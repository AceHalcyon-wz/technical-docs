# Modbus RTU 协议技术规范

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#通信协议 #Modbus协议 #串口通信 #设备驱动 #寄存器映射 #数据转换 #异常处理
- 关联模块：[REST API设计](./rest-api-design.md)、SerialManager、ModbusDeviceBase、DM2CMotorDevice
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

**适用设备**: DM2C系列步进驱动器  
**技术栈**: Python 3.11+ / PyModbus 3.5+ / FastAPI 0.109+  
**维护团队**: CAUC-SEP Backend Team

---

## 文档修订历史

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v1.0 | 2026-03-15 | Backend Engineer Agent | 初始版本，寄存器映射文档 |
| v2.0 | 2026-03-28 | Backend Engineer Agent | 重构版本，统一通信封装规范、常量管理、数据类型转换、异常处理规范 |

---

## 目录

- [1. 概述](#1-概述)
  - [1.1 协议特点](#11-协议特点)
  - [1.2 架构设计原则](#12-架构设计原则)
- [2. 统一Modbus通信封装规范](#2-统一modbus通信封装规范)
  - [2.1 SerialManager单例模式](#21-serialmanager单例模式)
  - [2.2 指令优先级队列](#22-指令优先级队列)
  - [2.3 指令生命周期管理](#23-指令生命周期管理)
  - [2.4 使用规范](#24-使用规范)
- [3. 寄存器地址常量管理](#3-寄存器地址常量管理)
  - [3.1 常量定义规范](#31-常量定义规范)
  - [3.2 DM2C驱动器寄存器映射](#32-dm2c驱动器寄存器映射)
  - [3.3 寄存器地址常量定义](#33-寄存器地址常量定义)
- [4. 数据类型转换规范](#4-数据类型转换规范)
  - [4.1 32位整数高低位转换](#41-32位整数高低位转换)
  - [4.2 物理量与脉冲转换](#42-物理量与脉冲转换)
  - [4.3 数据转换工具类](#43-数据转换工具类)
- [5. 异常处理规范](#5-异常处理规范)
  - [5.1 异常分类与处理策略](#51-异常分类与处理策略)
  - [5.2 超时重试机制](#52-超时重试机制)
  - [5.3 错误帧过滤](#53-错误帧过滤)
  - [5.4 安全兜底逻辑](#54-安全兜底逻辑)
- [6. 通信参数配置](#6-通信参数配置)
- [7. 数据帧格式](#7-数据帧格式)
- [8. 功能码说明](#8-功能码说明)
- [9. 控制字与状态字定义](#9-控制字与状态字定义)
- [10. 报警代码](#10-报警代码)
- [11. 完整代码示例](#11-完整代码示例)
- [12. 故障排除指南](#12-故障排除指南)
- [13. 参考资料](#13-参考资料)

---

## 1. 概述

CAUC-SEP自旋电子器件实验平台采用Modbus RTU协议与DM2C系列步进驱动器进行通信。本文档定义了统一的Modbus通信封装规范、寄存器地址常量管理、数据类型转换规范和异常处理规范，确保通信的可靠性、安全性和可维护性。

### 1.1 协议特点

| 特性 | 说明 |
|------|------|
| **物理层** | RS485/RS232串行通信 |
| **数据传输** | 二进制格式，高效率 |
| **错误检测** | CRC-16校验 |
| **主从架构** | 一主多从，支持多设备组网 |
| **通信管理** | 统一SerialManager单例模式 |
| **优先级调度** | 4级优先级队列（P0-P3） |
| **容错机制** | 超时重试、自动重连、心跳检测 |

### 1.2 架构设计原则

```
┌─────────────────────────────────────────────────────────────────┐
│                     应用层 (Application Layer)                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │ MotorDevice │  │ GaussDevice │  │ OtherDevice │              │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘              │
│         │                │                │                      │
│         └────────────────┼────────────────┘                      │
│                          ▼                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              ModbusDeviceBase (抽象基类)                   │  │
│  │  - read_holding_registers()                               │  │
│  │  - write_single_register()                                │  │
│  │  - write_multiple_registers()                             │  │
│  │  - _convert_signed_32bit() / _convert_unsigned_32bit()    │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              ▼                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              SerialManager (单例模式)                      │  │
│  │  - 指令优先级队列调度                                      │  │
│  │  - 超时管理与重试机制                                      │  │
│  │  - 心跳检测与自动重连                                      │  │
│  │  - 急停指令最高优先级                                      │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              ▼                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              PyModbus ModbusSerialClient                   │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              ▼                                   │
│                     物理层 (RS485/RS232)                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 统一Modbus通信封装规范

### 2.1 SerialManager单例模式

**核心原则**：所有Modbus通信必须通过`SerialManager`单例实例进行，禁止设备驱动直接创建串口连接。

**设计目标**：
- 全局唯一实例，避免重复创建串口连接
- 统一管理多个串口的通信队列
- 实现跨设备的指令优先级调度
- 提供心跳检测和自动重连机制

**实现位置**：[backend/core/communication/serial_manager.py](file:///d:/cauc-sep/backend/core/communication/serial_manager.py)

```python
from backend.core.communication import SerialManager, SerialPortConfig

# 获取单例实例（全局唯一）
manager = SerialManager.get_instance()

# 配置串口参数
config = SerialPortConfig(
    port="COM1",
    baudrate=38400,
    parity="N",
    stopbits=1,
    timeout=1.0,
    enable_heartbeat=True,
    heartbeat_address=0x1003,
    heartbeat_slave_id=1,
)

# 注册串口
await manager.register_port("motor_port", config, auto_connect=True)

# 注册设备到串口映射
manager.register_device("motor_01", "motor_port")
```

### 2.2 指令优先级队列

**优先级定义**：

| 优先级 | 枚举值 | 说明 | 典型应用场景 |
|--------|--------|------|--------------|
| P0 | `PRIORITY_CRITICAL` | 急停指令，最高优先级，立即执行 | 紧急停止、安全保护 |
| P1 | `PRIORITY_HIGH` | 报警指令，高优先级 | 报警清除、报警复位 |
| P2 | `PRIORITY_NORMAL` | 普通控制指令，正常优先级 | 运动控制、参数设置 |
| P3 | `PRIORITY_LOW` | 状态查询指令，低优先级 | 位置查询、状态读取 |

**调度规则**：
1. P0级指令（急停）必须立即执行，可中断当前P2/P3级指令
2. P1级指令可中断P2/P3级指令
3. 同优先级指令按FIFO顺序执行
4. 急停指令失败自动重试3次，间隔50ms

```python
from backend.core.communication import (
    CommandPriority,
    CommandType,
    SerialCommand,
    create_emergency_stop_command,
    create_read_command,
    create_write_command,
)

# P0 - 急停指令（最高优先级）
emergency_cmd = create_emergency_stop_command(
    device_id="motor_01",
    slave_id=1,
    address=0x040,
)

# P1 - 高优先级控制指令
control_cmd = create_write_command(
    device_id="motor_01",
    slave_id=1,
    address=0x1801,
    value=0x4001,
    priority=CommandPriority.PRIORITY_HIGH,
)

# P2 - 普通优先级控制指令
normal_cmd = create_write_command(
    device_id="motor_01",
    slave_id=1,
    address=0x602A,
    value=10000,
    priority=CommandPriority.PRIORITY_NORMAL,
)

# P3 - 低优先级状态查询指令
status_cmd = create_read_command(
    device_id="motor_01",
    slave_id=1,
    address=0x1003,
    count=1,
    priority=CommandPriority.PRIORITY_LOW,
)
```

### 2.3 指令生命周期管理

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   创建指令   │ ──▶ │   入队等待   │ ──▶ │   执行指令   │ ──▶ │   回调结果   │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
      │                   │                   │                   │
      ▼                   ▼                   ▼                   ▼
 SerialCommand      优先级队列排序      Modbus通信         成功/失败回调
                      P0 > P1 > P2 > P3    超时重试           日志记录
```

**指令数据结构**：

```python
@dataclass
class SerialCommand:
    """串口指令数据类"""
    command_id: str                    # 指令唯一标识
    command_type: CommandType          # 指令类型
    slave_id: int                      # 从站地址
    address: int                       # 寄存器起始地址
    value: int | list[int]             # 写入值或读取数量
    priority: CommandPriority          # 指令优先级
    timeout: float                     # 超时时间（秒）
    retry_count: int                   # 重试次数
    retry_interval_base: float         # 重试间隔基数（秒）
    callback: Callable | None          # 回调函数
    timestamp: float                   # 创建时间戳
    device_id: str                     # 设备标识
    is_emergency: bool                 # 是否为急停指令
    enable_crc_check: bool             # 是否启用CRC校验
```

### 2.4 使用规范

#### 2.4.1 设备驱动集成规范

**强制要求**：所有Modbus设备驱动必须继承`ModbusDeviceBase`抽象基类。

```python
from backend.core.hardware import ModbusDeviceBase
from backend.core.communication import SerialManager, SerialCommand, CommandType

class DM2CMotorDevice(ModbusDeviceBase[MotorState]):
    """
    DM2C步进电机驱动器设备驱动。
    
    继承ModbusDeviceBase，实现步进电机的运动控制、
    PR路径配置、限位管理等功能。
    
    Attributes:
        slave_id: Modbus从站地址
        port_name: 串口名称
        
    安全约束:
        - 所有运动指令必须先执行软件限位预校验
        - 急停指令必须使用P0优先级
        - 通信失败必须触发安全状态锁止
    """
    
    def __init__(self, device_id: str, config: DeviceConfig, slave_id: int = 1):
        super().__init__(device_id, config, slave_id)
        self._serial_manager = SerialManager.get_instance()
        self._port_name = config.connection_params.get("port_name", "motor_port")
        
    async def read_holding_registers(
        self, address: int, count: int = 1, priority: int = 5
    ) -> list[int] | None:
        """
        读取保持寄存器。
        
        Args:
            address: 起始地址
            count: 读取数量
            priority: 指令优先级（0=最高，9=最低）
            
        Returns:
            寄存器值列表，失败返回None
        """
        command = SerialCommand(
            command_id=f"read_{self.device_id}_{address:04X}_{time.time()}",
            command_type=CommandType.READ_HOLDING,
            slave_id=self.slave_id,
            address=address,
            value=count,
            priority=self._map_priority(priority),
            device_id=self.device_id,
        )
        
        result = await self._serial_manager.execute_command(
            self._port_name, command
        )
        
        return result.data if result.success else None
```

#### 2.4.2 急停指令执行规范

**安全约束**：急停指令必须使用P0优先级，跳过通信队列，立即执行。

```python
from backend.core.communication import create_emergency_stop_command

async def emergency_stop(self) -> bool:
    """
    执行紧急停止。
    
    急停指令具有最高优先级，失败时自动重试3次。
    
    Returns:
        bool: 执行是否成功
        
    安全约束:
        - 急停指令必须使用P0优先级
        - 超时时间100ms
        - 重试间隔50ms
        - 失败必须记录CRITICAL级别日志
    """
    command = create_emergency_stop_command(
        device_id=self.device_id,
        slave_id=self.slave_id,
        address=DM2C_REG_EMERGENCY_STOP,
    )
    
    result = await self._serial_manager.execute_command(
        self._port_name, command
    )
    
    if not result.success:
        logger.critical(
            f"急停指令执行失败: device_id={self.device_id}, "
            f"error={result.error_message}"
        )
        # 触发安全状态锁止
        self._lock_device_status()
        
    return result.success
```

---

## 3. 寄存器地址常量管理

### 3.1 常量定义规范

**强制要求**：所有寄存器地址必须定义为常量，禁止在代码中硬编码地址值。

**命名规范**：
- 格式：`{设备前缀}_REG_{功能描述}`
- 示例：`DM2C_REG_STATUS_WORD`、`DM2C_REG_TARGET_POSITION`

**文件位置**：[backend/core/utils/modbus_utils.py](file:///d:/cauc-sep/backend/core/utils/modbus_utils.py)

### 3.2 DM2C驱动器寄存器映射

#### 3.2.1 核心控制寄存器

| 寄存器地址 | 常量名 | 读/写 | 说明 | 数据类型 |
|------------|--------|-------|------|----------|
| 0x1801 | `DM2C_REG_CONTROL_WORD` | R/W | 控制命令写入 | UINT16 |
| 0x1003 | `DM2C_REG_STATUS_WORD` | R | 设备状态读取 | UINT16 |
| 0x6002 | `DM2C_REG_TRIGGER` | R/W | 运动触发与状态 | UINT16 |
| 0x2203 | `DM2C_REG_ALARM_CODE` | R | 当前报警代码 | UINT16 |

#### 3.2.2 位置相关寄存器（32位，高低位分离）

| 寄存器地址 | 常量名 | 读/写 | 说明 | 数据类型 |
|------------|--------|-------|------|----------|
| 0x602A | `DM2C_REG_TARGET_POSITION_HIGH` | R/W | 目标位置高16位 | UINT16 |
| 0x602B | `DM2C_REG_TARGET_POSITION_LOW` | R/W | 目标位置低16位 | UINT16 |
| 0x602C | `DM2C_REG_ACTUAL_POSITION_HIGH` | R | 实际位置高16位 | UINT16 |
| 0x602D | `DM2C_REG_ACTUAL_POSITION_LOW` | R | 实际位置低16位 | UINT16 |

#### 3.2.3 JOG运动参数寄存器

| 寄存器地址 | 常量名 | 读/写 | 说明 | 数据类型 |
|------------|--------|-------|------|----------|
| 0x01E1 | `DM2C_REG_JOG_SPEED` | R/W | JOG速度（步/秒） | UINT16 |
| 0x01E7 | `DM2C_REG_JOG_ACCELERATION` | R/W | JOG加速时间 | UINT16 |
| 0x01E8 | `DM2C_REG_JOG_DECELERATION` | R/W | JOG减速时间 | UINT16 |

#### 3.2.4 软件限位寄存器（32位）

| 寄存器地址 | 常量名 | 读/写 | 说明 | 数据类型 |
|------------|--------|-------|------|----------|
| 0x6006 | `DM2C_REG_POSITIVE_LIMIT_HIGH` | R/W | 正限位高16位 | UINT16 |
| 0x6007 | `DM2C_REG_POSITIVE_LIMIT_LOW` | R/W | 正限位低16位 | UINT16 |
| 0x6008 | `DM2C_REG_NEGATIVE_LIMIT_HIGH` | R/W | 负限位高16位 | UINT16 |
| 0x6009 | `DM2C_REG_NEGATIVE_LIMIT_LOW` | R/W | 负限位低16位 | UINT16 |

#### 3.2.5 PR路径配置寄存器

每个PR路径占用8个连续寄存器，基地址为`0x6200`。

| 偏移 | 常量名 | 说明 | 数据类型 |
|------|--------|------|----------|
| +0 | `DM2C_REG_PR_MODE` | 运动模式 | UINT16 |
| +1 | `DM2C_REG_PR_TARGET_HIGH` | 目标位置高位 | UINT16 |
| +2 | `DM2C_REG_PR_TARGET_LOW` | 目标位置低位 | UINT16 |
| +3 | `DM2C_REG_PR_VELOCITY` | 运行速度 | UINT16 |
| +4 | `DM2C_REG_PR_ACCELERATION` | 加速时间 | UINT16 |
| +5 | `DM2C_REG_PR_DECELERATION` | 减速时间 | UINT16 |
| +6 | `DM2C_REG_PR_DWELL_TIME` | 停顿时间 | UINT16 |
| +7 | - | 保留 | - |

**路径地址计算公式**：

```python
def get_pr_path_base_address(path_number: int) -> int:
    """
    计算PR路径基地址。
    
    Args:
        path_number: 路径号（0-15）
        
    Returns:
        int: 基地址
        
    Raises:
        ValueError: 路径号超出范围
    """
    if not 0 <= path_number <= 15:
        raise ValueError(f"路径号必须在0-15范围内，当前值: {path_number}")
    return 0x6200 + path_number * 8
```

### 3.3 寄存器地址常量定义

```python
# backend/core/utils/modbus_utils.py

# ==================== DM2C驱动器寄存器地址常量 ====================

# 核心控制寄存器
DM2C_REG_CONTROL_WORD = 0x1801      # 控制字
DM2C_REG_STATUS_WORD = 0x1003       # 状态字
DM2C_REG_TRIGGER = 0x6002           # 触发寄存器
DM2C_REG_ALARM_CODE = 0x2203        # 报警代码

# 位置相关寄存器
DM2C_REG_TARGET_POSITION_HIGH = 0x602A  # 目标位置高位
DM2C_REG_TARGET_POSITION_LOW = 0x602B   # 目标位置低位
DM2C_REG_ACTUAL_POSITION_HIGH = 0x602C  # 实际位置高位
DM2C_REG_ACTUAL_POSITION_LOW = 0x602D   # 实际位置低位

# JOG运动参数寄存器
DM2C_REG_JOG_SPEED = 0x01E1         # JOG速度
DM2C_REG_JOG_ACCELERATION = 0x01E7  # JOG加速时间
DM2C_REG_JOG_DECELERATION = 0x01E8  # JOG减速时间

# 软件限位寄存器
DM2C_REG_POSITIVE_LIMIT_HIGH = 0x6006  # 正限位高位
DM2C_REG_POSITIVE_LIMIT_LOW = 0x6007   # 正限位低位
DM2C_REG_NEGATIVE_LIMIT_HIGH = 0x6008  # 负限位高位
DM2C_REG_NEGATIVE_LIMIT_LOW = 0x6009   # 负限位低位

# 急停寄存器
DM2C_REG_EMERGENCY_STOP = 0x040     # 急停触发寄存器

# PR路径基地址
DM2C_REG_PR_BASE = 0x6200           # PR路径基地址

# ==================== 通用Modbus参数常量 ====================

MODBUS_DEFAULT_SLAVE_ID = 1         # 默认从站地址
MODBUS_DEFAULT_BAUDRATE = 38400     # 默认波特率
MODBUS_DEFAULT_TIMEOUT = 1.0        # 默认超时时间（秒）
MODBUS_MAX_RETRY_COUNT = 3          # 最大重试次数
MODBUS_RETRY_INTERVAL = 0.1         # 重试间隔基数（秒）

# 急停指令专用参数
MODBUS_EMERGENCY_STOP_TIMEOUT = 0.1         # 急停超时时间（秒）
MODBUS_EMERGENCY_STOP_RETRY_COUNT = 3       # 急停重试次数
MODBUS_EMERGENCY_STOP_RETRY_INTERVAL = 0.05 # 急停重试间隔（秒）
```

---

## 4. 数据类型转换规范

### 4.1 32位整数高低位转换

**背景**：Modbus寄存器为16位，32位数据需要拆分为高低两个16位寄存器存储。

**转换规则**：

```
32位有符号整数: -2,147,483,648 ~ 2,147,483,647
32位无符号整数: 0 ~ 4,294,967,295

存储格式: 高16位寄存器 + 低16位寄存器
组合公式: value = (high << 16) | low
```

**有符号32位整数转换**：

```python
def signed_32bit_to_registers(value: int) -> tuple[int, int]:
    """
    将有符号32位整数转换为两个16位寄存器值。
    
    Args:
        value: 有符号32位整数（-2147483648 ~ 2147483647）
        
    Returns:
        Tuple[int, int]: (高16位, 低16位)
        
    Example:
        >>> high, low = signed_32bit_to_registers(-10000)
        >>> print(f"High=0x{high:04X}, Low=0x{low:04X}")
        High=0xFFFF, Low=0xD8F0
    """
    # 处理负数（补码表示）
    if value < 0:
        value = value & 0xFFFFFFFF  # 转换为无符号32位
    
    high_word = (value >> 16) & 0xFFFF
    low_word = value & 0xFFFF
    
    return high_word, low_word


def registers_to_signed_32bit(high_word: int, low_word: int) -> int:
    """
    将两个16位寄存器值转换为有符号32位整数。
    
    Args:
        high_word: 高16位寄存器值
        low_word: 低16位寄存器值
        
    Returns:
        int: 有符号32位整数
        
    Example:
        >>> value = registers_to_signed_32bit(0xFFFF, 0xD8F0)
        >>> print(value)
        -10000
    """
    # 组合为32位无符号整数
    unsigned_value = (high_word << 16) | low_word
    
    # 转换为有符号整数
    if unsigned_value & 0x80000000:
        # 最高位为1，表示负数
        return unsigned_value - 0x100000000
    else:
        return unsigned_value
```

**无符号32位整数转换**：

```python
def unsigned_32bit_to_registers(value: int) -> tuple[int, int]:
    """
    将无符号32位整数转换为两个16位寄存器值。
    
    Args:
        value: 无符号32位整数（0 ~ 4294967295）
        
    Returns:
        Tuple[int, int]: (高16位, 低16位)
    """
    high_word = (value >> 16) & 0xFFFF
    low_word = value & 0xFFFF
    
    return high_word, low_word


def registers_to_unsigned_32bit(high_word: int, low_word: int) -> int:
    """
    将两个16位寄存器值转换为无符号32位整数。
    
    Args:
        high_word: 高16位寄存器值
        low_word: 低16位寄存器值
        
    Returns:
        int: 无符号32位整数
    """
    return (high_word << 16) | low_word
```

### 4.2 物理量与脉冲转换

**背景**：驱动器使用脉冲作为位置单位，需要与物理单位（毫米）进行转换。

**转换公式**：

```
位置（脉冲）= 位置（毫米）× 每毫米脉冲数
速度（脉冲/秒）= 速度（毫米/秒）× 每毫米脉冲数
```

**常用脉冲当量**：

| 丝杠导程 | 细分倍数 | 每毫米脉冲数 |
|----------|----------|--------------|
| 5mm | 1 | 200 |
| 5mm | 2 | 400 |
| 5mm | 4 | 800 |
| 5mm | 8 | 1600 |
| 10mm | 1 | 100 |
| 10mm | 2 | 200 |
| 10mm | 4 | 400 |
| 10mm | 8 | 800 |

```python
def position_to_registers(
    position_mm: float, 
    pulses_per_mm: float = 1600.0
) -> tuple[int, int]:
    """
    将位置（毫米）转换为脉冲数，再转换为两个16位寄存器值。
    
    Args:
        position_mm: 位置（毫米）
        pulses_per_mm: 每毫米脉冲数，默认1600
        
    Returns:
        Tuple[int, int]: (高16位, 低16位)
        
    Example:
        >>> high, low = position_to_registers(10.5, 1600)
        >>> print(f"位置10.5mm = {10.5 * 1600}脉冲")
    """
    position_pulses = int(position_mm * pulses_per_mm)
    return signed_32bit_to_registers(position_pulses)


def registers_to_position(
    high_word: int, 
    low_word: int, 
    pulses_per_mm: float = 1600.0
) -> float:
    """
    将两个16位寄存器值转换为位置（毫米）。
    
    Args:
        high_word: 高16位寄存器值
        low_word: 低16位寄存器值
        pulses_per_mm: 每毫米脉冲数，默认1600
        
    Returns:
        float: 位置（毫米）
    """
    position_pulses = registers_to_signed_32bit(high_word, low_word)
    return position_pulses / pulses_per_mm
```

### 4.3 数据转换工具类

**实现位置**：[backend/core/utils/modbus_utils.py](file:///d:/cauc-sep/backend/core/utils/modbus_utils.py)

```python
class ModbusDataConverter:
    """
    Modbus数据转换工具类。
    
    提供Modbus寄存器数据类型的转换功能，包括：
    - 有符号/无符号32位整数高低位转换
    - 16位整数与物理量转换
    - 位置、速度等物理量转换
    
    Example:
        >>> converter = ModbusDataConverter()
        >>> # 将32位有符号整数转换为两个16位寄存器
        >>> high, low = converter.signed_32bit_to_registers(-10000)
        >>> # 将两个16位寄存器转换为32位有符号整数
        >>> value = converter.registers_to_signed_32bit(high, low)
    """
    
    @staticmethod
    def signed_32bit_to_registers(value: int) -> tuple[int, int]:
        """将有符号32位整数转换为两个16位寄存器值。"""
        if value < 0:
            value = value & 0xFFFFFFFF
        high_word = (value >> 16) & 0xFFFF
        low_word = value & 0xFFFF
        return high_word, low_word
    
    @staticmethod
    def registers_to_signed_32bit(high_word: int, low_word: int) -> int:
        """将两个16位寄存器值转换为有符号32位整数。"""
        unsigned_value = (high_word << 16) | low_word
        if unsigned_value & 0x80000000:
            return unsigned_value - 0x100000000
        return unsigned_value
    
    @staticmethod
    def position_to_registers(
        position_mm: float, 
        pulses_per_mm: float = 1600.0
    ) -> tuple[int, int]:
        """将位置（毫米）转换为脉冲数寄存器值。"""
        position_pulses = int(position_mm * pulses_per_mm)
        return ModbusDataConverter.signed_32bit_to_registers(position_pulses)
    
    @staticmethod
    def registers_to_position(
        high_word: int, 
        low_word: int, 
        pulses_per_mm: float = 1600.0
    ) -> float:
        """将寄存器值转换为位置（毫米）。"""
        position_pulses = ModbusDataConverter.registers_to_signed_32bit(
            high_word, low_word
        )
        return position_pulses / pulses_per_mm
```

---

## 5. 异常处理规范

### 5.1 异常分类与处理策略

**异常分类**：

| 异常类型 | 错误码 | 处理策略 | 重试次数 |
|----------|--------|----------|----------|
| 通信超时 | TIMEOUT | 指数退避重试 | 3次 |
| CRC校验错误 | CRC_ERROR | 立即重试 | 3次 |
| 设备无响应 | NO_RESPONSE | 指数退避重试 | 3次 |
| 设备故障 | DEVICE_FAULT | 记录日志，停止操作 | 0次 |
| 非法参数 | ILLEGAL_PARAM | 记录日志，拒绝执行 | 0次 |
| 急停失败 | EMERGENCY_FAIL | 立即重试，CRITICAL日志 | 3次 |

**异常处理流程**：

```
┌─────────────┐
│  执行指令   │
└──────┬──────┘
       │
       ▼
┌─────────────┐     成功     ┌─────────────┐
│  检查结果   │ ───────────▶ │   返回结果   │
└──────┬──────┘              └─────────────┘
       │ 失败
       ▼
┌─────────────┐     否      ┌─────────────┐
│ 是否可重试  │ ──────────▶ │ 记录错误日志 │
└──────┬──────┘             │ 返回失败结果 │
       │ 是                  └─────────────┘
       ▼
┌─────────────┐
│ 指数退避等待 │
└──────┬──────┘
       │
       ▼
┌─────────────┐     未超限   ┌─────────────┐
│ 重试次数检查 │ ◀────────── │   重试执行   │
└──────┬──────┘              └─────────────┘
       │ 已达上限
       ▼
┌─────────────┐
│ 触发兜底逻辑 │
└─────────────┘
```

### 5.2 超时重试机制

**指数退避算法**：

```python
async def execute_with_retry(
    command: SerialCommand,
    max_retries: int = 3,
    retry_interval_base: float = 0.1,
) -> CommandResult:
    """
    执行带重试的Modbus操作。
    
    Args:
        command: 指令对象
        max_retries: 最大重试次数
        retry_interval_base: 重试间隔基数（秒）
        
    Returns:
        CommandResult: 执行结果
        
    重试策略:
        - 第1次重试: 等待 0.1s
        - 第2次重试: 等待 0.2s
        - 第3次重试: 等待 0.4s
        - 间隔公式: interval = base * 2^attempt
    """
    last_error: str | None = None
    
    for attempt in range(max_retries + 1):
        result = await execute_modbus_command(command)
        
        if result.success:
            result.retry_count = attempt
            return result
        
        last_error = result.error_message
        
        # 重试间隔（指数退避）
        if attempt < max_retries:
            backoff = retry_interval_base * (2 ** attempt)
            logger.warning(
                f"指令执行失败，准备重试: "
                f"attempt={attempt + 1}/{max_retries}, "
                f"backoff={backoff:.3f}s, error={last_error}"
            )
            await asyncio.sleep(backoff)
    
    # 所有重试失败
    return CommandResult(
        success=False,
        error_message=last_error or "指令执行失败",
        retry_count=max_retries,
    )
```

**急停指令特殊处理**：

```python
async def execute_emergency_command(command: SerialCommand) -> CommandResult:
    """
    执行急停指令（带重发机制）。
    
    急停指令具有最高优先级，失败时立即重试，不使用指数退避。
    
    Args:
        command: 急停指令
        
    Returns:
        CommandResult: 执行结果
        
    安全约束:
        - 超时时间: 100ms
        - 重试次数: 3次
        - 重试间隔: 50ms（固定）
        - 失败记录CRITICAL级别日志
    """
    for attempt in range(EMERGENCY_STOP_RETRY_COUNT):
        result = await execute_modbus_command(command)
        
        if result.success:
            logger.info(
                f"急停指令执行成功: attempt={attempt + 1}/"
                f"{EMERGENCY_STOP_RETRY_COUNT}"
            )
            return result
        
        logger.error(
            f"急停指令执行失败，准备重试: "
            f"attempt={attempt + 1}/{EMERGENCY_STOP_RETRY_COUNT}"
        )
        
        if attempt < EMERGENCY_STOP_RETRY_COUNT - 1:
            await asyncio.sleep(EMERGENCY_STOP_RETRY_INTERVAL)
    
    # 所有重试失败
    logger.critical(
        f"急停指令执行失败（已重试{EMERGENCY_STOP_RETRY_COUNT}次）"
    )
    return CommandResult(success=False, retry_count=EMERGENCY_STOP_RETRY_COUNT)
```

### 5.3 错误帧过滤

**CRC校验错误检测**：

```python
def is_crc_error(result: Any) -> bool:
    """
    判断是否为CRC校验错误。
    
    Args:
        result: Modbus响应结果
        
    Returns:
        bool: 是否为CRC错误
    """
    if result is None:
        return False
    error_str = str(result).upper()
    return "CRC" in error_str or "CHECKSUM" in error_str


def is_timeout_error(result: Any) -> bool:
    """
    判断是否为超时错误。
    
    Args:
        result: Modbus响应结果
        
    Returns:
        bool: 是否为超时错误
    """
    if result is None:
        return True
    error_str = str(result).upper()
    return "TIMEOUT" in error_str or "NO RESPONSE" in error_str
```

**错误帧过滤策略**：

```python
async def execute_with_error_filtering(
    command: SerialCommand,
) -> CommandResult:
    """
    执行指令并过滤错误帧。
    
    Args:
        command: 指令对象
        
    Returns:
        CommandResult: 执行结果
        
    错误帧过滤策略:
        - CRC错误: 立即重试，不等待
        - 超时错误: 指数退避重试
        - 设备故障: 不重试，直接返回
    """
    for attempt in range(command.retry_count + 1):
        result = await execute_modbus_command(command)
        
        if result.success:
            return result
        
        # CRC错误立即重试
        if is_crc_error(result):
            logger.warning(f"CRC校验错误，立即重试: attempt={attempt + 1}")
            continue
        
        # 超时错误指数退避
        if is_timeout_error(result):
            backoff = command.retry_interval_base * (2 ** attempt)
            logger.warning(f"通信超时，等待重试: backoff={backoff:.3f}s")
            await asyncio.sleep(backoff)
            continue
        
        # 其他错误直接返回
        return result
    
    return CommandResult(success=False, error_message="重试次数耗尽")
```

### 5.4 安全兜底逻辑

**设备状态锁止**：

```python
async def _lock_device_status(self) -> None:
    """
    锁止设备状态。
    
    当通信失败或急停失败时，将设备状态锁定为安全状态，
    拒绝执行任何运动指令，直到手动复位。
    
    安全约束:
        - 设置设备状态为LOCKED
        - 记录CRITICAL级别日志
        - 触发前端告警通知
    """
    self._status = DeviceStatus.LOCKED
    self._locked_reason = "通信失败或急停失败，设备已锁定"
    
    logger.critical(
        f"设备状态已锁定: device_id={self.device_id}, "
        f"reason={self._locked_reason}"
    )
    
    # 触发前端告警
    await self._notify_frontend_alarm(
        level="CRITICAL",
        message=f"设备 {self.device_id} 已锁定，请检查通信连接"
    )
```

**异常兜底处理**：

```python
async def safe_execute(
    self,
    command: SerialCommand,
    fallback_action: Callable | None = None,
) -> CommandResult:
    """
    安全执行指令，带兜底逻辑。
    
    Args:
        command: 指令对象
        fallback_action: 兜底动作（可选）
        
    Returns:
        CommandResult: 执行结果
        
    安全约束:
        - 执行失败触发兜底逻辑
        - 急停失败触发设备锁定
        - 所有异常记录完整日志
    """
    try:
        result = await self.execute_with_retry(command)
        
        if not result.success:
            # 执行兜底逻辑
            if fallback_action:
                logger.warning(f"执行兜底逻辑: device_id={self.device_id}")
                await fallback_action()
            
            # 急停失败触发设备锁定
            if command.is_emergency:
                await self._lock_device_status()
        
        return result
        
    except Exception as e:
        logger.error(
            f"指令执行异常: device_id={self.device_id}, "
            f"command_id={command.command_id}, error={e}",
            exc_info=True
        )
        
        # 触发兜底逻辑
        if fallback_action:
            await fallback_action()
        
        return CommandResult(
            success=False,
            error_message=f"执行异常: {e}",
        )
```

---

## 6. 通信参数配置

### 6.1 默认通信参数

| 参数 | RS485模式 | RS232模式 |
|------|-----------|-----------|
| 波特率 | 38400 bps（可配置） | 9600 bps（固定） |
| 数据位 | 8位 | 8位 |
| 校验位 | 无校验（可配置） | 无校验 |
| 停止位 | 1位（可配置） | 1位 |
| 从站地址 | 1-127（可配置） | 1（固定） |

### 6.2 波特率配置映射

| Pr5.22值 | 波特率 |
|----------|--------|
| 0 | 2400 bps |
| 1 | 4800 bps |
| 2 | 9600 bps |
| 3 | 19200 bps |
| 4 | 38400 bps |
| 5 | 57600 bps |
| 6 | 115200 bps |

### 6.3 数据格式配置映射（Pr5.24）

| 值 | 数据位 | 校验位 | 停止位 |
|----|--------|--------|--------|
| 0 | 8位 | 偶校验(E) | 2位 |
| 1 | 8位 | 奇校验(O) | 2位 |
| 2 | 8位 | 偶校验(E) | 1位 |
| 3 | 8位 | 奇校验(O) | 1位 |
| 4 | 8位 | 无校验(N) | 1位 |
| 5 | 8位 | 无校验(N) | 2位 |

---

## 7. 数据帧格式

### 7.1 帧结构

```
+--------+----------+----------+----------+
| 从站地址 | 功能码   | 数据域   | CRC校验  |
| 1字节   | 1字节    | N字节    | 2字节    |
+--------+----------+----------+----------+
```

### 7.2 CRC-16校验

采用Modbus标准CRC-16算法，多项式为0xA001，初始值为0xFFFF。

```python
def calculate_crc16(data: bytes) -> int:
    """
    计算Modbus CRC-16校验值。
    
    Args:
        data: 待校验数据
        
    Returns:
        int: CRC-16校验值（低字节在前）
        
    算法参数:
        - 多项式: 0xA001
        - 初始值: 0xFFFF
        - 输入反转: True
        - 输出反转: True
    """
    crc = 0xFFFF
    for byte in data:
        crc ^= byte
        for _ in range(8):
            if crc & 0x0001:
                crc = (crc >> 1) ^ 0xA001
            else:
                crc >>= 1
    return crc
```

---

## 8. 功能码说明

### 8.1 支持的功能码

| 功能码 | 名称 | 说明 |
|--------|------|------|
| 0x03 | 读保持寄存器 | 读取状态、位置等参数 |
| 0x06 | 写单个寄存器 | 控制命令、参数设置 |
| 0x10 | 写多个寄存器 | 批量配置PR路径参数 |

### 8.2 功能码 0x03 - 读保持寄存器

**请求帧格式**：

```
+--------+--------+----------+----------+
| 从站地址 | 0x03   | 起始地址 | 寄存器数 |
| 1字节   | 1字节  | 2字节    | 2字节    |
+--------+--------+----------+----------+
```

**响应帧格式**：

```
+--------+--------+----------+----------+
| 从站地址 | 0x03   | 字节数   | 数据     |
| 1字节   | 1字节  | 1字节    | N字节    |
+--------+--------+----------+----------+
```

**示例** - 读取状态字（地址0x1003）：

```
请求: 01 03 10 03 00 01 [CRC]
响应: 01 03 02 00 04 [CRC]  // 状态字 = 0x0004（运行中）
```

### 8.3 功能码 0x06 - 写单个寄存器

**请求帧格式**：

```
+--------+--------+----------+----------+
| 从站地址 | 0x06   | 寄存器地址| 数据值   |
| 1字节   | 1字节  | 2字节    | 2字节    |
+--------+--------+----------+----------+
```

**响应帧格式**：

```
+--------+--------+----------+----------+
| 从站地址 | 0x06   | 寄存器地址| 数据值   |
| 1字节   | 1字节  | 2字节    | 2字节    |
+--------+--------+----------+----------+
```

**示例** - 写入控制字（地址0x1801）启动正向JOG：

```
请求: 01 06 18 01 40 01 [CRC]
响应: 01 06 18 01 40 01 [CRC]  // 原样返回
```

### 8.4 功能码 0x10 - 写多个寄存器

**请求帧格式**：

```
+--------+--------+----------+----------+----------+----------+
| 从站地址 | 0x10   | 起始地址 | 寄存器数 | 字节数   | 数据     |
| 1字节   | 1字节  | 2字节    | 2字节    | 1字节    | N字节    |
+--------+--------+----------+----------+----------+----------+
```

**响应帧格式**：

```
+--------+--------+----------+----------+
| 从站地址 | 0x10   | 起始地址 | 寄存器数 |
| 1字节   | 1字节  | 2字节    | 2字节    |
+--------+--------+----------+----------+
```

---

## 9. 控制字与状态字定义

### 9.1 控制字命令（地址0x1801）

| 命令值 | 常量名 | 说明 |
|--------|--------|------|
| 0x4001 | `DM2C_CMD_JOG_POSITIVE` | 正向JOG，需50ms间隔连续发送 |
| 0x4002 | `DM2C_CMD_JOG_NEGATIVE` | 负向JOG，需50ms间隔连续发送 |
| 0x4000 | `DM2C_CMD_JOG_STOP` | JOG停止 |
| 0x0001 | `DM2C_CMD_CLEAR_ALARM` | 清除报警 |
| 0x1111 | `DM2C_CMD_RESET_ALARM` | 复位当前报警 |
| 0x1122 | `DM2C_CMD_RESET_HISTORY_ALARM` | 复位历史报警 |
| 0x2211 | `DM2C_CMD_SAVE_PARAMS` | 保存参数到EEPROM |
| 0x2222 | `DM2C_CMD_INIT_PARAMS` | 参数初始化（不含电机参数） |
| 0x2233 | `DM2C_CMD_FACTORY_RESET` | 恢复所有参数为出厂值 |
| 0x2244 | `DM2C_CMD_SAVE_MAPPING` | 保存映射参数到EEPROM |

### 9.2 状态字定义（地址0x1003）

| 位 | 名称 | 说明 |
|----|------|------|
| Bit0 | FAULT | 故障位（1=故障） |
| Bit1 | ENABLE | 使能状态（1=使能） |
| Bit2 | RUNNING | 运行状态（1=运行中） |
| Bit3 | INVALID | 无效位（1=无效状态） |
| Bit4 | CMD_COMPLETE | 命令完成（1=完成） |
| Bit5 | PATH_COMPLETE | 路径完成（1=完成） |
| Bit6 | HOME_COMPLETE | 回零完成（1=完成） |

**状态字解析示例**：

```python
def parse_status_word(status: int) -> dict[str, bool]:
    """
    解析状态字。
    
    Args:
        status: 状态字值
        
    Returns:
        dict: 解析后的状态信息
    """
    return {
        "fault": bool(status & 0x01),
        "enabled": bool(status & 0x02),
        "running": bool(status & 0x04),
        "invalid": bool(status & 0x08),
        "cmd_complete": bool(status & 0x10),
        "path_complete": bool(status & 0x20),
        "home_complete": bool(status & 0x40),
    }
```

### 9.3 触发寄存器定义（地址0x6002）

| 命令值 | 常量名 | 说明 |
|--------|--------|------|
| 0x0100 + N | `DM2C_TRIGGER_PATH_N` | 触发路径0~15执行 |
| 0x0020 | `DM2C_TRIGGER_HOME` | 回零触发 |
| 0x0021 | `DM2C_SET_ZERO_POSITION` | 设当前位置为零 |
| 0x0040 | `DM2C_TRIGGER_EMERGENCY_STOP` | 急停触发 |

---

## 10. 报警代码

### 10.1 报警代码定义

| 代码 | 常量名 | 名称 | 严重程度 |
|------|--------|------|----------|
| 0x01 | `DM2C_ALARM_OVER_CURRENT` | 过流保护 | 严重 |
| 0x02 | `DM2C_ALARM_OVER_VOLTAGE` | 过压保护 | 严重 |
| 0x40 | `DM2C_ALARM_CURRENT_SAMPLE_FAULT` | 电流采样故障 | 严重 |
| 0x80 | `DM2C_ALARM_LOCK_SHAFT` | 锁轴故障 | 严重 |
| 0x100 | `DM2C_ALARM_AUTO_TUNING_FAULT` | 参数自整定故障 | 警告 |
| 0x200 | `DM2C_ALARM_EEPROM_FAULT` | EEPROM故障 | 警告 |
| 0x210 | `DM2C_ALARM_IO_CONFIG_DUPLICATE` | IO配置重复 | 警告 |

### 10.2 报警处理流程

```python
async def handle_alarm(driver: ModbusDeviceBase) -> dict:
    """
    处理驱动器报警。
    
    Args:
        driver: DM2C驱动器实例
        
    Returns:
        dict: 报警信息
        
    处理流程:
        1. 读取报警代码
        2. 获取报警详情
        3. 记录日志
        4. 触发前端告警
    """
    # 读取报警代码
    alarm_code = await driver.read_holding_registers(DM2C_REG_ALARM_CODE, 1)
    
    if alarm_code is None or alarm_code[0] == 0:
        return {"code": 0, "name": "无报警", "severity": "NONE"}
    
    code = alarm_code[0]
    alarm_info = get_alarm_info(code)
    
    # 记录日志
    logger.error(
        f"检测到报警: code=0x{code:04X}, "
        f"name={alarm_info['name']}, severity={alarm_info['severity']}"
    )
    
    # 触发前端告警
    await notify_frontend_alarm(
        level=alarm_info['severity'],
        message=f"驱动器报警: {alarm_info['name']}"
    )
    
    return alarm_info
```

---

## 11. 完整代码示例

### 11.1 设备驱动完整示例

```python
"""
文件名: dm2c_motor_device.py
路径: backend/drivers/dm2c_motor_device.py
功能: DM2C步进电机驱动器完整实现示例
作者: Backend Engineer Agent
创建日期: 2026-03-28
依赖: Python 3.11+, PyModbus 3.5+

安全约束:
- 所有运动指令必须先执行软件限位预校验
- 急停指令必须使用P0优先级
- 通信失败必须触发安全状态锁止
"""

from __future__ import annotations

import asyncio
import logging
import time
from dataclasses import dataclass
from enum import IntEnum
from typing import Any

from backend.core.communication import (
    CommandPriority,
    CommandType,
    SerialCommand,
    SerialManager,
    SerialPortConfig,
    create_emergency_stop_command,
    create_read_command,
    create_write_command,
)
from backend.core.hardware import ModbusDeviceBase
from backend.core.utils.modbus_utils import (
    DM2C_REG_ACTUAL_POSITION_HIGH,
    DM2C_REG_ACTUAL_POSITION_LOW,
    DM2C_REG_ALARM_CODE,
    DM2C_REG_CONTROL_WORD,
    DM2C_REG_EMERGENCY_STOP,
    DM2C_REG_JOG_ACCELERATION,
    DM2C_REG_JOG_DECELERATION,
    DM2C_REG_JOG_SPEED,
    DM2C_REG_NEGATIVE_LIMIT_HIGH,
    DM2C_REG_NEGATIVE_LIMIT_LOW,
    DM2C_REG_POSITIVE_LIMIT_HIGH,
    DM2C_REG_POSITIVE_LIMIT_LOW,
    DM2C_REG_STATUS_WORD,
    DM2C_REG_TARGET_POSITION_HIGH,
    DM2C_REG_TARGET_POSITION_LOW,
    DM2C_REG_TRIGGER,
    ModbusDataConverter,
)

logger = logging.getLogger(__name__)


# ==================== 控制命令常量 ====================

class DM2CControlCommand(IntEnum):
    """DM2C控制命令常量"""
    JOG_POSITIVE = 0x4001      # 正向JOG
    JOG_NEGATIVE = 0x4002      # 负向JOG
    JOG_STOP = 0x4000          # JOG停止
    CLEAR_ALARM = 0x0001       # 清除报警
    RESET_ALARM = 0x1111       # 复位报警
    SAVE_PARAMS = 0x2211       # 保存参数


class DM2CTriggerCommand(IntEnum):
    """DM2C触发命令常量"""
    HOME = 0x0020              # 回零触发
    SET_ZERO = 0x0021          # 设当前位置为零
    EMERGENCY_STOP = 0x0040    # 急停触发


@dataclass
class MotorState:
    """电机状态数据类"""
    is_connected: bool = False
    is_enabled: bool = False
    is_running: bool = False
    is_alarm: bool = False
    alarm_code: int = 0
    current_position: int = 0
    target_position: int = 0
    status_word: int = 0


class DM2CMotorDevice(ModbusDeviceBase[MotorState]):
    """
    DM2C步进电机驱动器设备驱动。
    
    提供步进电机的运动控制、PR路径配置、限位管理等功能。
    
    Attributes:
        slave_id: Modbus从站地址
        port_name: 串口名称
        positive_limit: 正向软件限位（脉冲）
        negative_limit: 负向软件限位（脉冲）
        
    安全约束:
        - 所有运动指令必须先执行软件限位预校验
        - 急停指令必须使用P0优先级
        - 通信失败必须触发安全状态锁止
    """
    
    def __init__(
        self,
        device_id: str,
        config: dict[str, Any],
        slave_id: int = 1,
    ) -> None:
        """
        初始化DM2C电机驱动。
        
        Args:
            device_id: 设备唯一标识
            config: 设备配置字典
            slave_id: Modbus从站地址，默认1
            
        Raises:
            ValueError: 参数校验失败时抛出
        """
        # 调用父类初始化
        super().__init__(device_id, config, slave_id)
        
        # 获取串口管理器单例
        self._serial_manager = SerialManager.get_instance()
        self._port_name = config.get("port_name", "motor_port")
        
        # 软件限位配置
        self._positive_limit = config.get("positive_limit", 50000)
        self._negative_limit = config.get("negative_limit", -50000)
        
        # JOG参数
        self._jog_speed = config.get("jog_speed", 500)
        self._jog_acceleration = config.get("jog_acceleration", 100)
        self._jog_deceleration = config.get("jog_deceleration", 100)
        
        # 初始化状态
        self._state = MotorState()
        self._is_locked = False
        
        logger.info(
            f"DM2CMotorDevice初始化: device_id={device_id}, "
            f"slave_id={slave_id}, port={self._port_name}"
        )
    
    # ==================== 设备生命周期方法 ====================
    
    async def connect(self) -> bool:
        """
        连接设备。
        
        Returns:
            bool: 连接是否成功
            
        连接流程:
            1. 检查串口是否已注册
            2. 读取设备状态
            3. 读取软件限位配置
        """
        logger.info(f"开始连接设备: device_id={self.device_id}")
        
        try:
            # 读取状态字验证连接
            status = await self.read_status_word()
            if status is None:
                logger.error("读取状态字失败，连接失败")
                return False
            
            # 解析状态
            self._parse_status(status)
            self._state.is_connected = True
            
            # 读取当前位置
            position = await self.read_current_position()
            if position is not None:
                self._state.current_position = position
            
            logger.info(
                f"设备连接成功: device_id={self.device_id}, "
                f"status=0x{status:04X}"
            )
            return True
            
        except Exception as e:
            logger.error(f"设备连接异常: {e}", exc_info=True)
            return False
    
    async def disconnect(self) -> bool:
        """
        断开设备连接。
        
        Returns:
            bool: 断开是否成功
        """
        self._state.is_connected = False
        logger.info(f"设备已断开: device_id={self.device_id}")
        return True
    
    async def emergency_stop(self) -> bool:
        """
        执行紧急停止。
        
        急停指令具有最高优先级，失败时自动重试3次。
        
        Returns:
            bool: 执行是否成功
            
        安全约束:
            - 急停指令必须使用P0优先级
            - 超时时间100ms
            - 重试间隔50ms
            - 失败必须记录CRITICAL级别日志
        """
        logger.warning(f"执行急停: device_id={self.device_id}")
        
        # 创建急停指令
        command = create_emergency_stop_command(
            device_id=self.device_id,
            slave_id=self.slave_id,
            address=DM2C_REG_EMERGENCY_STOP,
        )
        
        # 执行指令
        result = await self._serial_manager.execute_command(
            self._port_name, command
        )
        
        if not result.success:
            logger.critical(
                f"急停指令执行失败: device_id={self.device_id}, "
                f"error={result.error_message}"
            )
            # 触发安全状态锁止
            self._is_locked = True
            
        return result.success
    
    async def get_status(self) -> MotorState:
        """
        获取设备状态。
        
        Returns:
            MotorState: 设备状态
        """
        return self._state
    
    # ==================== Modbus通信方法 ====================
    
    async def read_holding_registers(
        self, address: int, count: int = 1, priority: int = 5
    ) -> list[int] | None:
        """
        读取保持寄存器。
        
        Args:
            address: 起始地址
            count: 读取数量，默认1
            priority: 指令优先级（0=最高，9=最低），默认5
            
        Returns:
            寄存器值列表，失败返回None
        """
        command = create_read_command(
            device_id=self.device_id,
            slave_id=self.slave_id,
            address=address,
            count=count,
            priority=self._map_priority(priority),
        )
        
        result = await self._serial_manager.execute_command(
            self._port_name, command
        )
        
        return result.data if result.success else None
    
    async def write_single_register(
        self, address: int, value: int, priority: int = 5
    ) -> bool:
        """
        写入单个寄存器。
        
        Args:
            address: 寄存器地址
            value: 写入值（16位无符号整数）
            priority: 指令优先级（0=最高，9=最低），默认5
            
        Returns:
            bool: 写入是否成功
        """
        command = create_write_command(
            device_id=self.device_id,
            slave_id=self.slave_id,
            address=address,
            value=value,
            priority=self._map_priority(priority),
        )
        
        result = await self._serial_manager.execute_command(
            self._port_name, command
        )
        
        return result.success
    
    async def write_multiple_registers(
        self, address: int, values: list[int], priority: int = 5
    ) -> bool:
        """
        写入多个寄存器。
        
        Args:
            address: 起始地址
            values: 写入值列表
            priority: 指令优先级（0=最高，9=最低），默认5
            
        Returns:
            bool: 写入是否成功
        """
        command = create_write_command(
            device_id=self.device_id,
            slave_id=self.slave_id,
            address=address,
            value=values,
            priority=self._map_priority(priority),
        )
        
        result = await self._serial_manager.execute_command(
            self._port_name, command
        )
        
        return result.success
    
    # ==================== 运动控制方法 ====================
    
    async def absolute_move(
        self,
        target_position: int,
        speed: int,
        acceleration: int = 100,
        ignore_limits: bool = False,
    ) -> bool:
        """
        执行绝对定位运动。
        
        Args:
            target_position: 目标位置（脉冲）
            speed: 运动速度（脉冲/秒）
            acceleration: 加速时间，默认100
            ignore_limits: 是否忽略软件限位校验，默认False
            
        Returns:
            bool: 指令执行结果
            
        Raises:
            ValueError: 目标位置超出软件限位范围
            RuntimeError: 设备处于报警或锁定状态
            
        安全约束:
            - 运动指令下发前必须执行目标位置预校验
            - 驱动器处于报警状态时禁止下发运动指令
            - 设备锁定状态下禁止执行运动指令
        """
        # 检查设备锁定状态
        if self._is_locked:
            raise RuntimeError("设备已锁定，禁止执行运动指令")
        
        # 检查报警状态
        if self._state.is_alarm:
            raise RuntimeError("驱动器处于报警状态，请先复位报警")
        
        # 软件限位预校验
        if not ignore_limits:
            if not self._check_position_in_limits(target_position):
                raise ValueError(
                    f"目标位置{target_position}超出软件限位范围 "
                    f"[{self._negative_limit}, {self._positive_limit}]"
                )
        
        logger.info(
            f"执行绝对定位: target={target_position}, speed={speed}"
        )
        
        # 分解32位位置为高低16位
        high, low = ModbusDataConverter.signed_32bit_to_registers(
            target_position
        )
        
        # 写入目标位置
        success = await self.write_multiple_registers(
            DM2C_REG_TARGET_POSITION_HIGH,
            [high, low],
            priority=2,  # P2优先级
        )
        
        if not success:
            logger.error("写入目标位置失败")
            return False
        
        # 触发运动
        success = await self.write_single_register(
            DM2C_REG_TRIGGER,
            0x0100,  # 触发路径0
            priority=2,
        )
        
        if success:
            self._state.target_position = target_position
            logger.info("绝对定位指令下发成功")
        
        return success
    
    async def start_jog(self, direction: str) -> bool:
        """
        启动JOG点动运动。
        
        Args:
            direction: 方向，'+'或'-'
            
        Returns:
            bool: 启动是否成功
            
        安全约束:
            - JOG运动需要50ms间隔连续发送控制字
            - 设备锁定或报警状态下禁止执行
        """
        if self._is_locked or self._state.is_alarm:
            logger.error("设备锁定或报警，禁止JOG运动")
            return False
        
        # 确定JOG命令
        if direction == '+':
            cmd = DM2CControlCommand.JOG_POSITIVE
        elif direction == '-':
            cmd = DM2CControlCommand.JOG_NEGATIVE
        else:
            raise ValueError(f"无效的JOG方向: {direction}")
        
        # 写入JOG命令
        return await self.write_single_register(
            DM2C_REG_CONTROL_WORD,
            cmd,
            priority=2,
        )
    
    async def stop_jog(self) -> bool:
        """
        停止JOG点动运动。
        
        Returns:
            bool: 停止是否成功
        """
        return await self.write_single_register(
            DM2C_REG_CONTROL_WORD,
            DM2CControlCommand.JOG_STOP,
            priority=2,
        )
    
    # ==================== 状态读取方法 ====================
    
    async def read_status_word(self) -> int | None:
        """
        读取状态字。
        
        Returns:
            int: 状态字值，失败返回None
        """
        regs = await self.read_holding_registers(DM2C_REG_STATUS_WORD, 1)
        if regs:
            self._state.status_word = regs[0]
            self._parse_status(regs[0])
        return regs[0] if regs else None
    
    async def read_current_position(self) -> int | None:
        """
        读取当前位置。
        
        Returns:
            int: 当前位置（脉冲），失败返回None
        """
        # 读取高低位寄存器
        regs = await self.read_holding_registers(
            DM2C_REG_ACTUAL_POSITION_HIGH, 2
        )
        
        if regs and len(regs) == 2:
            position = ModbusDataConverter.registers_to_signed_32bit(
                regs[0], regs[1]
            )
            self._state.current_position = position
            return position
        
        return None
    
    async def read_alarm_code(self) -> int | None:
        """
        读取报警代码。
        
        Returns:
            int: 报警代码，无报警返回0，失败返回None
        """
        regs = await self.read_holding_registers(DM2C_REG_ALARM_CODE, 1)
        if regs:
            self._state.alarm_code = regs[0]
            self._state.is_alarm = regs[0] != 0
        return regs[0] if regs else None
    
    # ==================== 辅助方法 ====================
    
    def _map_priority(self, priority: int) -> CommandPriority:
        """
        映射优先级数值到枚举。
        
        Args:
            priority: 优先级数值（0-9）
            
        Returns:
            CommandPriority: 优先级枚举
        """
        if priority <= 0:
            return CommandPriority.PRIORITY_CRITICAL
        elif priority <= 2:
            return CommandPriority.PRIORITY_HIGH
        elif priority <= 5:
            return CommandPriority.PRIORITY_NORMAL
        else:
            return CommandPriority.PRIORITY_LOW
    
    def _check_position_in_limits(self, position: int) -> bool:
        """
        检查位置是否在软件限位范围内。
        
        Args:
            position: 位置值（脉冲）
            
        Returns:
            bool: 是否在限位范围内
        """
        return self._negative_limit <= position <= self._positive_limit
    
    def _parse_status(self, status: int) -> None:
        """
        解析状态字。
        
        Args:
            status: 状态字值
        """
        self._state.status_word = status
        self._state.is_alarm = bool(status & 0x01)
        self._state.is_enabled = bool(status & 0x02)
        self._state.is_running = bool(status & 0x04)
```

### 11.2 使用示例

```python
"""
文件名: motor_control_example.py
路径: backend/examples/motor_control_example.py
功能: DM2C电机控制完整使用示例
作者: Backend Engineer Agent
创建日期: 2026-03-28
"""

import asyncio
import logging

from backend.core.communication import SerialManager, SerialPortConfig
from backend.drivers.dm2c_motor_device import DM2CMotorDevice

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
)
logger = logging.getLogger(__name__)


async def main() -> None:
    """
    主函数：演示DM2C电机控制完整流程
    """
    # 1. 获取串口管理器单例
    manager = SerialManager.get_instance()
    
    # 2. 配置串口参数
    config = SerialPortConfig(
        port="COM1",
        baudrate=38400,
        parity="N",
        stopbits=1,
        timeout=1.0,
        enable_heartbeat=True,
        heartbeat_address=0x1003,
        heartbeat_slave_id=1,
    )
    
    # 3. 注册串口
    await manager.register_port("motor_port", config, auto_connect=True)
    
    # 4. 创建设备驱动实例
    motor = DM2CMotorDevice(
        device_id="motor_01",
        config={
            "port_name": "motor_port",
            "positive_limit": 50000,
            "negative_limit": -50000,
            "jog_speed": 500,
        },
        slave_id=1,
    )
    
    # 5. 连接设备
    if await motor.connect():
        logger.info("设备连接成功")
        
        # 6. 读取当前位置
        position = await motor.read_current_position()
        logger.info(f"当前位置: {position} 脉冲")
        
        # 7. 执行绝对定位
        try:
            success = await motor.absolute_move(
                target_position=10000,
                speed=500,
            )
            logger.info(f"绝对定位指令: {'成功' if success else '失败'}")
        except ValueError as e:
            logger.error(f"运动参数错误: {e}")
        
        # 8. JOG点动
        await motor.start_jog('+')
        await asyncio.sleep(1.0)
        await motor.stop_jog()
        
        # 9. 紧急停止（如需要）
        # await motor.emergency_stop()
        
        # 10. 断开连接
        await motor.disconnect()
    
    # 11. 清理
    await manager.unregister_port("motor_port")


if __name__ == "__main__":
    asyncio.run(main())
```

---

## 12. 故障排除指南

### 12.1 常见问题诊断

#### 问题1: 无法连接设备

**症状**: 连接超时或失败

**排查步骤**:

1. 检查串口号是否正确
2. 确认波特率与驱动器设置一致
3. 检查RS485接线（A+、B-极性）
4. 确认从站地址配置正确
5. 检查终端电阻（长距离通信需要）

**解决方案**:

```python
# 尝试不同波特率
for baudrate in [9600, 19200, 38400, 57600, 115200]:
    config = SerialPortConfig(port="COM1", baudrate=baudrate)
    manager = SerialManager.get_instance()
    if await manager.register_port("test_port", config, auto_connect=True):
        logger.info(f"连接成功: baudrate={baudrate}")
        break
```

#### 问题2: 数据读取错误

**症状**: 读取数据为0或异常值

**排查步骤**:

1. 检查寄存器地址是否正确
2. 确认从站地址
3. 检查CRC校验
4. 验证数据帧格式

**解决方案**:

```python
# 添加详细日志
result = await motor.read_holding_registers(0x1003, 1)
logger.info(f"读取结果: {result}")
```

#### 问题3: 运动命令无响应

**症状**: 写入命令后设备无动作

**排查步骤**:

1. 检查驱动器使能状态
2. 确认无报警状态
3. 验证目标位置在限位范围内
4. 检查触发命令是否正确发送

**解决方案**:

```python
# 检查状态
status = await motor.read_status_word()
if status & 0x01:
    alarm = await motor.read_alarm_code()
    logger.error(f"设备报警: 0x{alarm:04X}")
elif status & 0x04:
    logger.warning("设备正在运行，等待完成")
```

#### 问题4: CRC校验错误

**症状**: 通信频繁失败，CRC错误

**排查步骤**:

1. 检查通信线缆屏蔽
2. 确认接地良好
3. 检查波特率是否过高
4. 增加通信超时时间

**解决方案**:

```python
# 降低波特率，增加超时
config = SerialPortConfig(
    port="COM1",
    baudrate=9600,      # 降低波特率
    timeout=2.0,        # 增加超时
)
```

### 12.2 性能优化建议

1. **批量读写**: 使用功能码0x10批量写入多个寄存器
2. **合理轮询**: 避免过于频繁的状态查询
3. **错误重试**: 实现指数退避重试机制
4. **连接复用**: 保持长连接，避免频繁断开重连

---

## 13. 参考资料

- DM2C-RS556用户手册 V1.8
- Modbus协议规范（PI-MBUS-300）
- pymodbus库文档: https://pymodbus.readthedocs.io/
- CAUC-SEP项目代码规范: [backend/docs/code-standards.md](file:///d:/cauc-sep/backend/docs/code-standards.md)

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | Backend Engineer Agent | 重构版本，新增统一通信封装规范、常量管理、数据类型转换规范、异常处理规范、完整代码示例 |
| v1.0.0 | 2026-03-15 | Backend Engineer Agent | 初始版本，寄存器映射文档 |

---

**文档结束**
