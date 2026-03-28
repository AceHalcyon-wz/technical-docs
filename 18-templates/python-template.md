# Python 文档注释模板规范

## 📌 元数据
- 文档版本：v1.1.0
- 最后更新：2026-03-28
- 检索标签：#文档模板 #Python #Docstring #类型注解 #PEP8 #FastAPI #PyModbus #代码规范
- 关联模块：后端服务层、设备驱动层、API层
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

> 适用于 CAUC-SEP 项目所有 Python 后端代码（FastAPI + PyModbus 架构）

---

## 一、文件头注释模板

所有 `.py` 文件必须在文件头部添加以下格式的注释：

```python
"""
文件名: <文件名>.py
路径: <项目内相对路径>
功能: <简明扼要的功能描述，不超过100字>
作者: <作者名>
创建日期: <YYYY-MM-DD>
依赖: <主要依赖库及版本，如 PyModbus 3.5+, FastAPI 0.109+>
安全约束: <涉及设备控制、数据安全的文件必须标注安全约束>

修改历史:
    - <YYYY-MM-DD> <作者>: <修改内容简述>
    - <YYYY-MM-DD> <作者>: <修改内容简述>
"""
```

### 示例

```python
"""
文件名: motor_control_service.py
路径: backend/services/motor_control_service.py
功能: 步进电机控制业务逻辑层，处理运动控制、限位校验、PR路径管理
作者: Agent
创建日期: 2026-03-15
依赖: PyModbus 3.5+, FastAPI 0.109+, Pydantic 2.5+
安全约束: 所有运动指令必须先执行软件限位预校验，异常时必须触发安全停机

修改历史:
    - 2026-03-20 Agent: 添加PR路径循环执行功能
    - 2026-03-25 Agent: 优化Modbus通信超时重试机制
"""
```

---

## 二、类注释模板

所有公共类必须使用 Docstring 格式添加注释：

```python
class <ClassName>:
    """
    <类的简明功能描述>。
    
    <详细说明类的职责、设计意图、使用场景>
    
    Attributes:
        <attr_name> (<type>): <属性描述>
        <attr_name> (<type>): <属性描述>
    
    Example:
        >>> <使用示例代码>
    
    安全约束:
        1. <安全约束说明1>
        2. <安全约束说明2>
    
    Note:
        <额外注意事项>
    """
```

### 示例

```python
class MotorControlService:
    """
    步进电机控制核心服务类。
    
    提供电机运动控制、PR路径编程、限位校验、急停执行能力，
    所有方法均集成软件限位二次校验、异常兜底停机逻辑，
    驱动层通信异常时自动触发安全状态锁止。
    
    Attributes:
        _driver (MotorDevice): 电机驱动实例
        _logger (Logger): 日志记录器
        _limit_config (dict): 软件限位配置
    
    Example:
        >>> service = MotorControlService()
        >>> result = service.absolute_move(target_position=10000, speed=500)
        >>> print("执行成功" if result else "执行失败")
    
    安全约束:
        1. 所有运动指令下发前必须执行目标位置预校验
        2. 驱动器处于报警状态时，禁止下发任何运动指令
        3. 通信失败时必须记录错误日志，触发状态锁止
    
    Note:
        该服务类为单例模式，全局共享同一驱动实例
    """
```

---

## 三、函数/方法注释模板

所有公共函数和方法必须使用完整的 Docstring 格式：

```python
def <function_name>(<param1>: <type>, <param2>: <type>) -> <return_type>:
    """
    <函数功能的简明描述>。
    
    <详细说明函数的行为、使用场景、注意事项>
    
    Args:
        <param1>: <参数描述>
        <param2>: <参数描述>
            - <子选项或约束说明>
    
    Returns:
        <return_type>: <返回值描述>
            - <返回值的具体说明>
    
    Raises:
        <ExceptionType>: <异常触发条件>
        <ExceptionType>: <异常触发条件>
    
    Example:
        >>> <使用示例代码>
    
    安全约束:
        1. <安全约束说明>
        2. <安全约束说明>
    
    Note:
        <额外注意事项>
    """
```

