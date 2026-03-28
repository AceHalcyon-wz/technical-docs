<!--
文件名: single-device-emergency-stop.md
路径: docs/technical-docs/13-security-protection/emergency-stop/single-device-emergency-stop.md
功能: 单设备独立急停能力规范、接口定义、状态管理
作者: Agent
创建日期: 2026-03-28
依赖: emergency-stop-overview.md
-->

# 单设备独立急停能力规范

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#单设备急停 #设备隔离 #急停接口 #状态管理
- 关联文档：[emergency-stop-overview.md](./emergency-stop-overview.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. 设备急停接口规范](#1-设备急停接口规范)
  - [1.1 接口定义](#11-接口定义)
  - [1.2 急停记录数据结构](#12-急停记录数据结构)
- [2. 设备急停独立性保障](#2-设备急停独立性保障)
  - [2.1 独立性设计原则](#21-独立性设计原则)
  - [2.2 独立性实现规范](#22-独立性实现规范)
- [3. 急停状态管理](#3-急停状态管理)
  - [3.1 状态更新方法](#31-状态更新方法)
  - [3.2 状态查询方法](#32-状态查询方法)

---

## 1. 设备急停接口规范

所有设备驱动必须实现统一的急停接口，确保急停能力的一致性。

### 1.1 接口定义

```python
# backend/core/device_management/emergency_stop_manager.py

from abc import ABC, abstractmethod
from typing import Literal
from dataclasses import dataclass, field
from enum import Enum


class EmergencyStopLevel(Enum):
    """急停级别枚举。

    定义不同级别的急停操作，影响急停的范围和恢复流程。
    """

    DEVICE = "device"  # 单设备急停
    GROUP = "group"  # 设备组急停
    GLOBAL = "global"  # 全局急停


class EmergencyStopReason(Enum):
    """急停原因枚举。

    定义常见的急停触发原因，用于审计和复位校验。
    """

    USER_TRIGGERED = "user_triggered"  # 用户手动触发
    LIMIT_TRIGGERED = "limit_triggered"  # 限位触发
    ALARM_TRIGGERED = "alarm_triggered"  # 报警触发
    COMMUNICATION_ERROR = "communication_error"  # 通信异常
    SAFETY_INTERLOCK = "safety_interlock"  # 安全联锁
    SYSTEM_ERROR = "system_error"  # 系统错误
    UNKNOWN = "unknown"  # 未知原因


@dataclass
class EmergencyStopCommand:
    """急停命令数据类。

    封装急停指令的所有信息，用于优先级队列调度。

    Attributes:
        device_id: 设备唯一标识符，"ALL"表示全局急停
        level: 急停级别
        reason: 急停原因
        priority: 优先级（数值越小优先级越高）
        timestamp: 命令创建时间戳
        callback: 可选的回调函数，用于通知急停结果
        retry_count: 重试次数
        max_retries: 最大重试次数
        target_devices: 目标设备列表（全局急停时使用）
        execution_results: 执行结果列表
    """

    device_id: str
    level: EmergencyStopLevel = EmergencyStopLevel.DEVICE
    reason: str = "user_triggered"
    priority: int = 0  # 最高优先级
    timestamp: float = field(default_factory=time.time)
    callback: Callable[[bool, str], None] | None = None
    retry_count: int = 0
    max_retries: int = 3
    target_devices: list[str] = field(default_factory=list)
    execution_results: list[dict[str, Any]] = field(default_factory=list)

    def __lt__(self, other: "EmergencyStopCommand") -> bool:
        """比较运算符重载，用于优先级队列排序。

        全局急停优先级最高，同级别按时间戳排序。
        """
        if self.level == EmergencyStopLevel.GLOBAL and other.level != EmergencyStopLevel.GLOBAL:
            return True
        if other.level == EmergencyStopLevel.GLOBAL and self.level != EmergencyStopLevel.GLOBAL:
            return False
        return self.priority < other.priority
```

### 1.2 急停记录数据结构

```python
@dataclass
class EmergencyStopRecord:
    """急停记录数据类。

    用于记录急停操作的完整信息，支持审计和追溯。

    Attributes:
        device_id: 设备唯一标识符
        level: 急停级别
        reason: 急停原因
        timestamp: 急停执行时间戳
        success: 是否成功
        error_message: 错误信息（如果失败）
        resettable: 是否可复位
        reset_conditions: 复位条件列表
    """

    device_id: str
    level: EmergencyStopLevel
    reason: str
    timestamp: float
    success: bool
    error_message: str | None = None
    resettable: bool = True
    reset_conditions: list[str] = field(default_factory=list)
```

---

## 2. 设备急停独立性保障

### 2.1 独立性设计原则

| 原则 | 描述 | 实现方式 |
|------|------|----------|
| **设备隔离** | 每个设备的急停状态独立管理，单设备急停不影响其他设备 | 独立状态字典 |
| **通信隔离** | 急停指令使用独立的通信通道，避免被其他指令阻塞 | 专用IPC队列 |
| **状态隔离** | 急停状态独立存储，避免状态污染 | 设备级状态锁 |

### 2.2 独立性实现规范

```python
# backend/core/device_management/emergency_stop_manager.py

class EmergencyStopManager:
    """急停指令优先级调度管理器。

    实现急停指令的优先级调度、执行和记录功能。
    急停指令插入队列前端，跳过普通指令等待，保障最高执行优先级。

    Features:
        - 单设备独立急停 + 全局急停双轨制
        - 急停指令优先级队列调度（100ms内下发）
        - 急停指令超时重试机制（最多3次）
        - 本地急停兜底 + 驱动层兜底双重保障
        - 急停操作审计日志
        - 急停状态追踪
        - 执行结果反馈
    """

    _instance: "EmergencyStopManager | None" = None
    _lock = threading.Lock()

    def __new__(cls) -> "EmergencyStopManager":
        """单例模式实现，确保全局只有一个急停管理器实例。"""
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:
                    cls._instance = super().__new__(cls)
        return cls._instance

    def __init__(self) -> None:
        """初始化急停管理器。"""
        if hasattr(self, "_initialized") and self._initialized:
            return

        # 设备急停状态独立存储
        self._emergency_records: dict[str, EmergencyStopRecord] = {}
        self._device_states: dict[str, dict[str, Any]] = {}
        self._global_emergency_state: bool = False
        self._queue_lock = threading.Lock()
        self._execution_stats: dict[str, dict[str, Any]] = {}

        self._initialized = True
```

---

## 3. 急停状态管理

### 3.1 状态更新方法

```python
def _update_device_state(
    self,
    device_id: str,
    status: str,
    reason: str | None = None,
) -> None:
    """更新设备状态。

    Args:
        device_id: 设备唯一标识符
        status: 新状态
        reason: 状态变更原因
    """
    if device_id not in self._device_states:
        self._device_states[device_id] = {}

    self._device_states[device_id].update({
        "status": status,
        "reason": reason,
        "timestamp": time.time(),
    })
```

### 3.2 状态查询方法

```python
def is_emergency_stop(self, device_id: str) -> bool:
    """检查设备是否处于急停状态。

    Args:
        device_id: 设备唯一标识符

    Returns:
        bool: 是否处于急停状态
    """
    state = self._device_states.get(device_id)
    return state is not None and state.get("status") == "emergency_stop"


def is_global_emergency_stop(self) -> bool:
    """检查是否处于全局急停状态。

    Returns:
        bool: 是否处于全局急停状态
    """
    return self._global_emergency_state


def get_device_emergency_info(self, device_id: str) -> dict[str, Any] | None:
    """获取设备急停信息。

    Args:
        device_id: 设备唯一标识符

    Returns:
        Dict[str, Any] | None: 设备急停信息
    """
    return self._emergency_records.get(device_id)
```

---

## 关联文档

- [急停机制概述](./emergency-stop-overview.md)
- [急停指令优先级保障机制](./priority-queue.md)
- [三层兜底逻辑](./three-layer-fallback.md)

---

## 变更历史

| 版本 | 日期 | 作者 | 变更内容 |
|------|------|------|----------|
| v2.2.0 | 2026-03-28 | Agent | 从主文档拆分，独立成文 |
