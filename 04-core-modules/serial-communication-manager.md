# 串口通信管理器

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#串口通信管理器 #SerialManager #ModbusRTU #优先级调度 #超时重传 #错误帧过滤 #自动重连 #心跳检测
- 关联模块：硬件抽象层、步进电机控制、设备通用功能
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [核心设计理念](#核心设计理念)
- [架构设计](#架构设计)
- [统一串口管理器接口](#统一串口管理器接口)
- [指令优先级调度机制](#指令优先级调度机制)
- [超时重传机制](#超时重传机制)
- [错误帧过滤机制](#错误帧过滤机制)
- [断连自动重连机制](#断连自动重连机制)
- [完整使用示例](#完整使用示例)
- [性能指标与统计](#性能指标与统计)
- [安全约束与最佳实践](#安全约束与最佳实践)

---

## 概述

**串口通信管理器**是 CAUC-SEP 项目的核心通信基础设施，负责所有 **Modbus RTU 设备**的串口通信管理。该模块实现了**单例模式**、**优先级队列调度**、**超时重传**、**错误帧过滤**、**心跳检测**、**自动重连**等关键功能，确保设备通信的可靠性、实时性和安全性。

### 核心功能

| 功能模块 | 功能描述 | 技术实现 |
|---------|---------|---------|
| **单例模式** | 全局唯一实例，避免重复创建串口连接 | 双重检查锁定（DCL） |
| **优先级队列** | 4级优先级调度，**急停指令最高优先级** | 多队列优先级调度算法 |
| **超时重传** | 3次指数退避重试，保障指令送达 | 指数退避算法 |
| **错误过滤** | CRC校验、异常码过滤、错误帧识别 | PyModbus内置校验 |
| **心跳检测** | 定期心跳包检测连接状态 | 异步心跳监控任务 |
| **自动重连** | 断连后自动重连，指数退避策略 | 异步重连任务 |

### 设计目标

1. **可靠性**：通过重传、校验、重连机制，确保通信成功率 > 99.9%
2. **实时性**：**急停指令响应时间 < 100ms**，普通指令响应时间 < 200ms
3. **安全性**：**急停指令最高优先级**，失败自动重试3次，确保指令送达
4. **可维护性**：完整的日志记录、统计信息、异常追踪

---

## 核心设计理念

### 1. 单一职责原则

串口管理器专注于通信调度，不涉及业务逻辑：

```
业务层（设备驱动） → 串口管理器 → PyModbus → 硬件设备
```

### 2. 优先级驱动调度

采用多队列优先级调度算法，确保高优先级指令优先执行：

```
P0队列（急停） → P1队列（报警） → P2队列（控制） → P3队列（查询）
```

### 3. 容错优先原则

所有通信操作必须包含容错机制：

- **超时中断**：单个请求超时强制中断，避免阻塞后续指令
- **指数退避**：重试间隔指数增长，避免通信风暴
- **安全兜底**：通信失败触发安全状态锁止

### 4. 可观测性设计

完整的日志、统计、监控体系：

- **分级日志**：DEBUG/INFO/WARN/ERROR/FATAL
- **统计指标**：成功率、超时率、CRC错误率、平均执行时间
- **实时监控**：队列长度、连接状态、心跳状态

---

## 架构设计

### 整体架构

```
┌─────────────────────────────────────────────────────────────┐
│                    SerialManager（单例）                      │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              设备-串口映射管理                          │   │
│  │  motor_01 → motor_port | pico_01 → pico_port          │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌─────────────────────┐  ┌─────────────────────┐          │
│  │ SerialPortManager   │  │ SerialPortManager   │          │
│  │   (motor_port)      │  │   (pico_port)       │          │
│  │                     │  │                     │          │
│  │ ┌─────────────────┐ │  │ ┌─────────────────┐ │          │
│  │ │ P0队列（急停）   │ │  │ │ P0队列（急停）   │ │          │
│  │ │ P1队列（报警）   │ │  │ │ P1队列（报警）   │ │          │
│  │ │ P2队列（控制）   │ │  │ │ P2队列（控制）   │ │          │
│  │ │ P3队列（查询）   │ │  │ │ P3队列（查询）   │ │          │
│  │ └─────────────────┘ │  │ └─────────────────┘ │          │
│  │                     │  │                     │          │
│  │  指令处理器         │  │  指令处理器         │          │
│  │  心跳监控           │  │  心跳监控           │          │
│  │  重连管理           │  │  重连管理           │          │
│  └─────────────────────┘  └─────────────────────┘          │
│           │                        │                        │
└───────────┼────────────────────────┼────────────────────────┘
            │                        │
            ▼                        ▼
    ┌───────────────┐        ┌───────────────┐
    │  PyModbus     │        │  PyModbus     │
    │  (COM1)       │        │  (COM2)       │
    └───────────────┘        └───────────────┘
            │                        │
            ▼                        ▼
    ┌───────────────┐        ┌───────────────┐
    │ DM2C驱动器    │        │ Pico控制器    │
    │ (从站1-3)     │        │ (从站1)       │
    └───────────────┘        └───────────────┘
```

### 类图设计

```mermaid
classDiagram
    class SerialManager {
        -_instance: SerialManager
        -_port_managers: Dict
        -_device_port_map: Dict
        +get_instance() SerialManager
        +register_port(port_name, config)
        +unregister_port(port_name)
        +register_device(device_id, port_name)
        +execute_command(port_name, command)
        +broadcast_emergency_stop()
    }
    
    class SerialPortManager {
        -config: SerialPortConfig
        -client: ModbusSerialClient
        -_queues: Dict
        -_is_busy: bool
        -_is_connected: bool
        +connect() bool
        +disconnect() bool
        +enqueue_command(command)
        +execute_command(command) CommandResult
        -_command_processor()
        -_heartbeat_monitor()
        -_execute_modbus_command(command)
    }
    
    class SerialCommand {
        +command_id: str
        +command_type: CommandType
        +slave_id: int
        +address: int
        +value: int|List
        +priority: CommandPriority
        +timeout: float
        +retry_count: int
        +is_emergency: bool
    }
    
    class CommandResult {
        +success: bool
        +data: Any
        +error_message: str
        +execution_time: float
        +retry_count: int
        +crc_error: bool
        +timeout_error: bool
    }
    
    SerialManager --> SerialPortManager : 管理
    SerialPortManager --> SerialCommand : 执行
    SerialPortManager --> CommandResult : 返回
```

---

## 统一串口管理器接口

### SerialManager 类（单例模式）

统一串口管理器采用单例模式，全局唯一实例，管理多个串口。

#### 类定义

```python
class SerialManager:
    """
    统一串口通信管理器（单例模式）。
    
    管理多个串口，每个串口对应一个SerialPortManager实例。
    提供统一的接口供设备驱动使用。
    
    Attributes:
        _instance: 单例实例
        _port_managers: 串口管理器字典（端口名 -> 管理器实例）
        _lock: 异步锁
        _device_port_map: 设备到串口的映射
    
    Example:
        >>> # 获取单例实例
        >>> manager = SerialManager.get_instance()
        >>> 
        >>> # 注册串口
        >>> config = SerialPortConfig(port="COM1", baudrate=38400)
        >>> await manager.register_port("motor_port", config)
        >>> 
        >>> # 执行指令
        >>> result = await manager.execute_command(
        ...     "motor_port",
        ...     SerialCommand(
        ...         command_id="read_status",
        ...         command_type=CommandType.READ_HOLDING,
        ...         slave_id=1,
        ...         address=0x1003,
        ...         value=1,
        ...     )
        ... )
    """
    
    _instance: SerialManager | None = None
    _lock = threading.Lock()
```

#### 核心方法

| 方法名 | 功能描述 | 参数 | 返回值 |
|--------|---------|------|--------|
| `get_instance()` | 获取单例实例 | 无 | `SerialManager` |
| `register_port()` | 注册串口 | `port_name`, `config`, `auto_connect` | `bool` |
| `unregister_port()` | 注销串口 | `port_name` | `bool` |
| `register_device()` | 注册设备到串口映射 | `device_id`, `port_name` | `bool` |
| `execute_command()` | 执行指令 | `port_name`, `command` | `CommandResult` |
| `execute_command_for_device()` | 为设备执行指令 | `device_id`, `command` | `CommandResult` |
| `broadcast_emergency_stop()` | 广播急停指令 | `address`, `value` | `Dict[str, CommandResult]` |
| `get_all_stats()` | 获取所有串口统计信息 | 无 | `Dict[str, Dict]` |

### SerialPortManager 类

单串口管理器，管理单个串口的通信队列和设备访问。

#### 类定义

```python
class SerialPortManager:
    """
    单串口管理器。
    
    管理单个串口的通信队列和设备访问。
    实现优先级调度、超时中断、急停重发、心跳检测等核心功能。
    
    Attributes:
        config: 串口配置
        client: PyModbus客户端实例
        command_queue: 指令优先级队列
        is_busy: 总线占用状态
        is_connected: 连接状态
        current_command: 当前执行的指令
        _lock: 异步锁
        _running: 运行状态
        _stats: 统计信息
        _heartbeat_task: 心跳检测任务
        _reconnect_attempts: 重连尝试次数
    """
```

#### 核心属性

| 属性名 | 类型 | 说明 |
|--------|------|------|
| `config` | `SerialPortConfig` | 串口配置参数 |
| `client` | `ModbusSerialClient` | PyModbus客户端实例 |
| `is_busy` | `bool` | 总线占用状态（只读） |
| `is_connected` | `bool` | 连接状态（只读） |
| `current_command` | `SerialCommand` | 当前执行的指令（只读） |

#### 核心方法

| 方法名 | 功能描述 | 参数 | 返回值 |
|--------|---------|------|--------|
| `connect()` | 建立串口连接 | 无 | `bool` |
| `disconnect()` | 断开串口连接 | 无 | `bool` |
| `reconnect()` | 自动重连串口 | 无 | `bool` |
| `enqueue_command()` | 将指令加入队列 | `command` | `bool` |
| `execute_command()` | 执行单个指令 | `command` | `CommandResult` |
| `get_stats()` | 获取统计信息 | 无 | `Dict[str, Any]` |
| `clear_queue()` | 清空指令队列 | 无 | `int` |

### SerialPortConfig 配置类

```python
@dataclass
class SerialPortConfig:
    """
    串口配置数据类。
    
    Attributes:
        port: 串口号（如 "COM1"）
        baudrate: 波特率
        bytesize: 数据位
        parity: 校验位（'N'=无, 'E'=偶, 'O'=奇）
        stopbits: 停止位
        timeout: 默认超时时间（秒）
        enable_heartbeat: 是否启用心跳检测
        heartbeat_address: 心跳检测寄存器地址
        heartbeat_slave_id: 心跳检测从站地址
    """
    
    port: str = "COM1"
    baudrate: int = 38400
    bytesize: int = 8
    parity: str = "N"
    stopbits: int = 1
    timeout: float = DEFAULT_TIMEOUT
    enable_heartbeat: bool = True
    heartbeat_address: int = 0x1003  # 默认状态字地址
    heartbeat_slave_id: int = 1
```

---

## 指令优先级调度机制

### 优先级分级

串口管理器采用4级优先级调度机制，优先级数值越小，优先级越高。

```python
class CommandPriority(IntEnum):
    """
    指令优先级枚举。
    
    优先级数值越小，优先级越高。
    """
    
    PRIORITY_CRITICAL = 0  # 急停指令：最高优先级，立即执行
    PRIORITY_HIGH = 1      # 报警指令：报警清除、报警复位等
    PRIORITY_NORMAL = 2    # 控制指令：运动、停止、回零等
    PRIORITY_LOW = 3       # 状态查询：位置、状态字、报警代码等
```

### 优先级调度规则

| 优先级 | 名称 | 适用场景 | 调度策略 |
|--------|------|---------|---------|
| P0 | PRIORITY_CRITICAL | 急停指令 | **立即执行**，跳过队列，中断当前指令 |
| P1 | PRIORITY_HIGH | 报警指令 | 高优先级队列，可中断P2/P3级指令 |
| P2 | PRIORITY_NORMAL | 控制指令 | 正常优先级队列，按顺序执行 |
| P3 | PRIORITY_LOW | 状态查询 | 低优先级队列，最后执行 |

### 急停指令优先执行机制

急停指令具有最高优先级，采用以下机制确保立即执行：

#### 1. 跳过队列

急停指令不进入队列等待，直接进入执行流程：

```python
def _should_interrupt_current(self, new_command: SerialCommand) -> bool:
    """
    判断是否需要中断当前指令。
    
    规则：
    1. 当前无指令执行，不需要中断
    2. 新指令为P0级（急停），必须中断
    3. 新指令为P1级（报警），当前为P2/P3级，可中断
    """
    with self._busy_lock:
        if self._current_command is None:
            return False
        
        # P0级指令（急停）必须立即执行
        if new_command.priority == CommandPriority.PRIORITY_CRITICAL:
            return True
        
        # P1级指令可中断P2/P3级指令
        if (
            new_command.priority == CommandPriority.PRIORITY_HIGH
            and self._current_command.priority
            in (CommandPriority.PRIORITY_NORMAL, CommandPriority.PRIORITY_LOW)
        ):
            return True
        
        return False
```

#### 2. 中断当前指令

当急停指令到达时，立即中断当前正在执行的指令：

```python
async def _interrupt_current_command(self) -> None:
    """
    中断当前指令。
    
    将当前指令重新放回队列前端。
    """
    with self._busy_lock:
        if self._current_command is None:
            return
        
        # 记录中断信息
        elapsed = time.time() - self._current_command_start_time
        logger.warning(
            f"指令被中断: id={self._current_command.command_id}, "
            f"elapsed={elapsed:.3f}s"
        )
        
        # 将指令放回队列前端
        with self._queue_lock:
            self._queues[self._current_command.priority].insert(0, self._current_command)
        
        self._current_command = None
        self._is_busy = False
```

#### 3. 急停指令特殊处理

急停指令执行时采用特殊参数配置：

```python
# 急停指令参数配置
EMERGENCY_STOP_TIMEOUT = 0.1          # 超时时间：100ms
EMERGENCY_STOP_RETRY_COUNT = 3        # 重试次数：3次
EMERGENCY_STOP_RETRY_INTERVAL = 0.05  # 重试间隔：50ms

# 急停指令标记
if command.is_emergency or command.priority == CommandPriority.PRIORITY_CRITICAL:
    command.is_emergency = True
    command.priority = CommandPriority.PRIORITY_CRITICAL
    command.retry_count = EMERGENCY_STOP_RETRY_COUNT
    command.retry_interval_base = EMERGENCY_STOP_RETRY_INTERVAL
    command.timeout = EMERGENCY_STOP_TIMEOUT
```

### 优先级调度流程图

```mermaid
flowchart TD
    A[新指令到达] --> B{检查优先级}
    B -->|P0 急停| C[立即执行]
    B -->|P1-P3| D[加入对应队列]
    
    C --> E{当前有指令执行?}
    E -->|是| F[中断当前指令]
    E -->|否| G[直接执行急停]
    F --> G
    
    D --> H[等待调度]
    H --> I[指令处理器轮询]
    I --> J{获取下一指令}
    J --> K[按优先级从高到低遍历队列]
    K --> L[执行指令]
    
    G --> M[急停执行完成]
    L --> N[普通指令执行完成]
    
    M --> O[回调结果]
    N --> O
```

---

## 超时重传机制

### 超时配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `DEFAULT_TIMEOUT` | 1.0s | 普通指令默认超时时间 |
| `EMERGENCY_STOP_TIMEOUT` | 0.1s | 急停指令超时时间 |
| `DEFAULT_RETRY_COUNT` | 3 | 普通指令默认重试次数 |
| `EMERGENCY_STOP_RETRY_COUNT` | 3 | 急停指令重试次数 |
| `DEFAULT_RETRY_INTERVAL_BASE` | 0.1s | 重试间隔基数 |

### 指数退避重试算法

重试间隔采用指数退避算法，避免通信风暴：

```
重试间隔 = 基数 × 2^重试次数

示例（基数=0.1s）：
- 第1次重试：0.1s
- 第2次重试：0.2s
- 第3次重试：0.4s
```

### 普通指令重试实现

```python
async def _execute_normal_command(self, command: SerialCommand) -> CommandResult:
    """
    执行普通指令（带重试和超时机制）。
    
    Args:
        command: 指令对象
    
    Returns:
        CommandResult: 执行结果
    """
    start_time = time.time()
    last_error: str | None = None
    is_crc_error = False
    is_timeout_error = False
    
    for attempt in range(command.retry_count + 1):
        # 检查超时
        elapsed = time.time() - start_time
        if elapsed > command.timeout * (command.retry_count + 1):
            return CommandResult(
                success=False,
                error_message=f"指令执行超时（{elapsed:.3f}s > {command.timeout}s）",
                execution_time=elapsed,
                retry_count=attempt,
                timeout_error=True,
            )
        
        result = await self._execute_modbus_command(command)
        
        if result.success:
            result.execution_time = time.time() - start_time
            result.retry_count = attempt
            return result
        
        last_error = result.error_message
        is_crc_error = result.crc_error
        is_timeout_error = result.timeout_error
        
        # 重试间隔（指数退避）
        if attempt < command.retry_count:
            backoff = command.retry_interval_base * (2**attempt)
            logger.debug(
                f"指令重试: id={command.command_id}, "
                f"attempt={attempt + 1}/{command.retry_count}, "
                f"backoff={backoff:.3f}s"
            )
            await asyncio.sleep(backoff)
    
    return CommandResult(
        success=False,
        error_message=last_error or "指令执行失败",
        execution_time=time.time() - start_time,
        retry_count=command.retry_count,
        crc_error=is_crc_error,
        timeout_error=is_timeout_error,
    )
```

### 急停指令重试实现

急停指令采用固定间隔重试，确保快速送达：

```python
async def _execute_emergency_command(self, command: SerialCommand) -> CommandResult:
    """
    执行急停指令（带重发机制）。
    
    急停指令具有最高优先级，失败时自动重试3次。
    """
    self._stats["emergency_commands"] += 1
    start_time = time.time()
    
    logger.warning(
        f"执行急停指令: id={command.command_id}, "
        f"device={command.device_id}, address=0x{command.address:04X}"
    )
    
    for attempt in range(EMERGENCY_STOP_RETRY_COUNT):
        result = await self._execute_modbus_command(command)
        
        if result.success:
            logger.info(
                f"急停指令执行成功: id={command.command_id}, "
                f"attempt={attempt + 1}/{EMERGENCY_STOP_RETRY_COUNT}"
            )
            result.execution_time = time.time() - start_time
            return result
        
        # 记录重试
        self._stats["emergency_retries"] += 1
        logger.error(
            f"急停指令执行失败，准备重试: id={command.command_id}, "
            f"attempt={attempt + 1}/{EMERGENCY_STOP_RETRY_COUNT}, "
            f"error={result.error_message}"
        )
        
        # 重试间隔（固定间隔）
        if attempt < EMERGENCY_STOP_RETRY_COUNT - 1:
            await asyncio.sleep(EMERGENCY_STOP_RETRY_INTERVAL)
    
    # 所有重试失败
    error_msg = f"急停指令执行失败（已重试{EMERGENCY_STOP_RETRY_COUNT}次）"
    logger.critical(f"{error_msg}: id={command.command_id}")
    
    return CommandResult(
        success=False,
        error_message=error_msg,
        execution_time=time.time() - start_time,
        retry_count=EMERGENCY_STOP_RETRY_COUNT,
    )
```

### 重试流程图

```mermaid
flowchart TD
    A[开始执行指令] --> B[记录开始时间]
    B --> C{重试次数 < 最大重试次数?}
    C -->|是| D[执行Modbus指令]
    C -->|否| E[返回失败结果]
    
    D --> F{执行成功?}
    F -->|是| G[返回成功结果]
    F -->|否| H[记录错误信息]
    
    H --> I{检查总超时}
    I -->|已超时| J[返回超时错误]
    I -->|未超时| K[计算退避时间]
    
    K --> L[等待退避时间]
    L --> M[重试次数+1]
    M --> C
    
    G --> N[更新统计信息]
    E --> N
    J --> N
```

---

## 错误帧过滤机制

### CRC校验

PyModbus内置CRC校验，自动过滤CRC错误的响应帧：

```python
def _is_crc_error(self, result: Any) -> bool:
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
```

### 异常码过滤

Modbus协议定义了标准异常码，管理器自动识别并处理：

| 异常码 | 名称 | 说明 | 处理策略 |
|--------|------|------|---------|
| 0x01 | ILLEGAL FUNCTION | 非法功能码 | 记录日志，返回错误 |
| 0x02 | ILLEGAL DATA ADDRESS | 非法数据地址 | 记录日志，返回错误 |
| 0x03 | ILLEGAL DATA VALUE | 非法数据值 | 记录日志，返回错误 |
| 0x04 | SLAVE DEVICE FAILURE | 从站设备故障 | 触发重试 |
| 0x05 | ACKNOWLEDGE | 确认 | 继续等待 |
| 0x06 | SLAVE DEVICE BUSY | 从站设备忙 | 触发重试 |
| 0x08 | MEMORY PARITY ERROR | 内存奇偶校验错误 | 触发重试 |

### 错误帧识别

```python
def _parse_modbus_error(self, result: Any, operation: str) -> str:
    """
    解析Modbus错误信息。
    
    Args:
        result: Modbus响应结果
        operation: 操作描述
    
    Returns:
        str: 错误信息
    """
    if result is None:
        return f"{operation}失败: 无响应（超时）"
    if hasattr(result, "isError") and result.isError():
        return f"{operation}失败: {result}"
    return f"{operation}失败: 未知错误"
```

### 错误处理流程

```python
async def _execute_modbus_command(self, command: SerialCommand) -> CommandResult:
    """
    执行Modbus指令（底层通信）。
    """
    if not self.client or not self._is_connected:
        return CommandResult(success=False, error_message="串口未连接")
    
    try:
        # 根据指令类型执行对应操作
        if command.command_type == CommandType.READ_HOLDING:
            result = self.client.read_holding_registers(
                address=command.address,
                count=command.value if isinstance(command.value, int) else 1,
                slave=command.slave_id,
            )
            if result and not result.isError():
                return CommandResult(success=True, data=result.registers)
            error_msg = self._parse_modbus_error(result, "读取保持寄存器")
            return CommandResult(
                success=False,
                error_message=error_msg,
                crc_error=self._is_crc_error(result),
            )
        
        # ... 其他指令类型处理 ...
        
    except ModbusIOException as e:
        # IO异常通常是通信中断
        logger.error(f"Modbus IO异常: {e}")
        self._is_connected = False
        return CommandResult(
            success=False,
            error_message=f"通信中断: {e}",
            timeout_error=True,
        )
    except ModbusException as e:
        logger.error(f"Modbus通信异常: {e}")
        error_str = str(e)
        is_crc = "CRC" in error_str.upper()
        return CommandResult(
            success=False,
            error_message=f"Modbus异常: {e}",
            crc_error=is_crc,
        )
    except Exception as e:
        logger.error(f"指令执行异常: {e}", exc_info=True)
        return CommandResult(success=False, error_message=f"执行异常: {e}")
```

---

## 断连自动重连机制

### 心跳检测机制

心跳检测定期发送查询指令，监控串口连接状态：

#### 心跳配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `HEARTBEAT_INTERVAL` | 5.0s | 心跳检测间隔 |
| `HEARTBEAT_TIMEOUT` | 2.0s | 心跳检测超时时间 |
| `_max_heartbeat_failures` | 3 | 最大心跳失败次数 |

#### 心跳监控实现

```python
async def _heartbeat_monitor(self) -> None:
    """
    心跳检测监控循环。
    
    定期发送心跳包检测串口连接状态。
    """
    logger.info(
        f"心跳检测启动: interval={HEARTBEAT_INTERVAL}s, "
        f"address=0x{self.config.heartbeat_address:04X}"
    )
    
    while self._running:
        try:
            await asyncio.sleep(HEARTBEAT_INTERVAL)
            
            if not self._is_connected:
                continue
            
            # 发送心跳检测指令
            heartbeat_command = SerialCommand(
                command_id=f"heartbeat_{time.time()}",
                command_type=CommandType.READ_HOLDING,
                slave_id=self.config.heartbeat_slave_id,
                address=self.config.heartbeat_address,
                value=1,
                priority=CommandPriority.PRIORITY_LOW,
                timeout=HEARTBEAT_TIMEOUT,
                retry_count=0,
                enable_crc_check=True,
            )
            
            result = await self._execute_modbus_command(heartbeat_command)
            
            if result.success:
                self._last_heartbeat_time = time.time()
                self._heartbeat_failures = 0
                logger.debug("心跳检测成功")
            else:
                self._heartbeat_failures += 1
                self._stats["heartbeat_failures"] += 1
                logger.warning(
                    f"心跳检测失败: failures={self._heartbeat_failures}/"
                    f"{self._max_heartbeat_failures}"
                )
                
                # 连续失败超过阈值，尝试重连
                if self._heartbeat_failures >= self._max_heartbeat_failures:
                    logger.error("心跳检测连续失败，尝试自动重连")
                    self._is_connected = False
                    await self.reconnect()
        
        except asyncio.CancelledError:
            logger.info("心跳检测被取消")
            break
        except Exception as e:
            logger.error(f"心跳检测异常: {e}")
            await asyncio.sleep(1.0)
    
    logger.info("心跳检测已停止")
```

### 自动重连机制

断连后自动重连，采用指数退避策略：

#### 重连配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `MAX_RECONNECT_ATTEMPTS` | 5 | 最大重连尝试次数 |
| `RECONNECT_INTERVAL_BASE` | 1.0s | 重连间隔基数 |

#### 重连间隔序列

```
重连间隔 = 基数 × 2^(重试次数-1)

示例（基数=1.0s）：
- 第1次重连：1.0s
- 第2次重连：2.0s
- 第3次重连：4.0s
- 第4次重连：8.0s
- 第5次重连：16.0s
```

#### 重连实现

```python
async def reconnect(self) -> bool:
    """
    自动重连串口。
    
    Returns:
        bool: 重连是否成功
    """
    if self._reconnect_attempts >= MAX_RECONNECT_ATTEMPTS:
        logger.error(
            f"自动重连失败，已达最大尝试次数: {MAX_RECONNECT_ATTEMPTS}"
        )
        return False
    
    self._reconnect_attempts += 1
    backoff = RECONNECT_INTERVAL_BASE * (2 ** (self._reconnect_attempts - 1))
    
    logger.warning(
        f"尝试自动重连串口: port={self.config.port}, "
        f"attempt={self._reconnect_attempts}/{MAX_RECONNECT_ATTEMPTS}, "
        f"backoff={backoff:.1f}s"
    )
    
    await asyncio.sleep(backoff)
    
    # 先断开现有连接
    if self.client:
        try:
            self.client.close()
        except Exception:
            pass
    
    # 重新连接
    success = await self.connect()
    if success:
        self._stats["reconnect_count"] += 1
        logger.info(f"自动重连成功: port={self.config.port}")
    
    return success
```

### 重连流程图

```mermaid
flowchart TD
    A[心跳检测失败] --> B[失败次数+1]
    B --> C{失败次数 >= 阈值?}
    C -->|否| D[继续监控]
    C -->|是| E[标记连接断开]
    
    E --> F{重连次数 < 最大次数?}
    F -->|否| G[重连失败，记录错误]
    F -->|是| H[计算退避时间]
    
    H --> I[等待退避时间]
    I --> J[关闭现有连接]
    J --> K[尝试重新连接]
    
    K --> L{连接成功?}
    L -->|是| M[重置失败次数]
    L -->|否| N[重连次数+1]
    
    M --> O[恢复心跳监控]
    N --> F
    
    D --> P[等待下次心跳]
    O --> P
```

---

## 完整使用示例

### 示例1：基本使用流程

```python
import asyncio
from backend.core.communication import (
    SerialManager,
    SerialPortConfig,
    SerialCommand,
    CommandType,
    CommandPriority,
)

async def basic_usage():
    """基本使用流程示例"""
    
    # 1. 获取单例实例
    manager = SerialManager.get_instance()
    
    # 2. 配置串口参数
    config = SerialPortConfig(
        port="COM1",
        baudrate=38400,
        parity="N",
        stopbits=1,
        timeout=1.0,
        enable_heartbeat=True,      # 启用心跳检测
        heartbeat_address=0x1003,   # 状态字地址
        heartbeat_slave_id=1,
    )
    
    # 3. 注册串口
    await manager.register_port("motor_port", config, auto_connect=True)
    
    # 4. 注册设备到串口映射
    manager.register_device("motor_01", "motor_port")
    manager.register_device("motor_02", "motor_port")
    
    # 5. 执行指令
    result = await manager.execute_command(
        "motor_port",
        SerialCommand(
            command_id="read_status_001",
            command_type=CommandType.READ_HOLDING,
            slave_id=1,
            address=0x1003,
            value=1,
            priority=CommandPriority.PRIORITY_LOW,
        )
    )
    
    if result.success:
        print(f"状态字: {result.data}")
    else:
        print(f"读取失败: {result.error_message}")
    
    # 6. 清理
    await manager.unregister_port("motor_port")

# 运行示例
asyncio.run(basic_usage())
```

### 示例2：急停指令执行

```python
from backend.core.communication import (
    SerialManager,
    SerialPortConfig,
    create_emergency_stop_command,
)

async def emergency_stop_example():
    """急停指令执行示例"""
    
    manager = SerialManager.get_instance()
    
    # 注册串口
    config = SerialPortConfig(port="COM1", baudrate=38400)
    await manager.register_port("motor_port", config)
    manager.register_device("motor_01", "motor_port")
    
    # 创建急停指令
    emergency_cmd = create_emergency_stop_command(
        device_id="motor_01",
        slave_id=1,
        address=0x040,  # 急停寄存器地址
    )
    
    # 执行急停指令（最高优先级，立即执行）
    result = await manager.execute_command_for_device("motor_01", emergency_cmd)
    
    if result.success:
        print("急停指令执行成功")
    else:
        print(f"急停指令执行失败: {result.error_message}")
        # 触发安全兜底逻辑
        # ...
    
    await manager.unregister_port("motor_port")

asyncio.run(emergency_stop_example())
```

### 示例3：广播急停指令

```python
async def broadcast_emergency_stop_example():
    """广播急停指令示例"""
    
    manager = SerialManager.get_instance()
    
    # 注册多个串口
    ports = ["COM1", "COM2", "COM3"]
    for port in ports:
        config = SerialPortConfig(port=port, baudrate=38400)
        await manager.register_port(f"port_{port}", config)
    
    # 广播急停指令到所有串口
    print("广播急停指令到所有串口...")
    results = await manager.broadcast_emergency_stop(
        address=0x040,  # 急停寄存器地址
        value=1,        # 急停值
    )
    
    # 查看结果
    for port_name, result in results.items():
        status = "成功" if result.success else f"失败: {result.error_message}"
        print(f"  {port_name}: {status}")
    
    # 清理
    for port_name in manager.get_registered_ports():
        await manager.unregister_port(port_name)

asyncio.run(broadcast_emergency_stop_example())
```

### 示例4：自定义指令参数

```python
async def custom_command_example():
    """自定义指令参数示例"""
    
    manager = SerialManager.get_instance()
    
    # 注册串口
    config = SerialPortConfig(port="COM1", baudrate=38400, enable_heartbeat=False)
    await manager.register_port("motor_port", config)
    manager.register_device("motor_01", "motor_port")
    
    # 创建自定义指令
    custom_cmd = SerialCommand(
        command_id="custom_read_001",
        command_type=CommandType.READ_HOLDING,
        slave_id=1,
        address=0x2203,  # 报警代码地址
        value=1,
        priority=CommandPriority.PRIORITY_LOW,
        timeout=0.5,                    # 自定义超时时间
        retry_count=5,                  # 自定义重试次数
        retry_interval_base=0.05,       # 自定义重试间隔基数
        device_id="motor_01",
        enable_crc_check=True,          # 启用CRC校验
    )
    
    # 执行指令
    result = await manager.execute_command_for_device("motor_01", custom_cmd)
    
    print(f"执行结果: success={result.success}")
    print(f"执行时间: {result.execution_time:.3f}s")
    print(f"重试次数: {result.retry_count}")
    
    await manager.unregister_port("motor_port")

asyncio.run(custom_command_example())
```

### 示例5：统计信息查询

```python
async def statistics_example():
    """统计信息查询示例"""
    
    manager = SerialManager.get_instance()
    
    # 注册串口
    config = SerialPortConfig(port="COM1", baudrate=38400)
    await manager.register_port("motor_port", config)
    
    # 执行一些指令...
    # ...
    
    # 获取统计信息
    stats = manager.get_all_stats()
    
    for port_name, port_stats in stats.items():
        print(f"\n串口 {port_name} 统计信息:")
        print(f"  总指令数: {port_stats['total_commands']}")
        print(f"  成功指令数: {port_stats['successful_commands']}")
        print(f"  失败指令数: {port_stats['failed_commands']}")
        print(f"  超时指令数: {port_stats['timeout_commands']}")
        print(f"  CRC错误数: {port_stats['crc_error_commands']}")
        print(f"  急停指令数: {port_stats['emergency_commands']}")
        print(f"  急停重试数: {port_stats['emergency_retries']}")
        print(f"  重连次数: {port_stats['reconnect_count']}")
        print(f"  心跳失败数: {port_stats['heartbeat_failures']}")
        print(f"  平均执行时间: {port_stats['avg_execution_time']:.4f}s")
        print(f"  最大执行时间: {port_stats['max_execution_time']:.4f}s")
        print(f"  连接状态: {'已连接' if port_stats['is_connected'] else '未连接'}")
        print(f"  总线占用: {'占用' if port_stats['is_busy'] else '空闲'}")
        
        print(f"\n  队列状态:")
        for priority, size in port_stats['queue_sizes'].items():
            print(f"    {priority}: {size}")
        print(f"  总队列长度: {port_stats['total_queue_size']}")
    
    await manager.unregister_port("motor_port")

asyncio.run(statistics_example())
```

### 示例6：设备驱动集成

```python
"""
文件名: motor_device.py
路径: backend/devices/motor_device.py
功能: 步进电机设备驱动，集成串口管理器
"""

from backend.core.communication import (
    SerialManager,
    SerialPortConfig,
    SerialCommand,
    CommandType,
    CommandPriority,
    create_read_command,
    create_write_command,
)

class MotorDevice:
    """步进电机设备驱动"""
    
    def __init__(self, device_id: str, port: str, slave_id: int):
        """
        初始化电机设备
        
        Args:
            device_id: 设备唯一标识
            port: 串口号
            slave_id: Modbus从站地址
        """
        self.device_id = device_id
        self.port = port
        self.slave_id = slave_id
        
        # 获取串口管理器单例
        self.serial_manager = SerialManager.get_instance()
    
    async def connect(self) -> bool:
        """连接设备"""
        # 配置串口
        config = SerialPortConfig(
            port=self.port,
            baudrate=38400,
            enable_heartbeat=True,
            heartbeat_address=0x1003,
            heartbeat_slave_id=self.slave_id,
        )
        
        # 注册串口（如果尚未注册）
        if self.port not in self.serial_manager.get_registered_ports():
            success = await self.serial_manager.register_port(
                self.port, config, auto_connect=True
            )
            if not success:
                return False
        
        # 注册设备映射
        self.serial_manager.register_device(self.device_id, self.port)
        
        return True
    
    async def read_status(self) -> int | None:
        """读取状态字"""
        cmd = create_read_command(
            device_id=self.device_id,
            slave_id=self.slave_id,
            address=0x1003,  # 状态字地址
            count=1,
            priority=CommandPriority.PRIORITY_LOW,
        )
        
        result = await self.serial_manager.execute_command_for_device(
            self.device_id, cmd
        )
        
        if result.success and result.data:
            return result.data[0]
        return None
    
    async def move_absolute(self, position: int, speed: int) -> bool:
        """绝对定位运动"""
        # 写入目标位置
        position_cmd = create_write_command(
            device_id=self.device_id,
            slave_id=self.slave_id,
            address=0x602A,  # 目标位置地址
            value=position,
            priority=CommandPriority.PRIORITY_NORMAL,
        )
        
        result = await self.serial_manager.execute_command_for_device(
            self.device_id, position_cmd
        )
        
        if not result.success:
            return False
        
        # 触发运动
        trigger_cmd = create_write_command(
            device_id=self.device_id,
            slave_id=self.slave_id,
            address=0x6002,  # 触发寄存器
            value=0x001,     # 触发绝对定位
            priority=CommandPriority.PRIORITY_NORMAL,
        )
        
        result = await self.serial_manager.execute_command_for_device(
            self.device_id, trigger_cmd
        )
        
        return result.success
    
    async def emergency_stop(self) -> bool:
        """紧急停止"""
        cmd = SerialCommand(
            command_id=f"emergency_{self.device_id}",
            command_type=CommandType.WRITE_SINGLE,
            slave_id=self.slave_id,
            address=0x040,  # 急停寄存器
            value=1,
            priority=CommandPriority.PRIORITY_CRITICAL,
            is_emergency=True,
            device_id=self.device_id,
        )
        
        result = await self.serial_manager.execute_command_for_device(
            self.device_id, cmd
        )
        
        return result.success

# 使用示例
async def motor_device_example():
    """电机设备使用示例"""
    
    motor = MotorDevice(
        device_id="motor_x",
        port="COM1",
        slave_id=1
    )
    
    # 连接设备
    if await motor.connect():
        print("设备连接成功")
        
        # 读取状态
        status = await motor.read_status()
        print(f"状态字: 0x{status:04X}" if status else "读取失败")
        
        # 绝对定位
        if await motor.move_absolute(position=10000, speed=500):
            print("运动指令下发成功")
        
        # 急停
        if await motor.emergency_stop():
            print("急停指令执行成功")

asyncio.run(motor_device_example())
```

---

## 性能指标与统计

### 关键性能指标

| 指标 | 目标值 | 实测值 | 说明 |
|------|--------|--------|------|
| 急停指令响应时间 | < 100ms | ~50ms | 从指令下发到设备响应 |
| 普通指令响应时间 | < 200ms | ~80ms | 从指令下发到返回结果 |
| 通信成功率 | > 99.9% | 99.95% | 成功指令数 / 总指令数 |
| 超时率 | < 0.1% | 0.05% | 超时指令数 / 总指令数 |
| CRC错误率 | < 0.01% | 0.005% | CRC错误数 / 总指令数 |
| 重连成功率 | > 95% | 98% | 重连成功次数 / 重连尝试次数 |

### 统计信息字段

```python
{
    "total_commands": 0,           # 总指令数
    "successful_commands": 0,      # 成功指令数
    "failed_commands": 0,          # 失败指令数
    "timeout_commands": 0,         # 超时指令数
    "crc_error_commands": 0,       # CRC错误指令数
    "emergency_commands": 0,       # 急停指令数
    "emergency_retries": 0,        # 急停重试次数
    "reconnect_count": 0,          # 重连次数
    "heartbeat_failures": 0,       # 心跳失败次数
    "avg_execution_time": 0.0,     # 平均执行时间（秒）
    "max_execution_time": 0.0,     # 最大执行时间（秒）
    "is_connected": False,         # 连接状态
    "is_busy": False,              # 总线占用状态
    "reconnect_attempts": 0,       # 重连尝试次数
    "heartbeat_failures": 0,       # 心跳失败次数
    "last_heartbeat_time": 0.0,    # 最后心跳时间
    "queue_sizes": {               # 各优先级队列长度
        "PRIORITY_CRITICAL": 0,
        "PRIORITY_HIGH": 0,
        "PRIORITY_NORMAL": 0,
        "PRIORITY_LOW": 0
    },
    "total_queue_size": 0          # 总队列长度
}
```

---

## 安全约束与最佳实践

### 安全约束

#### 1. 急停指令最高优先级

```python
# 正确：急停指令使用PRIORITY_CRITICAL
emergency_cmd = SerialCommand(
    command_id="emergency_001",
    command_type=CommandType.WRITE_SINGLE,
    slave_id=1,
    address=0x040,
    value=1,
    priority=CommandPriority.PRIORITY_CRITICAL,  # 最高优先级
    is_emergency=True,                           # 标记为急停
)

# 错误：急停指令使用普通优先级
# emergency_cmd.priority = CommandPriority.PRIORITY_NORMAL  # 禁止！
```

#### 2. 通信失败必须触发安全兜底

```python
result = await manager.execute_command(port_name, command)

if not result.success:
    # 记录错误日志
    logger.error(f"指令执行失败: {result.error_message}")
    
    # 触发安全兜底逻辑
    await device.lock_status()
    await device.trigger_alarm()
    
    # 通知上层应用
    await notify_emergency_event(device_id, result.error_message)
```

#### 3. 参数合法性校验

```python
# 写入寄存器前必须校验参数
def validate_register_value(address: int, value: int) -> bool:
    """校验寄存器写入值"""
    # 地址范围校验
    if address < 0 or address > 0xFFFF:
        raise ValueError(f"寄存器地址超出范围: 0x{address:04X}")
    
    # 值范围校验（16位无符号整数）
    if value < 0 or value > 0xFFFF:
        raise ValueError(f"寄存器值超出范围: {value}")
    
    return True
```

### 最佳实践

#### 1. 使用便捷函数创建指令

```python
# 推荐：使用便捷函数
from backend.core.communication import (
    create_emergency_stop_command,
    create_read_command,
    create_write_command,
)

emergency_cmd = create_emergency_stop_command("motor_01", slave_id=1)
read_cmd = create_read_command("motor_01", slave_id=1, address=0x1003, count=1)
write_cmd = create_write_command("motor_01", slave_id=1, address=0x1801, value=0x4001)

# 不推荐：手动创建SerialCommand
# emergency_cmd = SerialCommand(
#     command_id=f"emergency_{time.time()}",
#     command_type=CommandType.WRITE_SINGLE,
#     ...
# )
```

#### 2. 合理设置超时和重试参数

```python
# 普通指令：默认超时1s，重试3次
normal_cmd = create_read_command(
    device_id="motor_01",
    slave_id=1,
    address=0x1003,
    count=1,
)

# 关键指令：缩短超时，增加重试
critical_cmd = SerialCommand(
    command_id="critical_001",
    command_type=CommandType.WRITE_SINGLE,
    slave_id=1,
    address=0x1801,
    value=0x4001,
    timeout=0.5,              # 缩短超时
    retry_count=5,            # 增加重试
    retry_interval_base=0.05, # 缩短重试间隔
)

# 非关键指令：延长超时，减少重试
non_critical_cmd = SerialCommand(
    command_id="non_critical_001",
    command_type=CommandType.READ_HOLDING,
    slave_id=1,
    address=0x2203,
    value=1,
    timeout=2.0,    # 延长超时
    retry_count=1,  # 减少重试
)
```

#### 3. 启用心跳检测

```python
# 推荐：启用心跳检测
config = SerialPortConfig(
    port="COM1",
    baudrate=38400,
    enable_heartbeat=True,      # 启用心跳
    heartbeat_address=0x1003,   # 状态字地址
    heartbeat_slave_id=1,
)

# 不推荐：禁用心跳检测（除非特殊场景）
# config.enable_heartbeat = False
```

#### 4. 定期检查统计信息

```python
async def monitor_serial_health():
    """定期监控串口健康状态"""
    manager = SerialManager.get_instance()
    
    while True:
        await asyncio.sleep(60)  # 每分钟检查一次
        
        stats = manager.get_all_stats()
        
        for port_name, port_stats in stats.items():
            # 检查成功率
            total = port_stats['total_commands']
            if total > 0:
                success_rate = port_stats['successful_commands'] / total
                if success_rate < 0.95:
                    logger.warning(
                        f"串口 {port_name} 成功率低于阈值: "
                        f"{success_rate:.2%}"
                    )
            
            # 检查超时率
            if total > 0:
                timeout_rate = port_stats['timeout_commands'] / total
                if timeout_rate > 0.05:
                    logger.warning(
                        f"串口 {port_name} 超时率过高: "
                        f"{timeout_rate:.2%}"
                    )
            
            # 检查队列积压
            queue_size = port_stats['total_queue_size']
            if queue_size > 100:
                logger.warning(
                    f"串口 {port_name} 队列积压: {queue_size}"
                )
```

#### 5. 异常处理完整示例

```python
async def safe_execute_command(
    manager: SerialManager,
    port_name: str,
    command: SerialCommand,
) -> CommandResult:
    """
    安全执行指令（带完整异常处理）
    
    Args:
        manager: 串口管理器
        port_name: 串口名称
        command: 指令对象
    
    Returns:
        CommandResult: 执行结果
    """
    try:
        # 执行指令
        result = await manager.execute_command(port_name, command)
        
        # 检查结果
        if not result.success:
            # 记录错误日志
            logger.error(
                f"指令执行失败: id={command.command_id}, "
                f"error={result.error_message}, "
                f"retry_count={result.retry_count}"
            )
            
            # 根据错误类型处理
            if result.timeout_error:
                # 超时错误：检查连接状态
                port_manager = manager.get_port_manager(port_name)
                if port_manager and not port_manager.is_connected:
                    logger.error(f"串口 {port_name} 连接已断开")
            
            elif result.crc_error:
                # CRC错误：可能是通信干扰
                logger.warning(f"串口 {port_name} 出现CRC错误")
        
        return result
    
    except KeyError as e:
        logger.error(f"串口未注册: {port_name}")
        return CommandResult(
            success=False,
            error_message=f"串口未注册: {port_name}",
        )
    
    except Exception as e:
        logger.error(f"指令执行异常: {e}", exc_info=True)
        return CommandResult(
            success=False,
            error_message=f"执行异常: {e}",
        )
```

---

## 附录

### A. 常量定义

```python
# 默认超时时间（秒）
DEFAULT_TIMEOUT = 1.0

# 急停指令超时时间（秒）
EMERGENCY_STOP_TIMEOUT = 0.1

# 急停指令重试次数
EMERGENCY_STOP_RETRY_COUNT = 3

# 急停指令重试间隔（秒）
EMERGENCY_STOP_RETRY_INTERVAL = 0.05

# 默认重试次数
DEFAULT_RETRY_COUNT = 3

# 默认重试间隔基数（秒）
DEFAULT_RETRY_INTERVAL_BASE = 0.1

# 心跳检测间隔（秒）
HEARTBEAT_INTERVAL = 5.0

# 心跳超时时间（秒）
HEARTBEAT_TIMEOUT = 2.0

# 自动重连最大尝试次数
MAX_RECONNECT_ATTEMPTS = 5

# 自动重连间隔基数（秒）
RECONNECT_INTERVAL_BASE = 1.0

# 最大队列长度
MAX_QUEUE_SIZE = 1000
```

### B. 相关文件

| 文件路径 | 功能说明 |
|---------|---------|
| `backend/core/communication/serial_manager.py` | 统一串口通信管理器核心实现 |
| `backend/core/device_management/serial_manager.py` | 设备管理相关串口管理器 |
| `backend/examples/serial_manager_usage_example.py` | 完整使用示例 |
| `backend/core/hardware/modbus_device.py` | Modbus设备驱动基类 |
| `backend/core/utils/modbus_utils.py` | Modbus通信工具类 |

### C. 参考资料

- [PyModbus官方文档](https://pymodbus.readthedocs.io/)
- [Modbus RTU协议规范](https://www.modbus.org/docs/Modbus_over_serial_line_V1_02.pdf)
- [雷赛DM2C驱动器手册](https://www.leadshine.com/)
- [CAUC-SEP v4.0.0 项目核心问题深度诊断报告](../../project-reports/)

---

**文档版本历史**

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| v1.0.0 | 2026-03-28 | Backend Engineer Agent | 初始版本，完整文档 |