### 示例

```python
def absolute_move(
    self, 
    request: MotorMoveRequest, 
    *, 
    ignore_limits: bool = False
) -> bool:
    """
    执行电机绝对定位运动。
    
    将电机移动到指定的脉冲位置，支持速度和加减速参数配置。
    运动指令下发前会自动执行软件限位校验和设备状态检查。
    
    Args:
        request: 电机运动请求模型
            - target_position: 目标脉冲位置，范围0-50000
            - speed: 运动速度，单位脉冲/秒
            - acceleration: 加减速时间，单位ms，默认100
        ignore_limits: 是否忽略软件限位校验，仅急停复位后可用，默认False
    
    Returns:
        bool: 指令执行结果
            - True: 指令成功下发到驱动器
            - False: 指令执行失败
    
    Raises:
        ValueError: 目标位置超出软件限位范围
        ModbusCommunicationError: 与驱动器通信失败
        DeviceAlarmError: 驱动器处于报警状态，拒绝执行运动指令
    
    Example:
        >>> service = MotorControlService()
        >>> req = MotorMoveRequest(target_position=10000, speed=500)
        >>> result = service.absolute_move(req)
        >>> print("运动执行成功" if result else "执行失败")
    
    安全约束:
        1. 运动指令下发前必须执行目标位置预校验，超出限位直接拦截
        2. 驱动器处于报警状态时，禁止下发任何运动指令
        3. 通信失败时必须记录错误日志，触发状态锁止
    
    Note:
        该方法为阻塞调用，会等待驱动器响应确认
    """
```

---

## 四、行内注释规范

### 4.1 基本原则

- 仅注释「为什么这么写」，不重复代码逻辑
- 重点标注：**安全约束**、**硬件通信**特殊处理、**业务规则**、**性能优化**
- 禁止无意义注释，禁止注释与代码逻辑完全重复

### 4.2 注释格式

```python
# <注释内容>
```

### 4.3 使用场景示例

#### 安全约束标注

```python
# 急停指令优先写入，跳过通信队列等待，保障最高优先级
self._modbus_client.write_register(
    address=GLOBAL_EMERGENCY_STOP_REG_ADDR, 
    value=1, 
    priority=0
)

# 限位触发后锁止运动，避免机械撞机
if position > MAX_POSITION_LIMIT:
    self._lock_device_status()
    return False
```

#### 硬件通信特殊处理

```python
# 有符号32位整数高低位转换，适配雷赛DM2C驱动器寄存器格式
position = (high_byte << 16) | low_byte
if position & 0x80000000:
    position -= 0x100000000

# Modbus RTU帧间隔要求，至少3.5个字符时间
time.sleep(0.01)  # 9600波特率下约10ms
```

#### 业务规则说明

```python
# PR路径编号从1开始，0表示手动模式
if pr_path_id == 0:
    raise ValueError("PR路径编号必须大于0")

# 实验数据采集频率限制，避免存储压力过大
if sample_rate > MAX_SAMPLE_RATE:
    sample_rate = MAX_SAMPLE_RATE
    logger.warning(f"采样频率超限，已调整为{MAX_SAMPLE_RATE}")
```

#### 性能优化说明

```python
# 开启SQLite WAL模式，解决单线程锁库问题，提升并发写入性能
self._db.execute("PRAGMA journal_mode=WAL;")

# 大数据量降采样，每10个点取1个，减少渲染压力
downsampled_data = raw_data[::10]
```

---

## 五、特殊标记规范

### 5.1 TODO 标记

```python
# TODO: 2026-04-15 添加PR路径循环执行逻辑 [P1-高]
# TODO: 2026-05-01 实现电机状态WebSocket推送 [P2-中]
```

### 5.2 FIXME 标记

