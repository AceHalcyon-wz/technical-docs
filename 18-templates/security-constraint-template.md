## 📌 元数据
- 文档版本：v1.1.0
- 最后更新：2026-03-28
- 检索标签：#文档模板 #安全约束 #异常处理 #急停机制 #审计日志 #设备控制 #参数校验 #限位保护
- 关联模块：安全防护体系、核心模块、开发指南
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

# 安全约束标注模板规范

> 适用于 CAUC-SEP 项目所有涉及设备控制、数据安全的代码

---

## 一、安全约束标注格式

### 1.1 文件级安全约束

在文件头注释中标注：

```python
"""
安全约束: <安全约束简述>

安全规则:
    1. <安全规则1>
    2. <安全规则2>
    3. <安全规则3>
"""
```

**示例：**

```python
"""
文件名: motor_control_service.py
路径: backend/services/motor_control_service.py
功能: 步进电机控制业务逻辑层

安全约束: 所有运动指令必须先执行软件限位预校验，异常时必须触发安全停机

安全规则:
    1. 运动指令下发前必须执行目标位置预校验，超出限位直接拦截
    2. 驱动器处于报警状态时，禁止下发任何运动指令
    3. 通信失败时必须记录错误日志，触发状态锁止
    4. 急停指令必须具有最高执行优先级，不可被其他操作阻塞
"""
```

### 1.2 函数级安全约束

在函数 Docstring 中标注：

```python
def some_function():
    """
    <函数描述>

    安全约束:
        1. <安全约束1>
        2. <安全约束2>

    异常兜底:
        <异常时的兜底处理逻辑>
    """
```

**示例：**

```python
def absolute_move(self, request: MotorMoveRequest) -> bool:
    """
    执行电机绝对定位运动。

    安全约束:
        1. 运动指令下发前必须执行目标位置预校验，超出限位直接拦截
        2. 驱动器处于报警状态时，禁止下发任何运动指令
        3. 通信失败时必须记录错误日志，触发状态锁止

    异常兜底:
        - 参数非法：抛出 ValueError，记录警告日志
        - 设备报警：抛出 DeviceAlarmError，拒绝执行
        - 通信失败：触发安全停机，锁止设备状态
    """
```

### 1.3 行内安全约束标记

使用 **`SAFETY`** 标记：

```python
# SAFETY: 急停指令必须优先执行，禁止修改执行顺序
# SAFETY: 此处为安全校验逻辑，禁止修改！
# SAFETY: 限位触发后必须锁止，避免机械撞机
```

---

## 二、兜底逻辑说明模板

### 2.1 异常兜底处理模板

```python
def critical_operation():
    """
    <函数描述>

    异常兜底:
        <异常类型1>:
            - 处理方式: <具体处理逻辑>
            - 状态变更: <状态如何变更>
            - 日志记录: <日志级别和内容>

        <异常类型2>:
            - 处理方式: <具体处理逻辑>
            - 状态变更: <状态如何变更>
            - 日志记录: <日志级别和内容>
    """
    try:
        # 正常逻辑
        pass
    except CommunicationError as e:
        # 兜底处理：通信失败
        self._lock_device_status()  # 状态变更：锁止设备
        self._logger.error(f"通信失败，触发安全停机: {e}", exc_info=True)  # 日志记录
        return False
    except DeviceAlarmError as e:
        # 兜底处理：设备报警
        self._logger.warning(f"设备报警，拒绝执行: {e}")  # 日志记录
        raise
```

### 2.2 完整兜底逻辑示例

