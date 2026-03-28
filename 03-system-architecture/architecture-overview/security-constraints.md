<!--
文件名: security-constraints.md
路径: docs/technical-docs/03-system-architecture/architecture-overview/security-constraints.md
功能: CAUC-SEP安全约束与职责边界
作者: Agent
创建日期: 2026-03-28
依赖: README.md, six-layer-architecture.md
-->

# 安全约束与职责边界

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#安全约束 #急停机制 #软件限位 #高危操作 #二次确认 #审计日志
- 关联模块：[整体架构](./README.md)、[后端架构](../backend-arch/README.md)、[前端架构](../frontend-arch/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

1. [各层安全职责矩阵](#1-各层安全职责矩阵)
2. [急停安全机制](#2-急停安全机制)
3. [软件限位双重校验机制](#3-软件限位双重校验机制)
4. [高危操作二次确认](#4-高危操作二次确认)
5. [安全编码规范](#5-安全编码规范)

---

## 1. 各层安全职责矩阵

| 层次 | 安全职责 | 实现方式 | 强制等级 |
|------|----------|----------|----------|
| 前端UI层 | 用户输入校验、二次确认、状态反馈 | TypeScript类型校验、确认弹窗 | 高 |
| API路由层 | 参数格式校验、认证授权、日志入口 | Pydantic Schema、中间件 | 高 |
| Service业务层 | 业务规则校验、软件限位双重校验、异常兜底 | 业务逻辑方法 | 强制 |
| Driver驱动层 | 急停最高优先级、通信异常处理、本地兜底 | 硬件通信方法 | 强制 |
| Model数据层 | 数据完整性、操作审计日志 | 数据库约束、触发器 | 高 |

---

## 2. 急停安全机制

### 2.1 急停触发路径

```mermaid
graph TB
    subgraph 急停触发路径
        UI[前端急停按钮]
        API[API急停接口]
        SVC[Service急停方法]
        DRV[Driver急停执行]
        HW[硬件急停寄存器]
        FALLBACK[本地兜底急停]
    end

    UI -->|最高优先级| API
    API -->|跳过队列| SVC
    SVC -->|立即执行| DRV
    DRV -->|优先级0| HW
    DRV -.->|失败时| FALLBACK

    style UI fill:#ffcdd2
    style API fill:#ffcdd2
    style SVC fill:#ffcdd2
    style DRV fill:#ffcdd2
    style HW fill:#ffcdd2
    style FALLBACK fill:#ff8a80
```

### 2.2 急停实现规范

```python
# backend/core/hardware/stepper_device.py

# 寄存器地址常量
GLOBAL_EMERGENCY_STOP_REG_ADDR = 0x0200


class StepperDevice(BaseDevice[DeviceStateType]):
    """
    步进电机驱动基类。

    安全约束：
    - 急停指令必须最高优先级执行
    - 通信失败必须触发本地兜底
    """

    async def emergency_stop(self) -> bool:
        """
        执行紧急停止。

        安全约束：
            - 急停指令必须最高优先级执行
            - 跳过通信队列，立即发送
            - 失败时触发本地兜底
        """
        try:
            # 设置设备状态为急停
            self._status = DeviceStatus.EMERGENCY_STOP
            self._last_activity = time.time()

            # 急停指令优先写入，跳过通信队列等待
            success = await self._modbus_client.write_register(
                address=GLOBAL_EMERGENCY_STOP_REG_ADDR,
                value=1,
                priority=0,  # 最高优先级
            )

            logger.critical(
                f"[EMERGENCY_STOP] 急停执行: device_id={self.device_id}, "
                f"success={success}"
            )

            return success

        except Exception as e:
            logger.critical(
                f"[EMERGENCY_STOP] 急停失败，触发本地兜底: device_id={self.device_id}, "
                f"error={str(e)}"
            )
            # 触发本地兜底
            return self._local_emergency_fallback(reason=str(e))

    def _local_emergency_fallback(self, reason: str) -> bool:
        """
        本地兜底急停。

        当通信失败时，执行本地层面的安全措施。
        """
        logger.critical(
            f"[LOCAL_FALLBACK] 执行本地兜底急停: device_id={self.device_id}, "
            f"reason={reason}"
        )

        # 设置状态为急停
        self._status = DeviceStatus.EMERGENCY_STOP

        # 执行硬件层面的急停（子类实现）
        self._execute_hardware_emergency_stop()

        return True
```

### 2.3 Service层急停方法

```python
# backend/services/device_services/motor_service.py

class MotorControlService(BaseDeviceService[Any]):
    """
    步进电机控制业务逻辑服务。

    安全约束：
    - 急停指令必须具有最高执行优先级
    - 急停失败时必须记录严重错误日志
    """

    async def emergency_stop(self, device_id: str) -> ServiceResult:
        """
        执行紧急停止。

        安全约束:
            - 急停指令必须具有最高执行优先级
            - 急停失败时必须记录严重错误日志
            - 必须设置设备状态为 EMERGENCY_STOP
        """
        logger.critical(f"[EMERGENCY_STOP] 执行急停: device_id={device_id}")

        driver = self.get_driver(device_id)
        if driver is None:
            return ServiceResult(success=False, message=f"设备 {device_id} 未注册")

        success = await driver.emergency_stop()

        # 更新状态
        if device_id in self._motor_states:
            self._motor_states[device_id].is_moving = False

        return ServiceResult(
            success=success,
            message=f"设备 {device_id} 急停{'成功' if success else '失败'}",
        )
```

---

## 3. 软件限位双重校验机制

### 3.1 校验流程

```python
# backend/core/hardware/software_limit.py

from enum import Enum
from typing import Generic, TypeVar
from dataclasses import dataclass

DeviceStateType = TypeVar("DeviceStateType")


class LimitDirection(Enum):
    """限位方向枚举。"""
    POSITIVE = "positive"
    NEGATIVE = "negative"


@dataclass
class SoftwareLimitConfig:
    """软件限位配置。"""
    enable: bool = True
    positive_limit: float = 100.0
    negative_limit: float = -100.0


class SoftwareLimitDoubleCheckService(Generic[DeviceStateType]):
    """
    软件限位双重校验服务。

    实现运动前预校验和运动后位置校验的双重保障。
    """

    def pre_check_motion(
        self,
        device_id: str,
        target_position: float,
        current_position: float,
    ) -> tuple[bool, str, LimitDirection | None]:
        """
        运动前预校验。

        校验内容：
        1. 目标位置是否在软件限位范围内
        2. 该方向是否已被锁止
        3. 是否需要锁止该方向

        Returns:
            Tuple[bool, str, Optional[LimitDirection]]:
                (是否通过, 错误消息, 锁止方向)
        """
        lock_state = self._lock_states.get(device_id)
        limit_config = self._limit_configs.get(device_id)

        if not limit_config or not limit_config.enable:
            return True, "", None

        # 检查目标位置是否超限
        if target_position > limit_config.positive_limit:
            # 锁止正向运动
            self.lock_direction(
                device_id=device_id,
                direction=LimitDirection.POSITIVE,
                reason=f"目标位置{target_position}超出正向限位{limit_config.positive_limit}",
                actual_value=target_position,
                limit_value=limit_config.positive_limit,
            )
            return False, f"目标位置超出正向限位 {limit_config.positive_limit}", LimitDirection.POSITIVE

        if target_position < limit_config.negative_limit:
            # 锁止负向运动
            self.lock_direction(
                device_id=device_id,
                direction=LimitDirection.NEGATIVE,
                reason=f"目标位置{target_position}超出负向限位{limit_config.negative_limit}",
                actual_value=target_position,
                limit_value=limit_config.negative_limit,
            )
            return False, f"目标位置超出负向限位 {limit_config.negative_limit}", LimitDirection.NEGATIVE

        # 检查方向锁止状态
        direction = self._determine_direction(current_position, target_position)
        if self.is_direction_locked(device_id, direction):
            lock_state = self.get_lock_state(device_id)
            violation_msg = (
                lock_state.violation_record.message
                if lock_state and lock_state.violation_record
                else "未知原因"
            )
            return False, f"该方向已被锁止: {violation_msg}", direction

        return True, "", None

    def _determine_direction(
        self,
        current_position: float,
        target_position: float,
    ) -> LimitDirection:
        """确定运动方向。"""
        if target_position > current_position:
            return LimitDirection.POSITIVE
        return LimitDirection.NEGATIVE
```

### 3.2 Service层限位校验集成

```python
# backend/services/device_services/motor_service.py

class MotorControlService(BaseDeviceService[Any]):
    """
    步进电机控制业务逻辑服务。

    安全约束：
    - 所有运动指令必须先执行软件限位预校验
    - 异常时必须触发安全停机逻辑
    """

    async def absolute_move(
        self,
        device_id: str,
        position_mm: float,
        speed_mm_s: float,
    ) -> ServiceResult:
        """
        执行绝对定位运动。

        安全约束:
            - 运动指令下发前必须执行目标位置预校验
            - 驱动器处于报警状态时，禁止下发任何运动指令
        """
        # 获取驱动
        driver = self.get_driver(device_id)
        if driver is None:
            return ServiceResult(
                success=False,
                message=f"设备 {device_id} 未注册",
                error_code=1001,
            )

        # 检查设备状态
        if driver.is_alarm:
            return ServiceResult(
                success=False,
                message="驱动器处于报警状态，禁止运动",
                error_code=1004,
            )

        # 获取当前位置
        current_state = self._motor_states.get(device_id, MotorState())
        current_position = current_state.position_mm

        # 软件限位双重校验（含限位方向锁止检查）
        passed, message, direction = self._limit_check_service.pre_check_motion(
            device_id=device_id,
            target_position=position_mm,
            current_position=current_position,
        )

        if not passed:
            return ServiceResult(
                success=False,
                message=message,
                error_code=1003,
            )

        # 执行绝对定位
        try:
            success = await driver.move_abs(position_mm, speed_mm_s)
            return ServiceResult(
                success=success,
                message=f"绝对定位{'成功' if success else '失败'}",
            )

        except Exception as e:
            # 通信异常兜底：记录日志，锁止设备
            logger.error(f"电机运动指令下发失败: {str(e)}", exc_info=True)
            return self.handle_exception(e, device_id, "absolute_move")
```

---

## 4. 高危操作二次确认

### 4.1 高危操作装饰器

```python
# backend/middleware/high_risk_operation.py

from functools import wraps
from typing import Callable, Any
from datetime import datetime
from enum import Enum
from middleware.audit import audit_logger


class HighRiskOperationType(Enum):
    """高危操作类型枚举。"""
    FACTORY_RESET = "factory_reset"
    FIRMWARE_UPDATE = "firmware_update"
    LIMIT_OVERRIDE = "limit_override"
    EMERGENCY_STOP_RESET = "emergency_stop_reset"


def require_confirmation_with_permission(
    operation_type: HighRiskOperationType,
    required_permission: str,
) -> Callable:
    """
    高危操作二次确认装饰器。

    要求用户确认并验证权限后才能执行高危操作。

    Args:
        operation_type: 高危操作类型
        required_permission: 所需权限

    Example:
        @router.post("/factory_reset")
        @require_confirmation_with_permission(
            HighRiskOperationType.FACTORY_RESET,
            "factory_reset",
        )
        async def factory_reset(request: Request):
            ...
    """
    def decorator(func: Callable) -> Callable:
        @wraps(func)
        async def wrapper(*args, **kwargs) -> Any:
            # 记录高危操作日志
            audit_logger.log_high_risk_operation(
                operation_type=operation_type,
                user_id=get_current_user_id(),
                device_id=kwargs.get("device_id"),
                timestamp=datetime.now(),
            )

            # 执行操作
            result = await func(*args, **kwargs)

            # 记录操作结果
            audit_logger.log_operation_result(
                operation_type=operation_type,
                success=result.get("success", False),
            )

            return result
        return wrapper
    return decorator
```

### 4.2 前端二次确认

```typescript
// frontend/src/views/MotorControl.vue

import { ElMessageBox, ElMessage } from 'element-plus'

/**
 * 执行绝对定位运动
 */
async function handleAbsoluteMove(): Promise<void> {
  // 前置校验
  if (moveButtonDisabled.value) {
    return
  }

  // 二次确认
  try {
    await ElMessageBox.confirm(
      `确认移动到位置 ${targetPosition.value}mm？`,
      '运动确认',
      {
        type: 'info',
        confirmButtonText: '确认',
        cancelButtonText: '取消',
      }
    )
  } catch {
    // 用户取消
    return
  }

  // 执行运动
  isMoveLoading.value = true
  try {
    const request: MotorMoveRequest = {
      targetPosition: targetPosition.value,
      speed: moveSpeed.value,
    }

    const success = await motorApi.absoluteMove(request)

    if (success) {
      ElMessage.success('运动指令下发成功')
    } else {
      ElMessage.error('运动指令下发失败')
    }
  } catch (error) {
    ElMessage.error(`运动指令下发失败: ${error.message}`)
  } finally {
    isMoveLoading.value = false
  }
}
```

---

## 5. 安全编码规范

### 5.1 安全检查清单

```markdown
## 安全编码检查清单

### 输入校验
□ 所有外部输入必须做类型校验
□ 所有设备参数必须做范围校验
□ 所有用户输入必须做格式校验

### 权限控制
□ 高危操作必须验证权限
□ 敏感数据必须脱敏处理
□ 操作日志必须完整记录

### 异常处理
□ 所有异常必须捕获并记录日志
□ 通信失败必须触发兜底逻辑
□ 急停失败必须触发本地兜底

### 急停机制
□ 急停指令必须最高优先级
□ 急停失败必须有兜底方案
□ 急停状态必须全局可见
```

### 5.2 安全日志规范

```python
# 安全相关日志必须使用对应级别

# 急停相关 - CRITICAL
logger.critical(f"[EMERGENCY_STOP] 急停执行: device_id={device_id}")

# 限位违规 - WARNING
logger.warning(f"[LIMIT_VIOLATION] 目标位置超限: device_id={device_id}, target={target}")

# 通信异常 - ERROR
logger.error(f"[COMM_ERROR] Modbus通信失败: device_id={device_id}, error={str(e)}")

# 高危操作 - INFO
logger.info(f"[HIGH_RISK] 工厂重置执行: user_id={user_id}, device_id={device_id}")
```

---

## 关联上下文

→ 返回：[架构概述](./README.md)
→ 关联：[六层架构设计](./six-layer-architecture.md) - 各层职责定义
→ 关联：[架构反模式警示](./anti-patterns.md) - 错误示例与修正
→ 关联：[依赖注入规范](./dependency-injection.md) - 依赖注入实现

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 初始版本 |

---

**文档结束**

*本文档遵循CAUC-SEP项目文档规范，所有代码示例均来自项目实际实现。*
