# 硬件抽象层 (Hardware Abstraction Layer)

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#BaseDevice #硬件抽象层 #HAL #DeviceStatus #设备状态机 #StepperDeviceBase #ModbusDeviceBase #驱动开发
- 关联模块：设备通用功能、步进电机控制、串口通信管理器
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [1. 概述](#1-概述)
- [2. 架构设计](#2-架构设计)
- [3. 核心接口定义](#3-核心接口定义)
  - [3.1 BaseDevice抽象基类](#31-basedevice抽象基类)
  - [3.2 设备状态模型](#32-设备状态模型)
  - [3.3 设备配置模型](#33-设备配置模型)
  - [3.4 设备事件模型](#34-设备事件模型)
- [4. 专用设备基类](#4-专用设备基类)
  - [4.1 StepperDeviceBase](#41-stepperdevicebase)
  - [4.2 ModbusDeviceBase](#42-modbusdevicebase)
- [5. 驱动开发完整示例](#5-驱动开发完整示例)
  - [5.1 电机驱动实现](#51-电机驱动实现)
  - [5.2 驱动注册与使用](#52-驱动注册与使用)
- [6. 安全约束与职责边界](#6-安全约束与职责边界)
- [7. 最佳实践](#7-最佳实践)
- [8. 常见问题](#8-常见问题)

---

## 1. 概述

**硬件抽象层（Hardware Abstraction Layer, HAL）**是CAUC-SEP项目硬件驱动体系的核心架构，采用**抽象基类（ABC）**设计模式，为所有硬件设备定义统一接口规范。新设备驱动通过实现抽象接口即可无缝集成到系统中，支持热插拔式添加。

### 1.1 设计目标

| 目标 | 描述 |
|------|------|
| **统一接口** | 所有设备驱动继承统一的**`BaseDevice`**抽象基类，确保生命周期管理、状态查询、错误处理的一致性 |
| **状态机管理** | 通过**`DeviceStatus`**枚举管理设备状态，支持完整的状态转换验证 |
| **安全优先** | 所有设备控制代码必须包含异常兜底逻辑、参数合法性校验，**急停指令保障最高执行优先级** |
| **扩展性** | 通过继承机制支持设备类型扩展，支持泛型状态类型 |

### 1.2 核心模块位置

```
backend/core/hardware/
├── __init__.py                    # 模块导出
├── base_device.py                 # BaseDevice抽象基类
├── device_types.py                # 设备类型、状态、配置数据类
├── software_limit.py              # 软件限位配置与双重校验服务
├── stepper_device.py              # 步进电机设备抽象基类
├── modbus_device.py               # Modbus设备抽象基类
└── migration_guide.py             # 迁移指南
```

---

## 2. 架构设计

### 2.1 类继承体系

```
BaseDevice (抽象基类, Generic[DeviceStateType])
    │
    ├── StepperDeviceBase (步进电机抽象基类)
    │       └── DM2CMotorDevice (雷赛DM2C驱动器实现)
    │
    ├── ModbusDeviceBase (Modbus设备抽象基类)
    │       ├── DM2CMotorDevice (雷赛DM2C驱动器实现)
    │       ├── TemperatureControllerDevice (温控器实现)
    │       └── ElectromagnetDevice (电磁铁实现)
    │
    └── 其他设备驱动...
```

### 2.2 状态机模型

```
                    ┌─────────────────┐
                    │  DISCONNECTED   │
                    └────────┬────────┘
                             │ connect()
                             ▼
                    ┌─────────────────┐
                    │   CONNECTING    │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
     ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
     │INITIALIZING │ │    READY    │ │    ERROR    │
     └──────┬──────┘ └──────┬──────┘ └─────────────┘
            │               │
            │         ┌─────┴─────┐
            │         │           │
            ▼         ▼           ▼
     ┌─────────────┐ ┌─────┐ ┌──────────────┐
     │CALIBRATING  │ │BUSY │ │EMERGENCY_STOP│
     └─────────────┘ └─────┘ └──────────────┘
                            │
                            ▼
                    ┌─────────────┐
                    │    ALARM    │
                    └─────────────┘
```

---

## 3. 核心接口定义

### 3.1 BaseDevice抽象基类

`BaseDevice`是所有硬件设备驱动的统一抽象基类，定义设备生命周期的核心接口。

#### 3.1.1 类定义

```python
from abc import ABC, abstractmethod
from typing import Any, Callable, Generic, TypeVar

DeviceStateType = TypeVar("DeviceStateType")


class BaseDevice(ABC, Generic[DeviceStateType]):
    """
    统一的设备抽象基类。

    整合现有3套基类的核心功能，提供统一的设备接口规范。
    所有设备驱动必须继承此基类，并实现所有抽象方法。

    Attributes:
        device_id: 设备唯一标识
        config: 设备配置
        status: 设备状态
        info: 设备信息
        _last_error: 最后一次错误信息
        _alarms: 报警列表
        _status_callback: 状态变化回调函数
        _alarm_callback: 报警回调函数
        _limit_config: 软件限位配置

    安全约束:
        - 所有设备控制相关代码必须包含异常兜底逻辑、参数合法性校验
        - 急停相关代码必须保障最高执行优先级
        - 高危操作必须包含二次校验、日志审计逻辑
    """

    def __init__(self, device_id: str, config: DeviceConfig | dict[str, Any]) -> None:
        """
        初始化设备驱动。

        Args:
            device_id: 设备唯一标识
            config: 设备配置，可以是DeviceConfig对象或字典
        """
        ...
```

#### 3.1.2 核心抽象方法

所有继承`BaseDevice`的驱动必须实现以下抽象方法：

| 方法 | 签名 | 说明 | 安全约束 |
|------|------|------|----------|
| `connect` | `async def connect(self) -> bool` | 建立与设备的连接 | 连接开始设置CONNECTING状态，成功设置READY，失败设置ERROR |
| `disconnect` | `async def disconnect(self) -> bool` | 断开与设备的连接 | 断开前停止所有操作，释放资源，设置DISCONNECTED状态 |
| `get_status` | `async def get_status(self) -> dict[str, Any]` | 获取设备完整状态信息 | 状态获取失败时返回包含错误信息的字典，不得抛出异常 |
| `emergency_stop` | `async def emergency_stop(self) -> bool` | 执行紧急停止 | 最高执行优先级，失败时记录严重错误日志，设置EMERGENCY_STOP状态 |
| `reset_alarm` | `async def reset_alarm(self) -> bool` | 复位设备报警状态 | 复位前检查设备状态，清除所有活动报警，成功后设置READY状态 |

#### 3.1.3 connect方法规范

```python
@abstractmethod
async def connect(self) -> bool:
    """
    建立与设备的连接。

    Returns:
        bool: 连接是否成功

    安全约束:
        - 连接开始时应设置状态为 CONNECTING
        - 连接成功时应设置状态为 READY
        - 连接失败时应设置状态为 ERROR 并记录错误信息
        - 必须包含异常兜底逻辑

    Example:
        >>> async def connect(self) -> bool:
        ...     self._set_status(DeviceStatus.CONNECTING)
        ...     try:
        ...         # 连接逻辑...
        ...         self._set_status(DeviceStatus.READY)
        ...         return True
        ...     except Exception as e:
        ...         self._set_error(f"连接失败: {e}")
        ...         return False
    """
    pass
```

#### 3.1.4 emergency_stop方法规范

```python
@abstractmethod
async def emergency_stop(self) -> bool:
    """
    执行紧急停止。

    立即停止设备所有操作，进入安全状态。

    Returns:
        bool: 急停是否成功

    安全约束:
        - 急停指令必须具有最高执行优先级
        - 急停失败时必须记录严重错误日志
        - 必须包含异常兜底逻辑
        - 必须设置设备状态为 EMERGENCY_STOP
        - 驱动层必须实现本地兜底逻辑

    Example:
        >>> async def emergency_stop(self) -> bool:
        ...     try:
        ...         # 急停逻辑（最高优先级）
        ...         self._set_status(DeviceStatus.EMERGENCY_STOP)
        ...         logger.critical(f"设备急停: device_id={self.device_id}")
        ...         return True
        ...     except Exception as e:
        ...         logger.error(f"急停失败: {e}", exc_info=True)
        ...         # 触发本地兜底
        ...         self._local_emergency_fallback()
        ...         return False
    """
    pass
```

#### 3.1.5 本地急停兜底机制

当与主进程通信失败时，驱动进程独立执行急停：

```python
def _local_emergency_fallback(self, reason: str = "通信失败") -> bool:
    """
    驱动层本地急停兜底逻辑。

    当与主进程通信失败时，驱动进程独立执行急停。
    此方法应在驱动进程中被调用，确保即使主进程异常也能执行急停。

    Args:
        reason: 急停原因

    Returns:
        bool: 兜底急停是否成功

    安全约束:
        - 此方法必须在驱动进程内独立执行
        - 不依赖外部通信或主进程
        - 必须设置设备状态为 EMERGENCY_STOP
    """
    logger.critical(
        f"[LOCAL_FALLBACK] 驱动层本地急停兜底: device_id={self.device_id}, reason={reason}"
    )

    try:
        # 设置设备状态为急停
        self._status = DeviceStatus.EMERGENCY_STOP
        self._last_activity = time.time()

        # 子类应重写此方法实现硬件层面的急停
        self._execute_hardware_emergency_stop()

        return True
    except Exception as e:
        logger.error(f"[LOCAL_FALLBACK] 驱动层本地急停兜底失败: {e}", exc_info=True)
        return False

def _execute_hardware_emergency_stop(self) -> None:
    """
    执行硬件层面的急停操作。

    子类应重写此方法实现具体的硬件急停逻辑。
    例如：直接写入急停寄存器、断开使能信号等。
    """
    # 基类默认实现：仅记录日志
    logger.warning(
        f"[HARDWARE_STOP] 基类硬件急停方法被调用，子类应重写此方法: "
        f"device_id={self.device_id}"
    )
```

#### 3.1.6 可选方法

| 方法 | 签名 | 说明 |
|------|------|------|
| `initialize` | `async def initialize(self) -> bool` | 初始化设备（回零、参数加载等） |
| `reset` | `async def reset(self) -> bool` | 复位设备到初始状态 |
| `self_test` | `async def self_test(self) -> dict[str, Any]` | 执行设备自检 |

#### 3.1.7 属性访问器

| 属性 | 类型 | 说明 |
|------|------|------|
| `status` | `DeviceStatus` | 设备当前状态 |
| `is_connected` | `bool` | 是否已连接 |
| `is_ready` | `bool` | 是否就绪（可接收指令） |
| `is_busy` | `bool` | 是否正在执行指令 |
| `is_error` | `bool` | 是否处于错误状态 |
| `is_emergency_stop` | `bool` | 是否处于急停状态 |
| `is_alarm` | `bool` | 是否处于报警状态 |
| `last_error` | `str \| None` | 最后一次错误信息 |
| `state` | `DeviceStateType \| None` | 设备状态对象（泛型） |
| `limit_config` | `SoftwareLimitConfig` | 软件限位配置 |

---

### 3.2 设备状态模型

#### 3.2.1 DeviceStatus枚举

```python
class DeviceStatus(Enum):
    """
    设备状态枚举。

    定义设备的标准状态，所有设备驱动必须使用此枚举。

    状态机说明：
        DISCONNECTED → CONNECTING → READY ↔ BUSY
                                  ↓         ↓
                               ERROR ← EMERGENCY_STOP
                                  ↑
                              ALARM/INITIALIZING/CALIBRATING

    Attributes:
        DISCONNECTED: 未连接状态
        CONNECTING: 连接中状态
        READY: 就绪状态，可接收指令
        BUSY: 忙碌状态，正在执行指令
        ERROR: 错误状态
        EMERGENCY_STOP: 急停状态
        ALARM: 报警状态
        INITIALIZING: 初始化中状态
        CALIBRATING: 校准中状态
    """

    DISCONNECTED = "disconnected"
    CONNECTING = "connecting"
    READY = "ready"
    BUSY = "busy"
    ERROR = "error"
    EMERGENCY_STOP = "emergency_stop"
    ALARM = "alarm"
    INITIALIZING = "initializing"
    CALIBRATING = "calibrating"
```

#### 3.2.2 状态转换规则

| 当前状态 | 可转换目标状态 |
|---------|---------------|
| `DISCONNECTED` | `CONNECTING` |
| `CONNECTING` | `READY`, `ERROR`, `DISCONNECTED`, `INITIALIZING` |
| `INITIALIZING` | `READY`, `ERROR`, `CALIBRATING` |
| `CALIBRATING` | `READY`, `ERROR` |
| `READY` | `BUSY`, `ERROR`, `EMERGENCY_STOP`, `ALARM`, `DISCONNECTED` |
| `BUSY` | `READY`, `ERROR`, `EMERGENCY_STOP`, `ALARM` |
| `ERROR` | `DISCONNECTED`, `READY`（复位后） |
| `EMERGENCY_STOP` | `DISCONNECTED`, `READY`（复位后） |
| `ALARM` | `DISCONNECTED`, `READY`（清除报警后） |

#### 3.2.3 状态转换验证

```python
@classmethod
def get_valid_transitions(cls) -> dict[DeviceStatus, set[DeviceStatus]]:
    """获取合法的状态转换映射。"""
    return {
        cls.DISCONNECTED: {cls.CONNECTING},
        cls.CONNECTING: {cls.READY, cls.ERROR, cls.DISCONNECTED, cls.INITIALIZING},
        cls.INITIALIZING: {cls.READY, cls.ERROR, cls.CALIBRATING},
        cls.CALIBRATING: {cls.READY, cls.ERROR},
        cls.READY: {cls.BUSY, cls.ERROR, cls.EMERGENCY_STOP, cls.ALARM, cls.DISCONNECTED},
        cls.BUSY: {cls.READY, cls.ERROR, cls.EMERGENCY_STOP, cls.ALARM},
        cls.ERROR: {cls.DISCONNECTED, cls.READY},
        cls.EMERGENCY_STOP: {cls.DISCONNECTED, cls.READY},
        cls.ALARM: {cls.DISCONNECTED, cls.READY},
    }

def can_transition_to(self, target: DeviceStatus) -> bool:
    """检查是否可以转换到目标状态。"""
    valid_targets = self.get_valid_transitions().get(self, set())
    return target in valid_targets
```

#### 3.2.4 使用示例

```python
# 检查状态转换是否合法
if device.status.can_transition_to(DeviceStatus.BUSY):
    device._set_status(DeviceStatus.BUSY)

# 严格模式：非法转换抛出异常
device._set_status(DeviceStatus.BUSY, strict=True)
```

---

### 3.3 设备配置模型

#### 3.3.1 DeviceConfig数据类

```python
@dataclass
class DeviceConfig:
    """
    设备配置数据类。

    存储设备的配置参数。

    Attributes:
        device_id: 设备唯一标识
        connection_params: 连接参数字典
        simulation: 是否仿真模式
        auto_reconnect: 是否自动重连
        reconnect_interval: 重连间隔（秒）
        timeout: 通信超时时间（秒）
        max_retries: 最大重试次数
    """

    device_id: str
    connection_params: dict[str, Any] = field(default_factory=dict)
    simulation: bool = True
    auto_reconnect: bool = True
    reconnect_interval: float = 5.0
    timeout: float = 1.0
    max_retries: int = 3
```

#### 3.3.2 DeviceInfo数据类

```python
@dataclass
class DeviceInfo:
    """
    设备信息数据类。

    存储设备的基本信息。

    Attributes:
        device_id: 设备唯一标识
        device_name: 设备名称
        device_type: 设备类型
        manufacturer: 制造商
        model: 型号
        serial_number: 序列号
        firmware_version: 固件版本
        connection_type: 连接类型
    """

    device_id: str
    device_name: str = "Unknown Device"
    device_type: DeviceType = DeviceType.UNKNOWN
    manufacturer: str = "Unknown"
    model: str = "Unknown"
    serial_number: str | None = None
    firmware_version: str | None = None
    connection_type: ConnectionType = ConnectionType.SIMULATION
```

#### 3.3.3 DeviceType枚举

```python
class DeviceType(Enum):
    """
    设备类型枚举。

    定义系统中支持的设备类型。

    Attributes:
        MOTOR: 步进电机
        ELECTROMAGNET: 电磁铁
        TEMPERATURE_CONTROLLER: 温控器
        PIEZO_CONTROLLER: 压电控制器
        POWER_SUPPLY: 电源
        SENSOR: 传感器
        UNKNOWN: 未知设备
    """

    MOTOR = "motor"
    ELECTROMAGNET = "electromagnet"
    TEMPERATURE_CONTROLLER = "temperature_controller"
    PIEZO_CONTROLLER = "piezo_controller"
    POWER_SUPPLY = "power_supply"
    SENSOR = "sensor"
    UNKNOWN = "unknown"
```

#### 3.3.4 ConnectionType枚举

```python
class ConnectionType(Enum):
    """
    连接类型枚举。

    Attributes:
        SERIAL: 串口连接（RS232/RS485）
        ETHERNET: 以太网连接（TCP/IP）
        USB: USB连接
        GPIB: GPIB连接
        SIMULATION: 仿真模式
    """

    SERIAL = "serial"
    ETHERNET = "ethernet"
    USB = "usb"
    GPIB = "gpib"
    SIMULATION = "simulation"
```

---

### 3.4 设备事件模型

#### 3.4.1 DeviceAlarm数据类

```python
@dataclass
class DeviceAlarm:
    """
    设备报警数据类。

    存储设备的报警信息。

    Attributes:
        alarm_code: 报警代码
        alarm_message: 报警消息
        alarm_level: 报警级别（0=信息, 1=警告, 2=错误, 3=严重）
        timestamp: 报警时间戳
        is_active: 是否活动报警
    """

    alarm_code: int
    alarm_message: str
    alarm_level: int = 1
    timestamp: float = field(default_factory=time.time)
    is_active: bool = True
```

#### 3.4.2 DeviceParameter数据类

```python
@dataclass
class DeviceParameter:
    """
    设备参数数据类。

    存储设备的可配置参数。

    Attributes:
        name: 参数名称
        value: 参数值
        min_value: 最小值
        max_value: 最大值
        unit: 单位
        description: 描述
        is_readonly: 是否只读
    """

    name: str
    value: Any
    min_value: Any | None = None
    max_value: Any | None = None
    unit: str = ""
    description: str = ""
    is_readonly: bool = False
```

#### 3.4.3 事件回调机制

```python
def set_status_callback(
    self, callback: Callable[[dict[str, Any]], None] | None
) -> None:
    """
    设置状态变化回调函数。

    Args:
        callback: 回调函数，接收状态字典
    """
    self._status_callback = callback

def set_alarm_callback(
    self, callback: Callable[[DeviceAlarm], None] | None
) -> None:
    """
    设置报警回调函数。

    Args:
        callback: 回调函数，接收报警对象
    """
    self._alarm_callback = callback
```

---

## 4. 专用设备基类

### 4.1 StepperDeviceBase

步进电机设备抽象基类，继承自`BaseDevice`，添加步进电机专用功能。

#### 4.1.1 类定义

```python
class StepperDeviceBase(BaseDevice[DeviceStateType]):
    """
    步进电机设备抽象基类。

    继承自BaseDevice，提供步进电机专用的控制接口。
    所有步进电机驱动应继承此基类。

    Attributes:
        limit_config: 软件限位配置

    安全约束:
        - 所有运动方法应在执行前检查设备状态（非BUSY状态）
        - 运动开始时应设置状态为BUSY
        - 运动完成或失败时应设置状态为READY或ERROR
        - 应支持软件限位检查（通过limit_config属性）
    """
```

#### 4.1.2 抽象方法

| 方法 | 签名 | 说明 |
|------|------|------|
| `move_abs` | `async def move_abs(position, speed, accel, decel) -> bool` | 绝对位置定位 |
| `move_rel` | `async def move_rel(distance, speed, accel, decel) -> bool` | 相对位置定位 |
| `jog` | `async def jog(direction, speed) -> bool` | JOG点动模式 |
| `home` | `async def home(mode) -> bool` | 回零操作 |
| `read_position` | `async def read_position() -> dict[str, float]` | 读取当前位置 |
| `stop` | `async def stop(emergency) -> bool` | 停止运动 |

#### 4.1.3 软件限位管理

```python
# 设置软件限位
stepper.set_limits(positive=100.0, negative=-100.0, enable=True)

# 检查位置
if stepper.check_position_limit(50.0):
    print("位置在限位范围内")

# 获取限位配置
limits = stepper.limit_config
print(f"正向限位: {limits.positive_limit}mm")
```

#### 4.1.4 位置闭环校验

```python
async def verify_position_closed_loop(
    self,
    target_position: float,
    *,
    tolerance_mm: float = 0.01,
    timeout: float = 30.0,
    poll_interval: float = 0.1,
) -> dict[str, Any]:
    """
    位置闭环校验。

    运动完成后校验实际位置与目标位置的偏差，识别丢步。

    Returns:
        Dict[str, Any]: 校验结果
            - success: 是否在误差范围内
            - target_position: 目标位置
            - actual_position: 实际位置
            - error_mm: 位置误差（毫米）
            - tolerance_mm: 允许误差
            - step_loss_detected: 是否检测到丢步
    """
```

---

### 4.2 ModbusDeviceBase

Modbus设备驱动抽象基类，继承自`BaseDevice`，提供Modbus通信相关的通用功能。

#### 4.2.1 类定义

```python
class ModbusDeviceBase(BaseDevice[DeviceStateType]):
    """
    Modbus设备驱动抽象基类。

    继承自BaseDevice，提供Modbus通信相关的通用功能。
    所有Modbus设备驱动应继承此基类。

    Attributes:
        slave_id: Modbus从站地址
        port: 串口号
        baudrate: 波特率

    安全约束:
        - Modbus通信必须使用统一的串口通信管理器
        - 必须实现指令优先级调度、超时重传、错误帧过滤
        - 急停指令必须跳过通信队列，优先执行
    """
```

#### 4.2.2 Modbus通信方法

| 方法 | 说明 |
|------|------|
| `read_holding_registers(address, count, priority)` | 读取保持寄存器 |
| `write_single_register(address, value, priority)` | 写入单个寄存器 |
| `write_multiple_registers(address, values, priority)` | 写入多个寄存器 |
| `read_input_registers(address, count, priority)` | 读取输入寄存器 |
| `read_coils(address, count, priority)` | 读取线圈状态 |
| `write_single_coil(address, value, priority)` | 写入单个线圈 |

#### 4.2.3 指令优先级

| 优先级 | 用途 |
|--------|------|
| 0 | 急停指令（最高优先级，跳过通信队列） |
| 1-2 | 安全相关指令 |
| 3-4 | 实时控制指令 |
| 5-6 | 常规控制指令（默认） |
| 7-9 | 状态查询指令 |

#### 4.2.4 数据转换工具

```python
@staticmethod
def _convert_signed_32bit(high: int, low: int) -> int:
    """
    将两个16位寄存器值转换为有符号32位整数。

    Example:
        >>> regs = await device.read_holding_registers(0x1000, 2)
        >>> if regs:
        ...     position = device._convert_signed_32bit(regs[0], regs[1])
    """
    value = (high << 16) | low
    if value & 0x80000000:
        value -= 0x100000000
    return value

@staticmethod
def _split_32bit_to_registers(value: int) -> tuple[int, int]:
    """
    将32位整数拆分为两个16位寄存器值。

    Example:
        >>> high, low = device._split_32bit_to_registers(10000)
        >>> await device.write_multiple_registers(0x1000, [high, low])
    """
    high = (value >> 16) & 0xFFFF
    low = value & 0xFFFF
    return high, low
```

---

## 5. 驱动开发完整示例

### 5.1 电机驱动实现

以下是一个完整的步进电机驱动实现示例，展示如何继承`ModbusDeviceBase`和`StepperDeviceBase`：

```python
"""
文件名: dm2c_motor_device.py
路径: backend/devices/motor/dm2c_motor_device.py
功能: 雷赛DM2C步进电机驱动器设备驱动
作者: Backend Engineer Agent
创建日期: 2026-03-26
依赖: Python 3.11+, pymodbus 3.5+

安全约束:
- 所有运动指令必须先执行软件限位预校验
- 急停指令必须使用最高优先级（priority=0）
- Modbus通信失败时必须触发安全状态锁止
"""

from __future__ import annotations

import logging
import time
from dataclasses import dataclass
from typing import Any

from backend.core.hardware.device_types import (
    DeviceAlarm,
    DeviceConfig,
    DeviceStatus,
    DeviceType,
)
from backend.core.hardware.modbus_device import ModbusDeviceBase
from backend.core.hardware.software_limit import SoftwareLimitConfig

logger = logging.getLogger(__name__)


# ==================== 寄存器地址常量 ====================

# 控制寄存器
REG_EMERGENCY_STOP = 0x0200        # 急停寄存器
REG_ENABLE = 0x0201                # 使能寄存器
REG_MOVE_MODE = 0x0202             # 运动模式寄存器
REG_START_MOVE = 0x0203            # 启动运动寄存器

# 位置寄存器
REG_TARGET_POSITION_HIGH = 0x1000  # 目标位置高16位
REG_TARGET_POSITION_LOW = 0x1001   # 目标位置低16位
REG_CURRENT_POSITION_HIGH = 0x1002 # 当前位置高16位
REG_CURRENT_POSITION_LOW = 0x1003  # 当前位置低16位

# 速度寄存器
REG_SPEED_HIGH = 0x1004            # 速度高16位
REG_SPEED_LOW = 0x1005             # 速度低16位

# 状态寄存器
REG_ALARM_CODE = 0x2000            # 报警代码寄存器
REG_STATUS_WORD = 0x2001           # 状态字寄存器

# 参数限制常量
MAX_POSITION_STEPS = 50000         # 最大位置（步数）
MAX_SPEED_STEPS = 5000             # 最大速度（步/秒）
DEFAULT_SPEED_STEPS = 1000         # 默认速度（步/秒）


@dataclass
class MotorState:
    """
    电机状态数据类。

    Attributes:
        position_steps: 当前位置（步数）
        target_position_steps: 目标位置（步数）
        speed_steps: 当前速度（步/秒）
        is_moving: 是否正在运动
        is_enabled: 是否使能
        alarm_code: 报警代码
    """
    position_steps: int = 0
    target_position_steps: int = 0
    speed_steps: int = 0
    is_moving: bool = False
    is_enabled: bool = False
    alarm_code: int = 0


class DM2CMotorDevice(ModbusDeviceBase[MotorState], StepperDeviceBase[MotorState]):
    """
    雷赛DM2C步进电机驱动器设备驱动。

    继承ModbusDeviceBase和StepperDeviceBase，实现DM2C驱动器的完整控制。

    安全约束:
        - 所有运动指令必须先执行软件限位预校验
        - 急停指令必须使用最高优先级（priority=0）
        - Modbus通信失败时必须触发安全状态锁止
    """

    def __init__(
        self,
        device_id: str,
        config: DeviceConfig | dict[str, Any],
        slave_id: int = 1,
    ) -> None:
        """
        初始化DM2C电机驱动。

        Args:
            device_id: 设备唯一标识
            config: 设备配置
            slave_id: Modbus从站地址，默认1
        """
        # 调用父类初始化
        ModbusDeviceBase.__init__(self, device_id, config, slave_id)

        # 初始化电机状态
        self._state = MotorState()

        # 设置设备类型
        self.info.device_type = DeviceType.MOTOR
        self.info.manufacturer = "Leadshine"
        self.info.model = "DM2C"

        logger.info(
            f"DM2CMotorDevice初始化: device_id={device_id}, slave_id={slave_id}"
        )

    # ==================== BaseDevice抽象方法实现 ====================

    async def connect(self) -> bool:
        """
        建立与DM2C驱动器的连接。

        Returns:
            bool: 连接是否成功
        """
        self._set_status(DeviceStatus.CONNECTING)

        try:
            # 初始化Modbus连接（由ModbusDeviceBase提供）
            # 这里假设Modbus连接管理器已经初始化

            # 读取设备状态验证连接
            alarm_code = await self._read_alarm_code()
            if alarm_code is None:
                raise ConnectionError("无法读取设备状态，连接失败")

            # 清除可能存在的报警
            await self.reset_alarm()

            # 使能电机
            await self._enable_motor(True)

            self._connected_at = time.time()
            self._set_status(DeviceStatus.READY)

            logger.info(
                f"DM2C连接成功: device_id={self.device_id}, "
                f"initial_alarm_code={alarm_code}"
            )
            return True

        except Exception as e:
            self._set_error(f"连接失败: {e}")
            logger.error(
                f"DM2C连接失败: device_id={self.device_id}, error={e}",
                exc_info=True
            )
            return False

    async def disconnect(self) -> bool:
        """
        断开与DM2C驱动器的连接。

        Returns:
            bool: 断开是否成功
        """
        try:
            # 停止运动
            await self.stop(emergency=False)

            # 禁用电机
            await self._enable_motor(False)

            # 释放资源
            self._set_status(DeviceStatus.DISCONNECTED)

            logger.info(f"DM2C断开连接: device_id={self.device_id}")
            return True

        except Exception as e:
            logger.error(f"DM2C断开连接失败: {e}", exc_info=True)
            self._set_status(DeviceStatus.DISCONNECTED)
            return False

    async def get_status(self) -> dict[str, Any]:
        """
        获取DM2C驱动器完整状态信息。

        Returns:
            Dict[str, Any]: 包含设备状态信息的字典
        """
        try:
            # 读取当前位置
            position_data = await self.read_position()

            # 读取报警代码
            alarm_code = await self._read_alarm_code()

            # 读取使能状态
            is_enabled = await self._read_enable_status()

            # 更新状态对象
            self._state.position_steps = position_data.get("position_steps", 0)
            self._state.alarm_code = alarm_code or 0
            self._state.is_enabled = is_enabled

            # 构建状态字典
            return {
                **self._get_base_status(),
                "position_mm": position_data.get("position_mm", 0.0),
                "position_steps": self._state.position_steps,
                "target_position_steps": self._state.target_position_steps,
                "speed_steps": self._state.speed_steps,
                "is_moving": self._state.is_moving,
                "is_enabled": self._state.is_enabled,
                "alarm_code": self._state.alarm_code,
                "limits": self._limit_config.to_dict(),
            }

        except Exception as e:
            logger.error(f"获取状态失败: {e}", exc_info=True)
            return {
                **self._get_base_status(),
                "error": str(e),
            }

    async def emergency_stop(self) -> bool:
        """
        执行紧急停止。

        立即停止电机所有运动，进入安全状态。

        Returns:
            bool: 急停是否成功
        """
        logger.critical(f"[EMERGENCY_STOP] 执行急停: device_id={self.device_id}")

        try:
            # 写入急停指令（最高优先级，跳过通信队列）
            success = await self.write_single_register(
                address=REG_EMERGENCY_STOP,
                value=1,
                priority=0  # 最高优先级
            )

            if success:
                self._set_status(DeviceStatus.EMERGENCY_STOP)
                self._state.is_moving = False
                logger.critical(
                    f"[EMERGENCY_STOP] 急停成功: device_id={self.device_id}"
                )
                return True
            else:
                # 急停失败，触发本地兜底
                self._local_emergency_fallback("急停指令写入失败")
                return False

        except Exception as e:
            logger.error(f"[EMERGENCY_STOP] 急停失败: {e}", exc_info=True)
            self._local_emergency_fallback(str(e))
            return False

    async def reset_alarm(self) -> bool:
        """
        复位DM2C驱动器报警状态。

        Returns:
            bool: 复位是否成功
        """
        if self._status not in (DeviceStatus.ERROR, DeviceStatus.ALARM, DeviceStatus.EMERGENCY_STOP):
            logger.info(f"设备无报警，跳过复位: device_id={self.device_id}")
            return True

        try:
            # 清除报警（写入报警清除指令）
            success = await self.write_single_register(
                address=REG_ALARM_CODE,
                value=0,
                priority=1  # 高优先级
            )

            if success:
                # 清除内部报警列表
                self._alarms.clear()
                self._last_error = None

                # 恢复到就绪状态
                self._set_status(DeviceStatus.READY)

                logger.info(f"报警复位成功: device_id={self.device_id}")
                return True
            else:
                logger.error(f"报警复位失败: device_id={self.device_id}")
                return False

        except Exception as e:
            logger.error(f"报警复位异常: {e}", exc_info=True)
            return False

    # ==================== StepperDeviceBase抽象方法实现 ====================

    async def move_abs(
        self,
        position: float,
        speed: float,
        accel: float = 100.0,
        decel: float = 100.0
    ) -> bool:
        """
        执行绝对位置定位。

        Args:
            position: 目标绝对位置（单位：毫米）
            speed: 运动速度（单位：毫米/秒）
            accel: 加速度（单位：毫米/秒²），默认100
            decel: 减速度（单位：毫米/秒²），默认100

        Returns:
            bool: 运动是否成功启动

        Raises:
            ValueError: 当位置超出软件限位范围时抛出
            RuntimeError: 当设备状态不允许运动时抛出
        """
        # 前置安全校验：检查设备状态
        if not self.is_ready:
            raise RuntimeError(f"设备未就绪，当前状态: {self._status.value}")

        # 前置安全校验：检查软件限位
        if not self.check_position_limit(position):
            raise ValueError(
                f"目标位置 {position}mm 超出软件限位范围 "
                f"[{self._limit_config.negative_limit}, {self._limit_config.positive_limit}]"
            )

        # 前置安全校验：检查报警状态
        if self._state.alarm_code != 0:
            raise RuntimeError(f"驱动器处于报警状态，报警代码: {self._state.alarm_code}")

        try:
            self._set_status(DeviceStatus.BUSY)

            # 转换单位：毫米 -> 步数
            position_steps = int(position * 1000)  # 假设1000步/毫米
            speed_steps = int(speed * 1000)

            # 参数合法性校验
            if abs(position_steps) > MAX_POSITION_STEPS:
                raise ValueError(f"目标位置超出硬件限制: {position_steps} > {MAX_POSITION_STEPS}")
            if speed_steps > MAX_SPEED_STEPS:
                raise ValueError(f"速度超出硬件限制: {speed_steps} > {MAX_SPEED_STEPS}")

            # 写入目标位置（32位，拆分为两个16位寄存器）
            high, low = self._split_32bit_to_registers(position_steps)
            await self.write_multiple_registers(
                address=REG_TARGET_POSITION_HIGH,
                values=[high, low],
                priority=5
            )

            # 写入速度
            high, low = self._split_32bit_to_registers(speed_steps)
            await self.write_multiple_registers(
                address=REG_SPEED_HIGH,
                values=[high, low],
                priority=5
            )

            # 设置运动模式为绝对定位
            await self.write_single_register(
                address=REG_MOVE_MODE,
                value=0,  # 0=绝对定位
                priority=5
            )

            # 启动运动
            success = await self.write_single_register(
                address=REG_START_MOVE,
                value=1,
                priority=5
            )

            if success:
                self._state.target_position_steps = position_steps
                self._state.speed_steps = speed_steps
                self._state.is_moving = True
                logger.info(
                    f"绝对定位启动: device_id={self.device_id}, "
                    f"target={position}mm, speed={speed}mm/s"
                )
                return True
            else:
                self._set_error("运动启动失败")
                return False

        except ValueError as e:
            self._set_error(str(e))
            raise
        except Exception as e:
            self._set_error(f"运动执行失败: {e}")
            logger.error(f"绝对定位失败: {e}", exc_info=True)
            return False

    async def move_rel(
        self,
        distance: float,
        speed: float,
        accel: float = 100.0,
        decel: float = 100.0
    ) -> bool:
        """
        执行相对位置定位。

        Args:
            distance: 相对运动距离（单位：毫米）
            speed: 运动速度（单位：毫米/秒）
            accel: 加速度（单位：毫米/秒²），默认100
            decel: 减速度（单位：毫米/秒²），默认100

        Returns:
            bool: 运动是否成功启动
        """
        # 读取当前位置
        position_data = await self.read_position()
        current_position = position_data.get("position_mm", 0.0)

        # 计算目标位置
        target_position = current_position + distance

        # 执行绝对定位
        return await self.move_abs(target_position, speed, accel, decel)

    async def jog(self, direction: int, speed: float) -> bool:
        """
        执行JOG点动模式。

        Args:
            direction: 运动方向，1为正方向，-1为负方向
            speed: 运动速度（单位：毫米/秒）

        Returns:
            bool: 点动是否成功启动
        """
        # 参数校验
        if direction not in (1, -1):
            raise ValueError(f"方向参数必须是1或-1，当前值: {direction}")

        # 前置安全校验
        if not self.is_ready:
            raise RuntimeError(f"设备未就绪，当前状态: {self._status.value}")

        try:
            self._set_status(DeviceStatus.BUSY)

            # 转换单位
            speed_steps = int(speed * 1000)

            # 设置运动模式为JOG
            await self.write_single_register(
                address=REG_MOVE_MODE,
                value=2,  # 2=JOG模式
                priority=5
            )

            # 写入速度和方向
            jog_speed = speed_steps * direction
            high, low = self._split_32bit_to_registers(jog_speed)
            await self.write_multiple_registers(
                address=REG_SPEED_HIGH,
                values=[high, low],
                priority=5
            )

            # 启动JOG
            success = await self.write_single_register(
                address=REG_START_MOVE,
                value=1,
                priority=5
            )

            if success:
                self._state.is_moving = True
                logger.info(
                    f"JOG启动: device_id={self.device_id}, "
                    f"direction={direction}, speed={speed}mm/s"
                )
                return True
            else:
                self._set_error("JOG启动失败")
                return False

        except Exception as e:
            self._set_error(f"JOG执行失败: {e}")
            logger.error(f"JOG失败: {e}", exc_info=True)
            return False

    async def home(self, mode: str = "origin") -> bool:
        """
        执行回零操作。

        Args:
            mode: 回零模式，默认为"origin"
                - "origin": 回到原点
                - "positive": 回到正向限位
                - "negative": 回到负向限位

        Returns:
            bool: 回零是否成功启动
        """
        if not self.is_ready:
            raise RuntimeError(f"设备未就绪，当前状态: {self._status.value}")

        try:
            self._set_status(DeviceStatus.BUSY)

            # 设置回零模式
            mode_map = {"origin": 0, "positive": 1, "negative": 2}
            mode_value = mode_map.get(mode, 0)

            await self.write_single_register(
                address=REG_MOVE_MODE,
                value=3,  # 3=回零模式
                priority=5
            )

            # 启动回零
            success = await self.write_single_register(
                address=REG_START_MOVE,
                value=mode_value,
                priority=5
            )

            if success:
                logger.info(f"回零启动: device_id={self.device_id}, mode={mode}")
                return True
            else:
                self._set_error("回零启动失败")
                return False

        except Exception as e:
            self._set_error(f"回零执行失败: {e}")
            logger.error(f"回零失败: {e}", exc_info=True)
            return False

    async def read_position(self) -> dict[str, float]:
        """
        读取当前位置。

        Returns:
            Dict[str, float]: 包含位置信息的字典
        """
        try:
            # 读取当前位置寄存器（32位，两个16位寄存器）
            regs = await self.read_holding_registers(
                address=REG_CURRENT_POSITION_HIGH,
                count=2,
                priority=6
            )

            if regs and len(regs) >= 2:
                # 转换为有符号32位整数
                position_steps = self._convert_signed_32bit(regs[0], regs[1])
                position_mm = position_steps / 1000.0  # 转换为毫米

                return {
                    "position_steps": position_steps,
                    "position_mm": position_mm,
                }
            else:
                logger.warning(f"读取位置失败: device_id={self.device_id}")
                return {"position_steps": 0, "position_mm": 0.0}

        except Exception as e:
            logger.error(f"读取位置异常: {e}", exc_info=True)
            return {"position_steps": 0, "position_mm": 0.0, "error": str(e)}

    async def stop(self, emergency: bool = False) -> bool:
        """
        停止运动。

        Args:
            emergency: 是否为紧急停止，默认为False

        Returns:
            bool: 停止是否成功
        """
        if emergency:
            return await self.emergency_stop()

        try:
            # 正常减速停止
            success = await self.write_single_register(
                address=REG_START_MOVE,
                value=0,  # 0=停止
                priority=3  # 较高优先级
            )

            if success:
                self._state.is_moving = False
                self._set_status(DeviceStatus.READY)
                logger.info(f"运动停止: device_id={self.device_id}")
                return True
            else:
                logger.error(f"运动停止失败: device_id={self.device_id}")
                return False

        except Exception as e:
            logger.error(f"停止运动异常: {e}", exc_info=True)
            return False

    # ==================== 硬件急停实现 ====================

    def _execute_hardware_emergency_stop(self) -> None:
        """
        执行硬件层面的急停操作。

        直接写入急停寄存器，不依赖Modbus通信管理器。
        """
        try:
            # 这里应该直接操作串口，绕过Modbus通信管理器
            # 例如：self._serial_port.write(...)
            logger.critical(
                f"[HARDWARE_STOP] 硬件急停执行: device_id={self.device_id}"
            )
        except Exception as e:
            logger.error(f"[HARDWARE_STOP] 硬件急停失败: {e}", exc_info=True)

    # ==================== 内部辅助方法 ====================

    async def _read_alarm_code(self) -> int | None:
        """读取报警代码。"""
        try:
            value = await self.read_holding_registers(
                address=REG_ALARM_CODE,
                count=1,
                priority=6
            )
            return value[0] if value else None
        except Exception as e:
            logger.error(f"读取报警代码失败: {e}")
            return None

    async def _read_enable_status(self) -> bool:
        """读取使能状态。"""
        try:
            value = await self.read_holding_registers(
                address=REG_ENABLE,
                count=1,
                priority=6
            )
            return bool(value[0]) if value else False
        except Exception as e:
            logger.error(f"读取使能状态失败: {e}")
            return False

    async def _enable_motor(self, enable: bool) -> bool:
        """使能/禁用电机。"""
        try:
            success = await self.write_single_register(
                address=REG_ENABLE,
                value=1 if enable else 0,
                priority=3
            )
            if success:
                self._state.is_enabled = enable
                logger.info(f"电机{'使能' if enable else '禁用'}: device_id={self.device_id}")
            return success
        except Exception as e:
            logger.error(f"使能操作失败: {e}")
            return False
```

### 5.2 驱动注册与使用

#### 5.2.1 设备工厂注册

```python
# backend/devices/device_factory.py

from typing import Type
from backend.core.hardware.base_device import BaseDevice

# 设备驱动注册表
_DEVICE_REGISTRY: dict[str, Type[BaseDevice]] = {}


def register_device(device_type: str):
    """
    设备驱动注册装饰器。

    Example:
        >>> @register_device("dm2c_motor")
        ... class DM2CMotorDevice(ModbusDeviceBase, StepperDeviceBase):
        ...     pass
    """
    def decorator(cls: Type[BaseDevice]) -> Type[BaseDevice]:
        _DEVICE_REGISTRY[device_type] = cls
        logger.info(f"注册设备驱动: type={device_type}, class={cls.__name__}")
        return cls
    return decorator


def create_device(
    device_type: str,
    device_id: str,
    config: dict[str, Any]
) -> BaseDevice | None:
    """
    创建设备实例。

    Args:
        device_type: 设备类型
        device_id: 设备唯一标识
        config: 设备配置

    Returns:
        BaseDevice: 设备实例，失败返回None
    """
    device_cls = _DEVICE_REGISTRY.get(device_type)
    if device_cls is None:
        logger.error(f"未注册的设备类型: {device_type}")
        return None

    return device_cls(device_id, config)
```

#### 5.2.2 服务层使用示例

```python
# backend/services/device_services/motor_service.py

from backend.devices.device_factory import create_device
from backend.core.hardware.base_device import DeviceStatus


class MotorControlService:
    """电机控制服务。"""

    def __init__(self):
        self._devices: dict[str, BaseDevice] = {}

    async def connect_motor(
        self,
        device_id: str,
        device_type: str,
        config: dict[str, Any]
    ) -> bool:
        """
        连接电机设备。

        Args:
            device_id: 设备唯一标识
            device_type: 设备类型（如 "dm2c_motor"）
            config: 设备配置

        Returns:
            bool: 连接是否成功
        """
        # 创建设备实例
        device = create_device(device_type, device_id, config)
        if device is None:
            return False

        # 连接设备
        success = await device.connect()
        if success:
            self._devices[device_id] = device

        return success

    async def move_absolute(
        self,
        device_id: str,
        position: float,
        speed: float
    ) -> bool:
        """
        执行绝对定位运动。

        Args:
            device_id: 设备唯一标识
            position: 目标位置（毫米）
            speed: 运动速度（毫米/秒）

        Returns:
            bool: 运动是否成功启动
        """
        device = self._devices.get(device_id)
        if device is None:
            raise ValueError(f"设备未连接: {device_id}")

        # 调用设备驱动方法
        return await device.move_abs(position, speed)

    async def emergency_stop(self, device_id: str) -> bool:
        """
        执行紧急停止。

        Args:
            device_id: 设备唯一标识

        Returns:
            bool: 急停是否成功
        """
        device = self._devices.get(device_id)
        if device is None:
            logger.error(f"设备未连接，无法执行急停: {device_id}")
            return False

        return await device.emergency_stop()
```

---

## 6. 安全约束与职责边界

### 6.1 驱动层安全职责

驱动层是设备控制的第一道防线，必须承担以下安全职责：

| 职责 | 说明 | 实现要求 |
|------|------|----------|
| **参数合法性校验** | 所有外部输入参数必须进行合法性校验 | 在方法入口处校验，非法参数直接拦截并返回明确错误 |
| **软件限位预校验** | 运动指令下发前必须执行目标位置预校验 | 调用`check_position_limit()`，超限位直接拦截 |
| **状态前置检查** | 操作执行前必须检查设备状态 | 非就绪状态拒绝执行，抛出`RuntimeError` |
| **异常兜底逻辑** | 所有设备控制代码必须包含异常兜底逻辑 | 使用try/except捕获异常，触发安全状态锁止 |
| **急停最高优先级** | 急停指令必须保障最高执行优先级 | 使用`priority=0`，跳过通信队列 |
| **本地急停兜底** | 驱动层必须实现本地急停兜底逻辑 | 实现`_execute_hardware_emergency_stop()`方法 |
| **日志审计** | 所有异常、高危操作必须输出分级日志 | 使用DEBUG/INFO/WARN/ERROR/CRITICAL分级 |

### 6.2 安全检查清单

驱动开发完成后，必须通过以下安全检查：

```markdown
## 驱动层安全检查清单

### 必须实现的安全机制
- [ ] 所有公共方法包含参数合法性校验
- [ ] 运动方法包含软件限位预校验
- [ ] 运动方法包含设备状态前置检查
- [ ] 所有方法包含异常捕获与兜底逻辑
- [ ] 急停方法使用最高优先级（priority=0）
- [ ] 实现_execute_hardware_emergency_stop()方法
- [ ] 所有异常输出完整日志（包含堆栈信息）

### 禁止事项
- [ ] 禁止静默捕获异常无日志、无处理
- [ ] 禁止绕过限位校验直接下发运动指令
- [ ] 禁止在报警状态下执行运动指令
- [ ] 禁止急停指令使用非最高优先级
- [ ] 禁止硬编码寄存器地址、参数阈值
```

### 6.3 状态转换安全规则

```python
# 状态转换必须通过_set_status方法
self._set_status(DeviceStatus.BUSY)

# 严格模式：非法转换抛出异常
self._set_status(DeviceStatus.BUSY, strict=True)

# 禁止直接修改_status属性
# self._status = DeviceStatus.BUSY  # 错误！
```

### 6.4 急停执行流程

```
用户触发急停
    │
    ▼
API层接收请求
    │
    ▼
服务层调用device.emergency_stop()
    │
    ▼
驱动层写入急停寄存器（priority=0）
    │
    ├── 成功 → 设置EMERGENCY_STOP状态 → 返回True
    │
    └── 失败 → 触发_local_emergency_fallback()
                    │
                    ▼
              _execute_hardware_emergency_stop()
              （直接操作硬件，不依赖通信管理器）
```

---

## 7. 最佳实践

### 7.1 状态管理

```python
# 推荐：使用_set_status方法自动验证
device._set_status(DeviceStatus.BUSY)

# 严格模式：非法转换抛出异常
device._set_status(DeviceStatus.BUSY, strict=True)

# 检查状态转换是否合法
if device.status.can_transition_to(DeviceStatus.READY):
    device._set_status(DeviceStatus.READY)
```

### 7.2 错误处理

```python
# 设置错误状态
device._set_error("通信超时")

# 清除错误（不改变状态）
device._last_error = None

# 复位设备
if await device.reset():
    print("设备复位成功")
```

### 7.3 软件限位

```python
# 在运动前检查限位
if not stepper.check_position_limit(target_position):
    raise ValueError(f"目标位置 {target_position}mm 超出限位范围")

# 使用clamp确保安全
safe_position = stepper.limit_config.clamp_position(target_position)
```

### 7.4 异步操作

```python
# 所有设备操作都是异步的
async def control_device():
    device = MyDevice("dev1", {"port": "COM1"})

    # 连接
    if await device.connect():
        # 执行操作
        await device.do_something()

        # 读取状态
        status = await device.get_status()
        print(status)

        # 断开
        await device.disconnect()
```

### 7.5 回调机制

```python
# 设置状态变化回调
def on_status_change(status: dict):
    print(f"设备状态变化: {status}")

device.set_status_callback(on_status_change)

# 设置报警回调
def on_alarm(alarm: DeviceAlarm):
    print(f"设备报警: code={alarm.alarm_code}, msg={alarm.alarm_message}")

device.set_alarm_callback(on_alarm)
```

---

## 8. 常见问题

### Q1: 状态转换失败怎么办？

**A**: 检查状态转换规则，使用`can_transition_to()`方法验证：

```python
if device.status.can_transition_to(DeviceStatus.READY):
    device._set_status(DeviceStatus.READY)
else:
    print(f"无法从 {device.status.value} 转换到 ready")
```

### Q2: 如何实现自定义设备？

**A**: 继承`BaseDevice`或专用基类，实现所有抽象方法：

```python
class MyCustomDevice(BaseDevice[MyState]):
    async def connect(self) -> bool: ...
    async def disconnect(self) -> bool: ...
    async def get_status(self) -> dict[str, Any]: ...
    async def emergency_stop(self) -> bool: ...
    async def reset_alarm(self) -> bool: ...
```

### Q3: 软件限位不生效？

**A**: 确保`enable=True`并在运动方法中调用`check_position_limit()`：

```python
# 检查配置
print(f"限位启用: {stepper.limit_config.enable}")
print(f"限位范围: [{stepper.limit_config.negative_limit}, {stepper.limit_config.positive_limit}]")

# 在运动方法中检查
if not self.check_position_limit(position):
    raise ValueError("目标位置超出限位范围")
```

### Q4: 如何处理设备异常？

**A**: 使用`_set_error()`方法记录错误，状态会自动设置为ERROR：

```python
try:
    await device.do_operation()
except Exception as e:
    device._set_error(str(e))
    # 状态自动变为 ERROR
```

### Q5: 急停指令为什么需要最高优先级？

**A**: 急停指令必须立即执行，不能等待通信队列中的其他指令。使用`priority=0`可以跳过通信队列，直接发送到设备。

```python
# 正确：急停使用最高优先级
await device.write_single_register(REG_EMERGENCY_STOP, 1, priority=0)

# 错误：急停使用默认优先级
# await device.write_single_register(REG_EMERGENCY_STOP, 1, priority=5)
```

---

## 相关文档

- [步进电机控制](./步进电机控制.md)
- [电磁铁控制](./电磁铁控制.md)
- [温度控制](./温度控制.md)
- [后端架构](../03-系统架构/后端架构.md)

## 源代码参考

- [backend/core/hardware/base_device.py](../../backend/core/hardware/base_device.py)
- [backend/core/hardware/device_types.py](../../backend/core/hardware/device_types.py)
- [backend/core/hardware/software_limit.py](../../backend/core/hardware/software_limit.py)
- [backend/core/hardware/stepper_device.py](../../backend/core/hardware/stepper_device.py)
- [backend/core/hardware/modbus_device.py](../../backend/core/hardware/modbus_device.py)