```python
def execute_device_command(self, command: DeviceCommand) -> CommandResult:
    """
    执行设备控制指令。

    安全约束:
        1. 所有指令执行前必须校验设备连接状态
        2. 高危指令必须进行二次确认
        3. 执行失败必须触发安全回退

    异常兜底:
        DeviceNotConnectedError:
            - 处理方式: 拒绝执行，返回错误结果
            - 状态变更: 无
            - 日志记录: WARNING级别，记录设备ID和指令类型

        CommandTimeoutError:
            - 处理方式: 重试3次，失败后触发安全停机
            - 状态变更: 设备状态置为 ERROR
            - 日志记录: ERROR级别，记录超时详情和重试次数

        DeviceAlarmError:
            - 处理方式: 立即停止当前操作，触发报警通知
            - 状态变更: 设备状态置为 ALARM
            - 日志记录: ERROR级别，记录报警代码和描述

        UnknownError:
            - 处理方式: 触发全局安全停机
            - 状态变更: 设备状态置为 LOCKED
            - 日志记录: FATAL级别，记录完整堆栈信息
    """
    # 前置校验：设备连接状态
    if not self._is_connected():
        self._logger.warning(
            f"设备未连接，拒绝执行指令: device_id={self.device_id}, command={command.type}"
        )
        return CommandResult(success=False, error="设备未连接")

    # 高危指令二次确认
    if command.is_dangerous():
        if not self._confirm_dangerous_operation(command):
            self._logger.info(f"高危指令被用户取消: {command.type}")
            return CommandResult(success=False, error="用户取消操作")

    try:
        # 执行指令
        result = self._execute_internal(command)
        self._logger.info(f"指令执行成功: {command.type}")
        return result

    except CommandTimeoutError as e:
        # 兜底处理：超时重试
        self._logger.error(f"指令执行超时，开始重试: {e}")
        for attempt in range(3):
            try:
                time.sleep(2 ** attempt)  # 指数退避
                result = self._execute_internal(command)
                self._logger.info(f"重试成功，第{attempt + 1}次")
                return result
            except CommandTimeoutError:
                continue

        # 重试失败，触发安全停机
        self._logger.error("重试失败，触发安全停机")
        self._set_device_status(DeviceStatus.ERROR)
        self._emergency_stop()
        return CommandResult(success=False, error="通信超时，已触发安全停机")

    except DeviceAlarmError as e:
        # 兜底处理：设备报警
        self._logger.error(f"设备报警: code={e.alarm_code}, msg={e.alarm_message}")
        self._set_device_status(DeviceStatus.ALARM)
        self._notify_alarm(e.alarm_code, e.alarm_message)
        return CommandResult(success=False, error=f"设备报警: {e.alarm_message}")

    except Exception as e:
        # 兜底处理：未知异常
        self._logger.fatal(f"未知异常，触发全局安全停机: {e}", exc_info=True)
        self._set_device_status(DeviceStatus.LOCKED)
        self._emergency_stop()
        return CommandResult(success=False, error="系统异常，已触发安全停机")
```

---

## 三、异常处理说明模板

### 3.1 异常分级处理模板

```python
"""
异常分级处理规范:

FATAL（致命）:
    - 触发条件: 系统级错误、不可恢复的硬件故障
    - 处理方式: 全局安全停机，锁止所有设备
    - 日志级别: FATAL
    - 用户通知: 立即弹窗告警，要求人工介入

ERROR（错误）:
    - 触发条件: 设备通信失败、指令执行失败
    - 处理方式: 单设备安全停机，记录详细日志
    - 日志级别: ERROR
    - 用户通知: 错误提示，提供重试选项

WARNING（警告）:
    - 触发条件: 参数接近限位、设备状态异常
    - 处理方式: 记录日志，继续执行但标记风险
    - 日志级别: WARNING
    - 用户通知: 警告提示，不阻断操作

INFO（信息）:
    - 触发条件: 正常操作日志、状态变更
    - 处理方式: 记录日志
    - 日志级别: INFO
    - 用户通知: 无
"""
```

### 3.2 异常处理代码模板

```python
from enum import Enum
from typing import Optional, Callable
import logging


class ErrorLevel(Enum):
    """错误级别枚举"""
    FATAL = "fatal"
    ERROR = "error"
    WARNING = "warning"
    INFO = "info"


class SafetyErrorHandler:
    """
    安全错误处理器。

    提供统一的异常分级处理、日志记录、安全兜底能力。

    安全约束:
        1. FATAL级别错误必须触发全局安全停机
        2. ERROR级别错误必须触发单设备安全停机
        3. 所有异常必须记录完整日志，包含堆栈信息
    """

    def __init__(self, logger: logging.Logger):
        self._logger = logger
        self._fatal_handlers: list[Callable] = []
        self._error_handlers: list[Callable] = []

    def register_fatal_handler(self, handler: Callable) -> None:
        """
        注册FATAL级别处理器。

        Args:
            handler: 处理函数，无参数，无返回值
        """
        self._fatal_handlers.append(handler)

    def handle_error(
        self,
        error: Exception,
        level: ErrorLevel,
        context: Optional[dict] = None
    ) -> None:
        """
        处理异常。

        Args:
            error: 异常对象
            level: 错误级别
            context: 上下文信息

        安全约束:
            1. FATAL级别必须触发全局安全停机
            2. 所有异常必须记录完整日志
        """
        context = context or {}
        error_info = {
            "error_type": type(error).__name__,
            "error_message": str(error),
            "context": context
        }

        if level == ErrorLevel.FATAL:
            # FATAL: 记录完整堆栈，触发全局安全停机
            self._logger.fatal(
                f"[FATAL] 系统致命错误: {error}",
                extra=error_info,
                exc_info=True
            )
            self._trigger_fatal_handlers()

        elif level == ErrorLevel.ERROR:
            # ERROR: 记录详细日志，触发单设备安全停机
            self._logger.error(
                f"[ERROR] 设备错误: {error}",
                extra=error_info,
                exc_info=True
            )
            self._trigger_error_handlers()

        elif level == ErrorLevel.WARNING:
            # WARNING: 记录警告日志
            self._logger.warning(
                f"[WARNING] 操作警告: {error}",
                extra=error_info
            )

        else:
            # INFO: 记录信息日志
            self._logger.info(
                f"[INFO] 操作信息: {error}",
                extra=error_info
            )

    def _trigger_fatal_handlers(self) -> None:
        """
        触发FATAL级别处理器。

        安全约束:
            执行失败不抛出异常，确保所有处理器都被调用
        """
        for handler in self._fatal_handlers:
            try:
                handler()
            except Exception as e:
                self._logger.error(f"FATAL处理器执行失败: {e}")

    def _trigger_error_handlers(self) -> None:
        """触发ERROR级别处理器。"""
        for handler in self._error_handlers:
            try:
                handler()
            except Exception as e:
                self._logger.error(f"ERROR处理器执行失败: {e}")
```

