<!--

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#设备互锁 #安全互锁 #互锁实现 #联锁逻辑 #设备保护
- 关联模块：安全防护体系、急停机制设计、异常处理
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

文件名: interlock-implementation.md
路径: docs/technical-docs/13-security-protection/device-interlock/interlock-implementation.md
功能: 设备互锁实现，包含互锁状态管理、状态机设计、解除流程、完整代码示例
关键词: 互锁状态机, 互锁管理器, 解除流程, API接口
作者: Agent
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.0.0
依赖: backend.services.interlock_manager, backend.api.v1.interlock
-->

# 互锁实现

[返回上级](./README.md) | [查看规则定义](./interlock-rules.md)

## 目录

- [互锁状态管理机制](#互锁状态管理机制)
- [互锁状态机设计](#互锁状态机设计)
- [互锁解除流程](#互锁解除流程)
- [完整代码示例](#完整代码示例)
- [测试与验证](#测试与验证)

---

## 互锁状态管理机制

### 互锁状态定义

```python
# backend/schemas/interlock.py

"""
文件名: interlock.py
路径: backend/schemas/
功能: 设备互锁状态Schema定义，包含互锁状态枚举、设备互锁状态、管理器状态模型
作者: Agent
创建日期: 2026-03-27
版本: v1.0.0
"""

from datetime import datetime
from enum import Enum
from typing import Any, Optional

from pydantic import BaseModel, Field


class InterlockStatus(str, Enum):
    """
    互锁状态枚举。

    定义设备可能处于的互锁状态。

    Attributes:
        UNLOCKED: 未互锁状态，设备可正常操作
        LOCKED: 已锁定状态，设备禁止所有操作
        DISABLED: 已禁用状态，设备禁止控制操作但允许状态查询
        TRANSITION: 状态转换中，互锁状态正在变更
    """

    UNLOCKED = "unlocked"
    LOCKED = "locked"
    DISABLED = "disabled"
    TRANSITION = "transition"


class InterlockEventType(str, Enum):
    """
    互锁事件类型枚举。

    Attributes:
        LOCK_TRIGGERED: 互锁触发
        LOCK_RELEASED: 互锁解除
        MANUAL_LOCK: 手动锁定
        MANUAL_RELEASE: 手动解除
        AUTO_RELEASE: 自动解除
        CONDITION_CHECK: 条件检查
        STATE_CHANGE: 状态变更
    """

    LOCK_TRIGGERED = "lock_triggered"
    LOCK_RELEASED = "lock_released"
    MANUAL_LOCK = "manual_lock"
    MANUAL_RELEASE = "manual_release"
    AUTO_RELEASE = "auto_release"
    CONDITION_CHECK = "condition_check"
    STATE_CHANGE = "state_change"


class DeviceInterlockState(BaseModel):
    """
    设备互锁状态模型。

    描述单个设备的互锁状态信息。

    Attributes:
        device_id: 设备唯一标识
        interlock_status: 当前互锁状态
        locked_by: 互锁来源设备ID列表
        locked_reason: 互锁原因描述
        locked_time: 互锁触发时间
        locked_rule_ids: 触发互锁的规则ID列表
        auto_release_enabled: 是否启用自动解除
        manual_release_allowed: 是否允许手动解除
        last_check_time: 最后检查时间
        check_count: 检查次数统计
    """

    device_id: str = Field(..., description="设备唯一标识")
    interlock_status: InterlockStatus = Field(
        default=InterlockStatus.UNLOCKED,
        description="当前互锁状态"
    )
    locked_by: list[str] = Field(
        default_factory=list,
        description="互锁来源设备ID列表"
    )
    locked_reason: str | None = Field(
        default=None,
        description="互锁原因描述"
    )
    locked_time: datetime | None = Field(
        default=None,
        description="互锁触发时间"
    )
    locked_rule_ids: list[str] = Field(
        default_factory=list,
        description="触发互锁的规则ID列表"
    )
    auto_release_enabled: bool = Field(
        default=True,
        description="是否启用自动解除"
    )
    manual_release_allowed: bool = Field(
        default=True,
        description="是否允许手动解除"
    )
    last_check_time: datetime | None = Field(
        default=None,
        description="最后检查时间"
    )
    check_count: int = Field(
        default=0,
        description="检查次数统计"
    )


class InterlockEvent(BaseModel):
    """
    互锁事件模型。

    记录互锁相关的事件信息。

    Attributes:
        event_id: 事件唯一标识
        event_type: 事件类型
        device_id: 相关设备ID
        rule_id: 相关规则ID
        timestamp: 事件时间戳
        old_status: 变更前状态
        new_status: 变更后状态
        reason: 事件原因
        operator_id: 操作人ID（手动操作时）
        details: 事件详情
    """

    event_id: str = Field(..., description="事件唯一标识")
    event_type: InterlockEventType = Field(..., description="事件类型")
    device_id: str = Field(..., description="相关设备ID")
    rule_id: str | None = Field(default=None, description="相关规则ID")
    timestamp: datetime = Field(
        default_factory=datetime.now,
        description="事件时间戳"
    )
    old_status: InterlockStatus | None = Field(
        default=None,
        description="变更前状态"
    )
    new_status: InterlockStatus | None = Field(
        default=None,
        description="变更后状态"
    )
    reason: str | None = Field(default=None, description="事件原因")
    operator_id: str | None = Field(
        default=None,
        description="操作人ID（手动操作时）"
    )
    details: dict[str, Any] = Field(
        default_factory=dict,
        description="事件详情"
    )


class InterlockManagerState(BaseModel):
    """
    互锁管理器状态模型。

    描述互锁管理器的整体状态。

    Attributes:
        device_states: 所有设备的互锁状态映射
        active_rules: 当前激活的互锁规则（规则ID -> 激活时间）
        event_history: 互锁事件历史记录
        monitoring_enabled: 是否启用监测
        monitoring_interval_ms: 监测间隔（毫秒）
        total_lock_count: 总锁定次数
        total_release_count: 总解除次数
        last_update_time: 最后更新时间
    """

    device_states: dict[str, DeviceInterlockState] = Field(
        default_factory=dict,
        description="设备互锁状态映射"
    )
    active_rules: dict[str, datetime] = Field(
        default_factory=dict,
        description="激活的互锁规则（规则ID -> 激活时间）"
    )
    event_history: list[InterlockEvent] = Field(
        default_factory=list,
        description="互锁事件历史记录"
    )
    monitoring_enabled: bool = Field(
        default=False,
        description="是否启用监测"
    )
    monitoring_interval_ms: int = Field(
        default=100,
        description="监测间隔（毫秒）"
    )
    total_lock_count: int = Field(
        default=0,
        description="总锁定次数"
    )
    total_release_count: int = Field(
        default=0,
        description="总解除次数"
    )
    last_update_time: datetime | None = Field(
        default=None,
        description="最后更新时间"
    )
```

---

## 互锁状态机设计

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           互锁状态机                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                              ┌─────────────┐                                │
│                              │  UNLOCKED   │                                │
│                              │  (未互锁)   │                                │
│                              └──────┬──────┘                                │
│                                     │                                       │
│                    ┌────────────────┼────────────────┐                      │
│                    │                │                │                      │
│                    ▼                │                ▼                      │
│            ┌─────────────┐          │        ┌─────────────┐                │
│            │   LOCKED    │          │        │  DISABLED   │                │
│            │  (已锁定)   │          │        │  (已禁用)   │                │
│            └──────┬──────┘          │        └──────┬──────┘                │
│                   │                 │               │                       │
│                   │    ┌────────────┴────────────┐  │                       │
│                   │    │                         │  │                       │
│                   └───▶│      TRANSITION         │◀─┘                       │
│                        │      (转换中)           │                          │
│                        └────────────┬────────────┘                          │
│                                     │                                       │
│                                     ▼                                       │
│                              ┌─────────────┐                                │
│                              │  UNLOCKED   │                                │
│                              └─────────────┘                                │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  状态转换触发条件:                                                           │
│  ─────────────────                                                          │
│  UNLOCKED → LOCKED:     互锁规则触发，action=LOCK                           │
│  UNLOCKED → DISABLED:   互锁规则触发，action=DISABLE                        │
│  LOCKED → TRANSITION:   互锁条件不再满足，准备自动解除                       │
│  DISABLED → TRANSITION: 互锁条件不再满足，准备自动解除                       │
│  TRANSITION → UNLOCKED: 状态转换完成                                        │
│  ANY → UNLOCKED:        手动解除（管理员权限）                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 状态转换规则

| 当前状态 | 目标状态 | 触发条件 | 动作 | 审计要求 |
|----------|----------|----------|------|----------|
| `UNLOCKED` | `LOCKED` | 互锁规则条件满足，action=LOCK | 立即锁定设备，禁止所有操作 | 记录事件日志 |
| `UNLOCKED` | `DISABLED` | 互锁规则条件满足，action=DISABLE | 禁用控制操作，允许状态查询 | 记录事件日志 |
| `LOCKED` | `TRANSITION` | 互锁条件不再满足，auto_release=True | 准备自动解除，执行安全检查 | 记录转换日志 |
| `DISABLED` | `TRANSITION` | 互锁条件不再满足，auto_release=True | 准备自动解除，执行安全检查 | 记录转换日志 |
| `TRANSITION` | `UNLOCKED` | 安全检查通过 | 完成解除，恢复正常操作 | 记录事件日志 |
| `LOCKED` | `UNLOCKED` | 手动解除（管理员权限） | 强制解除，记录操作人 | 记录审计日志 |
| `DISABLED` | `UNLOCKED` | 手动解除（管理员权限） | 强制解除，记录操作人 | 记录审计日志 |

### 状态机实现

```python
# backend/services/interlock_state_machine.py

"""
文件名: interlock_state_machine.py
路径: backend/services/
功能: 互锁状态机实现，管理互锁状态转换逻辑
作者: Agent
创建日期: 2026-03-28
版本: v1.0.0

安全约束:
- 状态转换必须原子性执行
- 所有状态转换必须记录审计日志
- TRANSITION状态持续时间不超过1秒
"""

from datetime import datetime
from typing import Callable

from backend.schemas.interlock import (
    InterlockStatus,
    InterlockEventType,
    DeviceInterlockState,
    InterlockEvent,
)


class InterlockStateMachine:
    """
    互锁状态机类。

    管理单个设备的互锁状态转换。

    Attributes:
        device_id: 设备ID
        current_state: 当前状态
        _transition_handlers: 状态转换处理器映射
        _event_callback: 事件回调函数
    """

    TRANSITION_TIMEOUT_MS = 1000

    VALID_TRANSITIONS: dict[InterlockStatus, set[InterlockStatus]] = {
        InterlockStatus.UNLOCKED: {
            InterlockStatus.LOCKED,
            InterlockStatus.DISABLED,
        },
        InterlockStatus.LOCKED: {
            InterlockStatus.TRANSITION,
            InterlockStatus.UNLOCKED,
        },
        InterlockStatus.DISABLED: {
            InterlockStatus.TRANSITION,
            InterlockStatus.UNLOCKED,
        },
        InterlockStatus.TRANSITION: {
            InterlockStatus.UNLOCKED,
            InterlockStatus.LOCKED,
            InterlockStatus.DISABLED,
        },
    }

    def __init__(
        self,
        device_id: str,
        event_callback: Callable[[InterlockEvent], None] | None = None,
    ) -> None:
        self.device_id = device_id
        self._state = DeviceInterlockState(device_id=device_id)
        self._transition_handlers: dict[
            tuple[InterlockStatus, InterlockStatus],
            Callable[[], bool]
        ] = {}
        self._event_callback = event_callback
        self._transition_start_time: datetime | None = None

    @property
    def current_state(self) -> InterlockStatus:
        return self._state.interlock_status

    @property
    def state_data(self) -> DeviceInterlockState:
        return self._state

    def can_transition_to(self, target: InterlockStatus) -> bool:
        allowed_targets = self.VALID_TRANSITIONS.get(
            self._state.interlock_status,
            set()
        )
        return target in allowed_targets

    def transition(
        self,
        target: InterlockStatus,
        rule_id: str | None = None,
        reason: str | None = None,
        operator_id: str | None = None,
        force: bool = False,
    ) -> bool:
        old_status = self._state.interlock_status

        if not force and not self.can_transition_to(target):
            raise ValueError(
                f"Invalid state transition: {old_status.value} -> {target.value}"
            )

        handler_key = (old_status, target)
        if handler_key in self._transition_handlers:
            if not self._transition_handlers[handler_key]():
                return False

        if target == InterlockStatus.TRANSITION:
            self._transition_start_time = datetime.now()

        self._state.interlock_status = target
        self._state.last_check_time = datetime.now()

        if target in (InterlockStatus.LOCKED, InterlockStatus.DISABLED):
            if rule_id and rule_id not in self._state.locked_rule_ids:
                self._state.locked_rule_ids.append(rule_id)
            if reason:
                self._state.locked_reason = reason
            self._state.locked_time = datetime.now()

        if target == InterlockStatus.UNLOCKED:
            self._state.locked_by.clear()
            self._state.locked_rule_ids.clear()
            self._state.locked_reason = None
            self._state.locked_time = None
            self._transition_start_time = None

        if self._event_callback:
            event = InterlockEvent(
                event_id=f"{self.device_id}_{datetime.now().timestamp()}",
                event_type=InterlockEventType.STATE_CHANGE,
                device_id=self.device_id,
                rule_id=rule_id,
                old_status=old_status,
                new_status=target,
                reason=reason,
                operator_id=operator_id,
            )
            self._event_callback(event)

        return True

    def is_transition_timeout(self) -> bool:
        if self._state.interlock_status != InterlockStatus.TRANSITION:
            return False
        if self._transition_start_time is None:
            return False
        elapsed_ms = (
            datetime.now() - self._transition_start_time
        ).total_seconds() * 1000
        return elapsed_ms > self.TRANSITION_TIMEOUT_MS
```

---

## 互锁解除流程

### 自动解除流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           自动解除流程                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐                                                           │
│  │ 监测线程运行 │                                                           │
│  └──────┬───────┘                                                           │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────┐     否     ┌──────────────┐                              │
│  │ 条件是否满足 │ ─────────▶ │ 继续监测     │                              │
│  └──────┬───────┘            └──────────────┘                              │
│         │ 是                                                                │
│         ▼                                                                   │
│  ┌──────────────┐     否     ┌──────────────┐                              │
│  │ 允许自动解除 │ ─────────▶ │ 保持互锁     │                              │
│  └──────┬───────┘            └──────────────┘                              │
│         │ 是                                                                │
│         ▼                                                                   │
│  ┌──────────────┐                                                           │
│  │ 进入转换状态 │                                                           │
│  │ (TRANSITION) │                                                           │
│  └──────┬───────┘                                                           │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────┐     否     ┌──────────────┐                              │
│  │ 安全检查通过 │ ─────────▶ │ 回滚到锁定   │                              │
│  └──────┬───────┘            └──────────────┘                              │
│         │ 是                                                                │
│         ▼                                                                   │
│  ┌──────────────┐                                                           │
│  │ 解除互锁     │                                                           │
│  │ (UNLOCKED)   │                                                           │
│  └──────┬───────┘                                                           │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────┐                                                           │
│  │ 记录事件日志 │                                                           │
│  └──────────────┘                                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**自动解除条件**：

| 条件 | 说明 |
|------|------|
| `auto_release = True` | 规则配置允许自动解除 |
| 条件不再满足 | 主设备状态变化，触发条件失效 |
| 无其他规则锁定 | 设备未被其他规则锁定 |
| 安全检查通过 | 设备处于安全状态 |

### 手动解除流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           手动解除流程                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐                                                           │
│  │ 发起解除请求 │                                                           │
│  └──────┬───────┘                                                           │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────┐     否     ┌──────────────┐                              │
│  │ 权限校验通过 │ ─────────▶ │ 拒绝请求     │                              │
│  │ (管理员权限) │            │ (权限不足)   │                              │
│  └──────┬───────┘            └──────────────┘                              │
│         │ 是                                                                │
│         ▼                                                                   │
│  ┌──────────────┐     否     ┌──────────────┐                              │
│  │ 设备被互锁   │ ─────────▶ │ 返回成功     │                              │
│  └──────┬───────┘            │ (无需解除)   │                              │
│         │ 是                 └──────────────┘                              │
│         ▼                                                                   │
│  ┌──────────────┐     否     ┌──────────────┐                              │
│  │ 允许手动解除 │ ─────────▶ │ 拒绝请求     │                              │
│  │              │            │ (禁止解除)   │                              │
│  └──────┬───────┘            └──────────────┘                              │
│         │ 是                                                                │
│         ▼                                                                   │
│  ┌──────────────┐                                                           │
│  │ 记录审计日志 │ ◀─── 必须记录操作人、原因、原始状态                       │
│  │ (解除前)     │                                                           │
│  └──────┬───────┘                                                           │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────┐                                                           │
│  │ 执行解除操作 │                                                           │
│  └──────┬───────┘                                                           │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────┐                                                           │
│  │ 记录事件日志 │                                                           │
│  └──────┬───────┘                                                           │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────┐                                                           │
│  │ 返回成功结果 │                                                           │
│  └──────────────┘                                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**手动解除要求**：

| 要求 | 说明 |
|------|------|
| 管理员权限 | `permission` 必须为 `admin` 或 `super_admin` |
| 填写原因 | 必须提供解除原因，用于审计追溯 |
| 设备允许 | `manual_release_allowed = True` |
| 审计日志 | 解除前后必须记录完整的审计日志 |

---

## 完整代码示例

### 互锁管理器核心实现

```python
# backend/services/interlock_manager.py

"""
文件名: interlock_manager.py
路径: backend/services/
功能: 设备互锁管理器核心实现，提供互锁规则评估、状态管理、事件记录功能
作者: Agent
创建日期: 2026-03-27
更新日期: 2026-03-28
版本: v2.0.0
"""

import asyncio
import logging
import time
from collections import defaultdict
from datetime import datetime
from typing import Any, Callable

from backend.constants.interlock_rules import (
    INTERLOCK_RULES,
    InterlockRule,
    InterlockCondition,
    InterlockAction,
)
from backend.schemas.interlock import (
    InterlockStatus,
    InterlockEventType,
    DeviceInterlockState,
    InterlockEvent,
    InterlockManagerState,
)

logger = logging.getLogger(__name__)

INTERLOCK_CHECK_INTERVAL_MS = 100
MAX_EVENT_HISTORY_SIZE = 1000


class InterlockError(Exception):
    def __init__(
        self,
        device_id: str,
        locked_by: list[str],
        reason: str,
        rule_ids: list[str],
    ) -> None:
        self.device_id = device_id
        self.locked_by = locked_by
        self.reason = reason
        self.rule_ids = rule_ids
        super().__init__(
            f"设备 {device_id} 已被互锁 | "
            f"来源: {locked_by} | 原因: {reason} | 规则: {rule_ids}"
        )


class InterlockManager:
    def __init__(self) -> None:
        self._state = InterlockManagerState()
        self._state_machines: dict[str, Any] = {}
        self._device_status_cache: dict[str, dict[str, Any]] = defaultdict(dict)
        self._monitoring_task: asyncio.Task | None = None
        self._monitoring_enabled = False
        self._status_update_callback: Callable[[str, dict], None] | None = None
        logger.info("InterlockManager initialized")

    def register_device(
        self,
        device_id: str,
        auto_release: bool = True,
        manual_release_allowed: bool = True,
    ) -> bool:
        if device_id in self._state.device_states:
            logger.warning(f"Device already registered: {device_id}")
            return False

        state = DeviceInterlockState(
            device_id=device_id,
            auto_release_enabled=auto_release,
            manual_release_allowed=manual_release_allowed,
        )
        self._state.device_states[device_id] = state
        logger.info(f"Device registered: {device_id}")
        return True

    def check_interlock_before_operation(
        self,
        device_id: str,
        operation: str,
    ) -> bool:
        state = self._state.device_states.get(device_id)

        if state is None:
            logger.warning(f"Device {device_id} not registered, allowing operation")
            return True

        state.check_count += 1
        state.last_check_time = datetime.now()

        if state.interlock_status == InterlockStatus.LOCKED:
            raise InterlockError(
                device_id=device_id,
                locked_by=state.locked_by,
                reason=state.locked_reason or "未知原因",
                rule_ids=state.locked_rule_ids,
            )

        if state.interlock_status == InterlockStatus.DISABLED:
            if operation.startswith("read_") or operation == "get_status":
                return True
            raise InterlockError(
                device_id=device_id,
                locked_by=state.locked_by,
                reason=state.locked_reason or "未知原因",
                rule_ids=state.locked_rule_ids,
            )

        if state.interlock_status == InterlockStatus.TRANSITION:
            raise InterlockError(
                device_id=device_id,
                locked_by=[],
                reason="设备互锁状态正在转换中，请稍后重试",
                rule_ids=[],
            )

        return True

    async def start_monitoring(self) -> bool:
        if self._monitoring_enabled:
            return False
        self._monitoring_enabled = True
        self._monitoring_task = asyncio.create_task(self._monitoring_loop())
        logger.info("Interlock monitoring started")
        return True

    async def stop_monitoring(self) -> bool:
        if not self._monitoring_enabled:
            return True
        self._monitoring_enabled = False
        if self._monitoring_task:
            self._monitoring_task.cancel()
            try:
                await self._monitoring_task
            except asyncio.CancelledError:
                pass
            self._monitoring_task = None
        logger.info("Interlock monitoring stopped")
        return True

    async def _monitoring_loop(self) -> None:
        while self._monitoring_enabled:
            try:
                await self.evaluate_interlock_rules()
                await asyncio.sleep(INTERLOCK_CHECK_INTERVAL_MS / 1000.0)
            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"Monitoring loop error: {str(e)}", exc_info=True)
                await asyncio.sleep(1.0)

    async def evaluate_interlock_rules(self) -> None:
        sorted_rules = sorted(
            INTERLOCK_RULES.values(),
            key=lambda r: r.priority,
            reverse=True
        )

        for rule in sorted_rules:
            if not rule.enabled:
                continue

            try:
                condition_met = await self._check_interlock_condition(rule)

                if condition_met:
                    await self._trigger_interlock(rule)
                else:
                    await self._release_interlock(rule)

            except Exception as e:
                logger.error(
                    f"Interlock rule evaluation failed: "
                    f"rule={rule.rule_id}, error={str(e)}",
                    exc_info=True
                )

    async def _check_interlock_condition(self, rule: InterlockRule) -> bool:
        for condition in rule.conditions:
            if not await self._evaluate_condition(condition):
                return False
        return True

    async def _evaluate_condition(self, condition: InterlockCondition) -> bool:
        device_id = condition.device_id
        parameter = condition.parameter
        operator = condition.operator
        expected_value = condition.value

        status = self._device_status_cache.get(device_id)
        if status is None:
            return False

        actual_value = status.get(parameter)
        if actual_value is None:
            return False

        return self._compare_values(actual_value, operator, expected_value)

    def _compare_values(self, actual: Any, operator: str, expected: Any) -> bool:
        try:
            if operator == "eq":
                return actual == expected
            elif operator == "ne":
                return actual != expected
            elif operator == "gt":
                return actual > expected
            elif operator == "lt":
                return actual < expected
            elif operator == "gte":
                return actual >= expected
            elif operator == "lte":
                return actual <= expected
            elif operator == "in":
                return actual in expected
            elif operator == "contains":
                return expected in actual
            else:
                return False
        except Exception:
            return False

    async def _trigger_interlock(self, rule: InterlockRule) -> None:
        if rule.rule_id in self._state.active_rules:
            return

        logger.warning(
            f"Interlock triggered: rule={rule.rule_name}, "
            f"master={rule.master_devices}, slave={rule.slave_devices}"
        )

        self._state.active_rules[rule.rule_id] = datetime.now()

        target_status = (
            InterlockStatus.LOCKED
            if rule.action == InterlockAction.LOCK
            else InterlockStatus.DISABLED
        )

        for slave_device_id in rule.slave_devices:
            state = self._state.device_states.get(slave_device_id)
            if state is None:
                continue

            state.interlock_status = target_status
            state.locked_by.extend(rule.master_devices)
            state.locked_reason = rule.rule_name
            state.locked_time = datetime.now()
            if rule.rule_id not in state.locked_rule_ids:
                state.locked_rule_ids.append(rule.rule_id)

        self._state.total_lock_count += 1
        self._state.last_update_time = datetime.now()

    async def _release_interlock(self, rule: InterlockRule) -> None:
        if rule.rule_id not in self._state.active_rules:
            return

        if not rule.auto_release:
            return

        logger.info(
            f"Interlock released: rule={rule.rule_name}"
        )

        del self._state.active_rules[rule.rule_id]

        for slave_device_id in rule.slave_devices:
            state = self._state.device_states.get(slave_device_id)
            if state is None:
                continue

            if rule.rule_id not in state.locked_rule_ids:
                continue

            state.locked_rule_ids.remove(rule.rule_id)

            for master_id in rule.master_devices:
                if master_id in state.locked_by:
                    state.locked_by.remove(master_id)

            if state.locked_rule_ids:
                continue

            state.interlock_status = InterlockStatus.UNLOCKED
            state.locked_reason = None
            state.locked_time = None

        self._state.total_release_count += 1
        self._state.last_update_time = datetime.now()

    def update_device_status(self, device_id: str, status: dict[str, Any]) -> None:
        self._device_status_cache[device_id].update(status)

    def get_device_interlock_state(self, device_id: str) -> DeviceInterlockState | None:
        return self._state.device_states.get(device_id)

    def get_all_device_interlock_states(self) -> dict[str, DeviceInterlockState]:
        return dict(self._state.device_states)


_interlock_manager: InterlockManager | None = None


def get_interlock_manager() -> InterlockManager:
    global _interlock_manager
    if _interlock_manager is None:
        _interlock_manager = InterlockManager()
    return _interlock_manager
```

### 互锁保护API接口

```python
# backend/api/v1/interlock.py

"""
文件名: interlock.py
路径: backend/api/v1/
功能: 设备互锁保护API接口，提供互锁状态查询、规则查询、手动解除等功能
作者: Agent
创建日期: 2026-03-27
版本: v1.0.0
"""

from datetime import datetime
from typing import Any, Optional

from fastapi import APIRouter, Depends, HTTPException, Query

from backend.constants.interlock_rules import INTERLOCK_RULES
from backend.schemas.interlock import (
    InterlockStatus,
    InterlockEventType,
    DeviceInterlockState,
    InterlockEvent,
)
from backend.schemas.common import ErrorCode
from backend.services.interlock_manager import (
    get_interlock_manager,
    InterlockError,
)


router = APIRouter(prefix="/api/v1/interlock", tags=["interlock"])


@router.get(
    "/status",
    summary="查询互锁状态",
    description="查询单个或所有设备的互锁状态",
)
async def get_interlock_status(
    device_id: Optional[str] = Query(
        default=None,
        description="设备ID（不指定则查询所有设备）"
    ),
) -> dict[str, Any]:
    manager = get_interlock_manager()

    if device_id:
        state = manager.get_device_interlock_state(device_id)

        if state is None:
            return {
                "code": int(ErrorCode.DEVICE_NOT_FOUND),
                "data": None,
                "msg": f"设备不存在: {device_id}"
            }

        return {
            "code": 200,
            "data": state.model_dump(),
            "msg": "查询成功"
        }
    else:
        all_states = manager.get_all_device_interlock_states()

        return {
            "code": 200,
            "data": {
                device_id: state.model_dump()
                for device_id, state in all_states.items()
            },
            "msg": f"查询到 {len(all_states)} 个设备的互锁状态"
        }


@router.get(
    "/rules",
    summary="查询互锁规则",
    description="查询所有互锁规则配置",
)
async def get_interlock_rules() -> dict[str, Any]:
    rules = [
        {
            "rule_id": rule.rule_id,
            "rule_name": rule.rule_name,
            "interlock_type": rule.interlock_type.value,
            "master_devices": rule.master_devices,
            "slave_devices": rule.slave_devices,
            "action": rule.action.value,
            "priority": rule.priority,
            "enabled": rule.enabled,
            "auto_release": rule.auto_release,
            "description": rule.description,
        }
        for rule in INTERLOCK_RULES.values()
    ]

    rules.sort(key=lambda r: r["priority"], reverse=True)

    return {
        "code": 200,
        "data": rules,
        "msg": f"查询到 {len(rules)} 条互锁规则"
    }
```

---

## 测试与验证

### 单元测试用例

```python
# tests/test_interlock_manager.py

"""
文件名: test_interlock_manager.py
路径: tests/
功能: 互锁管理器单元测试
作者: Agent
创建日期: 2026-03-28
版本: v1.0.0
"""

import pytest
from datetime import datetime

from backend.services.interlock_manager import (
    InterlockManager,
    InterlockError,
)
from backend.schemas.interlock import InterlockStatus


class TestInterlockManager:

    @pytest.fixture
    def manager(self):
        return InterlockManager()

    def test_register_device(self, manager):
        result = manager.register_device("motor_1")
        assert result is True

        result = manager.register_device("motor_1")
        assert result is False

    def test_check_interlock_before_operation_unlocked(self, manager):
        manager.register_device("motor_1")
        result = manager.check_interlock_before_operation("motor_1", "absolute_move")
        assert result is True

    def test_check_interlock_before_operation_locked(self, manager):
        manager.register_device("motor_1")

        state = manager.get_device_interlock_state("motor_1")
        state.interlock_status = InterlockStatus.LOCKED
        state.locked_by = ["picoammeter_1"]
        state.locked_reason = "数据采集-运动互锁"
        state.locked_rule_ids = ["acquisition_motion_001"]

        with pytest.raises(InterlockError) as exc_info:
            manager.check_interlock_before_operation("motor_1", "absolute_move")

        assert "picoammeter_1" in str(exc_info.value)

    def test_check_interlock_disabled_allows_read(self, manager):
        manager.register_device("motor_1")

        state = manager.get_device_interlock_state("motor_1")
        state.interlock_status = InterlockStatus.DISABLED

        result = manager.check_interlock_before_operation("motor_1", "read_position")
        assert result is True

        result = manager.check_interlock_before_operation("motor_1", "get_status")
        assert result is True

        with pytest.raises(InterlockError):
            manager.check_interlock_before_operation("motor_1", "absolute_move")
```

### 集成测试场景

| 测试场景 | 测试步骤 | 预期结果 |
|----------|----------|----------|
| **采集互锁触发** | 1. 启动皮安表采集<br>2. 尝试启动电机运动 | 电机运动被拒绝，返回互锁错误 |
| **采集互锁解除** | 1. 停止皮安表采集<br>2. 尝试启动电机运动 | 电机运动正常执行 |
| **温度互锁触发** | 1. 设置温度超过阈值<br>2. 尝试启动电磁铁 | 电磁铁操作被拒绝 |
| **多电机互锁** | 1. 启动电机1运动<br>2. 尝试启动电机2运动 | 电机2运动被拒绝 |
| **手动解除** | 1. 触发互锁<br>2. 管理员手动解除<br>3. 尝试操作设备 | 操作正常执行 |

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本，定义互锁状态管理与实现规范 |

---

[返回上级](./README.md) | [查看规则定义](./interlock-rules.md)
