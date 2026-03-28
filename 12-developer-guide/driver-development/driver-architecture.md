# 驱动架构设计

<!--
文件名: driver-architecture.md
路径: docs/technical-docs/12-developer-guide/driver-development/driver-architecture.md
功能: 驱动架构详细设计，包含类图、通信协议、状态机设计
作者: Tech Writer Agent
创建日期: 2026-03-28
版本: v1.0.0
-->

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#驱动架构 #BaseDevice #状态机 #通信协议 #Modbus
- 关联模块：设备驱动层、通信层、设备管理器
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

**版本**: v1.0.0
**更新日期**: 2026-03-28
**所属模块**: [驱动开发指南](./README.md)

---

## 目录

- [架构概述](#架构概述)
- [BaseDevice基类设计](#basedevice基类设计)
- [设备管理器设计](#设备管理器设计)
- [通信协议设计](#通信协议设计)
- [状态机设计](#状态机设计)
- [安全机制设计](#安全机制设计)

---

## 架构概述

CAUC-SEP驱动架构采用分层设计，将设备控制逻辑与硬件通信分离，实现高内聚低耦合。

### 架构层次

```mermaid
graph TB
    subgraph "应用服务层"
        S1[ExperimentService]
        S2[DeviceControlService]
        S3[DataAcquisitionService]
    end

    subgraph "设备抽象层"
        D1[DeviceManager<br/>设备管理器]
        D2[BaseDevice<br/>设备基类]
        D3[DeviceRegistry<br/>驱动注册表]
    end

    subgraph "驱动实现层"
        R1[MotorDriver]
        R2[MagnetDriver]
        R3[DAQDriver]
        R4[InstrumentDriver]
    end

    subgraph "通信抽象层"
        C1[CommunicationManager<br/>通信管理器]
        C2[ModbusClient]
        C3[TCPSocketClient]
        C4[USBClient]
    end

    subgraph "硬件层"
        H1[串口设备]
        H2[网络设备]
        H3[USB设备]
    end

    S1 --> D1
    S2 --> D1
    S3 --> D1

    D1 --> D2
    D1 --> D3

    D2 --> R1
    D2 --> R2
    D2 --> R3
    D2 --> R4

    R1 --> C2
    R2 --> C2
    R2 --> C3
    R3 --> C4

    C1 --> C2
    C1 --> C3
    C1 --> C4

    C2 --> H1
    C3 --> H2
    C4 --> H3
```

### 设计原则

| 原则 | 实现方式 |
|------|----------|
| **开闭原则** | 通过继承 **BaseDevice** 扩展新设备，无需修改现有代码 |
| **依赖倒置** | 应用层依赖抽象接口，不依赖具体驱动实现 |
| **单一职责** | 每个驱动类只负责一种设备的控制逻辑 |
| **接口隔离** | 定义最小化接口，不同设备类型实现不同接口 |

---

## BaseDevice基类设计

### 类图

```mermaid
classDiagram
    class BaseDevice {
        <<abstract>>
        +device_id: str
        +config: Dict
        +status: DeviceStatus
        #_logger: Logger
        #_lock: threading.Lock
        
        +__init__(device_id, config)
        +connect() bool
        +disconnect() bool
        +get_status() Dict
        +emergency_stop() bool
        +reset() bool
        +is_connected() bool
        #_validate_config() bool
        #_log_operation(operation, details)
    }

    class MotorDriver {
        +position: int
        +speed: int
        +is_moving: bool
        
        +move_absolute(position, speed) bool
        +move_relative(distance, speed) bool
        +stop() bool
        +get_position() int
        +set_limit(min, max) bool
    }

    class MagnetDriver {
        +current: float
        +field_value: float
        
        +set_current(current) bool
        +ramp_current(target, rate) bool
        +get_field() float
        +degauss() bool
    }

    class DAQDriver {
        +sample_rate: int
        +channels: List
        
        +start_acquisition() bool
        +stop_acquisition() bool
        +read_data() ndarray
        +configure_channel(ch, config) bool
    }

    BaseDevice <|-- MotorDriver
    BaseDevice <|-- MagnetDriver
    BaseDevice <|-- DAQDriver
```

### BaseDevice接口定义

```python
"""
文件名: backend/drivers/base_driver.py
功能: 设备驱动抽象基类
"""

from abc import ABC, abstractmethod
from typing import Dict, Any, Optional
from enum import Enum
import threading
import logging


class DeviceStatus(Enum):
    """**设备状态枚举**。"""
    DISCONNECTED = "disconnected"
    CONNECTING = "connecting"
    CONNECTED = "connected"
    BUSY = "busy"
    ERROR = "error"
    ALARM = "alarm"


class BaseDevice(ABC):
    """
    **设备驱动抽象基类**。

    所有设备驱动必须继承此类并实现抽象方法。
    提供设备连接、断开、状态查询、急停等通用功能。
    """

    def __init__(self, device_id: str, config: Dict[str, Any]):
        """
        初始化设备驱动。

        Args:
            device_id: 设备唯一标识符
            config: 设备配置参数字典
        """
        self.device_id = device_id
        self.config = config
        self._status = DeviceStatus.DISCONNECTED
        self._logger = logging.getLogger(f"{self.__class__.__name__}.{device_id}")
        self._lock = threading.Lock()

        # 验证配置
        if not self._validate_config():
            raise ValueError(f"设备 {device_id} 配置参数无效")

    @abstractmethod
    def connect(self) -> bool:
        """
        连接设备。

        Returns:
            连接是否成功
        """
        pass

    @abstractmethod
    def disconnect(self) -> bool:
        """
        断开设备连接。

        Returns:
            断开是否成功
        """
        pass

    @abstractmethod
    def get_status(self) -> Dict[str, Any]:
        """
        获取设备状态。

        Returns:
            设备状态字典，至少包含 'status' 字段
        """
        pass

    @abstractmethod
    def emergency_stop(self) -> bool:
        """
        执行紧急停止。

        此方法具有最高优先级，必须立即执行。
        所有驱动必须实现此方法。

        Returns:
            急停是否成功执行
        """
        pass

    def reset(self) -> bool:
        """
        复位设备。

        Returns:
            复位是否成功
        """
        self._logger.info(f"设备 {self.device_id} 执行复位")
        return True

    def is_connected(self) -> bool:
        """
        检查设备是否已连接。

        Returns:
            是否已连接
        """
        return self._status in [
            DeviceStatus.CONNECTED,
            DeviceStatus.BUSY,
        ]

    def _validate_config(self) -> bool:
        """
        验证配置参数。

        Returns:
            配置是否有效
        """
        return True

    def _log_operation(self, operation: str, details: Optional[Dict] = None):
        """
        记录操作日志。

        Args:
            operation: 操作名称
            details: 操作详情
        """
        log_msg = f"[{self.device_id}] {operation}"
        if details:
            log_msg += f" | {details}"
        self._logger.info(log_msg)
```

---

## 设备管理器设计

### DeviceManager类

```python
"""
文件名: backend/core/device_manager.py
功能: 设备管理器，管理所有设备实例的生命周期
"""

from typing import Dict, Type, Optional, Any
import threading
import logging

from backend.drivers.base_driver import BaseDevice, DeviceStatus


class DeviceManager:
    """
    **设备管理器**。

    负责设备实例的创建、销毁、状态监控和统一调度。
    实现设备注册表模式，支持动态加载驱动。
    """

    def __init__(self):
        """初始化设备管理器。"""
        self._devices: Dict[str, BaseDevice] = {}
        self._driver_registry: Dict[str, Type[BaseDevice]] = {}
        self._lock = threading.RLock()
        self._logger = logging.getLogger(__name__)

    def register_driver(self, device_type: str, driver_class: Type[BaseDevice]) -> None:
        """
        注册设备驱动。

        Args:
            device_type: 设备类型标识
            driver_class: 驱动类
        """
        self._driver_registry[device_type] = driver_class
        self._logger.info(f"注册驱动: {device_type} -> {driver_class.__name__}")

    def create_device(
        self,
        device_id: str,
        device_type: str,
        config: Dict[str, Any],
    ) -> Optional[BaseDevice]:
        """
        创建设备实例。

        Args:
            device_id: 设备唯一标识
            device_type: 设备类型
            config: 设备配置

        Returns:
            设备实例，创建失败返回None
        """
        with self._lock:
            if device_id in self._devices:
                self._logger.warning(f"设备 {device_id} 已存在")
                return self._devices[device_id]

            driver_class = self._driver_registry.get(device_type)
            if not driver_class:
                self._logger.error(f"未注册的设备类型: {device_type}")
                return None

            try:
                device = driver_class(device_id, config)
                self._devices[device_id] = device
                self._logger.info(f"创建设备实例: {device_id}")
                return device

            except Exception as e:
                self._logger.error(f"创建设备 {device_id} 失败: {e}")
                return None

    def get_device(self, device_id: str) -> Optional[BaseDevice]:
        """
        获取设备实例。

        Args:
            device_id: 设备唯一标识

        Returns:
            设备实例，不存在返回None
        """
        return self._devices.get(device_id)

    def remove_device(self, device_id: str) -> bool:
        """
        移除设备实例。

        Args:
            device_id: 设备唯一标识

        Returns:
            移除是否成功
        """
        with self._lock:
            device = self._devices.pop(device_id, None)
            if device:
                device.disconnect()
                self._logger.info(f"移除设备: {device_id}")
                return True
            return False

    def connect_all(self) -> Dict[str, bool]:
        """
        连接所有设备。

        Returns:
            设备ID到连接结果的映射
        """
        results = {}
        for device_id, device in self._devices.items():
            try:
                results[device_id] = device.connect()
            except Exception as e:
                self._logger.error(f"连接设备 {device_id} 失败: {e}")
                results[device_id] = False
        return results

    def disconnect_all(self) -> Dict[str, bool]:
        """断开所有设备连接。"""
        results = {}
        for device_id, device in self._devices.items():
            try:
                results[device_id] = device.disconnect()
            except Exception as e:
                self._logger.error(f"断开设备 {device_id} 失败: {e}")
                results[device_id] = False
        return results

    def emergency_stop_all(self) -> Dict[str, bool]:
        """
        对所有设备执行急停。

        Returns:
            设备ID到急停结果的映射
        """
        results = {}
        for device_id, device in self._devices.items():
            try:
                results[device_id] = device.emergency_stop()
            except Exception as e:
                self._logger.error(f"设备 {device_id} 急停失败: {e}")
                results[device_id] = False
        return results

    def get_all_status(self) -> Dict[str, Dict[str, Any]]:
        """获取所有设备状态。"""
        return {
            device_id: device.get_status()
            for device_id, device in self._devices.items()
        }
```

---

## 通信协议设计

### Modbus RTU协议封装

```python
"""
文件名: backend/core/modbus_client.py
功能: Modbus RTU/TCP通信客户端封装
"""

from typing import Optional, List, Union
from enum import Enum
import time
import threading
import logging

from pymodbus.client import ModbusSerialClient, ModbusTcpClient


class ConnectionType(Enum):
    """连接类型枚举。"""
    SERIAL = "serial"
    TCP = "tcp"


class ModbusClient:
    """
    **Modbus通信客户端**。

    封装Modbus RTU/TCP通信，提供统一的读写接口。
    支持超时重试、错误处理、线程安全。
    """

    DEFAULT_TIMEOUT = 1.0
    DEFAULT_RETRIES = 3
    DEFAULT_RETRY_DELAY = 0.1

    def __init__(
        self,
        connection_type: ConnectionType = ConnectionType.SERIAL,
        host: Optional[str] = None,
        port: Union[str, int] = "/dev/ttyUSB0",
        baudrate: int = 9600,
        parity: str = "N",
        stopbits: int = 1,
        bytesize: int = 8,
        timeout: float = DEFAULT_TIMEOUT,
        retries: int = DEFAULT_RETRIES,
        unit_id: int = 1,
    ):
        """
        初始化Modbus客户端。

        Args:
            connection_type: 连接类型
            host: TCP主机地址（TCP模式必需）
            port: 串口路径或TCP端口
            baudrate: 波特率（串口模式）
            parity: 校验位（串口模式）
            stopbits: 停止位（串口模式）
            bytesize: 数据位（串口模式）
            timeout: 通信超时时间
            retries: 重试次数
            unit_id: Modbus从站地址
        """
        self._connection_type = connection_type
        self._timeout = timeout
        self._retries = retries
        self._unit_id = unit_id
        self._lock = threading.Lock()
        self._logger = logging.getLogger(__name__)

        # 创建客户端
        if connection_type == ConnectionType.SERIAL:
            self._client = ModbusSerialClient(
                port=port,
                baudrate=baudrate,
                parity=parity,
                stopbits=stopbits,
                bytesize=bytesize,
                timeout=timeout,
            )
        else:
            self._client = ModbusTcpClient(
                host=host,
                port=port,
                timeout=timeout,
            )

    def connect(self) -> bool:
        """连接设备。"""
        with self._lock:
            success = self._client.connect()
            if success:
                self._logger.info("Modbus连接成功")
            else:
                self._logger.error("Modbus连接失败")
            return success

    def close(self) -> None:
        """关闭连接。"""
        with self._lock:
            self._client.close()
            self._logger.info("Modbus连接已关闭")

    def read_holding_registers(
        self,
        address: int,
        count: int,
    ) -> Optional[List[int]]:
        """
        读取保持寄存器（功能码0x03）。

        Args:
            address: 起始地址
            count: 寄存器数量

        Returns:
            寄存器值列表，失败返回None
        """
        for attempt in range(self._retries):
            try:
                with self._lock:
                    result = self._client.read_holding_registers(
                        address=address,
                        count=count,
                        slave=self._unit_id,
                    )

                if not result.isError():
                    return result.registers

                self._logger.warning(
                    f"读取寄存器失败 (地址: {address}, 尝试: {attempt + 1})"
                )

            except Exception as e:
                self._logger.error(f"读取寄存器异常: {e}")

            if attempt < self._retries - 1:
                time.sleep(self.DEFAULT_RETRY_DELAY)

        return None

    def write_single_register(
        self,
        address: int,
        value: int,
    ) -> bool:
        """
        写入单个寄存器（功能码0x06）。

        Args:
            address: 寄存器地址
            value: 写入值

        Returns:
            写入是否成功
        """
        for attempt in range(self._retries):
            try:
                with self._lock:
                    result = self._client.write_register(
                        address=address,
                        value=value,
                        slave=self._unit_id,
                    )

                if not result.isError():
                    return True

                self._logger.warning(
                    f"写入寄存器失败 (地址: {address}, 尝试: {attempt + 1})"
                )

            except Exception as e:
                self._logger.error(f"写入寄存器异常: {e}")

            if attempt < self._retries - 1:
                time.sleep(self.DEFAULT_RETRY_DELAY)

        return False

    def write_multiple_registers(
        self,
        address: int,
        values: List[int],
    ) -> bool:
        """
        写入多个寄存器（功能码0x10）。

        Args:
            address: 起始地址
            values: 写入值列表

        Returns:
            写入是否成功
        """
        for attempt in range(self._retries):
            try:
                with self._lock:
                    result = self._client.write_registers(
                        address=address,
                        values=values,
                        slave=self._unit_id,
                    )

                if not result.isError():
                    return True

                self._logger.warning(
                    f"批量写入寄存器失败 (地址: {address}, 尝试: {attempt + 1})"
                )

            except Exception as e:
                self._logger.error(f"批量写入寄存器异常: {e}")

            if attempt < self._retries - 1:
                time.sleep(self.DEFAULT_RETRY_DELAY)

        return False
```

---

## 状态机设计

### 设备状态转换

```mermaid
stateDiagram-v2
    [*] --> Disconnected: 初始化

    Disconnected --> Connecting: connect()
    Connecting --> Connected: 连接成功
    Connecting --> Error: 连接失败

    Connected --> Busy: 执行操作
    Busy --> Connected: 操作完成
    Busy --> Alarm: 操作异常

    Connected --> Alarm: 设备报警
    Alarm --> Connected: 报警清除

    Connected --> Disconnected: disconnect()
    Error --> Disconnected: disconnect()

    Alarm --> Disconnected: disconnect()
    Error --> Connecting: reconnect()
```

### 状态管理实现

```python
"""
文件名: backend/core/device_state.py
功能: 设备状态机管理
"""

from enum import Enum
from typing import Optional, Callable, Dict
import logging


class DeviceState(Enum):
    """**设备状态枚举**。"""
    DISCONNECTED = "disconnected"
    CONNECTING = "connecting"
    CONNECTED = "connected"
    BUSY = "busy"
    ALARM = "alarm"
    ERROR = "error"


class DeviceStateMachine:
    """
    **设备状态机**。

    管理设备状态转换，支持状态变更回调和状态验证。
    """

    # 允许的状态转换
    TRANSITIONS: Dict[DeviceState, list] = {
        DeviceState.DISCONNECTED: [DeviceState.CONNECTING],
        DeviceState.CONNECTING: [DeviceState.CONNECTED, DeviceState.ERROR],
        DeviceState.CONNECTED: [DeviceState.BUSY, DeviceState.ALARM, DeviceState.DISCONNECTED],
        DeviceState.BUSY: [DeviceState.CONNECTED, DeviceState.ALARM],
        DeviceState.ALARM: [DeviceState.CONNECTED, DeviceState.DISCONNECTED],
        DeviceState.ERROR: [DeviceState.CONNECTING, DeviceState.DISCONNECTED],
    }

    def __init__(self, device_id: str):
        """
        初始化状态机。

        Args:
            device_id: 设备ID
        """
        self._device_id = device_id
        self._state = DeviceState.DISCONNECTED
        self._callbacks: Dict[DeviceState, list] = {}
        self._logger = logging.getLogger(f"StateMachine.{device_id}")

    @property
    def state(self) -> DeviceState:
        """获取当前状态。"""
        return self._state

    def can_transition_to(self, new_state: DeviceState) -> bool:
        """
        检查是否可以转换到目标状态。

        Args:
            new_state: 目标状态

        Returns:
            是否允许转换
        """
        allowed = self.TRANSITIONS.get(self._state, [])
        return new_state in allowed

    def transition_to(self, new_state: DeviceState) -> bool:
        """
        执行状态转换。

        Args:
            new_state: 目标状态

        Returns:
            转换是否成功
        """
        if not self.can_transition_to(new_state):
            self._logger.warning(
                f"非法状态转换: {self._state.value} -> {new_state.value}"
            )
            return False

        old_state = self._state
        self._state = new_state

        self._logger.info(
            f"状态转换: {old_state.value} -> {new_state.value}"
        )

        # 触发回调
        self._trigger_callbacks(new_state)

        return True

    def on_state_change(
        self,
        state: DeviceState,
        callback: Callable,
    ) -> None:
        """
        注册状态变更回调。

        Args:
            state: 监听的状态
            callback: 回调函数
        """
        if state not in self._callbacks:
            self._callbacks[state] = []
        self._callbacks[state].append(callback)

    def _trigger_callbacks(self, state: DeviceState) -> None:
        """触发状态回调。"""
        callbacks = self._callbacks.get(state, [])
        for callback in callbacks:
            try:
                callback(self._device_id, state)
            except Exception as e:
                self._logger.error(f"状态回调执行失败: {e}")
```

---

## 安全机制设计

### 安全检查框架

```python
"""
文件名: backend/core/safety_guard.py
功能: 设备安全检查框架
"""

from typing import Dict, Any, Optional, Callable
from functools import wraps
import logging


class SafetyGuard:
    """
    **安全检查框架**。

    提供设备操作前的安全检查、参数校验和异常兜底机制。
    """

    def __init__(self, device_id: str):
        """
        初始化安全检查器。

        Args:
            device_id: 设备ID
        """
        self._device_id = device_id
        self._logger = logging.getLogger(f"SafetyGuard.{device_id}")
        self._safety_checks: Dict[str, Callable] = {}

    def register_check(self, check_name: str, check_func: Callable) -> None:
        """
        注册安全检查函数。

        Args:
            check_name: 检查名称
            check_func: 检查函数，返回布尔值
        """
        self._safety_checks[check_name] = check_func

    def run_all_checks(self) -> tuple[bool, list[str]]:
        """
        执行所有安全检查。

        Returns:
            (是否全部通过, 失败的检查列表)
        """
        failed_checks = []

        for check_name, check_func in self._safety_checks.items():
            try:
                if not check_func():
                    failed_checks.append(check_name)
                    self._logger.warning(f"安全检查失败: {check_name}")
            except Exception as e:
                failed_checks.append(check_name)
                self._logger.error(f"安全检查异常: {check_name} - {e}")

        return len(failed_checks) == 0, failed_checks


def safety_check(guard_attr: str = "_safety_guard"):
    """
    **安全检查装饰器**。

    在执行设备操作前自动进行安全检查。

    Args:
        guard_attr: 安全检查器属性名
    """
    def decorator(func):
        @wraps(func)
        def wrapper(self, *args, **kwargs):
            guard = getattr(self, guard_attr, None)
            if guard:
                passed, failed = guard.run_all_checks()
                if not passed:
                    raise SafetyCheckError(
                        f"安全检查未通过: {failed}"
                    )
            return func(self, *args, **kwargs)
        return wrapper
    return decorator


class SafetyCheckError(Exception):
    """安全检查异常。"""
    pass
```

---

## 相关文档

- [返回性能优化指南](./README.md)
- [驱动实现指南](./driver-implementation.md)
- [模块开发指南](../module-development.md)
- [API扩展指南](../api-extension.md)

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，从原大文件拆分创建 | Agent |

---

## 关联上下文
→ 关联：[驱动开发指南-快速开始](./README.md#快速开始)
→ 关联：[驱动实现指南-电机驱动实现](./driver-implementation.md#电机驱动实现)
→ 关联：[模块开发指南-设备驱动开发](../module-development.md#设备驱动开发)

---

*CAUC-SEP 自旋电子器件实验平台 | 开发者指南*
*版本 0.3.0 | (c) 2025-2026 版权所有*