---

## 四、安全校验代码模板

### 4.1 参数校验模板

```python
def validate_motor_params(
    target_position: int,
    speed: int,
    acceleration: Optional[int] = None
) -> None:
    """
    校验电机运动参数。

    Args:
        target_position: 目标位置
        speed: 运动速度
        acceleration: 加减速时间

    Raises:
        ValueError: 参数非法

    安全约束:
        1. 所有参数必须进行范围校验
        2. 非法参数必须抛出明确异常
    """
    # 位置范围校验
    if not (MOTOR_MIN_POSITION <= target_position <= MOTOR_MAX_POSITION):
        raise ValueError(
            f"目标位置 {target_position} 超出范围 "
            f"[{MOTOR_MIN_POSITION}, {MOTOR_MAX_POSITION}]"
        )

    # 速度范围校验
    if not (MOTOR_MIN_SPEED <= speed <= MOTOR_MAX_SPEED):
        raise ValueError(
            f"运动速度 {speed} 超出范围 "
            f"[{MOTOR_MIN_SPEED}, {MOTOR_MAX_SPEED}]"
        )

    # 加速度范围校验（可选参数）
    if acceleration is not None:
        if not (MOTOR_MIN_ACCELERATION <= acceleration <= MOTOR_MAX_ACCELERATION):
            raise ValueError(
                f"加减速时间 {acceleration} 超出范围 "
                f"[{MOTOR_MIN_ACCELERATION}, {MOTOR_MAX_ACCELERATION}]"
            )
```

### 4.2 限位校验模板

```python
def check_position_limits(
    target_position: int,
    limit_config: LimitConfig,
    *,
    allow_override: bool = False
) -> bool:
    """
    校验目标位置是否在软件限位范围内。

    Args:
        target_position: 目标位置
        limit_config: 限位配置
        allow_override: 是否允许覆盖限位校验

    Returns:
        bool: 是否在限位范围内

    安全约束:
        1. 限位校验不可被绕过（除非明确允许）
        2. 超限位必须记录日志
    """
    # SAFETY: 限位校验逻辑，禁止修改！
    if allow_override:
        # 仅在明确允许时跳过校验
        logging.warning(
            f"限位校验已跳过: target_position={target_position}"
        )
        return True

    min_limit = limit_config.min_position
    max_limit = limit_config.max_position

    if not (min_limit <= target_position <= max_limit):
        logging.error(
            f"目标位置超限: target_position={target_position}, "
            f"limit=[{min_limit}, {max_limit}]"
        )
        return False

    return True
```

### 4.3 设备状态校验模板

```python
def check_device_ready(device: Device) -> tuple[bool, str]:
    """
    检查设备是否就绪。

    Args:
        device: 设备实例

    Returns:
        tuple[bool, str]: (是否就绪, 原因说明)

    安全约束:
        1. 设备未连接时禁止执行任何操作
        2. 设备报警时禁止执行运动指令
    """
    # 连接状态检查
    if not device.is_connected:
        return False, "设备未连接"

    # 报警状态检查
    if device.alarm_code != 0:
        return False, f"设备处于报警状态: code={device.alarm_code}"

    # 运动状态检查（可选）
    if device.is_moving:
        return False, "设备正在运动中"

    return True, "设备就绪"
```

---

## 五、急停机制模板

### 5.1 急停函数模板

