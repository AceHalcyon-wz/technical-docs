# 设备状态管理

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#设备连接 #设备断开 #状态轮询 #状态缓存 #状态推送 #DeviceStatus #ConnectionParams #DeviceStatusCache
- 关联模块：设备控制通用功能、硬件抽象层、串口通信管理器
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [1. 概述](#1-概述)
- [2. 设备连接标准流程](#2-设备连接标准流程)
  - [2.1 连接参数校验](#21-连接参数校验)
  - [2.2 连接状态管理](#22-连接状态管理)
  - [2.3 连接异常处理](#23-连接异常处理)
  - [2.4 完整连接流程代码示例](#24-完整连接流程代码示例)
- [3. 设备断开标准流程](#3-设备断开标准流程)
  - [3.1 断开前清理](#31-断开前清理)
  - [3.2 资源释放](#32-资源释放)
  - [3.3 断开状态确认](#33-断开状态确认)
  - [3.4 完整断开流程代码示例](#34-完整断开流程代码示例)
- [4. 设备状态查询标准流程](#4-设备状态查询标准流程)
  - [4.1 状态轮询机制](#41-状态轮询机制)
  - [4.2 状态缓存策略](#42-状态缓存策略)
  - [4.3 状态推送机制](#43-状态推送机制)
  - [4.4 完整状态查询代码示例](#44-完整状态查询代码示例)
- [相关文档](#相关文档)
- [源代码参考](#源代码参考)
- [版本历史](#版本历史)

---

## 1. 概述

设备状态管理模块定义了CAUC-SEP项目中**设备连接**、**设备断开**、**状态查询**的标准流程。该模块确保设备状态转换符合**状态机规范**，支持**轮询**、**缓存**、**推送**等多种状态监控模式。

[返回模块索引](./README.md)

---

## 2. 设备连接标准流程

**设备连接**是设备操作的第一步，必须严格遵循**参数校验**、**状态管理**、**异常处理**的标准流程。

### 2.1 连接参数校验

**连接参数校验**确保传入的配置参数合法有效，避免无效参数传入驱动层。

#### 2.1.1 参数校验规则

| 参数类型 | 校验规则 | 错误处理 |
|---------|---------|---------|
| **串口参数** | port非空、波特率在有效范围、数据位/校验位/停止位合法 | 抛出`ValueError` |
| **网络参数** | IP地址格式正确、端口号在有效范围(1-65535) | 抛出`ValueError` |
| **设备地址** | 从站地址在有效范围(1-247) | 抛出`ValueError` |
| **超时参数** | 超时时间大于0、重试次数非负 | 抛出`ValueError` |

#### 2.1.2 参数校验代码示例

```python
from dataclasses import dataclass, field
from typing import Any


@dataclass
class ConnectionParams:
    """
    连接参数数据类。

    Attributes:
        port: 串口号或IP地址
        baudrate: 波特率（串口模式）
        slave_id: 从站地址（Modbus模式）
        timeout: 通信超时时间（秒）
        max_retries: 最大重试次数
        connection_type: 连接类型
    """

    port: str
    baudrate: int = 38400
    slave_id: int = 1
    timeout: float = 1.0
    max_retries: int = 3
    connection_type: str = "serial"

    def validate(self) -> bool:
        """
        校验连接参数合法性。

        Returns:
            bool: 参数是否合法

        Raises:
            ValueError: 参数非法时抛出
        """
        # 校验端口
        if not self.port or not isinstance(self.port, str):
            raise ValueError(f"无效的端口参数: {self.port}")

        # 校验波特率
        valid_baudrates = [2400, 4800, 9600, 19200, 38400, 57600, 115200]
        if self.connection_type == "serial" and self.baudrate not in valid_baudrates:
            raise ValueError(
                f"无效的波特率: {self.baudrate}, 有效值: {valid_baudrates}"
            )

        # 校验从站地址
        if not 1 <= self.slave_id <= 247:
            raise ValueError(f"从站地址超出范围: {self.slave_id}, 有效范围: 1-247")

        # 校验超时时间
        if self.timeout <= 0:
            raise ValueError(f"超时时间必须大于0: {self.timeout}")

        # 校验重试次数
        if self.max_retries < 0:
            raise ValueError(f"重试次数不能为负数: {self.max_retries}")

        return True


def validate_connection_params(params: dict[str, Any]) -> ConnectionParams:
    """
    校验连接参数字典并返回ConnectionParams对象。

    Args:
        params: 连接参数字典

    Returns:
        ConnectionParams: 校验后的连接参数对象

    Raises:
        ValueError: 参数非法时抛出

    Example:
        >>> params = {"port": "COM3", "baudrate": 38400, "slave_id": 1}
        >>> conn_params = validate_connection_params(params)
    """
    try:
        conn_params = ConnectionParams(
            port=params.get("port", ""),
            baudrate=params.get("baudrate", 38400),
            slave_id=params.get("slave_id", 1),
            timeout=params.get("timeout", 1.0),
            max_retries=params.get("max_retries", 3),
            connection_type=params.get("connection_type", "serial"),
        )
        conn_params.validate()
        return conn_params
    except (KeyError, TypeError) as e:
        raise ValueError(f"连接参数格式错误: {e}") from e
```

---

### 2.2 连接状态管理

连接状态管理确保设备状态转换符合状态机规范，避免非法状态转换。

#### 2.2.1 状态转换规则

| 当前状态 | 目标状态 | 触发条件 | 说明 |
|---------|---------|---------|------|
| DISCONNECTED | CONNECTING | 调用connect() | 开始连接 |
| CONNECTING | READY | 连接成功 | 连接完成 |
| CONNECTING | ERROR | 连接失败 | 连接异常 |
| CONNECTING | INITIALIZING | 连接成功后需初始化 | 设备初始化 |
| CONNECTING | DISCONNECTED | 连接取消 | 用户取消连接 |

#### 2.2.2 状态管理代码示例

```python
import logging
import time
from enum import Enum
from typing import Any, Callable

logger = logging.getLogger(__name__)


class DeviceStatus(Enum):
    """设备状态枚举。"""

    DISCONNECTED = "disconnected"
    CONNECTING = "connecting"
    READY = "ready"
    BUSY = "busy"
    ERROR = "error"
    EMERGENCY_STOP = "emergency_stop"
    ALARM = "alarm"
    INITIALIZING = "initializing"
    CALIBRATING = "calibrating"

    @classmethod
    def get_valid_transitions(cls) -> dict["DeviceStatus", set["DeviceStatus"]]:
        """获取合法的状态转换映射。"""
        return {
            cls.DISCONNECTED: {cls.CONNECTING},
            cls.CONNECTING: {
                cls.READY,
                cls.ERROR,
                cls.DISCONNECTED,
                cls.INITIALIZING,
            },
            cls.INITIALIZING: {cls.READY, cls.ERROR, cls.CALIBRATING},
            cls.CALIBRATING: {cls.READY, cls.ERROR},
            cls.READY: {
                cls.BUSY,
                cls.ERROR,
                cls.EMERGENCY_STOP,
                cls.ALARM,
                cls.DISCONNECTED,
            },
            cls.BUSY: {cls.READY, cls.ERROR, cls.EMERGENCY_STOP, cls.ALARM},
            cls.ERROR: {cls.DISCONNECTED, cls.READY},
            cls.EMERGENCY_STOP: {cls.DISCONNECTED, cls.READY},
            cls.ALARM: {cls.DISCONNECTED, cls.READY},
        }

    def can_transition_to(self, target: "DeviceStatus") -> bool:
        """检查是否可以转换到目标状态。"""
        valid_targets = self.get_valid_transitions().get(self, set())
        return target in valid_targets


class ConnectionStateManager:
    """
    连接状态管理器。

    管理设备连接过程中的状态转换，确保状态转换符合状态机规范。

    Attributes:
        _status: 当前状态
        _status_callback: 状态变化回调函数
        _connected_at: 连接建立时间
    """

    def __init__(self) -> None:
        """初始化状态管理器。"""
        self._status = DeviceStatus.DISCONNECTED
        self._status_callback: Callable[[dict[str, Any]], None] | None = None
        self._connected_at: float | None = None
        self._last_error: str | None = None

    @property
    def status(self) -> DeviceStatus:
        """获取当前状态。"""
        return self._status

    @property
    def is_connected(self) -> bool:
        """是否已连接。"""
        return self._status not in (
            DeviceStatus.DISCONNECTED,
            DeviceStatus.CONNECTING,
        )

    @property
    def connected_at(self) -> float | None:
        """获取连接建立时间。"""
        return self._connected_at

    def set_status_callback(
        self, callback: Callable[[dict[str, Any]], None] | None
    ) -> None:
        """
        设置状态变化回调函数。

        Args:
            callback: 回调函数，接收状态字典
        """
        self._status_callback = callback

    def transition_to(
        self,
        new_status: DeviceStatus,
        *,
        strict: bool = False,
        reason: str | None = None,
    ) -> bool:
        """
        执行状态转换。

        Args:
            new_status: 目标状态
            strict: 是否严格模式，True时非法转换抛出异常
            reason: 状态转换原因

        Returns:
            bool: 状态转换是否成功

        Raises:
            ValueError: 严格模式下非法状态转换时抛出
        """
        old_status = self._status

        # 检查状态转换是否合法
        if not old_status.can_transition_to(new_status):
            msg = (
                f"非法状态转换: {old_status.value} -> {new_status.value}, "
                f"reason: {reason}"
            )
            if strict:
                raise ValueError(msg)
            logger.warning(msg)
            return False

        # 执行状态转换
        self._status = new_status

        # 记录连接时间
        if new_status == DeviceStatus.READY and old_status == DeviceStatus.CONNECTING:
            self._connected_at = time.time()

        # 触发状态回调
        if self._status_callback:
            self._status_callback(
                {
                    "old_status": old_status.value,
                    "new_status": new_status.value,
                    "reason": reason,
                    "timestamp": time.time(),
                }
            )

        logger.info(
            f"状态转换: {old_status.value} -> {new_status.value}, reason: {reason}"
        )
        return True

    def set_error(self, error_msg: str) -> None:
        """
        设置错误状态。

        Args:
            error_msg: 错误信息
        """
        self._last_error = error_msg
        self.transition_to(DeviceStatus.ERROR, reason=error_msg)
        logger.error(f"设备错误: {error_msg}")
```

---

### 2.3 连接异常处理

连接异常处理确保连接失败时执行正确的兜底逻辑，避免资源泄漏。

#### 2.3.1 异常处理策略

| 异常类型 | 处理策略 | 重试机制 |
|---------|---------|---------|
| 通信超时 | 记录日志，返回失败，触发重试 | 指数退避重试 |
| 连接拒绝 | 记录日志，返回失败 | 不重试 |
| 参数错误 | 抛出ValueError | 不重试 |
| 设备无响应 | 记录日志，返回失败，触发重试 | 固定间隔重试 |
| 权限错误 | 记录日志，返回失败 | 不重试 |

#### 2.3.2 异常处理代码示例

```python
import asyncio
import logging
from typing import Any

logger = logging.getLogger(__name__)


class ConnectionError(Exception):
    """连接错误异常。"""

    pass


class ConnectionTimeoutError(ConnectionError):
    """连接超时异常。"""

    pass


class DeviceNotRespondingError(ConnectionError):
    """设备无响应异常。"""

    pass


async def connect_with_retry(
    connect_func: Callable[[], bool],
    max_retries: int = 3,
    base_delay: float = 1.0,
    max_delay: float = 10.0,
) -> bool:
    """
    带重试机制的连接函数。

    Args:
        connect_func: 连接函数
        max_retries: 最大重试次数
        base_delay: 基础延迟时间（秒）
        max_delay: 最大延迟时间（秒）

    Returns:
        bool: 连接是否成功

    安全约束:
        1. 重试采用指数退避策略，避免频繁重试
        2. 重试失败后设置设备状态为ERROR
        3. 所有异常记录完整日志
    """
    last_error: Exception | None = None

    for attempt in range(max_retries + 1):
        try:
            logger.info(f"连接尝试 {attempt + 1}/{max_retries + 1}")
            success = await connect_func()
            if success:
                logger.info(f"连接成功，尝试次数: {attempt + 1}")
                return True

            # 连接函数返回False，视为连接失败
            raise ConnectionError("连接函数返回失败")

        except ConnectionTimeoutError as e:
            last_error = e
            logger.warning(f"连接超时: {e}, 尝试 {attempt + 1}/{max_retries + 1}")

        except DeviceNotRespondingError as e:
            last_error = e
            logger.warning(f"设备无响应: {e}, 尝试 {attempt + 1}/{max_retries + 1}")

        except ConnectionError as e:
            last_error = e
            logger.error(f"连接错误: {e}")
            # 连接错误不重试
            break

        except ValueError as e:
            # 参数错误不重试
            logger.error(f"参数错误: {e}")
            raise

        except Exception as e:
            last_error = e
            logger.error(f"未知连接异常: {e}", exc_info=True)

        # 计算退避延迟（指数退避）
        if attempt < max_retries:
            delay = min(base_delay * (2**attempt), max_delay)
            logger.info(f"等待 {delay:.1f} 秒后重试...")
            await asyncio.sleep(delay)

    # 所有重试失败
    logger.error(
        f"连接失败，已尝试 {max_retries + 1} 次，最后错误: {last_error}"
    )
    return False
```

---

### 2.4 完整连接流程代码示例

```python
"""
设备连接完整流程示例
包含：参数校验、状态管理、异常处理、资源初始化
"""
import asyncio
import logging
from typing import Any

from backend.core.hardware.device_types import DeviceConfig, DeviceStatus

logger = logging.getLogger(__name__)


async def standard_device_connect(
    device: Any,
    config: DeviceConfig | dict[str, Any],
) -> bool:
    """
    标准设备连接流程。

    Args:
        device: 设备实例
        config: 设备配置

    Returns:
        bool: 连接是否成功

    安全约束:
        1. 连接前必须校验参数合法性
        2. 连接过程必须管理状态转换
        3. 连接失败必须执行清理操作
        4. 所有异常必须记录完整日志
    """
    # 1. 参数校验
    try:
        if isinstance(config, dict):
            conn_params = validate_connection_params(config)
        else:
            conn_params = validate_connection_params(config.connection_params)
    except ValueError as e:
        logger.error(f"连接参数校验失败: {e}")
        return False

    # 2. 状态检查
    if device.status != DeviceStatus.DISCONNECTED:
        logger.warning(
            f"设备状态非DISCONNECTED，当前状态: {device.status.value}"
        )
        if device.status == DeviceStatus.CONNECTING:
            logger.warning("设备正在连接中，请稍后再试")
            return False

    # 3. 设置连接中状态
    device._state_manager.transition_to(DeviceStatus.CONNECTING, reason="开始连接")

    try:
        # 4. 执行连接（带重试）
        async def _do_connect() -> bool:
            return await device._connect_internal(conn_params)

        success = await connect_with_retry(
            connect_func=_do_connect,
            max_retries=conn_params.max_retries,
            base_delay=1.0,
        )

        if not success:
            raise ConnectionError("连接重试失败")

        # 5. 连接后初始化
        if hasattr(device, "_initialize_after_connect"):
            device._state_manager.transition_to(
                DeviceStatus.INITIALIZING, reason="连接后初始化"
            )
            init_success = await device._initialize_after_connect()
            if not init_success:
                raise ConnectionError("连接后初始化失败")

        # 6. 设置就绪状态
        device._state_manager.transition_to(DeviceStatus.READY, reason="连接成功")

        logger.info(
            f"设备连接成功: device_id={device.device_id}, "
            f"connection_type={conn_params.connection_type}"
        )
        return True

    except Exception as e:
        # 7. 异常处理：设置错误状态
        device._state_manager.set_error(f"连接失败: {e}")
        logger.error(
            f"设备连接失败: device_id={device.device_id}, error={e}",
            exc_info=True,
        )

        # 8. 清理资源
        await device._cleanup_connection()

        return False


# 使用示例
async def example_connect():
    """连接示例。"""
    from backend.devices.motor.dm2c_motor_device import DM2CMotorDevice

    device = DM2CMotorDevice(
        device_id="motor_x",
        config={
            "port": "COM3",
            "baudrate": 38400,
            "slave_id": 1,
        },
    )

    success = await standard_device_connect(
        device=device,
        config=device.config,
    )

    if success:
        print("连接成功")
    else:
        print("连接失败")
```

---

## 3. 设备断开标准流程

设备断开流程确保资源正确释放、状态正确转换，避免资源泄漏。

### 3.1 断开前清理

断开前清理确保设备处于安全状态后再断开连接。

#### 3.1.1 清理检查项

| 检查项 | 处理方式 | 说明 |
|-------|---------|------|
| 设备是否正在运动 | 先停止运动 | 避免断开时设备失控 |
| 是否有活动报警 | 记录报警状态 | 保留报警信息供后续分析 |
| 是否有未完成任务 | 取消任务 | 避免任务中断导致数据丢失 |
| 是否有定时器/订阅 | 停止定时器/取消订阅 | 避免资源泄漏 |

#### 3.1.2 断开前清理代码示例

```python
import asyncio
import logging
from typing import Any

logger = logging.getLogger(__name__)


async def pre_disconnect_cleanup(device: Any) -> bool:
    """
    断开前清理操作。

    Args:
        device: 设备实例

    Returns:
        bool: 清理是否成功

    安全约束:
        1. 必须停止所有运动操作
        2. 必须取消所有定时器和订阅
        3. 清理失败不影响断开流程
    """
    cleanup_success = True

    try:
        # 1. 停止运动（如果设备支持）
        if hasattr(device, "stop"):
            try:
                await device.stop(emergency=False)
                logger.info("设备运动已停止")
            except Exception as e:
                logger.warning(f"停止运动失败: {e}")
                cleanup_success = False

        # 2. 取消所有后台任务
        if hasattr(device, "_background_tasks"):
            for task_name, task in list(device._background_tasks.items()):
                if not task.done():
                    task.cancel()
                    try:
                        await task
                    except asyncio.CancelledError:
                        pass
                    logger.info(f"后台任务已取消: {task_name}")

        # 3. 停止状态轮询
        if hasattr(device, "stop_status_polling"):
            device.stop_status_polling()
            logger.info("状态轮询已停止")

        # 4. 取消事件订阅
        if hasattr(device, "_event_subscriptions"):
            for sub_name in list(device._event_subscriptions.keys()):
                device._event_subscriptions.pop(sub_name, None)
                logger.info(f"事件订阅已取消: {sub_name}")

        # 5. 清理缓存
        if hasattr(device, "_status_cache"):
            device._status_cache.clear()

        return cleanup_success

    except Exception as e:
        logger.error(f"断开前清理异常: {e}", exc_info=True)
        return False
```

---

### 3.2 资源释放

资源释放确保所有占用的资源正确归还系统。

#### 3.2.1 资源释放清单

| 资源类型 | 释放方式 | 检查方法 |
|---------|---------|---------|
| 串口连接 | 关闭串口 | 检查串口是否已关闭 |
| 网络连接 | 关闭Socket | 检查Socket是否已关闭 |
| 文件句柄 | 关闭文件 | 检查文件是否已关闭 |
| 内存缓存 | 清空缓存 | 检查缓存是否为空 |
| 定时器 | 取消定时器 | 检查定时器是否已取消 |
| 线程/协程 | 结束线程/协程 | 检查是否已结束 |

#### 3.2.2 资源释放代码示例

```python
import logging
from typing import Any

logger = logging.getLogger(__name__)


async def release_device_resources(device: Any) -> bool:
    """
    释放设备占用的所有资源。

    Args:
        device: 设备实例

    Returns:
        bool: 资源释放是否成功
    """
    release_success = True

    try:
        # 1. 释放通信资源
        if hasattr(device, "_communication_manager"):
            try:
                await device._communication_manager.close()
                logger.info("通信管理器已关闭")
            except Exception as e:
                logger.warning(f"关闭通信管理器失败: {e}")
                release_success = False

        # 2. 释放串口资源
        if hasattr(device, "_serial_port"):
            try:
                if device._serial_port and device._serial_port.is_open:
                    device._serial_port.close()
                    logger.info("串口已关闭")
            except Exception as e:
                logger.warning(f"关闭串口失败: {e}")
                release_success = False

        # 3. 释放网络资源
        if hasattr(device, "_socket"):
            try:
                if device._socket:
                    device._socket.close()
                    logger.info("网络连接已关闭")
            except Exception as e:
                logger.warning(f"关闭网络连接失败: {e}")
                release_success = False

        # 4. 清理内存缓存
        if hasattr(device, "_cache"):
            device._cache.clear()
            logger.info("内存缓存已清空")

        # 5. 清理回调函数
        if hasattr(device, "_status_callback"):
            device._status_callback = None
        if hasattr(device, "_alarm_callback"):
            device._alarm_callback = None

        return release_success

    except Exception as e:
        logger.error(f"资源释放异常: {e}", exc_info=True)
        return False
```

---

### 3.3 断开状态确认

断开状态确认确保设备正确进入断开状态。

#### 3.3.1 状态确认检查

```python
import logging
from typing import Any

from backend.core.hardware.device_types import DeviceStatus

logger = logging.getLogger(__name__)


def confirm_disconnected_state(device: Any) -> dict[str, Any]:
    """
    确认设备断开状态。

    Args:
        device: 设备实例

    Returns:
        Dict[str, Any]: 断开状态确认结果
            - status: 当前状态
            - resources_released: 资源是否已释放
            - cleanup_complete: 清理是否完成
            - timestamp: 确认时间戳
    """
    import time

    result = {
        "status": device.status.value,
        "resources_released": True,
        "cleanup_complete": True,
        "timestamp": time.time(),
    }

    # 检查状态
    if device.status != DeviceStatus.DISCONNECTED:
        logger.warning(
            f"设备状态非DISCONNECTED: {device.status.value}"
        )
        result["status"] = device.status.value

    # 检查资源释放
    if hasattr(device, "_serial_port"):
        if device._serial_port and device._serial_port.is_open:
            logger.warning("串口未关闭")
            result["resources_released"] = False

    if hasattr(device, "_socket"):
        if device._socket:
            logger.warning("网络连接未关闭")
            result["resources_released"] = False

    # 检查清理完成
    if hasattr(device, "_background_tasks"):
        active_tasks = [
            name for name, task in device._background_tasks.items()
            if not task.done()
        ]
        if active_tasks:
            logger.warning(f"存在未完成的后台任务: {active_tasks}")
            result["cleanup_complete"] = False

    return result
```

---

### 3.4 完整断开流程代码示例

```python
"""
设备断开完整流程示例
包含：断开前清理、资源释放、状态确认
"""
import asyncio
import logging
from typing import Any

from backend.core.hardware.device_types import DeviceStatus

logger = logging.getLogger(__name__)


async def standard_device_disconnect(device: Any) -> bool:
    """
    标准设备断开流程。

    Args:
        device: 设备实例

    Returns:
        bool: 断开是否成功

    安全约束:
        1. 断开前必须停止所有操作
        2. 必须释放所有占用的资源
        3. 断开失败也必须设置DISCONNECTED状态
        4. 所有异常必须记录完整日志
    """
    logger.info(f"开始断开设备: device_id={device.device_id}")

    try:
        # 1. 断开前清理
        cleanup_success = await pre_disconnect_cleanup(device)
        if not cleanup_success:
            logger.warning("断开前清理未完全成功")

        # 2. 执行设备内部断开逻辑
        if hasattr(device, "_disconnect_internal"):
            try:
                await device._disconnect_internal()
            except Exception as e:
                logger.warning(f"内部断开逻辑异常: {e}")

        # 3. 释放资源
        release_success = await release_device_resources(device)
        if not release_success:
            logger.warning("资源释放未完全成功")

        # 4. 设置断开状态（即使清理/释放失败也要设置）
        if device.status != DeviceStatus.DISCONNECTED:
            device._state_manager.transition_to(
                DeviceStatus.DISCONNECTED, reason="断开连接"
            )

        # 5. 确认断开状态
        confirm_result = confirm_disconnected_state(device)

        logger.info(
            f"设备断开完成: device_id={device.device_id}, "
            f"result={confirm_result}"
        )

        return confirm_result["resources_released"] and confirm_result["cleanup_complete"]

    except Exception as e:
        logger.error(
            f"设备断开异常: device_id={device.device_id}, error={e}",
            exc_info=True,
        )

        # 异常时也必须设置断开状态
        if device.status != DeviceStatus.DISCONNECTED:
            device._state_manager.transition_to(
                DeviceStatus.DISCONNECTED, reason=f"断开异常: {e}"
            )

        return False


# 使用示例
async def example_disconnect():
    """断开示例。"""
    from backend.devices.motor.dm2c_motor_device import DM2CMotorDevice

    device = DM2CMotorDevice(
        device_id="motor_x",
        config={"port": "COM3"},
    )

    # 先连接
    await device.connect()

    # 断开
    success = await standard_device_disconnect(device)

    if success:
        print("断开成功")
    else:
        print("断开失败（但状态已设置为DISCONNECTED）")
```

---

## 4. 设备状态查询标准流程

设备状态查询是设备监控的核心功能，需要支持轮询、缓存、推送等多种模式。

### 4.1 状态轮询机制

状态轮询机制定期查询设备状态，支持可配置的轮询间隔和条件触发。

#### 4.1.1 轮询参数配置

| 参数 | 说明 | 默认值 | 推荐范围 |
|------|------|--------|---------|
| poll_interval | 轮询间隔（毫秒） | 100 | 50-1000 |
| poll_timeout | 单次查询超时（秒） | 1.0 | 0.5-5.0 |
| max_poll_errors | 最大连续错误次数 | 3 | 1-10 |
| error_backoff | 错误退避倍数 | 2.0 | 1.5-3.0 |

#### 4.1.2 状态轮询代码示例

```python
"""
设备状态轮询服务
"""
import asyncio
import logging
import time
from dataclasses import dataclass, field
from typing import Any, Callable

logger = logging.getLogger(__name__)


@dataclass
class PollingConfig:
    """
    轮询配置数据类。

    Attributes:
        poll_interval: 轮询间隔（毫秒）
        poll_timeout: 单次查询超时（秒）
        max_poll_errors: 最大连续错误次数
        error_backoff: 错误退避倍数
        enable_cache: 是否启用缓存
        cache_ttl: 缓存有效期（秒）
    """

    poll_interval: int = 100
    poll_timeout: float = 1.0
    max_poll_errors: int = 3
    error_backoff: float = 2.0
    enable_cache: bool = True
    cache_ttl: float = 0.05


class DeviceStatusPollingService:
    """
    设备状态轮询服务。

    提供可配置的状态轮询能力，支持错误退避、缓存优化。

    Attributes:
        _device: 设备实例
        _config: 轮询配置
        _polling_task: 轮询任务
        _is_polling: 是否正在轮询
        _consecutive_errors: 连续错误次数
        _status_cache: 状态缓存
        _last_poll_time: 上次轮询时间
        _status_callbacks: 状态变化回调列表
    """

    def __init__(
        self,
        device: Any,
        config: PollingConfig | None = None,
    ) -> None:
        """
        初始化轮询服务。

        Args:
            device: 设备实例
            config: 轮询配置
        """
        self._device = device
        self._config = config or PollingConfig()
        self._polling_task: asyncio.Task | None = None
        self._is_polling = False
        self._consecutive_errors = 0
        self._status_cache: dict[str, Any] = {}
        self._last_poll_time: float = 0
        self._status_callbacks: list[Callable[[dict[str, Any]], None]] = []

    @property
    def is_polling(self) -> bool:
        """是否正在轮询。"""
        return self._is_polling

    @property
    def last_status(self) -> dict[str, Any]:
        """获取最后一次状态。"""
        return self._status_cache.copy()

    def add_status_callback(
        self, callback: Callable[[dict[str, Any]], None]
    ) -> None:
        """
        添加状态变化回调。

        Args:
            callback: 回调函数
        """
        self._status_callbacks.append(callback)

    def remove_status_callback(
        self, callback: Callable[[dict[str, Any]], None]
    ) -> None:
        """
        移除状态变化回调。

        Args:
            callback: 回调函数
        """
        if callback in self._status_callbacks:
            self._status_callbacks.remove(callback)

    async def start_polling(self) -> None:
        """
        启动状态轮询。

        安全约束:
            1. 轮询任务异常时自动重试
            2. 连续错误达到阈值时停止轮询
            3. 轮询间隔支持错误退避
        """
        if self._is_polling:
            logger.warning("轮询已在运行中")
            return

        self._is_polling = True
        self._consecutive_errors = 0
        self._polling_task = asyncio.create_task(self._polling_loop())

        logger.info(
            f"状态轮询已启动: device_id={self._device.device_id}, "
            f"interval={self._config.poll_interval}ms"
        )

    async def stop_polling(self) -> None:
        """停止状态轮询。"""
        self._is_polling = False

        if self._polling_task and not self._polling_task.done():
            self._polling_task.cancel()
            try:
                await self._polling_task
            except asyncio.CancelledError:
                pass

        logger.info(f"状态轮询已停止: device_id={self._device.device_id}")

    async def _polling_loop(self) -> None:
        """轮询循环。"""
        while self._is_polling:
            try:
                # 检查缓存是否有效
                if self._config.enable_cache and self._is_cache_valid():
                    await asyncio.sleep(self._config.poll_interval / 1000.0)
                    continue

                # 执行状态查询
                status = await self._poll_status()

                # 更新缓存
                self._status_cache = status
                self._last_poll_time = time.time()

                # 重置连续错误计数
                self._consecutive_errors = 0

                # 触发回调
                await self._notify_callbacks(status)

            except asyncio.CancelledError:
                break

            except Exception as e:
                self._consecutive_errors += 1
                logger.error(
                    f"状态轮询错误: attempt={self._consecutive_errors}, error={e}"
                )

                # 检查是否达到最大错误次数
                if self._consecutive_errors >= self._config.max_poll_errors:
                    logger.error(
                        f"连续错误达到阈值，停止轮询: "
                        f"errors={self._consecutive_errors}"
                    )
                    self._is_polling = False
                    break

                # 错误退避
                backoff_interval = (
                    self._config.poll_interval
                    * (self._config.error_backoff ** self._consecutive_errors)
                )
                await asyncio.sleep(backoff_interval / 1000.0)

            else:
                # 正常轮询间隔
                await asyncio.sleep(self._config.poll_interval / 1000.0)

    async def _poll_status(self) -> dict[str, Any]:
        """
        执行单次状态查询。

        Returns:
            Dict[str, Any]: 设备状态
        """
        try:
            # 使用超时保护
            status = await asyncio.wait_for(
                self._device.get_status(),
                timeout=self._config.poll_timeout,
            )
            return status

        except asyncio.TimeoutError:
            logger.warning(
                f"状态查询超时: timeout={self._config.poll_timeout}s"
            )
            raise

    def _is_cache_valid(self) -> bool:
        """检查缓存是否有效。"""
        if not self._status_cache:
            return False

        elapsed = time.time() - self._last_poll_time
        return elapsed < self._config.cache_ttl

    async def _notify_callbacks(self, status: dict[str, Any]) -> None:
        """通知所有回调函数。"""
        for callback in self._status_callbacks:
            try:
                callback(status)
            except Exception as e:
                logger.error(f"状态回调执行异常: {e}")


# 使用示例
async def example_polling():
    """轮询示例。"""
    from backend.devices.motor.dm2c_motor_device import DM2CMotorDevice

    device = DM2CMotorDevice(
        device_id="motor_x",
        config={"port": "COM3"},
    )

    await device.connect()

    # 创建轮询服务
    polling_service = DeviceStatusPollingService(
        device=device,
        config=PollingConfig(
            poll_interval=100,
            enable_cache=True,
        ),
    )

    # 添加状态回调
    def on_status_change(status: dict):
        print(f"状态变化: position={status.get('position_mm')}mm")

    polling_service.add_status_callback(on_status_change)

    # 启动轮询
    await polling_service.start_polling()

    # 运行一段时间
    await asyncio.sleep(10.0)

    # 停止轮询
    await polling_service.stop_polling()
    await device.disconnect()
```

---

### 4.2 状态缓存策略

状态缓存策略减少不必要的设备查询，提升系统响应速度。

#### 4.2.1 缓存策略类型

| 策略类型 | 说明 | 适用场景 |
|---------|------|---------|
| 时间过期缓存 | 缓存固定时间后过期 | 高频状态查询 |
| 变化检测缓存 | 状态变化时更新缓存 | 状态稳定场景 |
| 分层缓存 | 关键状态实时、次要状态缓存 | 混合场景 |

#### 4.2.2 状态缓存代码示例

```python
"""
设备状态缓存管理器
"""
import logging
import time
from dataclasses import dataclass, field
from typing import Any, Callable

logger = logging.getLogger(__name__)


@dataclass
class CacheEntry:
    """
    缓存条目数据类。

    Attributes:
        value: 缓存值
        timestamp: 缓存时间戳
        ttl: 有效期（秒）
    """

    value: Any
    timestamp: float
    ttl: float

    def is_expired(self) -> bool:
        """检查缓存是否过期。"""
        return time.time() - self.timestamp > self.ttl


class DeviceStatusCache:
    """
    设备状态缓存管理器。

    提供分层缓存能力，支持不同状态字段的不同缓存策略。

    Attributes:
        _cache: 缓存存储
        _field_ttls: 字段级TTL配置
        _change_detectors: 变化检测器
    """

    def __init__(self) -> None:
        """初始化缓存管理器。"""
        self._cache: dict[str, CacheEntry] = {}
        self._field_ttls: dict[str, float] = {
            # 关键状态：短TTL
            "position_mm": 0.05,
            "is_moving": 0.05,
            "alarm_code": 0.1,
            # 次要状态：长TTL
            "is_enabled": 1.0,
            "device_id": 60.0,
            "firmware_version": 3600.0,
        }
        self._change_detectors: dict[str, Callable[[Any, Any], bool]] = {}

    def get(self, key: str) -> Any | None:
        """
        获取缓存值。

        Args:
            key: 缓存键

        Returns:
            Any: 缓存值，过期或不存在返回None
        """
        entry = self._cache.get(key)
        if entry is None or entry.is_expired():
            return None
        return entry.value

    def set(
        self,
        key: str,
        value: Any,
        ttl: float | None = None,
    ) -> None:
        """
        设置缓存值。

        Args:
            key: 缓存键
            value: 缓存值
            ttl: 有效期（秒），None使用默认TTL
        """
        if ttl is None:
            ttl = self._field_ttls.get(key, 0.1)

        self._cache[key] = CacheEntry(
            value=value,
            timestamp=time.time(),
            ttl=ttl,
        )

    def get_multi(self, keys: list[str]) -> dict[str, Any]:
        """
        批量获取缓存值。

        Args:
            keys: 缓存键列表

        Returns:
            Dict[str, Any]: 缓存键值对
        """
        result = {}
        for key in keys:
            value = self.get(key)
            if value is not None:
                result[key] = value
        return result

    def set_multi(
        self,
        items: dict[str, Any],
        ttl: float | None = None,
    ) -> None:
        """
        批量设置缓存值。

        Args:
            items: 缓存键值对
            ttl: 有效期（秒）
        """
        for key, value in items.items():
            self.set(key, value, ttl)

    def invalidate(self, key: str) -> None:
        """
        使缓存失效。

        Args:
            key: 缓存键
        """
        self._cache.pop(key, None)

    def invalidate_all(self) -> None:
        """使所有缓存失效。"""
        self._cache.clear()

    def get_expired_keys(self) -> list[str]:
        """
        获取所有过期的缓存键。

        Returns:
            List[str]: 过期键列表
        """
        return [key for key, entry in self._cache.items() if entry.is_expired()]

    def cleanup_expired(self) -> int:
        """
        清理过期缓存。

        Returns:
            int: 清理的缓存数量
        """
        expired_keys = self.get_expired_keys()
        for key in expired_keys:
            self._cache.pop(key, None)
        return len(expired_keys)

    def set_field_ttl(self, field: str, ttl: float) -> None:
        """
        设置字段TTL。

        Args:
            field: 字段名
            ttl: 有效期（秒）
        """
        self._field_ttls[field] = ttl

    def set_change_detector(
        self,
        field: str,
        detector: Callable[[Any, Any], bool],
    ) -> None:
        """
        设置变化检测器。

        Args:
            field: 字段名
            detector: 检测函数，返回True表示有变化
        """
        self._change_detectors[field] = detector

    def has_changed(self, field: str, old_value: Any, new_value: Any) -> bool:
        """
        检测字段是否有变化。

        Args:
            field: 字段名
            old_value: 旧值
            new_value: 新值

        Returns:
            bool: 是否有变化
        """
        detector = self._change_detectors.get(field)
        if detector:
            return detector(old_value, new_value)

        # 默认：值不相等即为变化
        return old_value != new_value
```

---

### 4.3 状态推送机制

状态推送机制支持主动推送状态变化，减少轮询开销。

#### 4.3.1 推送模式

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| 变化推送 | 状态变化时推送 | 实时监控 |
| 定期推送 | 固定间隔推送 | 周期性监控 |
| 事件触发推送 | 特定事件触发推送 | 告警场景 |

#### 4.3.2 状态推送代码示例

```python
"""
设备状态推送服务
"""
import asyncio
import logging
from dataclasses import dataclass, field
from enum import Enum
from typing import Any, Callable

logger = logging.getLogger(__name__)


class PushMode(Enum):
    """推送模式枚举。"""

    ON_CHANGE = "on_change"
    PERIODIC = "periodic"
    EVENT_TRIGGERED = "event_triggered"


@dataclass
class PushConfig:
    """
    推送配置数据类。

    Attributes:
        mode: 推送模式
        interval: 推送间隔（秒，仅PERIODIC模式）
        fields: 推送字段列表
        include_unchanged: 是否包含未变化的字段
    """

    mode: PushMode = PushMode.ON_CHANGE
    interval: float = 1.0
    fields: list[str] = field(default_factory=list)
    include_unchanged: bool = False


class DeviceStatusPushService:
    """
    设备状态推送服务。

    提供多种推送模式，支持WebSocket、回调等多种推送方式。

    Attributes:
        _device: 设备实例
        _config: 推送配置
        _subscribers: 订阅者列表
        _last_status: 上次推送的状态
        _push_task: 推送任务
    """

    def __init__(
        self,
        device: Any,
        config: PushConfig | None = None,
    ) -> None:
        """
        初始化推送服务。

        Args:
            device: 设备实例
            config: 推送配置
        """
        self._device = device
        self._config = config or PushConfig()
        self._subscribers: list[Callable[[dict[str, Any]], None]] = []
        self._last_status: dict[str, Any] = {}
        self._push_task: asyncio.Task | None = None
        self._is_running = False

    def subscribe(self, callback: Callable[[dict[str, Any]], None]) -> None:
        """
        订阅状态推送。

        Args:
            callback: 回调函数
        """
        self._subscribers.append(callback)
        logger.info(f"新增状态订阅者，当前订阅数: {len(self._subscribers)}")

    def unsubscribe(self, callback: Callable[[dict[str, Any]], None]) -> None:
        """
        取消订阅。

        Args:
            callback: 回调函数
        """
        if callback in self._subscribers:
            self._subscribers.remove(callback)
            logger.info(f"取消状态订阅，当前订阅数: {len(self._subscribers)}")

    async def start(self) -> None:
        """启动推送服务。"""
        if self._is_running:
            return

        self._is_running = True

        if self._config.mode == PushMode.PERIODIC:
            self._push_task = asyncio.create_task(self._periodic_push_loop())
        elif self._config.mode == PushMode.ON_CHANGE:
            self._push_task = asyncio.create_task(self._on_change_push_loop())

        logger.info(
            f"状态推送服务已启动: mode={self._config.mode.value}"
        )

    async def stop(self) -> None:
        """停止推送服务。"""
        self._is_running = False

        if self._push_task and not self._push_task.done():
            self._push_task.cancel()
            try:
                await self._push_task
            except asyncio.CancelledError:
                pass

        logger.info("状态推送服务已停止")

    async def push_now(self, status: dict[str, Any] | None = None) -> None:
        """
        立即推送状态。

        Args:
            status: 状态数据，None则查询当前状态
        """
        if status is None:
            status = await self._device.get_status()

        await self._push_to_subscribers(status)

    async def _periodic_push_loop(self) -> None:
        """定期推送循环。"""
        while self._is_running:
            try:
                status = await self._device.get_status()
                await self._push_to_subscribers(status)
                await asyncio.sleep(self._config.interval)
            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"定期推送异常: {e}")
                await asyncio.sleep(1.0)

    async def _on_change_push_loop(self) -> None:
        """变化推送循环。"""
        while self._is_running:
            try:
                status = await self._device.get_status()

                # 检测变化
                changed_fields = self._detect_changes(status)

                if changed_fields:
                    # 推送变化的状态
                    push_data = (
                        status
                        if self._config.include_unchanged
                        else {k: v for k, v in status.items() if k in changed_fields}
                    )
                    await self._push_to_subscribers(push_data)

                self._last_status = status
                await asyncio.sleep(0.1)  # 变化检测间隔

            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"变化推送异常: {e}")
                await asyncio.sleep(1.0)

    def _detect_changes(self, new_status: dict[str, Any]) -> list[str]:
        """
        检测状态变化。

        Args:
            new_status: 新状态

        Returns:
            List[str]: 变化的字段列表
        """
        changed_fields = []

        for key, new_value in new_status.items():
            # 过滤字段
            if self._config.fields and key not in self._config.fields:
                continue

            old_value = self._last_status.get(key)

            if old_value != new_value:
                changed_fields.append(key)

        return changed_fields

    async def _push_to_subscribers(self, status: dict[str, Any]) -> None:
        """推送给所有订阅者。"""
        for callback in self._subscribers:
            try:
                if asyncio.iscoroutinefunction(callback):
                    await callback(status)
                else:
                    callback(status)
            except Exception as e:
                logger.error(f"推送回调执行异常: {e}")
```

---

### 4.4 完整状态查询代码示例

```python
"""
设备状态查询完整示例
包含：轮询、缓存、推送
"""
import asyncio
import logging
from typing import Any

logger = logging.getLogger(__name__)


class DeviceStatusService:
    """
    设备状态服务。

    整合轮询、缓存、推送能力，提供统一的状态查询接口。

    Attributes:
        _device: 设备实例
        _cache: 状态缓存
        _polling_service: 轮询服务
        _push_service: 推送服务
    """

    def __init__(self, device: Any) -> None:
        """
        初始化状态服务。

        Args:
            device: 设备实例
        """
        self._device = device
        self._cache = DeviceStatusCache()
        self._polling_service = DeviceStatusPollingService(
            device=device,
            config=PollingConfig(
                poll_interval=100,
                enable_cache=True,
            ),
        )
        self._push_service = DeviceStatusPushService(
            device=device,
            config=PushConfig(mode=PushMode.ON_CHANGE),
        )

        # 轮询服务更新缓存
        self._polling_service.add_status_callback(
            lambda status: self._cache.set_multi(status)
        )

    async def get_status(
        self,
        use_cache: bool = True,
        fields: list[str] | None = None,
    ) -> dict[str, Any]:
        """
        获取设备状态。

        Args:
            use_cache: 是否使用缓存
            fields: 指定字段列表，None返回全部状态

        Returns:
            Dict[str, Any]: 设备状态
        """
        # 尝试从缓存获取
        if use_cache and fields:
            cached = self._cache.get_multi(fields)
            if cached:
                return cached

        # 从设备获取
        status = await self._device.get_status()

        # 更新缓存
        self._cache.set_multi(status)

        # 过滤字段
        if fields:
            return {k: v for k, v in status.items() if k in fields}

        return status

    async def start_monitoring(self) -> None:
        """启动状态监控。"""
        await self._polling_service.start_polling()
        await self._push_service.start()
        logger.info(f"状态监控已启动: device_id={self._device.device_id}")

    async def stop_monitoring(self) -> None:
        """停止状态监控。"""
        await self._polling_service.stop_polling()
        await self._push_service.stop()
        logger.info(f"状态监控已停止: device_id={self._device.device_id}")

    def subscribe_status(
        self,
        callback: Callable[[dict[str, Any]], None],
    ) -> None:
        """
        订阅状态变化。

        Args:
            callback: 回调函数
        """
        self._push_service.subscribe(callback)

    def unsubscribe_status(
        self,
        callback: Callable[[dict[str, Any]], None],
    ) -> None:
        """
        取消状态订阅。

        Args:
            callback: 回调函数
        """
        self._push_service.unsubscribe(callback)

    def invalidate_cache(self, field: str | None = None) -> None:
        """
        使缓存失效。

        Args:
            field: 字段名，None使所有缓存失效
        """
        if field:
            self._cache.invalidate(field)
        else:
            self._cache.invalidate_all()


# 使用示例
async def example_status_service():
    """状态服务示例。"""
    from backend.devices.motor.dm2c_motor_device import DM2CMotorDevice

    device = DM2CMotorDevice(
        device_id="motor_x",
        config={"port": "COM3"},
    )

    await device.connect()

    # 创建状态服务
    status_service = DeviceStatusService(device)

    # 订阅状态变化
    def on_status_change(status: dict):
        print(f"状态变化: position={status.get('position_mm')}mm")

    status_service.subscribe_status(on_status_change)

    # 启动监控
    await status_service.start_monitoring()

    # 获取状态（使用缓存）
    status = await status_service.get_status(use_cache=True)
    print(f"当前状态: {status}")

    # 运行一段时间
    await asyncio.sleep(10.0)

    # 停止监控
    await status_service.stop_monitoring()
    await device.disconnect()
```

---

## 相关文档

- [返回模块索引](./README.md)
- [设备控制通用功能](./device-control.md)
- [硬件抽象层](../硬件抽象层.md)
- [后端架构](../../03-系统架构/后端架构.md)

---

## 源代码参考

- [backend/core/hardware/base_device.py](../../../backend/core/hardware/base_device.py)
- [backend/core/hardware/device_types.py](../../../backend/core/hardware/device_types.py)
- [backend/services/device_connection_service.py](../../../backend/services/device_connection_service.py)
- [backend/services/device_status_service.py](../../../backend/services/device_status_service.py)

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| v1.0.0 | 2026-03-28 | Tech Writer Agent | 初始版本，定义设备状态管理标准流程 |
