<!--
文件名: service-layer.md
路径: docs/technical-docs/03-system-architecture/backend-arch/service-layer.md
功能: Service业务层详细设计文档
作者: CAUC-SEP技术团队
创建日期: 2026-03-28
-->

# Service业务层

## 📌 元数据
- **文档版本**：v2.1.0
- **最后更新**：2026-03-28
- **检索标签**：#Service层 #业务层 #业务编排 #异常处理 #安全兜底
- **关联模块**：API路由层、Driver驱动层、依赖注入容器
- **适用范围**：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. 职责定义](#1-职责定义)
- [2. 目录结构](#2-目录结构)
- [3. 正确实践示例](#3-正确实践示例)
- [4. Service层设计原则](#4-service层设计原则)

---

## 1. 职责定义

Service业务层是系统的核心，**负责以下职责**：

| 职责 | 说明 | 示例 |
|------|------|------|
| 业务逻辑编排 | 协调多个设备、多个步骤的业务流程 | PR路径多段联动、实验流程编排 |
| 异常处理 | 捕获异常、记录日志、执行兜底逻辑 | 通信失败时触发安全停机 |
| 日志记录 | 记录操作日志、审计日志、错误日志 | 记录运动指令执行结果 |
| 安全兜底 | 参数二次校验、限位保护、急停响应 | 超限位时拦截运动指令 |
| 状态管理 | 管理业务状态、缓存中间结果 | 实验状态机管理 |

**禁止事项**：
- 禁止包含硬件通信协议细节（Modbus寄存器地址、功能码）
- 禁止直接操作数据库（应调用Model层）
- 禁止直接操作串口/网络连接

---

## 2. 目录结构

```
backend/services/
├── __init__.py
├── motor_advanced_service.py        # 电机高级控制服务
├── electromagnet_advanced_service.py # 电磁铁高级控制服务
├── temperature_advanced_service.py   # 温度高级控制服务
├── piezo_advanced_service.py         # 压电陶瓷高级控制服务
├── picoammeter_advanced_service.py   # 皮安表高级控制服务
├── emergency_stop_service.py         # 急停服务（跨设备协调）
├── limit_protection_service.py       # 限位保护服务
├── device_coordinator_service.py     # 设备协调服务
├── data_acquisition_service.py       # 数据采集服务
├── data_analysis_service.py          # 数据分析服务
└── experiment_lifecycle_service.py   # 实验生命周期服务
```

---

## 3. 正确实践示例

```python
"""
步进电机高级控制服务

文件名: motor_advanced_service.py
路径: backend/services/motor_advanced_service.py
功能: 提供电机运动控制业务逻辑编排、限位校验、异常处理、安全兜底
作者: Backend Engineer Agent
创建日期: 2026-03-25
版本: 1.0.0

核心职责:
    - 业务逻辑编排: 协调运动控制、限位校验、状态监控
    - 异常处理: 捕获Driver层异常，执行安全兜底逻辑
    - 日志记录: 记录操作日志、错误日志
    - 安全兜底: 参数二次校验、限位保护、急停响应

依赖:
    - backend.core.dm2c_driver: DM2C步进驱动器（仅调用接口，不涉及协议细节）
    - backend.schemas.motor: 电机相关数据模型

安全约束:
    - 所有运动指令必须先执行软件限位预校验
    - 通信异常时必须触发安全状态锁止
    - 高危操作必须有完整审计日志
"""

import logging
from dataclasses import dataclass
from typing import Any

from core.dm2c_driver import DM2CDriver
from core.hardware import DeviceStatus
from schemas.motor import MoveRequest, MotorStatus

logger = logging.getLogger(__name__)


# ==================== 常量定义 ====================

# 软件限位默认值（脉冲）
DEFAULT_MIN_POSITION = 0
DEFAULT_MAX_POSITION = 50000

# 位置容差（脉冲）
POSITION_TOLERANCE = 10


@dataclass
class LimitConfig:
    """软件限位配置。"""
    min_position: int = DEFAULT_MIN_POSITION
    max_position: int = DEFAULT_MAX_POSITION
    enabled: bool = True


class MotorAdvancedService:
    """
    步进电机高级控制服务。

    提供电机运动控制业务逻辑编排，所有方法均集成软件限位二次校验、
    异常兜底停机逻辑，驱动层通信异常时自动触发安全状态锁止。

    Attributes:
        driver: DM2C驱动器实例
        limit_config: 软件限位配置

    Example:
        >>> service = MotorAdvancedService(driver)
        >>> result = await service.execute_absolute_move(request)
    """

    def __init__(self, driver: DM2CDriver) -> None:
        """
        初始化电机控制服务。

        Args:
            driver: DM2C驱动器实例
        """
        self._driver = driver
        self._limit_config = LimitConfig()
        self._logger = logging.getLogger(f"{__name__}.{self.__class__.__name__}")

    async def execute_absolute_move(self, request: MoveRequest) -> dict[str, Any]:
        """
        执行电机绝对定位运动。

        业务流程:
            1. 前置安全校验：检查设备连接状态
            2. 限位预校验：检查目标位置是否在软件限位范围内
            3. 状态检查：检查设备是否处于报警状态
            4. 执行运动：调用Driver层执行运动指令
            5. 结果处理：记录日志，返回执行结果

        Args:
            request: 电机运动请求，包含目标位置、速度等参数

        Returns:
            dict: 运动执行结果，包含目标位置、执行状态等

        Raises:
            ValueError: 目标位置超出软件限位范围
            RuntimeError: 设备未连接或处于报警状态

        安全约束:
            1. 运动指令下发前必须执行目标位置预校验
            2. 驱动器处于报警状态时，禁止下发任何运动指令
            3. 通信失败时必须记录错误日志，触发状态锁止
        """
        # 1. 前置安全校验：检查设备连接状态
        if self._driver.status != DeviceStatus.READY:
            error_msg = f"设备状态异常，当前状态: {self._driver.status.value}"
            self._logger.error(error_msg)
            raise RuntimeError(error_msg)

        # 2. 限位预校验：检查目标位置是否在软件限位范围内
        if self._limit_config.enabled:
            if not self._check_position_in_limits(request.target_position):
                error_msg = (
                    f"目标位置 {request.target_position} 超出软件限位范围 "
                    f"[{self._limit_config.min_position}, {self._limit_config.max_position}]"
                )
                self._logger.warning(error_msg)
                raise ValueError(error_msg)

        # 3. 状态检查：检查设备是否处于报警状态
        if await self._is_device_in_alarm():
            error_msg = "驱动器处于报警状态，请先复位报警"
            self._logger.error(error_msg)
            raise RuntimeError(error_msg)

        # 4. 执行运动：调用Driver层执行运动指令
        try:
            self._logger.info(
                f"执行绝对定位运动: 目标位置={request.target_position}, "
                f"速度={request.speed}"
            )
            success = await self._driver.move_absolute(
                position=request.target_position,
                speed=request.speed,
                acceleration=request.acceleration,
                deceleration=request.deceleration,
            )

            # 5. 结果处理：记录日志，返回执行结果
            if success:
                self._logger.info(f"运动指令执行成功: 目标位置={request.target_position}")
                return {
                    "success": True,
                    "target_position": request.target_position,
                    "speed": request.speed,
                }
            else:
                self._logger.error("运动指令执行失败: Driver返回失败状态")
                return {
                    "success": False,
                    "error": "Driver返回失败状态",
                }

        except Exception as e:
            # 通信异常兜底：记录日志，锁止设备
            self._logger.error(f"电机运动指令下发失败: {e}", exc_info=True)
            await self._lock_device_status()
            raise RuntimeError(f"运动指令下发失败: {e}") from e

    def _check_position_in_limits(self, position: int) -> bool:
        """
        检查位置是否在软件限位范围内。

        Args:
            position: 待检查的位置值（脉冲）

        Returns:
            bool: True表示在限位范围内，False表示超出限位
        """
        return (
            self._limit_config.min_position - POSITION_TOLERANCE
            <= position
            <= self._limit_config.max_position + POSITION_TOLERANCE
        )

    async def _is_device_in_alarm(self) -> bool:
        """
        检查设备是否处于报警状态。

        Returns:
            bool: True表示设备处于报警状态
        """
        alarm_code = await self._driver.read_alarm_code()
        return alarm_code != 0

    async def _lock_device_status(self) -> None:
        """
        锁止设备状态，禁止后续运动指令。

        安全兜底方法，在通信异常时调用。
        """
        self._logger.warning("设备状态已锁止，禁止后续运动指令")
        # 设置设备为错误状态
        self._driver.status = DeviceStatus.ERROR

    async def get_real_time_status(self) -> MotorStatus:
        """
        获取电机实时状态。

        Returns:
            MotorStatus: 电机状态数据模型
        """
        return await self._driver.get_status()
```

---

## 4. Service层设计原则

1. **业务逻辑内聚**：一个Service类负责一个业务领域
2. **异常处理完整**：所有异常必须捕获、记录、处理
3. **日志记录规范**：关键操作必须有INFO日志，异常必须有ERROR日志
4. **安全兜底机制**：通信失败时必须执行安全回退操作

---

## 相关文档

- [API路由层](./api-layer.md) - 调用Service层的上层
- [Driver驱动层](./driver-layer.md) - Service层调用的下层
- [分层反模式警示](./anti-pattern-warning.md) - Service层常见错误示例
- [依赖注入容器](../dependency-injection/di-container.md) - Service层依赖注入实现

---

## 关联上下文

→ 上级文档：[后端架构索引](./README.md)
→ 上级调用：[API路由层](./api-layer.md)
→ 下级调用：[Driver驱动层](./driver-layer.md)
→ 关联：[依赖注入-模块解耦](../dependency-injection/module-decoupling.md)

---

**文档修订历史**

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 从backend-architecture.md拆分 |
| v2.1.0 | 2026-03-28 | CAUC-SEP技术团队 | 独立文档，补充关联上下文 |