```python
def emergency_stop(self, *, reason: str = "用户触发") -> bool:
    """
    执行紧急停止。

    Args:
        reason: 急停原因

    Returns:
        bool: 执行结果

    安全约束:
        1. 急停指令具有最高执行优先级
        2. 急停必须立即执行，不可被阻塞
        3. 急停后必须锁止设备状态
        4. 急停操作必须记录审计日志

    异常兜底:
        通信失败: 仍返回True，但记录ERROR日志
    """
    # SAFETY: 急停指令优先写入，跳过通信队列等待
    self._logger.critical(f"[急停触发] 原因: {reason}")

    try:
        # 立即发送急停指令，最高优先级
        self._modbus_client.write_register(
            address=GLOBAL_EMERGENCY_STOP_REG_ADDR,
            value=1,
            priority=0  # 最高优先级
        )

        # 锁止设备状态
        self._lock_device_status()

        # 记录审计日志
        self._audit_log.record(
            action="emergency_stop",
            reason=reason,
            timestamp=datetime.now()
        )

        self._logger.info("急停指令执行成功")
        return True

    except CommunicationError as e:
        # 兜底处理：通信失败仍返回成功，但记录错误
        self._logger.error(f"急停指令发送失败: {e}")
        self._lock_device_status()  # 仍然锁止状态
        return True  # SAFETY: 急停始终返回成功，避免上层重试
```

### 5.2 急停状态恢复模板

```python
def reset_emergency_stop(self) -> bool:
    """
    复位急停状态。

    Returns:
        bool: 复位结果

    安全约束:
        1. 复位前必须确认设备安全
        2. 复位后必须重新校准限位
        3. 复位操作需要二次确认
    """
    # 检查设备是否仍处于危险状态
    if self._is_device_in_danger():
        self._logger.error("设备仍处于危险状态，拒绝复位")
        return False

    try:
        # 发送复位指令
        self._modbus_client.write_register(
            address=GLOBAL_EMERGENCY_STOP_REG_ADDR,
            value=0
        )

        # 解除状态锁止
        self._unlock_device_status()

        # 重新校准限位
        self._recalibrate_limits()

        self._logger.info("急停状态复位成功")
        return True

    except CommunicationError as e:
        self._logger.error(f"急停复位失败: {e}")
        return False
```

---

## 六、审计日志模板

### 6.1 审计日志记录模板

```python
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
import json


class AuditAction(Enum):
    """审计动作类型"""
    EMERGENCY_STOP = "emergency_stop"
    DEVICE_MOVE = "device_move"
    LIMIT_OVERRIDE = "limit_override"
    ALARM_RESET = "alarm_reset"
    CONFIG_CHANGE = "config_change"


@dataclass
class AuditRecord:
    """审计记录"""
    action: AuditAction
    timestamp: datetime
    user_id: str
    device_id: str
    details: dict
    result: str

    def to_json(self) -> str:
        """转换为JSON字符串"""
        return json.dumps({
            "action": self.action.value,
            "timestamp": self.timestamp.isoformat(),
            "user_id": self.user_id,
            "device_id": self.device_id,
            "details": self.details,
            "result": self.result
        })


class AuditLogger:
    """
    审计日志记录器。

    安全约束:
        1. 所有高危操作必须记录审计日志
        2. 审计日志不可篡改
        3. 审计日志必须持久化存储
    """

    def record(
        self,
        action: AuditAction,
        user_id: str,
        device_id: str,
        details: dict,
        result: str
    ) -> None:
        """
        记录审计日志。

        Args:
            action: 动作类型
            user_id: 用户ID
            device_id: 设备ID
            details: 操作详情
            result: 操作结果
        """
        record = AuditRecord(
            action=action,
            timestamp=datetime.now(),
            user_id=user_id,
            device_id=device_id,
            details=details,
            result=result
        )

        # 持久化存储
        self._save_to_database(record)

        # 同时输出到日志
        self._logger.info(f"[AUDIT] {record.to_json()}")
```

---

## 七、检查清单

编写安全相关代码前请确认：

- [ ] 文件头注释包含安全约束说明
- [ ] 函数 Docstring 包含安全约束和异常兜底说明
- [ ] 关键安全代码使用 **`SAFETY`** 标记
- [ ] 所有异常有完整的兜底处理逻辑
- [ ] 高危操作有二次确认机制
- [ ] 急停指令具有最高优先级
- [ ] 所有安全相关操作有审计日志
- [ ] 参数校验完整，无遗漏
- [ ] 限位校验不可被绕过
- [ ] 设备状态检查完整

---

## 关联上下文

→ 关联：[13-security-protection-急停设计](../13-security-protection/emergency-stop-design.md)
→ 关联：[13-security-protection-限位保护](../13-security-protection/limit-protection/limit-implementation.md)
→ 关联：[13-security-protection-异常处理](../13-security-protection/exception-handling/handling-logic.md)
→ 关联：[18-templates-Python模板](python-template.md)
→ 关联：[09-development-guide-代码规范](../09-development-guide/code-standards.md)