```python
# FIXME: 当前实现存在Modbus通信队列阻塞问题 [P0-紧急]
# FIXME: 内存泄漏风险 - 定时器未正确销毁 [P1-高]
```

### 5.3 HACK 标记

```python
# HACK: 临时绕过驱动器寄存器写入延迟，等待固件修复 [P3-低]
```

### 5.4 SAFETY 标记

```python
# SAFETY: 此处为安全校验逻辑，禁止修改！
# SAFETY: 急停指令必须优先执行，禁止修改执行顺序
```

### 5.5 NOTE 标记

```python
# NOTE: 此处故意不使用缓存，保证数据实时性
# NOTE: 该方法仅在内部调用，外部请使用 public_method()
```

---

## 六、常量定义注释规范

所有常量必须添加注释说明用途、取值依据：

```python
# === 电机控制常量 ===
MOTOR_MAX_POSITION_LIMIT = 50000  # 最大位置限位，单位：脉冲
MOTOR_MIN_POSITION_LIMIT = 0      # 最小位置限位，单位：脉冲
MOTOR_DEFAULT_SPEED = 500         # 默认运动速度，单位：脉冲/秒

# === Modbus通信常量 ===
MODBUS_DEFAULT_BAUDRATE = 9600    # 默认波特率
MODBUS_DEFAULT_TIMEOUT = 1.0      # 默认超时时间，单位：秒
MODBUS_MAX_RETRIES = 3            # 最大重试次数

# === 全局急停寄存器地址 ===
GLOBAL_EMERGENCY_STOP_REG_ADDR = 0x0200  # 全局急停寄存器地址
```

---

## 七、异常类注释规范

自定义异常类必须添加完整的 Docstring：

```python
class DeviceAlarmError(Exception):
    """
    设备报警异常。
    
    当驱动器处于报警状态时抛出，表示设备无法正常执行指令。
    
    Attributes:
        alarm_code (int): 报警代码
        alarm_message (str): 报警描述信息
    
    Example:
        >>> raise DeviceAlarmError(alarm_code=10, alarm_message="过流保护触发")
    """
    
    def __init__(self, alarm_code: int, alarm_message: str):
        """
        初始化设备报警异常。
        
        Args:
            alarm_code: 报警代码，参考驱动器手册
            alarm_message: 报警描述信息
        """
        self.alarm_code = alarm_code
        self.alarm_message = alarm_message
        super().__init__(f"设备报警[{alarm_code}]: {alarm_message}")
```

---

## 八、模块级文档注释

模块文件底部可添加模块级别的使用说明：

```python
"""
模块使用示例
============

基础使用:
    >>> from backend.services.motor_control_service import MotorControlService
    >>> service = MotorControlService()
    >>> service.connect()

执行运动:
    >>> request = MotorMoveRequest(target_position=10000, speed=500)
    >>> result = service.absolute_move(request)

紧急停止:
    >>> service.emergency_stop()

注意事项:
    1. 使用前必须先调用 connect() 建立连接
    2. 所有运动指令会自动执行限位校验
    3. 异常时会自动触发安全停机
"""
```

---

## 九、检查清单

提交代码前请确认：

- [ ] 文件头注释完整，包含功能、作者、依赖、**安全约束**
- [ ] 所有公共类有完整的 Docstring
- [ ] 所有公共方法有完整的 Args/Returns/Raises/Example
- [ ] 行内注释说明「为什么」，不重复代码逻辑
- [ ] 安全相关代码有 **SAFETY** 标记
- [ ] 常量定义有注释说明用途
- [ ] 无冗余注释、无调试代码、无注释掉的代码块

---

## 关联上下文
→ 关联：[typescript-vue-template.md-TypeScript/Vue注释规范](./typescript-vue-template.md)
→ 关联：[security-constraint-template.md-安全约束标注](./security-constraint-template.md)
→ 关联：[api-template.md-API文档模板](./api-template.md)
→ 关联：[document-quality-checklist.md-文档质量检查](./document-quality-checklist.md)
