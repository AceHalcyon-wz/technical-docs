# 设备控制通用功能

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#设备急停 #设备复位 #设备校准 #EmergencyStop #Calibration #DeviceCommonService #急停优先级
- 关联模块：设备状态管理、硬件抽象层、急停机制设计
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [1. 概述](#1-概述)
- [2. 设备急停标准流程](#2-设备急停标准流程)
  - [2.1 急停指令下发](#21-急停指令下发)
  - [2.2 急停状态确认](#22-急停状态确认)
  - [2.3 急停复位流程](#23-急停复位流程)
  - [2.4 完整急停流程代码示例](#24-完整急停流程代码示例)
- [3. 设备复位标准流程](#3-设备复位标准流程)
  - [3.1 复位前检查](#31-复位前检查)
  - [3.2 复位执行](#32-复位执行)
  - [3.3 复位后校验](#33-复位后校验)
  - [3.4 完整复位流程代码示例](#34-完整复位流程代码示例)
- [4. 设备校准标准流程](#4-设备校准标准流程)
  - [4.1 校准参数定义](#41-校准参数定义)
  - [4.2 校准执行流程](#42-校准执行流程)
  - [4.3 校准结果验证](#43-校准结果验证)
  - [4.4 完整校准流程代码示例](#44-完整校准流程代码示例)
- [5. 设备通用功能服务类](#5-设备通用功能服务类)
- [6. 最佳实践](#6-最佳实践)
- [7. 常见问题](#7-常见问题)
- [相关文档](#相关文档)
- [源代码参考](#源代码参考)
- [版本历史](#版本历史)

---

## 1. 概述

设备控制通用功能模块定义了CAUC-SEP项目中**设备急停**、**设备复位**、**设备校准**等控制操作的标准流程。该模块确保所有控制操作符合安全规范，**急停保障最高执行优先级**，高危操作包含二次校验。

[返回模块索引](./README.md) | [查看设备状态管理](./device-status.md)

---

## 2. 设备急停标准流程

**设备急停**是安全控制的核心功能，必须保障**最高执行优先级**和可靠性。

### 2.1 急停指令下发

**急停指令下发**必须跳过通信队列，立即执行。

#### 2.1.1 急停优先级定义

| 优先级 | 用途 | 说明 |
|--------|------|------|
| **0** | **急停指令** | 最高优先级，跳过通信队列 |
| **1** | 安全相关指令 | 报警清除、使能控制 |
| **2-3** | 实时控制指令 | 运动控制、位置设置 |
| **4-6** | 常规控制指令 | 参数配置、模式切换 |
| **7-9** | 状态查询指令 | 状态读取、诊断查询 |

#### 2.1.2 急停指令下发代码示例

```python
"""
设备急停服务
"""
import asyncio
import logging
import time
from dataclasses import dataclass, field
from enum import Enum
from typing import Any, Callable

from backend.core.hardware.device_types import DeviceStatus

logger = logging.getLogger(__name__)


class EmergencyStopLevel(Enum):
    """急停级别枚举。"""

    SOFT_STOP = "soft_stop"      # 软件停止（减速停止）
    HARD_STOP = "hard_stop"      # 硬件停止（立即停止）
    POWER_OFF = "power_off"      # 断电停止


@dataclass
class EmergencyStopResult:
    """
    急停结果数据类。

    Attributes:
        success: 是否成功
        level: 急停级别
        device_id: 设备ID
        timestamp: 时间戳
        error_message: 错误信息
        fallback_triggered: 是否触发兜底逻辑
    """

    success: bool
    level: EmergencyStopLevel
    device_id: str
    timestamp: float = field(default_factory=time.time)
    error_message: str | None = None
    fallback_triggered: bool = False


class DeviceEmergencyService:
    """
    设备急停服务。

    提供可靠的急停执行能力，支持多级急停、本地兜底。

    Attributes:
        _device: 设备实例
        _emergency_callbacks: 急停回调列表
        _last_emergency_time: 上次急停时间
    """

    # 急停指令优先级（最高）
    EMERGENCY_PRIORITY = 0

    # 急停超时时间
    EMERGENCY_TIMEOUT = 1.0

    def __init__(self, device: Any) -> None:
        """
        初始化急停服务。

        Args:
            device: 设备实例
        """
        self._device = device
        self._emergency_callbacks: list[Callable[[EmergencyStopResult], None]] = []
        self._last_emergency_time: float | None = None

    def add_emergency_callback(
        self, callback: Callable[[EmergencyStopResult], None]
    ) -> None:
        """
        添加急停回调。

        Args:
            callback: 回调函数
        """
        self._emergency_callbacks.append(callback)

    async def execute_emergency_stop(
        self,
        level: EmergencyStopLevel = EmergencyStopLevel.HARD_STOP,
    ) -> EmergencyStopResult:
        """
        执行急停操作。

        Args:
            level: 急停级别

        Returns:
            EmergencyStopResult: 急停结果

        安全约束:
            1. 急停指令必须使用最高优先级
            2. 急停失败必须触发本地兜底逻辑
            3. 急停后必须设置设备状态为EMERGENCY_STOP
            4. 所有急停操作记录完整日志
        """
        logger.critical(
            f"[EMERGENCY_STOP] 开始执行急停: device_id={self._device.device_id}, "
            f"level={level.value}"
        )

        result = EmergencyStopResult(
            success=False,
            level=level,
            device_id=self._device.device_id,
        )

        try:
            # 1. 执行急停（带超时）
            success = await asyncio.wait_for(
                self._execute_emergency_internal(level),
                timeout=self.EMERGENCY_TIMEOUT,
            )

            if success:
                result.success = True
                self._last_emergency_time = time.time()

                # 2. 设置急停状态
                self._device._state_manager.transition_to(
                    DeviceStatus.EMERGENCY_STOP,
                    reason=f"急停执行: level={level.value}",
                )

                logger.critical(
                    f"[EMERGENCY_STOP] 急停成功: device_id={self._device.device_id}"
                )

            else:
                # 3. 急停失败，触发本地兜底
                result.fallback_triggered = True
                result.error_message = "急停指令执行失败"

                await self._execute_local_fallback(level)

                logger.critical(
                    f"[EMERGENCY_STOP] 急停失败，已触发本地兜底: "
                    f"device_id={self._device.device_id}"
                )

        except asyncio.TimeoutError:
            # 4. 超时，触发本地兜底
            result.fallback_triggered = True
            result.error_message = f"急停超时: {self.EMERGENCY_TIMEOUT}s"

            await self._execute_local_fallback(level)

            logger.critical(
                f"[EMERGENCY_STOP] 急停超时，已触发本地兜底: "
                f"device_id={self._device.device_id}"
            )

        except Exception as e:
            # 5. 异常，触发本地兜底
            result.fallback_triggered = True
            result.error_message = f"急停异常: {e}"

            await self._execute_local_fallback(level)

            logger.critical(
                f"[EMERGENCY_STOP] 急停异常，已触发本地兜底: "
                f"device_id={self._device.device_id}, error={e}",
                exc_info=True,
            )

        # 6. 触发回调
        await self._notify_callbacks(result)

        return result

    async def _execute_emergency_internal(
        self, level: EmergencyStopLevel
    ) -> bool:
        """
        执行内部急停逻辑。

        Args:
            level: 急停级别

        Returns:
            bool: 是否成功
        """
        if level == EmergencyStopLevel.SOFT_STOP:
            # 软件停止：减速停止
            return await self._device.stop(emergency=False)

        elif level == EmergencyStopLevel.HARD_STOP:
            # 硬件停止：立即停止
            return await self._device.stop(emergency=True)

        elif level == EmergencyStopLevel.POWER_OFF:
            # 断电停止：禁用使能
            if hasattr(self._device, "_enable_motor"):
                return await self._device._enable_motor(False)
            return await self._device.stop(emergency=True)

        return False

    async def _execute_local_fallback(self, level: EmergencyStopLevel) -> None:
        """
        执行本地兜底逻辑。

        Args:
            level: 急停级别

        安全约束:
            1. 本地兜底不依赖外部通信
            2. 直接操作硬件实现急停
        """
        logger.critical(
            f"[LOCAL_FALLBACK] 执行本地急停兜底: device_id={self._device.device_id}"
        )

        # 设置急停状态
        self._device._state_manager.transition_to(
            DeviceStatus.EMERGENCY_STOP,
            reason="本地兜底急停",
        )

        # 执行硬件层急停
        if hasattr(self._device, "_execute_hardware_emergency_stop"):
            try:
                self._device._execute_hardware_emergency_stop()
            except Exception as e:
                logger.error(f"[LOCAL_FALLBACK] 硬件急停失败: {e}")

    async def _notify_callbacks(self, result: EmergencyStopResult) -> None:
        """通知所有急停回调。"""
        for callback in self._emergency_callbacks:
            try:
                if asyncio.iscoroutinefunction(callback):
                    await callback(result)
                else:
                    callback(result)
            except Exception as e:
                logger.error(f"急停回调执行异常: {e}")

    @property
    def last_emergency_time(self) -> float | None:
        """获取上次急停时间。"""
        return self._last_emergency_time


# 使用示例
async def example_emergency_stop():
    """急停示例。"""
    from backend.devices.motor.dm2c_motor_device import DM2CMotorDevice

    device = DM2CMotorDevice(
        device_id="motor_x",
        config={"port": "COM3"},
    )

    await device.connect()

    # 创建急停服务
    emergency_service = DeviceEmergencyService(device)

    # 添加急停回调
    def on_emergency(result: EmergencyStopResult):
        print(f"急停结果: success={result.success}, level={result.level.value}")

    emergency_service.add_emergency_callback(on_emergency)

    # 执行急停
    result = await emergency_service.execute_emergency_stop(
        level=EmergencyStopLevel.HARD_STOP
    )

    print(f"急停执行完成: {result}")

    await device.disconnect()
```

---

### 2.2 急停状态确认

急停状态确认确保设备已进入安全状态。

#### 2.2.1 急停状态确认代码示例

```python
"""
急停状态确认
"""
import asyncio
import logging
import time
from typing import Any

from backend.core.hardware.device_types import DeviceStatus

logger = logging.getLogger(__name__)


async def confirm_emergency_stop_state(
    device: Any,
    timeout: float = 5.0,
    poll_interval: float = 0.1,
) -> dict[str, Any]:
    """
    确认急停状态。

    Args:
        device: 设备实例
        timeout: 确认超时时间（秒）
        poll_interval: 轮询间隔（秒）

    Returns:
        Dict[str, Any]: 确认结果
            - confirmed: 是否确认
            - device_status: 设备状态
            - is_moving: 是否正在运动
            - position: 当前位置
            - timestamp: 确认时间戳

    安全约束:
        1. 急停确认必须验证设备已停止运动
        2. 急停确认必须验证设备状态为EMERGENCY_STOP
        3. 确认超时视为确认失败
    """
    start_time = time.time()
    result = {
        "confirmed": False,
        "device_status": None,
        "is_moving": None,
        "position": None,
        "timestamp": None,
    }

    while time.time() - start_time < timeout:
        try:
            # 读取设备状态
            status = await device.get_status()

            result["device_status"] = status.get("status")
            result["is_moving"] = status.get("is_moving", False)
            result["position"] = status.get("position_mm")
            result["timestamp"] = time.time()

            # 检查是否满足急停状态
            is_emergency_status = (
                device.status == DeviceStatus.EMERGENCY_STOP
            )
            is_stopped = not result["is_moving"]

            if is_emergency_status and is_stopped:
                result["confirmed"] = True
                logger.info(
                    f"急停状态确认成功: device_id={device.device_id}, "
                    f"status={result['device_status']}, "
                    f"is_moving={result['is_moving']}"
                )
                return result

            await asyncio.sleep(poll_interval)

        except Exception as e:
            logger.error(f"急停状态确认异常: {e}")
            await asyncio.sleep(poll_interval)

    # 超时
    logger.error(
        f"急停状态确认超时: device_id={device.device_id}, "
        f"timeout={timeout}s"
    )
    return result
```

---

### 2.3 急停复位流程

急停复位流程确保设备从急停状态安全恢复。

#### 2.3.1 急停复位流程图

```
┌─────────────────────────────────────────────────────────┐
│              EMERGENCY_STOP 状态                         │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           1. 检查急停原因                               │
│              - 确认急停触发条件已解除                    │
│              - 检查是否存在设备故障                     │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           2. 清除报警状态                               │
│              - 读取报警代码                             │
│              - 执行报警清除                             │
│              - 验证报警已清除                           │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           3. 恢复设备使能                               │
│              - 检查使能状态                             │
│              - 执行使能操作                             │
│              - 验证使能成功                             │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           4. 状态转换                                   │
│              - 设置设备状态为READY                      │
│              - 记录复位日志                             │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│              READY 状态                                 │
└─────────────────────────────────────────────────────────┘
```

#### 2.3.2 急停复位代码示例

```python
"""
急停复位服务
"""
import asyncio
import logging
import time
from dataclasses import dataclass, field
from typing import Any

from backend.core.hardware.device_types import DeviceStatus

logger = logging.getLogger(__name__)


@dataclass
class EmergencyResetResult:
    """
    急停复位结果数据类。

    Attributes:
        success: 是否成功
        device_id: 设备ID
        alarm_cleared: 报警是否已清除
        enabled: 是否已使能
        error_message: 错误信息
        timestamp: 时间戳
    """

    success: bool
    device_id: str
    alarm_cleared: bool = False
    enabled: bool = False
    error_message: str | None = None
    timestamp: float = field(default_factory=time.time)


async def reset_from_emergency_stop(device: Any) -> EmergencyResetResult:
    """
    从急停状态复位。

    Args:
        device: 设备实例

    Returns:
        EmergencyResetResult: 复位结果

    安全约束:
        1. 复位前必须确认急停触发条件已解除
        2. 复位必须清除所有报警
        3. 复位失败必须保持EMERGENCY_STOP状态
        4. 所有操作记录完整日志
    """
    logger.info(
        f"[EMERGENCY_RESET] 开始急停复位: device_id={device.device_id}"
    )

    result = EmergencyResetResult(
        success=False,
        device_id=device.device_id,
    )

    # 1. 检查当前状态
    if device.status != DeviceStatus.EMERGENCY_STOP:
        logger.warning(
            f"设备非急停状态，当前状态: {device.status.value}"
        )
        result.error_message = f"设备非急停状态: {device.status.value}"
        return result

    try:
        # 2. 清除报警
        if hasattr(device, "reset_alarm"):
            alarm_success = await device.reset_alarm()
            if alarm_success:
                result.alarm_cleared = True
                logger.info("报警已清除")
            else:
                result.error_message = "报警清除失败"
                logger.error("报警清除失败")
                return result

        # 3. 恢复使能
        if hasattr(device, "_enable_motor"):
            enable_success = await device._enable_motor(True)
            if enable_success:
                result.enabled = True
                logger.info("设备已使能")
            else:
                result.error_message = "设备使能失败"
                logger.error("设备使能失败")
                return result

        # 4. 设置就绪状态
        device._state_manager.transition_to(
            DeviceStatus.READY,
            reason="急停复位成功",
        )

        result.success = True
        logger.info(
            f"[EMERGENCY_RESET] 急停复位成功: device_id={device.device_id}"
        )

        return result

    except Exception as e:
        result.error_message = f"复位异常: {e}"
        logger.error(
            f"[EMERGENCY_RESET] 急停复位异常: device_id={device.device_id}, "
            f"error={e}",
            exc_info=True,
        )

        # 保持急停状态
        return result


# 使用示例
async def example_emergency_reset():
    """急停复位示例。"""
    from backend.devices.motor.dm2c_motor_device import DM2CMotorDevice

    device = DM2CMotorDevice(
        device_id="motor_x",
        config={"port": "COM3"},
    )

    await device.connect()

    # 执行急停
    emergency_service = DeviceEmergencyService(device)
    await emergency_service.execute_emergency_stop()

    # 确认急停状态
    confirm_result = await confirm_emergency_stop_state(device)
    print(f"急停状态确认: {confirm_result}")

    # 执行复位
    reset_result = await reset_from_emergency_stop(device)
    print(f"复位结果: {reset_result}")

    await device.disconnect()
```

---

### 2.4 完整急停流程代码示例

```python
"""
设备急停完整流程示例
包含：急停下发、状态确认、复位恢复
"""
import asyncio
import logging
from typing import Any

logger = logging.getLogger(__name__)


class DeviceEmergencyController:
    """
    设备急停控制器。

    整合急停下发、状态确认、复位恢复能力。

    Attributes:
        _device: 设备实例
        _emergency_service: 急停服务
    """

    def __init__(self, device: Any) -> None:
        """
        初始化急停控制器。

        Args:
            device: 设备实例
        """
        self._device = device
        self._emergency_service = DeviceEmergencyService(device)

    async def emergency_stop(
        self,
        level: EmergencyStopLevel = EmergencyStopLevel.HARD_STOP,
        confirm: bool = True,
        timeout: float = 5.0,
    ) -> dict[str, Any]:
        """
        执行急停（完整流程）。

        Args:
            level: 急停级别
            confirm: 是否确认状态
            timeout: 确认超时时间

        Returns:
            Dict[str, Any]: 急停结果
        """
        # 1. 执行急停
        stop_result = await self._emergency_service.execute_emergency_stop(level)

        if not stop_result.success:
            return {
                "success": False,
                "stop_result": stop_result,
                "confirm_result": None,
            }

        # 2. 确认急停状态
        if confirm:
            confirm_result = await confirm_emergency_stop_state(
                self._device, timeout=timeout
            )
            return {
                "success": confirm_result["confirmed"],
                "stop_result": stop_result,
                "confirm_result": confirm_result,
            }

        return {
            "success": True,
            "stop_result": stop_result,
            "confirm_result": None,
        }

    async def reset_emergency(self) -> EmergencyResetResult:
        """
        复位急停状态。

        Returns:
            EmergencyResetResult: 复位结果
        """
        return await reset_from_emergency_stop(self._device)

    def add_emergency_callback(
        self, callback: Callable[[EmergencyStopResult], None]
    ) -> None:
        """
        添加急停回调。

        Args:
            callback: 回调函数
        """
        self._emergency_service.add_emergency_callback(callback)


# 完整流程示例
async def example_full_emergency_flow():
    """完整急停流程示例。"""
    from backend.devices.motor.dm2c_motor_device import DM2CMotorDevice

    device = DM2CMotorDevice(
        device_id="motor_x",
        config={"port": "COM3"},
    )

    await device.connect()

    # 创建急停控制器
    controller = DeviceEmergencyController(device)

    # 添加急停回调
    def on_emergency(result):
        print(f"[回调] 急停执行: success={result.success}")

    controller.add_emergency_callback(on_emergency)

    # 执行急停（带状态确认）
    result = await controller.emergency_stop(
        level=EmergencyStopLevel.HARD_STOP,
        confirm=True,
        timeout=5.0,
    )

    print(f"急停结果: {result}")

    # 等待一段时间
    await asyncio.sleep(2.0)

    # 复位急停
    reset_result = await controller.reset_emergency()
    print(f"复位结果: {reset_result}")

    await device.disconnect()
```

---

## 3. 设备复位标准流程

设备复位流程用于将设备从异常状态恢复到正常工作状态。

### 3.1 复位前检查

复位前检查确保设备满足复位条件。

#### 3.1.1 复位条件检查清单

| 检查项 | 检查方法 | 不满足时的处理 |
|-------|---------|---------------|
| 设备已连接 | 检查连接状态 | 提示先连接设备 |
| 无活动报警 | 读取报警代码 | 先清除报警 |
| 无运动任务 | 检查运动状态 | 先停止运动 |
| 参数有效 | 检查配置参数 | 提示重新配置 |

#### 3.1.2 复位前检查代码示例

```python
"""
设备复位前检查
"""
import logging
from dataclasses import dataclass, field
from typing import Any

from backend.core.hardware.device_types import DeviceStatus

logger = logging.getLogger(__name__)


@dataclass
class ResetPreCheckResult:
    """
    复位前检查结果数据类。

    Attributes:
        can_reset: 是否可以复位
        device_connected: 设备是否已连接
        no_active_alarm: 是否无活动报警
        no_motion_task: 是否无运动任务
        params_valid: 参数是否有效
        issues: 问题列表
    """

    can_reset: bool
    device_connected: bool = True
    no_active_alarm: bool = True
    no_motion_task: bool = True
    params_valid: bool = True
    issues: list[str] = field(default_factory=list)


async def pre_reset_check(device: Any) -> ResetPreCheckResult:
    """
    复位前检查。

    Args:
        device: 设备实例

    Returns:
        ResetPreCheckResult: 检查结果
    """
    result = ResetPreCheckResult(can_reset=True)

    # 1. 检查设备连接状态
    if device.status == DeviceStatus.DISCONNECTED:
        result.device_connected = False
        result.issues.append("设备未连接")
        result.can_reset = False

    # 2. 检查报警状态
    if hasattr(device, "_state"):
        alarm_code = getattr(device._state, "alarm_code", 0)
        if alarm_code != 0:
            result.no_active_alarm = False
            result.issues.append(f"存在活动报警: 0x{alarm_code:04X}")

    # 3. 检查运动状态
    if hasattr(device, "_state"):
        is_moving = getattr(device._state, "is_moving", False)
        if is_moving:
            result.no_motion_task = False
            result.issues.append("设备正在运动中")

    # 4. 检查参数有效性
    if hasattr(device, "_limit_config"):
        limit_config = device._limit_config
        if not limit_config.enable:
            result.params_valid = False
            result.issues.append("软件限位未启用")

    # 综合判断
    result.can_reset = (
        result.device_connected
        and result.no_active_alarm
        and result.no_motion_task
    )

    if result.issues:
        logger.warning(f"复位前检查发现问题: {result.issues}")

    return result
```

---

### 3.2 复位执行

复位执行按照标准流程恢复设备状态。

#### 3.2.1 复位执行步骤

```
┌─────────────────────────────────────────────────────────┐
│           1. 停止所有运动                               │
│              - 发送停止指令                             │
│              - 等待运动停止                             │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           2. 清除报警状态                               │
│              - 读取报警代码                             │
│              - 执行报警清除                             │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           3. 恢复默认参数                               │
│              - 加载默认配置                             │
│              - 应用到设备                               │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           4. 恢复设备使能                               │
│              - 检查使能状态                             │
│              - 执行使能操作                             │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           5. 设置就绪状态                               │
│              - 更新设备状态                             │
│              - 记录复位日志                             │
└─────────────────────────────────────────────────────────┘
```

#### 3.2.2 复位执行代码示例

```python
"""
设备复位执行
"""
import asyncio
import logging
import time
from dataclasses import dataclass, field
from typing import Any

from backend.core.hardware.device_types import DeviceStatus

logger = logging.getLogger(__name__)


@dataclass
class ResetResult:
    """
    复位结果数据类。

    Attributes:
        success: 是否成功
        device_id: 设备ID
        motion_stopped: 运动是否已停止
        alarm_cleared: 报警是否已清除
        params_restored: 参数是否已恢复
        enabled: 是否已使能
        error_message: 错误信息
        timestamp: 时间戳
    """

    success: bool
    device_id: str
    motion_stopped: bool = False
    alarm_cleared: bool = False
    params_restored: bool = False
    enabled: bool = False
    error_message: str | None = None
    timestamp: float = field(default_factory=time.time)


async def execute_device_reset(device: Any) -> ResetResult:
    """
    执行设备复位。

    Args:
        device: 设备实例

    Returns:
        ResetResult: 复位结果

    安全约束:
        1. 复位前必须执行预检查
        2. 复位失败必须记录详细错误信息
        3. 复位后必须验证设备状态
    """
    logger.info(f"[RESET] 开始设备复位: device_id={device.device_id}")

    result = ResetResult(
        success=False,
        device_id=device.device_id,
    )

    try:
        # 1. 复位前检查
        pre_check = await pre_reset_check(device)
        if not pre_check.can_reset:
            result.error_message = f"复位前检查失败: {pre_check.issues}"
            logger.error(f"[RESET] {result.error_message}")
            return result

        # 2. 停止运动
        if hasattr(device, "stop"):
            stop_success = await device.stop(emergency=False)
            if stop_success:
                result.motion_stopped = True
                logger.info("[RESET] 运动已停止")
            else:
                result.error_message = "停止运动失败"
                return result

        # 3. 清除报警
        if hasattr(device, "reset_alarm"):
            alarm_success = await device.reset_alarm()
            if alarm_success:
                result.alarm_cleared = True
                logger.info("[RESET] 报警已清除")
            else:
                logger.warning("[RESET] 报警清除失败，继续复位")

        # 4. 恢复默认参数
        if hasattr(device, "_restore_default_params"):
            params_success = await device._restore_default_params()
            if params_success:
                result.params_restored = True
                logger.info("[RESET] 参数已恢复")

        # 5. 恢复使能
        if hasattr(device, "_enable_motor"):
            enable_success = await device._enable_motor(True)
            if enable_success:
                result.enabled = True
                logger.info("[RESET] 设备已使能")

        # 6. 设置就绪状态
        device._state_manager.transition_to(
            DeviceStatus.READY,
            reason="设备复位完成",
        )

        result.success = True
        logger.info(f"[RESET] 设备复位成功: device_id={device.device_id}")

        return result

    except Exception as e:
        result.error_message = f"复位异常: {e}"
        logger.error(
            f"[RESET] 设备复位异常: device_id={device.device_id}, error={e}",
            exc_info=True,
        )
        return result
```

---

### 3.3 复位后校验

复位后校验确保设备已正确恢复到就绪状态。

#### 3.3.1 复位后校验代码示例

```python
"""
设备复位后校验
"""
import asyncio
import logging
import time
from typing import Any

from backend.core.hardware.device_types import DeviceStatus

logger = logging.getLogger(__name__)


async def verify_reset_result(
    device: Any,
    timeout: float = 5.0,
) -> dict[str, Any]:
    """
    验证复位结果。

    Args:
        device: 设备实例
        timeout: 验证超时时间

    Returns:
        Dict[str, Any]: 验证结果
            - verified: 是否验证通过
            - status: 设备状态
            - alarm_code: 报警代码
            - is_enabled: 是否使能
            - is_moving: 是否运动中
            - position: 当前位置
    """
    start_time = time.time()
    result = {
        "verified": False,
        "status": None,
        "alarm_code": None,
        "is_enabled": None,
        "is_moving": None,
        "position": None,
    }

    while time.time() - start_time < timeout:
        try:
            # 读取设备状态
            status = await device.get_status()

            result["status"] = status.get("status")
            result["alarm_code"] = status.get("alarm_code", 0)
            result["is_enabled"] = status.get("is_enabled", False)
            result["is_moving"] = status.get("is_moving", False)
            result["position"] = status.get("position_mm")

            # 验证条件
            is_ready = device.status == DeviceStatus.READY
            no_alarm = result["alarm_code"] == 0
            is_enabled = result["is_enabled"]
            not_moving = not result["is_moving"]

            if is_ready and no_alarm and is_enabled and not_moving:
                result["verified"] = True
                logger.info(
                    f"复位验证成功: device_id={device.device_id}, "
                    f"status={result['status']}"
                )
                return result

            await asyncio.sleep(0.1)

        except Exception as e:
            logger.error(f"复位验证异常: {e}")
            await asyncio.sleep(0.1)

    logger.error(
        f"复位验证超时: device_id={device.device_id}, timeout={timeout}s"
    )
    return result
```

---

### 3.4 完整复位流程代码示例

```python
"""
设备复位完整流程示例
"""
import asyncio
import logging
from typing import Any

logger = logging.getLogger(__name__)


class DeviceResetService:
    """
    设备复位服务。

    整合复位前检查、复位执行、复位后校验能力。

    Attributes:
        _device: 设备实例
    """

    def __init__(self, device: Any) -> None:
        """
        初始化复位服务。

        Args:
            device: 设备实例
        """
        self._device = device

    async def reset(self, verify: bool = True) -> dict[str, Any]:
        """
        执行设备复位（完整流程）。

        Args:
            verify: 是否执行复位后校验

        Returns:
            Dict[str, Any]: 复位结果
                - pre_check: 复位前检查结果
                - reset_result: 复位执行结果
                - verify_result: 复位后校验结果
        """
        result = {
            "pre_check": None,
            "reset_result": None,
            "verify_result": None,
        }

        # 1. 复位前检查
        result["pre_check"] = await pre_reset_check(self._device)

        if not result["pre_check"].can_reset:
            logger.error(
                f"复位前检查失败: issues={result['pre_check'].issues}"
            )
            return result

        # 2. 执行复位
        result["reset_result"] = await execute_device_reset(self._device)

        if not result["reset_result"].success:
            logger.error(f"复位执行失败: {result['reset_result'].error_message}")
            return result

        # 3. 复位后校验
        if verify:
            result["verify_result"] = await verify_reset_result(self._device)

            if not result["verify_result"]["verified"]:
                logger.error("复位后校验失败")

        return result


# 使用示例
async def example_device_reset():
    """设备复位示例。"""
    from backend.devices.motor.dm2c_motor_device import DM2CMotorDevice

    device = DM2CMotorDevice(
        device_id="motor_x",
        config={"port": "COM3"},
    )

    await device.connect()

    # 创建复位服务
    reset_service = DeviceResetService(device)

    # 执行复位
    result = await reset_service.reset(verify=True)

    print(f"复位结果: {result}")

    await device.disconnect()
```

---

## 4. 设备校准标准流程

设备校准流程用于校准设备参数，确保设备精度。

### 4.1 校准参数定义

校准参数定义了校准所需的配置信息。

#### 4.1.1 校准参数数据类

```python
"""
设备校准参数定义
"""
from dataclasses import dataclass, field
from enum import Enum
from typing import Any


class CalibrationType(Enum):
    """校准类型枚举。"""

    POSITION = "position"          # 位置校准
    VELOCITY = "velocity"          # 速度校准
    HOME = "home"                  # 回零校准
    SENSOR = "sensor"              # 传感器校准
    FULL = "full"                  # 完全校准


class CalibrationStatus(Enum):
    """校准状态枚举。"""

    IDLE = "idle"                  # 空闲
    IN_PROGRESS = "in_progress"    # 校准中
    COMPLETED = "completed"        # 已完成
    FAILED = "failed"              # 失败
    CANCELLED = "cancelled"        # 已取消


@dataclass
class CalibrationParameter:
    """
    校准参数数据类。

    Attributes:
        name: 参数名称
        target_value: 目标值
        tolerance: 容差
        unit: 单位
        min_value: 最小值
        max_value: 最大值
        description: 描述
    """

    name: str
    target_value: float
    tolerance: float = 0.01
    unit: str = ""
    min_value: float | None = None
    max_value: float | None = None
    description: str = ""

    def validate(self) -> bool:
        """验证参数有效性。"""
        if self.tolerance < 0:
            return False
        if self.min_value is not None and self.target_value < self.min_value:
            return False
        if self.max_value is not None and self.target_value > self.max_value:
            return False
        return True


@dataclass
class CalibrationConfig:
    """
    校准配置数据类。

    Attributes:
        calibration_type: 校准类型
        parameters: 校准参数列表
        auto_save: 是否自动保存
        retry_count: 重试次数
        timeout: 超时时间（秒）
    """

    calibration_type: CalibrationType
    parameters: list[CalibrationParameter] = field(default_factory=list)
    auto_save: bool = True
    retry_count: int = 3
    timeout: float = 60.0

    def validate(self) -> bool:
        """验证配置有效性。"""
        if self.retry_count < 0:
            return False
        if self.timeout <= 0:
            return False
        for param in self.parameters:
            if not param.validate():
                return False
        return True
```

---

### 4.2 校准执行流程

校准执行流程按照标准步骤执行校准操作。

#### 4.2.1 校准执行流程图

```
┌─────────────────────────────────────────────────────────┐
│           1. 校准前准备                                 │
│              - 检查设备状态                             │
│              - 加载校准配置                             │
│              - 记录初始状态                             │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           2. 执行校准操作                               │
│              - 设置校准参数                             │
│              - 执行校准动作                             │
│              - 等待校准完成                             │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           3. 校准结果验证                               │
│              - 读取校准结果                             │
│              - 计算校准误差                             │
│              - 判断是否通过                             │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           4. 保存校准结果                               │
│              - 保存参数到设备                           │
│              - 记录校准日志                             │
│              - 更新校准状态                             │
└─────────────────────────────────────────────────────────┘
```

#### 4.2.2 校准执行代码示例

```python
"""
设备校准执行
"""
import asyncio
import logging
import time
from dataclasses import dataclass, field
from typing import Any, Callable

from backend.core.hardware.device_types import DeviceStatus

logger = logging.getLogger(__name__)


@dataclass
class CalibrationResult:
    """
    校准结果数据类。

    Attributes:
        success: 是否成功
        calibration_type: 校准类型
        device_id: 设备ID
        parameters: 参数校准结果
        errors: 误差列表
        timestamp: 时间戳
        error_message: 错误信息
    """

    success: bool
    calibration_type: CalibrationType
    device_id: str
    parameters: dict[str, dict[str, Any]] = field(default_factory=dict)
    errors: dict[str, float] = field(default_factory=dict)
    timestamp: float = field(default_factory=time.time)
    error_message: str | None = None


class DeviceCalibrationService:
    """
    设备校准服务。

    提供标准化的设备校准能力。

    Attributes:
        _device: 设备实例
        _status: 校准状态
        _progress: 校准进度
        _progress_callback: 进度回调
    """

    def __init__(self, device: Any) -> None:
        """
        初始化校准服务。

        Args:
            device: 设备实例
        """
        self._device = device
        self._status = CalibrationStatus.IDLE
        self._progress = 0.0
        self._progress_callback: Callable[[float, str], None] | None = None

    @property
    def status(self) -> CalibrationStatus:
        """获取校准状态。"""
        return self._status

    @property
    def progress(self) -> float:
        """获取校准进度。"""
        return self._progress

    def set_progress_callback(
        self, callback: Callable[[float, str], None]
    ) -> None:
        """
        设置进度回调。

        Args:
            callback: 回调函数
        """
        self._progress_callback = callback

    async def calibrate(
        self,
        config: CalibrationConfig,
    ) -> CalibrationResult:
        """
        执行设备校准。

        Args:
            config: 校准配置

        Returns:
            CalibrationResult: 校准结果

        安全约束:
            1. 校准前必须检查设备状态
            2. 校准过程必须监控设备状态
            3. 校准失败必须恢复安全状态
        """
        logger.info(
            f"[CALIBRATION] 开始校准: device_id={self._device.device_id}, "
            f"type={config.calibration_type.value}"
        )

        result = CalibrationResult(
            success=False,
            calibration_type=config.calibration_type,
            device_id=self._device.device_id,
        )

        # 1. 校准前准备
        if not await self._prepare_calibration(config):
            result.error_message = "校准前准备失败"
            return result

        self._status = CalibrationStatus.IN_PROGRESS
        self._progress = 0.0

        try:
            # 2. 执行校准
            if config.calibration_type == CalibrationType.POSITION:
                result = await self._calibrate_position(config)
            elif config.calibration_type == CalibrationType.HOME:
                result = await self._calibrate_home(config)
            elif config.calibration_type == CalibrationType.FULL:
                result = await self._calibrate_full(config)
            else:
                result.error_message = f"不支持的校准类型: {config.calibration_type.value}"

            # 3. 保存校准结果
            if result.success and config.auto_save:
                await self._save_calibration_result(result)

            self._status = (
                CalibrationStatus.COMPLETED
                if result.success
                else CalibrationStatus.FAILED
            )

            logger.info(
                f"[CALIBRATION] 校准完成: device_id={self._device.device_id}, "
                f"success={result.success}"
            )

            return result

        except asyncio.CancelledError:
            self._status = CalibrationStatus.CANCELLED
            result.error_message = "校准被取消"
            logger.warning(f"[CALIBRATION] 校准被取消: device_id={self._device.device_id}")
            return result

        except Exception as e:
            self._status = CalibrationStatus.FAILED
            result.error_message = f"校准异常: {e}"
            logger.error(
                f"[CALIBRATION] 校准异常: device_id={self._device.device_id}, "
                f"error={e}",
                exc_info=True,
            )
            return result

        finally:
            self._progress = 1.0 if result.success else 0.0

    async def _prepare_calibration(self, config: CalibrationConfig) -> bool:
        """
        校准前准备。

        Args:
            config: 校准配置

        Returns:
            bool: 是否准备成功
        """
        # 检查设备状态
        if self._device.status != DeviceStatus.READY:
            logger.error(
                f"设备状态非READY: {self._device.status.value}"
            )
            return False

        # 验证配置
        if not config.validate():
            logger.error("校准配置无效")
            return False

        # 设置校准状态
        self._device._state_manager.transition_to(
            DeviceStatus.CALIBRATING,
            reason=f"开始校准: {config.calibration_type.value}",
        )

        return True

    async def _calibrate_position(
        self, config: CalibrationConfig
    ) -> CalibrationResult:
        """
        位置校准。

        Args:
            config: 校准配置

        Returns:
            CalibrationResult: 校准结果
        """
        result = CalibrationResult(
            success=True,
            calibration_type=config.calibration_type,
            device_id=self._device.device_id,
        )

        total_params = len(config.parameters)

        for i, param in enumerate(config.parameters):
            self._update_progress(i / total_params, f"校准参数: {param.name}")

            # 执行校准动作
            calib_success = await self._execute_position_calibration(param)

            # 验证校准结果
            if calib_success:
                error = await self._verify_position_calibration(param)
                result.parameters[param.name] = {
                    "target": param.target_value,
                    "tolerance": param.tolerance,
                    "error": error,
                    "passed": abs(error) <= param.tolerance,
                }
                result.errors[param.name] = error

                if abs(error) > param.tolerance:
                    result.success = False

        self._update_progress(1.0, "校准完成")
        return result

    async def _calibrate_home(
        self, config: CalibrationConfig
    ) -> CalibrationResult:
        """
        回零校准。

        Args:
            config: 校准配置

        Returns:
            CalibrationResult: 校准结果
        """
        result = CalibrationResult(
            success=False,
            calibration_type=config.calibration_type,
            device_id=self._device.device_id,
        )

        self._update_progress(0.0, "开始回零校准")

        # 执行回零
        if hasattr(self._device, "home"):
            home_success = await self._device.home()
            if home_success:
                # 等待回零完成
                await asyncio.sleep(2.0)

                # 验证回零结果
                position = await self._device.read_position()
                home_position = position.get("position_mm", 0.0)

                result.parameters["home_position"] = {
                    "target": 0.0,
                    "actual": home_position,
                    "error": abs(home_position),
                }
                result.errors["home_position"] = abs(home_position)
                result.success = abs(home_position) < 0.1  # 容差0.1mm

        self._update_progress(1.0, "回零校准完成")
        return result

    async def _calibrate_full(
        self, config: CalibrationConfig
    ) -> CalibrationResult:
        """
        完全校准。

        Args:
            config: 校准配置

        Returns:
            CalibrationResult: 校准结果
        """
        result = CalibrationResult(
            success=True,
            calibration_type=config.calibration_type,
            device_id=self._device.device_id,
        )

        # 1. 回零校准
        self._update_progress(0.0, "回零校准")
        home_result = await self._calibrate_home(config)
        if not home_result.success:
            result.success = False
            result.error_message = "回零校准失败"
            return result

        # 2. 位置校准
        self._update_progress(0.5, "位置校准")
        position_result = await self._calibrate_position(config)
        if not position_result.success:
            result.success = False
            result.error_message = "位置校准失败"

        result.parameters.update(position_result.parameters)
        result.errors.update(position_result.errors)

        self._update_progress(1.0, "完整校准完成")
        return result

    async def _execute_position_calibration(
        self, param: CalibrationParameter
    ) -> bool:
        """
        执行位置校准动作。

        Args:
            param: 校准参数

        Returns:
            bool: 是否成功
        """
        if hasattr(self._device, "move_abs"):
            return await self._device.move_abs(
                position=param.target_value,
                speed=100.0,
                accel=500.0,
                decel=500.0,
            )
        return False

    async def _verify_position_calibration(
        self, param: CalibrationParameter
    ) -> float:
        """
        验证位置校准结果。

        Args:
            param: 校准参数

        Returns:
            float: 校准误差
        """
        if hasattr(self._device, "read_position"):
            position = await self._device.read_position()
            actual = position.get("position_mm", 0.0)
            return actual - param.target_value
        return 0.0

    async def _save_calibration_result(
        self, result: CalibrationResult
    ) -> bool:
        """
        保存校准结果。

        Args:
            result: 校准结果

        Returns:
            bool: 是否成功
        """
        if hasattr(self._device, "save_parameters"):
            return await self._device.save_parameters()
        return False

    def _update_progress(self, progress: float, message: str) -> None:
        """
        更新校准进度。

        Args:
            progress: 进度（0.0-1.0）
            message: 进度消息
        """
        self._progress = progress
        if self._progress_callback:
            self._progress_callback(progress, message)
        logger.debug(f"[CALIBRATION] 进度: {progress*100:.1f}%, {message}")


# 使用示例
async def example_device_calibration():
    """设备校准示例。"""
    from backend.devices.motor.dm2c_motor_device import DM2CMotorDevice

    device = DM2CMotorDevice(
        device_id="motor_x",
        config={"port": "COM3"},
    )

    await device.connect()

    # 创建校准服务
    calibration_service = DeviceCalibrationService(device)

    # 设置进度回调
    def on_progress(progress: float, message: str):
        print(f"[{progress*100:.1f}%] {message}")

    calibration_service.set_progress_callback(on_progress)

    # 配置校准参数
    config = CalibrationConfig(
        calibration_type=CalibrationType.POSITION,
        parameters=[
            CalibrationParameter(
                name="position_0",
                target_value=0.0,
                tolerance=0.01,
                unit="mm",
            ),
            CalibrationParameter(
                name="position_50",
                target_value=50.0,
                tolerance=0.01,
                unit="mm",
            ),
        ],
        auto_save=True,
    )

    # 执行校准
    result = await calibration_service.calibrate(config)

    print(f"校准结果: success={result.success}")
    print(f"参数结果: {result.parameters}")
    print(f"误差: {result.errors}")

    await device.disconnect()
```

---

### 4.3 校准结果验证

校准结果验证确保校准参数满足精度要求。

#### 4.3.1 校准结果验证代码示例

```python
"""
校准结果验证
"""
import logging
from typing import Any

logger = logging.getLogger(__name__)


def validate_calibration_result(
    result: CalibrationResult,
    strict: bool = False,
) -> dict[str, Any]:
    """
    验证校准结果。

    Args:
        result: 校准结果
        strict: 是否严格模式

    Returns:
        Dict[str, Any]: 验证结果
            - valid: 是否有效
            - passed_count: 通过参数数量
            - failed_count: 失败参数数量
            - max_error: 最大误差
            - details: 详细结果
    """
    validation = {
        "valid": result.success,
        "passed_count": 0,
        "failed_count": 0,
        "max_error": 0.0,
        "details": {},
    }

    for param_name, param_result in result.parameters.items():
        passed = param_result.get("passed", False)
        error = abs(param_result.get("error", 0.0))

        validation["details"][param_name] = {
            "passed": passed,
            "error": error,
            "target": param_result.get("target"),
            "tolerance": param_result.get("tolerance"),
        }

        if passed:
            validation["passed_count"] += 1
        else:
            validation["failed_count"] += 1

        if error > validation["max_error"]:
            validation["max_error"] = error

    # 严格模式：所有参数必须通过
    if strict:
        validation["valid"] = validation["failed_count"] == 0

    return validation


def generate_calibration_report(
    result: CalibrationResult,
    validation: dict[str, Any],
) -> str:
    """
    生成校准报告。

    Args:
        result: 校准结果
        validation: 验证结果

    Returns:
        str: 校准报告
    """
    lines = [
        "=" * 60,
        "设备校准报告",
        "=" * 60,
        f"设备ID: {result.device_id}",
        f"校准类型: {result.calibration_type.value}",
        f"校准时间: {result.timestamp}",
        f"校准结果: {'成功' if result.success else '失败'}",
        "",
        "参数校准结果:",
        "-" * 60,
    ]

    for param_name, param_result in result.parameters.items():
        passed = "通过" if param_result.get("passed") else "失败"
        target = param_result.get("target", 0.0)
        error = param_result.get("error", 0.0)
        tolerance = param_result.get("tolerance", 0.0)

        lines.append(
            f"  {param_name}: 目标={target}, 误差={error:.4f}, "
            f"容差={tolerance}, 结果={passed}"
        )

    lines.extend([
        "",
        "统计信息:",
        "-" * 60,
        f"  通过参数: {validation['passed_count']}",
        f"  失败参数: {validation['failed_count']}",
        f"  最大误差: {validation['max_error']:.4f}",
        "",
        "=" * 60,
    ])

    return "\n".join(lines)
```

---

### 4.4 完整校准流程代码示例

```python
"""
设备校准完整流程示例
"""
import asyncio
import logging
from typing import Any

logger = logging.getLogger(__name__)


async def full_calibration_workflow(
    device: Any,
    calibration_type: CalibrationType = CalibrationType.FULL,
) -> dict[str, Any]:
    """
    完整校准工作流。

    Args:
        device: 设备实例
        calibration_type: 校准类型

    Returns:
        Dict[str, Any]: 校准工作流结果
    """
    result = {
        "calibration_result": None,
        "validation": None,
        "report": None,
    }

    # 创建校准服务
    calibration_service = DeviceCalibrationService(device)

    # 配置校准
    config = CalibrationConfig(
        calibration_type=calibration_type,
        parameters=[
            CalibrationParameter(
                name="home",
                target_value=0.0,
                tolerance=0.1,
                unit="mm",
            ),
            CalibrationParameter(
                name="position_25",
                target_value=25.0,
                tolerance=0.01,
                unit="mm",
            ),
            CalibrationParameter(
                name="position_50",
                target_value=50.0,
                tolerance=0.01,
                unit="mm",
            ),
        ],
        auto_save=True,
    )

    # 执行校准
    calibration_result = await calibration_service.calibrate(config)
    result["calibration_result"] = calibration_result

    # 验证校准结果
    validation = validate_calibration_result(calibration_result, strict=True)
    result["validation"] = validation

    # 生成报告
    report = generate_calibration_report(calibration_result, validation)
    result["report"] = report

    # 打印报告
    print(report)

    return result


# 使用示例
async def example_full_calibration():
    """完整校准示例。"""
    from backend.devices.motor.dm2c_motor_device import DM2CMotorDevice

    device = DM2CMotorDevice(
        device_id="motor_x",
        config={"port": "COM3"},
    )

    await device.connect()

    # 执行完整校准
    result = await full_calibration_workflow(
        device=device,
        calibration_type=CalibrationType.FULL,
    )

    print(f"校准完成: valid={result['validation']['valid']}")

    await device.disconnect()
```

---

## 5. 设备通用功能服务类

设备通用功能服务类整合所有通用功能，提供统一的操作接口。

```python
"""
设备通用功能服务类
"""
import asyncio
import logging
from typing import Any, Callable

from backend.core.hardware.device_types import DeviceConfig, DeviceStatus

logger = logging.getLogger(__name__)


class DeviceCommonService:
    """
    设备通用功能服务。

    整合连接、断开、状态查询、急停、复位、校准等通用功能。

    Attributes:
        _device: 设备实例
        _status_service: 状态服务
        _emergency_service: 急停服务
        _reset_service: 复位服务
        _calibration_service: 校准服务
    """

    def __init__(self, device: Any) -> None:
        """
        初始化通用服务。

        Args:
            device: 设备实例
        """
        self._device = device
        self._status_service = DeviceStatusService(device)
        self._emergency_service = DeviceEmergencyService(device)
        self._reset_service = DeviceResetService(device)
        self._calibration_service = DeviceCalibrationService(device)

    # ==================== 连接管理 ====================

    async def connect(
        self,
        config: DeviceConfig | dict[str, Any],
    ) -> bool:
        """
        连接设备。

        Args:
            config: 设备配置

        Returns:
            bool: 是否成功
        """
        return await standard_device_connect(self._device, config)

    async def disconnect(self) -> bool:
        """
        断开设备。

        Returns:
            bool: 是否成功
        """
        return await standard_device_disconnect(self._device)

    # ==================== 状态管理 ====================

    async def get_status(
        self,
        use_cache: bool = True,
        fields: list[str] | None = None,
    ) -> dict[str, Any]:
        """
        获取设备状态。

        Args:
            use_cache: 是否使用缓存
            fields: 指定字段

        Returns:
            Dict[str, Any]: 设备状态
        """
        return await self._status_service.get_status(use_cache, fields)

    async def start_monitoring(self) -> None:
        """启动状态监控。"""
        await self._status_service.start_monitoring()

    async def stop_monitoring(self) -> None:
        """停止状态监控。"""
        await self._status_service.stop_monitoring()

    def subscribe_status(
        self, callback: Callable[[dict[str, Any]], None]
    ) -> None:
        """
        订阅状态变化。

        Args:
            callback: 回调函数
        """
        self._status_service.subscribe_status(callback)

    # ==================== 急停管理 ====================

    async def emergency_stop(
        self,
        level: EmergencyStopLevel = EmergencyStopLevel.HARD_STOP,
        confirm: bool = True,
    ) -> dict[str, Any]:
        """
        执行急停。

        Args:
            level: 急停级别
            confirm: 是否确认状态

        Returns:
            Dict[str, Any]: 急停结果
        """
        controller = DeviceEmergencyController(self._device)
        return await controller.emergency_stop(level, confirm)

    async def reset_emergency(self) -> EmergencyResetResult:
        """
        复位急停状态。

        Returns:
            EmergencyResetResult: 复位结果
        """
        return await reset_from_emergency_stop(self._device)

    def add_emergency_callback(
        self, callback: Callable[[EmergencyStopResult], None]
    ) -> None:
        """
        添加急停回调。

        Args:
            callback: 回调函数
        """
        self._emergency_service.add_emergency_callback(callback)

    # ==================== 复位管理 ====================

    async def reset(self, verify: bool = True) -> dict[str, Any]:
        """
        复位设备。

        Args:
            verify: 是否验证

        Returns:
            Dict[str, Any]: 复位结果
        """
        return await self._reset_service.reset(verify)

    # ==================== 校准管理 ====================

    async def calibrate(
        self,
        config: CalibrationConfig,
    ) -> CalibrationResult:
        """
        校准设备。

        Args:
            config: 校准配置

        Returns:
            CalibrationResult: 校准结果
        """
        return await self._calibration_service.calibrate(config)

    def set_calibration_progress_callback(
        self, callback: Callable[[float, str], None]
    ) -> None:
        """
        设置校准进度回调。

        Args:
            callback: 回调函数
        """
        self._calibration_service.set_progress_callback(callback)

    # ==================== 便捷属性 ====================

    @property
    def status(self) -> DeviceStatus:
        """设备状态。"""
        return self._device.status

    @property
    def is_connected(self) -> bool:
        """是否已连接。"""
        return self._device.is_connected

    @property
    def is_ready(self) -> bool:
        """是否就绪。"""
        return self._device.is_ready

    @property
    def is_emergency_stop(self) -> bool:
        """是否急停状态。"""
        return self._device.status == DeviceStatus.EMERGENCY_STOP


# 使用示例
async def example_common_service():
    """通用服务示例。"""
    from backend.devices.motor.dm2c_motor_device import DM2CMotorDevice

    device = DM2CMotorDevice(
        device_id="motor_x",
        config={"port": "COM3"},
    )

    # 创建通用服务
    common_service = DeviceCommonService(device)

    # 连接
    success = await common_service.connect({"port": "COM3"})
    print(f"连接: {success}")

    # 启动监控
    await common_service.start_monitoring()

    # 获取状态
    status = await common_service.get_status()
    print(f"状态: {status}")

    # 执行急停
    emergency_result = await common_service.emergency_stop()
    print(f"急停: {emergency_result}")

    # 复位急停
    reset_result = await common_service.reset_emergency()
    print(f"复位: {reset_result}")

    # 断开
    await common_service.disconnect()
```

---

## 6. 最佳实践

### 6.1 急停操作最佳实践

```python
# 推荐：添加急停回调
emergency_service.add_emergency_callback(on_emergency)

# 推荐：急停后确认状态
result = await emergency_controller.emergency_stop(confirm=True)

# 推荐：复位前检查急停原因
if device.status == DeviceStatus.EMERGENCY_STOP:
    await reset_from_emergency_stop(device)
```

### 6.2 复位操作最佳实践

```python
# 推荐：复位前执行检查
pre_check = await pre_reset_check(device)
if pre_check.can_reset:
    await execute_device_reset(device)

# 推荐：复位后验证结果
verify_result = await verify_reset_result(device)
```

### 6.3 校准操作最佳实践

```python
# 推荐：设置进度回调
calibration_service.set_progress_callback(on_progress)

# 推荐：验证校准结果
validation = validate_calibration_result(result, strict=True)

# 推荐：保存校准报告
report = generate_calibration_report(result, validation)
```

---

## 7. 常见问题

### Q1: 急停后无法复位？

**A**: 检查急停原因和设备状态：

```python
# 检查设备状态
if device.status == DeviceStatus.EMERGENCY_STOP:
    # 检查报警
    alarm_code = await device.read_alarm_code()
    if alarm_code != 0:
        await device.reset_alarm()
    # 复位
    await reset_from_emergency_stop(device)
```

### Q2: 校准精度不满足要求？

**A**: 检查校准参数和设备状态：

```python
# 检查校准参数
for param in config.parameters:
    if not param.validate():
        print(f"参数无效: {param.name}")

# 检查设备状态
if device.status != DeviceStatus.READY:
    print("设备未就绪")
```

### Q3: 设备状态不一致？

**A**: 强制刷新状态：

```python
# 使缓存失效
status_service.invalidate_cache()

# 重新读取状态
status = await device.get_status()
```

---

## 相关文档

- [返回模块索引](./README.md)
- [设备状态管理](./device-status.md)
- [硬件抽象层](../硬件抽象层.md)
- [急停机制设计](../../14-安全防护体系/急停机制设计.md)

---

## 源代码参考

- [backend/core/hardware/base_device.py](../../../backend/core/hardware/base_device.py)
- [backend/core/hardware/device_types.py](../../../backend/core/hardware/device_types.py)
- [backend/services/device_common_service.py](../../../backend/services/device_common_service.py)
- [backend/services/device_emergency_service.py](../../../backend/services/device_emergency_service.py)

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| v1.0.0 | 2026-03-28 | Tech Writer Agent | 初始版本，定义设备控制通用功能标准流程 |
