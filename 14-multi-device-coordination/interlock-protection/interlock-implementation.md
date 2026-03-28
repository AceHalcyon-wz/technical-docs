# 互锁实现

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#设备控制 #互锁实现 #InterlockState #InterlockMonitor #InterlockManager
- 关联模块：[14-multi-device-coordination/interlock-protection/README.md](./README.md)、[interlock-rules.md](./interlock-rules.md)
- 适用范围：CAUC-SEP项目设备互锁保护状态机与检查器实现

## 文档导航

- **[README.md](./README.md)** - 互锁保护概述
- **[interlock-rules.md](./interlock-rules.md)** - 互锁规则定义
- **[interlock-implementation.md](./interlock-implementation.md)** - 互锁实现（当前文档）

---

## 目录

- [互锁状态机设计](#互锁状态机设计)
  - [状态定义](#状态定义)
  - [状态转换规则](#状态转换规则)
  - [状态监控机制](#状态监控机制)
- [互锁保护完整实现](#互锁保护完整实现)
  - [互锁规则配置模块](#互锁规则配置模块)
  - [互锁检查器实现](#互锁检查器实现)
  - [互锁管理器实现](#互锁管理器实现)

---

## 互锁状态机设计

### 状态定义

```python
# backend/services/interlock/interlock_state_machine.py

"""
文件名: interlock_state_machine.py
路径: backend/services/interlock/interlock_state_machine.py
功能: 互锁状态机核心实现
作者: Agent
创建日期: 2026-03-28
"""

from enum import Enum
from typing import Dict, Any, List, Optional, Callable
from dataclasses import dataclass, field
import time


class InterlockState(Enum):
    """
    互锁状态枚举
    
    状态说明:
    - UNLOCKED: 解锁状态，允许所有操作
    - LOCKED: 锁定状态，禁止特定操作
    - ALARM: 报警状态，需要人工干预
    - EMERGENCY_STOP: 急停状态，所有操作禁止
    """
    UNLOCKED = "unlocked"
    LOCKED = "locked"
    ALARM = "alarm"
    EMERGENCY_STOP = "emergency_stop"


class InterlockEventType(Enum):
    """互锁事件类型枚举"""
    LOCK_TRIGGER = "lock_trigger"           # 互锁触发
    LOCK_RELEASE = "lock_release"           # 互锁释放
    ALARM_TRIGGER = "alarm_trigger"         # 报警触发
    ALARM_CLEAR = "alarm_clear"             # 报警清除
    EMERGENCY_STOP_TRIGGER = "emergency_stop_trigger"  # 急停触发
    EMERGENCY_STOP_RESET = "emergency_stop_reset"      # 急停复位
    STATE_CHANGE = "state_change"           # 状态变更


@dataclass
class InterlockEvent:
    """
    互锁事件
    
    Attributes:
        event_id: 事件ID
        event_type: 事件类型
        device_id: 设备ID
        trigger_rule: 触发规则ID
        timestamp: 时间戳
        message: 事件消息
        previous_state: 前一状态
        current_state: 当前状态
        metadata: 元数据
    """
    event_id: str
    event_type: InterlockEventType
    device_id: str
    trigger_rule: str
    timestamp: int
    message: str
    previous_state: Optional[InterlockState] = None
    current_state: Optional[InterlockState] = None
    metadata: Dict[str, Any] = field(default_factory=dict)


@dataclass
class InterlockStateInfo:
    """
    互锁状态信息
    
    Attributes:
        state: 当前状态
        lock_reason: 锁定原因
        lock_time: 锁定时间
        trigger_rule: 触发规则
        retry_count: 重试次数
        last_update_time: 最后更新时间
    """
    state: InterlockState
    lock_reason: Optional[str] = None
    lock_time: Optional[float] = None
    trigger_rule: Optional[str] = None
    retry_count: int = 0
    last_update_time: float = field(default_factory=time.time)
```

### 状态转换规则

```python
# backend/services/interlock/interlock_state_transition.py

"""
文件名: interlock_state_transition.py
路径: backend/services/interlock/interlock_state_transition.py
功能: 互锁状态转换规则定义
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Tuple, Optional
from dataclasses import dataclass

from backend.services.interlock.interlock_state_machine import (
    InterlockState,
    InterlockEventType,
)


@dataclass
class StateTransition:
    """
    状态转换规则
    
    Attributes:
        from_state: 源状态
        to_state: 目标状态
        event_type: 触发事件类型
        condition: 转换条件（可选）
        action: 转换动作（可选）
    """
    from_state: InterlockState
    to_state: InterlockState
    event_type: InterlockEventType
    condition: Optional[str] = None
    action: Optional[str] = None


# 状态转换规则表
STATE_TRANSITIONS: Dict[Tuple[InterlockState, InterlockEventType], InterlockState] = {
    # 从UNLOCKED状态的转换
    (InterlockState.UNLOCKED, InterlockEventType.LOCK_TRIGGER): InterlockState.LOCKED,
    (InterlockState.UNLOCKED, InterlockEventType.ALARM_TRIGGER): InterlockState.ALARM,
    (InterlockState.UNLOCKED, InterlockEventType.EMERGENCY_STOP_TRIGGER): InterlockState.EMERGENCY_STOP,
    
    # 从LOCKED状态的转换
    (InterlockState.LOCKED, InterlockEventType.LOCK_RELEASE): InterlockState.UNLOCKED,
    (InterlockState.LOCKED, InterlockEventType.ALARM_TRIGGER): InterlockState.ALARM,
    (InterlockState.LOCKED, InterlockEventType.EMERGENCY_STOP_TRIGGER): InterlockState.EMERGENCY_STOP,
    
    # 从ALARM状态的转换
    (InterlockState.ALARM, InterlockEventType.ALARM_CLEAR): InterlockState.LOCKED,
    (InterlockState.ALARM, InterlockEventType.EMERGENCY_STOP_TRIGGER): InterlockState.EMERGENCY_STOP,
    
    # 从EMERGENCY_STOP状态的转换
    (InterlockState.EMERGENCY_STOP, InterlockEventType.EMERGENCY_STOP_RESET): InterlockState.LOCKED,
}


class StateTransitionEngine:
    """
    状态转换引擎
    
    根据当前状态和事件类型，确定目标状态。
    """
    
    def __init__(self) -> None:
        """初始化状态转换引擎"""
        self._transitions = STATE_TRANSITIONS
    
    def get_next_state(
        self,
        current_state: InterlockState,
        event_type: InterlockEventType
    ) -> Optional[InterlockState]:
        """
        获取下一状态
        
        Args:
            current_state: 当前状态
            event_type: 事件类型
        
        Returns:
            目标状态，如果转换无效返回None
        """
        key = (current_state, event_type)
        return self._transitions.get(key)
    
    def is_valid_transition(
        self,
        from_state: InterlockState,
        to_state: InterlockState,
        event_type: InterlockEventType
    ) -> bool:
        """
        检查状态转换是否有效
        
        Args:
            from_state: 源状态
            to_state: 目标状态
            event_type: 事件类型
        
        Returns:
            转换是否有效
        """
        next_state = self.get_next_state(from_state, event_type)
        return next_state == to_state
    
    def get_allowed_events(
        self,
        current_state: InterlockState
    ) -> list[InterlockEventType]:
        """
        获取当前状态下允许的事件类型
        
        Args:
            current_state: 当前状态
        
        Returns:
            允许的事件类型列表
        """
        allowed = []
        for (state, event_type), _ in self._transitions.items():
            if state == current_state:
                allowed.append(event_type)
        return allowed
```

### 状态监控机制

```python
# backend/services/interlock/interlock_monitor.py

"""
文件名: interlock_monitor.py
路径: backend/services/interlock/interlock_monitor.py
功能: 互锁状态监控服务
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Any, List, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import time
import threading
from collections import deque

from backend.services.interlock.interlock_state_machine import (
    InterlockState,
    InterlockEventType,
    InterlockEvent,
    InterlockStateInfo,
)
from backend.services.interlock.interlock_state_transition import StateTransitionEngine


class MonitorAlertLevel(Enum):
    """监控告警级别"""
    INFO = "info"
    WARNING = "warning"
    ERROR = "error"
    CRITICAL = "critical"


@dataclass
class MonitorAlert:
    """
    监控告警
    
    Attributes:
        alert_id: 告警ID
        level: 告警级别
        device_id: 设备ID
        message: 告警消息
        timestamp: 时间戳
        state: 相关状态
        acknowledged: 是否已确认
    """
    alert_id: str
    level: MonitorAlertLevel
    device_id: str
    message: str
    timestamp: int
    state: InterlockState
    acknowledged: bool = False


class InterlockMonitor:
    """
    互锁状态监控器
    
    实时监控设备互锁状态，生成告警，记录事件历史。
    """
    
    def __init__(
        self,
        device_id: str,
        max_event_history: int = 1000,
        max_alert_history: int = 100
    ) -> None:
        """
        初始化互锁状态监控器
        
        Args:
            device_id: 设备ID
            max_event_history: 最大事件历史记录数
            max_alert_history: 最大告警历史记录数
        """
        self._device_id = device_id
        self._transition_engine = StateTransitionEngine()
        
        self._state_info = InterlockStateInfo(state=InterlockState.UNLOCKED)
        self._event_history: deque[InterlockEvent] = deque(maxlen=max_event_history)
        self._alert_history: deque[MonitorAlert] = deque(maxlen=max_alert_history)
        
        self._state_callbacks: List[Callable[[InterlockState, InterlockState], None]] = []
        self._alert_callbacks: List[Callable[[MonitorAlert], None]] = []
        
        self._lock = threading.Lock()
    
    def register_state_callback(
        self,
        callback: Callable[[InterlockState, InterlockState], None]
    ) -> None:
        """
        注册状态变更回调
        
        Args:
            callback: 回调函数，参数为(旧状态, 新状态)
        """
        with self._lock:
            self._state_callbacks.append(callback)
    
    def register_alert_callback(
        self,
        callback: Callable[[MonitorAlert], None]
    ) -> None:
        """
        注册告警回调
        
        Args:
            callback: 回调函数
        """
        with self._lock:
            self._alert_callbacks.append(callback)
    
    def process_event(
        self,
        event_type: InterlockEventType,
        trigger_rule: str = "",
        message: str = "",
        metadata: Optional[Dict[str, Any]] = None
    ) -> InterlockEvent:
        """
        处理互锁事件
        
        Args:
            event_type: 事件类型
            trigger_rule: 触发规则ID
            message: 事件消息
            metadata: 元数据
        
        Returns:
            互锁事件对象
        """
        with self._lock:
            current_time = int(time.time() * 1000)
            previous_state = self._state_info.state
            
            # 获取目标状态
            next_state = self._transition_engine.get_next_state(
                previous_state, event_type
            )
            
            if next_state is None:
                # 无效的状态转换
                return InterlockEvent(
                    event_id=f"{self._device_id}_{current_time}",
                    event_type=event_type,
                    device_id=self._device_id,
                    trigger_rule=trigger_rule,
                    timestamp=current_time,
                    message=f"无效的状态转换: {previous_state.value} -> {event_type.value}",
                    previous_state=previous_state,
                    current_state=previous_state,
                    metadata=metadata or {}
                )
            
            # 更新状态
            self._state_info.state = next_state
            self._state_info.last_update_time = time.time()
            
            if next_state == InterlockState.LOCKED:
                self._state_info.lock_reason = message
                self._state_info.lock_time = time.time()
                self._state_info.trigger_rule = trigger_rule
            elif next_state == InterlockState.UNLOCKED:
                self._state_info.lock_reason = None
                self._state_info.lock_time = None
                self._state_info.trigger_rule = None
                self._state_info.retry_count = 0
            
            # 创建事件
            event = InterlockEvent(
                event_id=f"{self._device_id}_{current_time}",
                event_type=event_type,
                device_id=self._device_id,
                trigger_rule=trigger_rule,
                timestamp=current_time,
                message=message,
                previous_state=previous_state,
                current_state=next_state,
                metadata=metadata or {}
            )
            
            # 记录事件
            self._event_history.append(event)
            
            # 生成告警
            self._check_and_generate_alert(event)
            
            # 触发回调
            for callback in self._state_callbacks:
                try:
                    callback(previous_state, next_state)
                except Exception:
                    pass
        
        return event
    
    def _check_and_generate_alert(self, event: InterlockEvent) -> None:
        """检查并生成告警"""
        alert_level = None
        
        if event.event_type == InterlockEventType.EMERGENCY_STOP_TRIGGER:
            alert_level = MonitorAlertLevel.CRITICAL
        elif event.event_type == InterlockEventType.ALARM_TRIGGER:
            alert_level = MonitorAlertLevel.ERROR
        elif event.event_type == InterlockEventType.LOCK_TRIGGER:
            alert_level = MonitorAlertLevel.WARNING
        elif event.current_state == InterlockState.ALARM:
            alert_level = MonitorAlertLevel.ERROR
        elif event.current_state == InterlockState.EMERGENCY_STOP:
            alert_level = MonitorAlertLevel.CRITICAL
        
        if alert_level:
            alert = MonitorAlert(
                alert_id=f"alert_{event.event_id}",
                level=alert_level,
                device_id=self._device_id,
                message=event.message,
                timestamp=event.timestamp,
                state=event.current_state
            )
            
            self._alert_history.append(alert)
            
            # 触发告警回调
            for callback in self._alert_callbacks:
                try:
                    callback(alert)
                except Exception:
                    pass
    
    def get_current_state(self) -> InterlockState:
        """
        获取当前互锁状态
        
        Returns:
            当前互锁状态
        """
        with self._lock:
            return self._state_info.state
    
    def get_state_info(self) -> InterlockStateInfo:
        """
        获取状态详细信息
        
        Returns:
            状态详细信息
        """
        with self._lock:
            return InterlockStateInfo(
                state=self._state_info.state,
                lock_reason=self._state_info.lock_reason,
                lock_time=self._state_info.lock_time,
                trigger_rule=self._state_info.trigger_rule,
                retry_count=self._state_info.retry_count,
                last_update_time=self._state_info.last_update_time
            )
    
    def get_event_history(self, limit: int = 100) -> List[InterlockEvent]:
        """
        获取事件历史
        
        Args:
            limit: 返回记录数量限制
        
        Returns:
            事件历史列表
        """
        with self._lock:
            return list(self._event_history)[-limit:]
    
    def get_alert_history(self, limit: int = 50) -> List[MonitorAlert]:
        """
        获取告警历史
        
        Args:
            limit: 返回记录数量限制
        
        Returns:
            告警历史列表
        """
        with self._lock:
            return list(self._alert_history)[-limit:]
    
    def increment_retry_count(self) -> int:
        """
        增加重试计数
        
        Returns:
            当前重试次数
        """
        with self._lock:
            self._state_info.retry_count += 1
            return self._state_info.retry_count
    
    def acknowledge_alert(self, alert_id: str) -> bool:
        """
        确认告警
        
        Args:
            alert_id: 告警ID
        
        Returns:
            是否成功确认
        """
        with self._lock:
            for alert in self._alert_history:
                if alert.alert_id == alert_id:
                    alert.acknowledged = True
                    return True
            return False
```

---

## 互锁保护完整实现

### 互锁规则配置模块

```python
# backend/config/interlock_config.py

"""
文件名: interlock_config.py
路径: backend/config/interlock_config.py
功能: 互锁规则配置管理
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Any, List
from pydantic import BaseModel, Field
from enum import Enum


class InterlockPriority(str, Enum):
    """互锁优先级"""
    P0 = "P0"  # 最高优先级
    P1 = "P1"  # 高优先级
    P2 = "P2"  # 中优先级
    P3 = "P3"  # 低优先级


class InterlockRuleConfig(BaseModel):
    """
    互锁规则配置
    
    Attributes:
        rule_id: 规则ID
        rule_name: 规则名称
        description: 规则描述
        priority: 优先级
        check_condition: 检查条件
        check_devices: 检查设备列表
        error_message: 错误信息
        resolution: 解决建议
        safety_impact: 安全影响说明
        enabled: 是否启用
    """
    rule_id: str = Field(..., description="规则ID")
    rule_name: str = Field(..., description="规则名称")
    description: str = Field(..., description="规则描述")
    priority: InterlockPriority = Field(default=InterlockPriority.P2, description="优先级")
    check_condition: str = Field(default="", description="检查条件表达式")
    check_devices: List[str] = Field(default_factory=list, description="检查设备列表")
    error_message: str = Field(..., description="错误信息")
    resolution: str = Field(..., description="解决建议")
    safety_impact: str = Field(default="", description="安全影响说明")
    enabled: bool = Field(default=True, description="是否启用")


class InterlockConfigManager:
    """
    互锁规则配置管理器
    
    管理所有互锁规则的配置，提供规则查询、启用/禁用功能。
    """
    
    def __init__(self) -> None:
        """初始化互锁规则配置管理器"""
        self._rules: Dict[str, InterlockRuleConfig] = {}
        self._load_default_rules()
    
    def _load_default_rules(self) -> None:
        """加载默认互锁规则"""
        from backend.constants.interlock_rules import (
            INTERLOCK_RULE_COLLECT_NO_MOTION,
            INTERLOCK_RULE_COLLECT_NO_TEMP_CHANGE,
            INTERLOCK_RULE_TEMP_CHANGE_NO_MEASUREMENT,
            INTERLOCK_RULE_TEMP_STABILITY,
            INTERLOCK_RULE_MULTI_MOTOR_LINKAGE,
            INTERLOCK_RULE_MOTOR_MOTION_MUTEX,
        )
        
        default_rules = [
            INTERLOCK_RULE_COLLECT_NO_MOTION,
            INTERLOCK_RULE_COLLECT_NO_TEMP_CHANGE,
            INTERLOCK_RULE_TEMP_CHANGE_NO_MEASUREMENT,
            INTERLOCK_RULE_TEMP_STABILITY,
            INTERLOCK_RULE_MULTI_MOTOR_LINKAGE,
            INTERLOCK_RULE_MOTOR_MOTION_MUTEX,
        ]
        
        for rule_dict in default_rules:
            rule = InterlockRuleConfig(
                rule_id=rule_dict["rule_id"],
                rule_name=rule_dict["rule_name"],
                description=rule_dict.get("description", ""),
                priority=InterlockPriority(rule_dict.get("priority", "P2")),
                check_condition=rule_dict.get("check_condition", ""),
                check_devices=rule_dict.get("check_devices", []),
                error_message=rule_dict.get("error_message", ""),
                resolution=rule_dict.get("resolution", ""),
                safety_impact=rule_dict.get("safety_impact", ""),
                enabled=True
            )
            self._rules[rule.rule_id] = rule
    
    def get_rule(self, rule_id: str) -> InterlockRuleConfig:
        """
        获取互锁规则
        
        Args:
            rule_id: 规则ID
        
        Returns:
            互锁规则配置
        
        Raises:
            KeyError: 规则不存在
        """
        if rule_id not in self._rules:
            raise KeyError(f"互锁规则不存在: {rule_id}")
        return self._rules[rule_id]
    
    def get_all_rules(self) -> List[InterlockRuleConfig]:
        """
        获取所有互锁规则
        
        Returns:
            互锁规则列表
        """
        return list(self._rules.values())
    
    def get_enabled_rules(self) -> List[InterlockRuleConfig]:
        """
        获取所有启用的互锁规则
        
        Returns:
            启用的互锁规则列表
        """
        return [rule for rule in self._rules.values() if rule.enabled]
    
    def get_rules_by_priority(self, priority: InterlockPriority) -> List[InterlockRuleConfig]:
        """
        获取指定优先级的互锁规则
        
        Args:
            priority: 优先级
        
        Returns:
            互锁规则列表
        """
        return [
            rule for rule in self._rules.values()
            if rule.priority == priority and rule.enabled
        ]
    
    def enable_rule(self, rule_id: str) -> bool:
        """
        启用互锁规则
        
        Args:
            rule_id: 规则ID
        
        Returns:
            是否成功
        """
        if rule_id in self._rules:
            self._rules[rule_id].enabled = True
            return True
        return False
    
    def disable_rule(self, rule_id: str) -> bool:
        """
        禁用互锁规则
        
        Args:
            rule_id: 规则ID
        
        Returns:
            是否成功
        """
        if rule_id in self._rules:
            self._rules[rule_id].enabled = False
            return True
        return False
```

### 互锁检查器实现

```python
# backend/services/interlock/interlock_checker.py

"""
文件名: interlock_checker.py
路径: backend/services/interlock/interlock_checker.py
功能: 统一互锁检查器
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Any, List, Tuple, Optional
from dataclasses import dataclass
from enum import Enum
import time

from backend.config.interlock_config import InterlockConfigManager, InterlockPriority
from backend.services.interlock.interlock_monitor import InterlockMonitor
from backend.services.interlock.interlock_state_machine import (
    InterlockState,
    InterlockEventType,
)
from backend.services.interlock.motion_interlock_checker import MotionInterlockChecker
from backend.services.interlock.temperature_interlock_checker import (
    TemperatureChangeInterlockChecker,
    TemperatureStabilityChecker,
)
from backend.services.interlock.multi_motor_interlock_checker import (
    MultiMotorInterlockChecker,
    MotorStatus,
)


class OperationType(str, Enum):
    """操作类型枚举"""
    MOTOR_MOVE = "motor_move"           # 电机运动
    ACQUISITION_START = "acquisition_start"  # 开始采集
    ACQUISITION_STOP = "acquisition_stop"    # 停止采集
    TEMPERATURE_CHANGE = "temperature_change"  # 温度变化
    MEASUREMENT = "measurement"         # 测量
    EMERGENCY_STOP = "emergency_stop"   # 急停


@dataclass
class InterlockCheckResult:
    """
    互锁检查结果
    
    Attributes:
        passed: 检查是否通过
        operation_type: 操作类型
        failed_rules: 失败的规则列表
        error_messages: 错误信息列表
        resolutions: 解决建议列表
        check_duration_ms: 检查耗时
        timestamp: 时间戳
    """
    passed: bool
    operation_type: OperationType
    failed_rules: List[str]
    error_messages: List[str]
    resolutions: List[str]
    check_duration_ms: float
    timestamp: int


class UnifiedInterlockChecker:
    """
    统一互锁检查器
    
    整合所有互锁检查逻辑，提供统一的检查接口。
    """
    
    def __init__(self, device_id: str = "system") -> None:
        """
        初始化统一互锁检查器
        
        Args:
            device_id: 设备ID
        """
        self._config_manager = InterlockConfigManager()
        self._monitor = InterlockMonitor(device_id)
        
        self._motion_checker = MotionInterlockChecker()
        self._temp_change_checker = TemperatureChangeInterlockChecker()
        self._temp_stability_checker = TemperatureStabilityChecker()
        self._multi_motor_checker = MultiMotorInterlockChecker()
        
        self._device_states: Dict[str, Any] = {}
    
    def update_device_state(
        self,
        device_id: str,
        state: Dict[str, Any]
    ) -> None:
        """
        更新设备状态
        
        Args:
            device_id: 设备ID
            state: 设备状态数据
        """
        self._device_states[device_id] = {
            **state,
            "update_time": time.time()
        }
    
    def check_operation(
        self,
        operation_type: OperationType,
        operation_params: Dict[str, Any]
    ) -> InterlockCheckResult:
        """
        检查操作是否允许执行
        
        Args:
            operation_type: 操作类型
            operation_params: 操作参数
        
        Returns:
            互锁检查结果
        """
        start_time = time.time()
        failed_rules: List[str] = []
        error_messages: List[str] = []
        resolutions: List[str] = []
        
        # 检查急停状态（最高优先级）
        if self._monitor.get_current_state() == InterlockState.EMERGENCY_STOP:
            failed_rules.append("EMERGENCY_STOP")
            error_messages.append("急停已触发，禁止所有操作")
            resolutions.append("复位急停后再进行操作")
            
            return InterlockCheckResult(
                passed=False,
                operation_type=operation_type,
                failed_rules=failed_rules,
                error_messages=error_messages,
                resolutions=resolutions,
                check_duration_ms=(time.time() - start_time) * 1000,
                timestamp=int(time.time() * 1000)
            )
        
        # 根据操作类型执行不同的检查
        if operation_type == OperationType.MOTOR_MOVE:
            self._check_motor_move(
                operation_params, failed_rules, error_messages, resolutions
            )
        elif operation_type == OperationType.ACQUISITION_START:
            self._check_acquisition_start(
                operation_params, failed_rules, error_messages, resolutions
            )
        elif operation_type == OperationType.MEASUREMENT:
            self._check_measurement(
                operation_params, failed_rules, error_messages, resolutions
            )
        elif operation_type == OperationType.TEMPERATURE_CHANGE:
            self._check_temperature_change(
                operation_params, failed_rules, error_messages, resolutions
            )
        
        # 记录互锁事件
        if failed_rules:
            self._monitor.process_event(
                event_type=InterlockEventType.LOCK_TRIGGER,
                trigger_rule=failed_rules[0],
                message="; ".join(error_messages)
            )
        
        return InterlockCheckResult(
            passed=len(failed_rules) == 0,
            operation_type=operation_type,
            failed_rules=failed_rules,
            error_messages=error_messages,
            resolutions=resolutions,
            check_duration_ms=(time.time() - start_time) * 1000,
            timestamp=int(time.time() * 1000)
        )
    
    def _check_motor_move(
        self,
        params: Dict[str, Any],
        failed_rules: List[str],
        error_messages: List[str],
        resolutions: List[str]
    ) -> None:
        """检查电机运动操作"""
        motor_id = params.get("motor_id", "motor")
        target_position = params.get("target_position", 0)
        
        # 获取电机状态
        motor_status = self._device_states.get(motor_id, {})
        
        # 检查运动状态互锁
        motion_result = self._motion_checker.check_motion_status(motor_status)
        if not motion_result.passed:
            failed_rules.append(motion_result.rule_id)
            error_messages.append(motion_result.error_message)
            resolutions.append(motion_result.resolution)
        
        # 检查采集状态
        picoammeter_status = self._device_states.get("picoammeter", {})
        if picoammeter_status.get("is_collecting", False):
            failed_rules.append("COLLECT_003")
            error_messages.append("皮安表正在采集，禁止电机运动")
            resolutions.append("等待采集完成后再运动")
        
        # 检查多电机联动
        motor_statuses = {
            mid: MotorStatus(
                motor_id=mid,
                current_position=state.get("current_position", 0),
                target_position=state.get("target_position", 0),
                is_moving=state.get("is_moving", False),
                velocity=state.get("velocity", 0)
            )
            for mid, state in self._device_states.items()
            if mid.startswith("motor")
        }
        
        multi_motor_passed, multi_motor_results = self._multi_motor_checker.check_all_interlocks(
            motor_statuses, motor_id, target_position
        )
        
        if not multi_motor_passed:
            for result in multi_motor_results:
                if result.has_conflict:
                    failed_rules.append(result.rule_id)
                    error_messages.append(result.error_message)
                    resolutions.append(result.resolution)
    
    def _check_acquisition_start(
        self,
        params: Dict[str, Any],
        failed_rules: List[str],
        error_messages: List[str],
        resolutions: List[str]
    ) -> None:
        """检查采集启动操作"""
        # 检查设备连接状态
        required_devices = ["picoammeter", "motor", "temperature_controller"]
        for device_id in required_devices:
            device_state = self._device_states.get(device_id, {})
            if not device_state.get("is_connected", False):
                failed_rules.append("COLLECT_001")
                error_messages.append(f"设备{device_id}未连接")
                resolutions.append("检查设备连接状态")
        
        # 检查运动状态
        motor_status = self._device_states.get("motor", {})
        motion_result = self._motion_checker.check_motion_status(motor_status)
        if not motion_result.passed:
            failed_rules.append(motion_result.rule_id)
            error_messages.append(motion_result.error_message)
            resolutions.append(motion_result.resolution)
        
        # 检查温度稳定性
        temp_status = self._device_states.get("temperature_controller", {})
        self._temp_stability_checker.set_target_temperature(
            temp_status.get("target_temp", 0)
        )
        stability_result = self._temp_stability_checker.check_stability(
            temp_status.get("current_temp", 0)
        )
        if not stability_result.is_stable:
            failed_rules.append("TEMP_005")
            error_messages.append(stability_result.error_message)
            resolutions.append(stability_result.resolution)
        
        # 检查温度变化
        temp_change_result = self._temp_change_checker.check_temperature_change(temp_status)
        if not temp_change_result.passed:
            failed_rules.append(temp_change_result.rule_id)
            error_messages.append(temp_change_result.error_message)
            resolutions.append(temp_change_result.resolution)
    
    def _check_measurement(
        self,
        params: Dict[str, Any],
        failed_rules: List[str],
        error_messages: List[str],
        resolutions: List[str]
    ) -> None:
        """检查测量操作"""
        temp_status = self._device_states.get("temperature_controller", {})
        
        # 检查温度变化状态
        temp_change_result = self._temp_change_checker.check_temperature_change(temp_status)
        if not temp_change_result.passed:
            failed_rules.append(temp_change_result.rule_id)
            error_messages.append(temp_change_result.error_message)
            resolutions.append(temp_change_result.resolution)
        
        # 检查温度稳定性
        self._temp_stability_checker.set_target_temperature(
            temp_status.get("target_temp", 0)
        )
        stability_result = self._temp_stability_checker.check_stability(
            temp_status.get("current_temp", 0)
        )
        if not stability_result.is_stable:
            failed_rules.append("TEMP_005")
            error_messages.append(stability_result.error_message)
            resolutions.append(stability_result.resolution)
    
    def _check_temperature_change(
        self,
        params: Dict[str, Any],
        failed_rules: List[str],
        error_messages: List[str],
        resolutions: List[str]
    ) -> None:
        """检查温度变化操作"""
        target_temp = params.get("target_temp", 0)
        
        # 检查温度范围
        if not (-50 <= target_temp <= 300):
            failed_rules.append("TEMP_001")
            error_messages.append(f"目标温度{target_temp}°C超出安全范围[-50, 300]")
            resolutions.append("调整目标温度至安全范围内")
        
        # 检查采集状态
        picoammeter_status = self._device_states.get("picoammeter", {})
        if picoammeter_status.get("is_collecting", False):
            failed_rules.append("COLLECT_005")
            error_messages.append("采集过程中禁止温度变化")
            resolutions.append("等待采集完成后再调整温度")
    
    def get_monitor(self) -> InterlockMonitor:
        """
        获取互锁监控器
        
        Returns:
            互锁监控器实例
        """
        return self._monitor
```

### 互锁管理器实现

```python
# backend/services/interlock/interlock_manager.py

"""
文件名: interlock_manager.py
路径: backend/services/interlock/interlock_manager.py
功能: 互锁保护管理器 - 顶层统一接口
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Any, Optional, Callable
from dataclasses import dataclass
import logging

from backend.services.interlock.interlock_checker import (
    UnifiedInterlockChecker,
    OperationType,
    InterlockCheckResult,
)
from backend.services.interlock.interlock_monitor import (
    InterlockMonitor,
    MonitorAlert,
)
from backend.services.interlock.interlock_state_machine import (
    InterlockState,
    InterlockEventType,
)


logger = logging.getLogger(__name__)


@dataclass
class InterlockManagerConfig:
    """
    互锁管理器配置
    
    Attributes:
        device_id: 设备ID
        enable_logging: 是否启用日志
        auto_release_on_stable: 温度稳定后是否自动释放互锁
        max_retry_count: 最大重试次数
    """
    device_id: str = "system"
    enable_logging: bool = True
    auto_release_on_stable: bool = False
    max_retry_count: int = 3


class InterlockManager:
    """
    互锁保护管理器
    
    提供互锁保护的顶层统一接口，整合检查、监控、事件处理。
    """
    
    def __init__(self, config: Optional[InterlockManagerConfig] = None) -> None:
        """
        初始化互锁保护管理器
        
        Args:
            config: 管理器配置
        """
        self._config = config or InterlockManagerConfig()
        self._checker = UnifiedInterlockChecker(self._config.device_id)
        self._monitor = self._checker.get_monitor()
        
        # 注册告警回调
        self._monitor.register_alert_callback(self._on_alert)
        
        # 注册状态变更回调
        self._monitor.register_state_callback(self._on_state_change)
        
        self._alert_handlers: Dict[str, Callable[[MonitorAlert], None]] = {}
    
    def update_device_state(
        self,
        device_id: str,
        state: Dict[str, Any]
    ) -> None:
        """
        更新设备状态
        
        Args:
            device_id: 设备ID
            state: 设备状态数据
        """
        self._checker.update_device_state(device_id, state)
    
    def check_motor_move(
        self,
        motor_id: str,
        target_position: int,
        velocity: int = 500
    ) -> InterlockCheckResult:
        """
        检查电机运动操作
        
        Args:
            motor_id: 电机ID
            target_position: 目标位置
            velocity: 运动速度
        
        Returns:
            互锁检查结果
        """
        return self._checker.check_operation(
            operation_type=OperationType.MOTOR_MOVE,
            operation_params={
                "motor_id": motor_id,
                "target_position": target_position,
                "velocity": velocity
            }
        )
    
    def check_acquisition_start(self) -> InterlockCheckResult:
        """
        检查采集启动操作
        
        Returns:
            互锁检查结果
        """
        return self._checker.check_operation(
            operation_type=OperationType.ACQUISITION_START,
            operation_params={}
        )
    
    def check_measurement(self) -> InterlockCheckResult:
        """
        检查测量操作
        
        Returns:
            互锁检查结果
        """
        return self._checker.check_operation(
            operation_type=OperationType.MEASUREMENT,
            operation_params={}
        )
    
    def check_temperature_change(
        self,
        target_temp: float
    ) -> InterlockCheckResult:
        """
        检查温度变化操作
        
        Args:
            target_temp: 目标温度
        
        Returns:
            互锁检查结果
        """
        return self._checker.check_operation(
            operation_type=OperationType.TEMPERATURE_CHANGE,
            operation_params={"target_temp": target_temp}
        )
    
    def trigger_emergency_stop(self, reason: str = "") -> None:
        """
        触发急停
        
        Args:
            reason: 急停原因
        """
        self._monitor.process_event(
            event_type=InterlockEventType.EMERGENCY_STOP_TRIGGER,
            trigger_rule="EMERGENCY_STOP",
            message=reason or "急停按钮触发"
        )
        
        if self._config.enable_logging:
            logger.critical(f"急停已触发: {reason}")
    
    def reset_emergency_stop(self) -> bool:
        """
        复位急停
        
        Returns:
            是否成功复位
        """
        if self._monitor.get_current_state() != InterlockState.EMERGENCY_STOP:
            return False
        
        self._monitor.process_event(
            event_type=InterlockEventType.EMERGENCY_STOP_RESET,
            trigger_rule="",
            message="急停已复位"
        )
        
        if self._config.enable_logging:
            logger.info("急停已复位")
        
        return True
    
    def get_current_state(self) -> InterlockState:
        """
        获取当前互锁状态
        
        Returns:
            当前互锁状态
        """
        return self._monitor.get_current_state()
    
    def is_operation_allowed(self, operation_type: OperationType) -> bool:
        """
        检查操作是否允许（简化接口）
        
        Args:
            operation_type: 操作类型
        
        Returns:
            是否允许
        """
        current_state = self._monitor.get_current_state()
        
        if current_state == InterlockState.EMERGENCY_STOP:
            return False
        
        if current_state == InterlockState.ALARM:
            return operation_type == OperationType.EMERGENCY_STOP
        
        return True
    
    def register_alert_handler(
        self,
        alert_level: str,
        handler: Callable[[MonitorAlert], None]
    ) -> None:
        """
        注册告警处理器
        
        Args:
            alert_level: 告警级别
            handler: 处理函数
        """
        self._alert_handlers[alert_level] = handler
    
    def _on_alert(self, alert: MonitorAlert) -> None:
        """
        告警回调处理
        
        Args:
            alert: 告警对象
        """
        if self._config.enable_logging:
            logger.warning(
                f"互锁告警 [{alert.level.value}]: {alert.message}"
            )
        
        # 调用注册的处理器
        handler = self._alert_handlers.get(alert.level.value)
        if handler:
            try:
                handler(alert)
            except Exception as e:
                logger.error(f"告警处理器执行失败: {e}")
    
    def _on_state_change(
        self,
        old_state: InterlockState,
        new_state: InterlockState
    ) -> None:
        """
        状态变更回调处理
        
        Args:
            old_state: 旧状态
            new_state: 新状态
        """
        if self._config.enable_logging:
            logger.info(
                f"互锁状态变更: {old_state.value} -> {new_state.value}"
            )
    
    def get_status_report(self) -> Dict[str, Any]:
        """
        获取互锁状态报告
        
        Returns:
            状态报告字典
        """
        state_info = self._monitor.get_state_info()
        event_history = self._monitor.get_event_history(limit=10)
        alert_history = self._monitor.get_alert_history(limit=5)
        
        return {
            "current_state": state_info.state.value,
            "lock_reason": state_info.lock_reason,
            "lock_time": state_info.lock_time,
            "trigger_rule": state_info.trigger_rule,
            "retry_count": state_info.retry_count,
            "last_update": state_info.last_update_time,
            "recent_events": [
                {
                    "event_id": e.event_id,
                    "type": e.event_type.value,
                    "message": e.message,
                    "timestamp": e.timestamp
                }
                for e in event_history
            ],
            "recent_alerts": [
                {
                    "alert_id": a.alert_id,
                    "level": a.level.value,
                    "message": a.message,
                    "acknowledged": a.acknowledged
                }
                for a in alert_history
            ]
        }
```

---

## 相关文档

- [README.md](./README.md) - 互锁保护概述
- [互锁规则定义](./interlock-rules.md) - 详细的互锁规则定义与检查流程
- [时序同步机制](../timing-sync/README.md) - 多设备时序同步控制
- [自动化实验流程编排](../自动化实验流程编排.md) - 流程模板与执行引擎
- [硬件抽象层](../../04-核心模块/硬件抽象层.md) - 设备统一抽象接口
- [设备控制API](../../07-API参考/设备控制API.md) - 设备控制接口规范
- [安全机制设计](../../05-系统设计/安全机制设计.md) - 系统安全机制

---

## 版本历史

| 版本 | 日期 | 修改内容 | 作者 |
|-----|------|---------|------|
| v1.0.0 | 2026-03-27 | 初始版本，创建文档框架 | Agent |
| v2.0.0 | 2026-03-28 | 拆分文档，完善状态机设计与实现代码 | Agent |
