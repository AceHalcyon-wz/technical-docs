# 软件时序控制机制

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#设备控制 #软件同步 #SynchronizedTimer #TaskScheduler #TimeSlotAllocator
- 关联模块：[14-multi-device-coordination/timing-sync/README.md](./README.md)、[hardware-sync.md](./hardware-sync.md)
- 适用范围：CAUC-SEP项目软件时序控制与NTP时间同步开发

## 文档导航

- **[README.md](./README.md)** - 时序同步概述
- **[hardware-sync.md](./hardware-sync.md)** - 硬件触发同步
- **[software-sync.md](./software-sync.md)** - 软件时序控制（当前文档）

## 目录

- [概述](#概述)
- [定时器同步](#定时器同步)
  - [定时器同步架构](#定时器同步架构)
  - [定时器同步实现](#定时器同步实现)
- [任务调度](#任务调度)
  - [任务调度器实现](#任务调度器实现)
- [时间片分配](#时间片分配)
  - [时间片分配策略](#时间片分配策略)
- [时间戳对齐逻辑](#时间戳对齐逻辑)
  - [NTP时间同步](#ntp时间同步)
  - [本地时钟校准](#本地时钟校准)
  - [时间戳修正](#时间戳修正)
- [完整代码示例](#完整代码示例)
- [相关文档](#相关文档)
- [版本历史](#版本历史)

## 概述

软件时序控制机制是CAUC-SEP项目实现Level 2-4标准同步（±5ms~±100ms）的核心技术。通过软件定时器、任务调度器、时间片分配器实现设备间的精确协同，适用于多轴电机联动、数据采集同步、状态监控等场景。

**返回导航**: [时序同步机制概述](./README.md) | [硬件触发同步机制](./hardware-sync.md)

---

## 定时器同步

### 定时器同步架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        定时器同步架构                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │                    主定时器 (Master Timer)                        │ │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐                 │ │
│  │  │ 时钟源     │  │ 分频器     │  │ 计数器     │                 │ │
│  │  └────────────┘  └────────────┘  └────────────┘                 │ │
│  └──────────────────────────┬───────────────────────────────────────┘ │
│                             │                                          │
│              ┌──────────────┼──────────────┐                          │
│              ↓              ↓              ↓                          │
│        ┌──────────┐  ┌──────────┐  ┌──────────┐                      │
│        │ 定时器A  │  │ 定时器B  │  │ 定时器C  │                      │
│        │ 10ms周期 │  │ 50ms周期 │  │ 100ms周期│                      │
│        └────┬─────┘  └────┬─────┘  └────┬─────┘                      │
│             │              │              │                            │
│             ↓              ↓              ↓                            │
│        ┌──────────┐  ┌──────────┐  ┌──────────┐                      │
│        │ 电机控制 │  │ 数据采集 │  │ 状态更新 │                      │
│        └──────────┘  └──────────┘  └──────────┘                      │
│                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

### 定时器同步实现

```python
import asyncio
import time
from dataclasses import dataclass, field
from typing import Any, Callable, Dict, List, Optional
from enum import IntEnum


class TimerPriority(IntEnum):
    """定时器优先级枚举"""
    HIGHEST = 0  # 最高优先级（急停、安全）
    HIGH = 1     # 高优先级（运动控制）
    NORMAL = 2   # 普通优先级（数据采集）
    LOW = 3      # 低优先级（状态监控）


@dataclass
class TimerTask:
    """
    定时器任务数据结构
    
    Attributes:
        task_id: 任务ID
        name: 任务名称
        interval_ms: 执行间隔（毫秒）
        callback: 回调函数
        priority: 优先级
        enabled: 是否启用
        last_execute_time: 上次执行时间
        execute_count: 执行次数
        max_executions: 最大执行次数（0表示无限）
    """
    task_id: str
    name: str
    interval_ms: int
    callback: Callable[[], Any]
    priority: TimerPriority = TimerPriority.NORMAL
    enabled: bool = True
    last_execute_time: float = 0.0
    execute_count: int = 0
    max_executions: int = 0
    
    def should_execute(self, current_time: float) -> bool:
        """
        检查是否应该执行
        
        Args:
            current_time: 当前时间
        
        Returns:
            bool: 是否应该执行
        """
        if not self.enabled:
            return False
        
        if self.max_executions > 0 and self.execute_count >= self.max_executions:
            return False
        
        elapsed_ms = (current_time - self.last_execute_time) * 1000
        return elapsed_ms >= self.interval_ms
    
    def to_dict(self) -> dict:
        """转换为字典格式"""
        return {
            "task_id": self.task_id,
            "name": self.name,
            "interval_ms": self.interval_ms,
            "priority": self.priority.value,
            "enabled": self.enabled,
            "last_execute_time": self.last_execute_time,
            "execute_count": self.execute_count,
            "max_executions": self.max_executions,
        }


class SynchronizedTimer:
    """
    同步定时器
    
    提供多任务定时调度能力，支持优先级调度和精确时间控制。
    """
    
    def __init__(self, precision_ms: int = 1):
        """
        初始化同步定时器
        
        Args:
            precision_ms: 定时精度（毫秒）
        """
        self._precision_ms = precision_ms
        self._tasks: Dict[str, TimerTask] = {}
        self._running = False
        self._timer_task: Optional[asyncio.Task] = None
        self._lock = asyncio.Lock()
    
    def register_task(
        self,
        task_id: str,
        name: str,
        interval_ms: int,
        callback: Callable[[], Any],
        priority: TimerPriority = TimerPriority.NORMAL,
        max_executions: int = 0
    ) -> bool:
        """
        注册定时任务
        
        Args:
            task_id: 任务ID
            name: 任务名称
            interval_ms: 执行间隔（毫秒）
            callback: 回调函数
            priority: 优先级
            max_executions: 最大执行次数
        
        Returns:
            bool: 注册是否成功
        """
        if task_id in self._tasks:
            return False
        
        task = TimerTask(
            task_id=task_id,
            name=name,
            interval_ms=interval_ms,
            callback=callback,
            priority=priority,
            max_executions=max_executions,
        )
        
        self._tasks[task_id] = task
        return True
    
    def unregister_task(self, task_id: str) -> bool:
        """
        注销定时任务
        
        Args:
            task_id: 任务ID
        
        Returns:
            bool: 注销是否成功
        """
        if task_id not in self._tasks:
            return False
        
        del self._tasks[task_id]
        return True
    
    def enable_task(self, task_id: str, enabled: bool = True) -> bool:
        """
        启用/禁用任务
        
        Args:
            task_id: 任务ID
            enabled: 是否启用
        
        Returns:
            bool: 操作是否成功
        """
        if task_id not in self._tasks:
            return False
        
        self._tasks[task_id].enabled = enabled
        return True
    
    async def start(self) -> None:
        """启动定时器"""
        if self._running:
            return
        
        self._running = True
        self._timer_task = asyncio.create_task(self._timer_loop())
    
    async def stop(self) -> None:
        """停止定时器"""
        self._running = False
        
        if self._timer_task:
            self._timer_task.cancel()
            try:
                await self._timer_task
            except asyncio.CancelledError:
                pass
            self._timer_task = None
    
    async def _timer_loop(self) -> None:
        """定时器主循环"""
        while self._running:
            current_time = time.time()
            
            # 按优先级排序任务
            sorted_tasks = sorted(
                self._tasks.values(),
                key=lambda t: t.priority
            )
            
            # 执行到期任务
            for task in sorted_tasks:
                if task.should_execute(current_time):
                    try:
                        if asyncio.iscoroutinefunction(task.callback):
                            await task.callback()
                        else:
                            task.callback()
                        
                        task.last_execute_time = current_time
                        task.execute_count += 1
                    
                    except Exception as e:
                        # 记录错误但不中断定时器
                        print(f"[Timer] Task {task.name} error: {e}")
            
            # 精度控制
            await asyncio.sleep(self._precision_ms / 1000.0)
    
    def get_task_status(self, task_id: str) -> Optional[dict]:
        """
        获取任务状态
        
        Args:
            task_id: 任务ID
        
        Returns:
            Optional[dict]: 任务状态
        """
        task = self._tasks.get(task_id)
        return task.to_dict() if task else None
    
    def get_all_tasks(self) -> List[dict]:
        """
        获取所有任务状态
        
        Returns:
            List[dict]: 任务状态列表
        """
        return [task.to_dict() for task in self._tasks.values()]
```

---

## 任务调度

### 任务调度器实现

```python
import heapq
from dataclasses import dataclass, field
from typing import Any, Callable, Optional
from datetime import datetime


@dataclass(order=True)
class ScheduledTask:
    """
    调度任务数据结构
    
    按执行时间排序，支持优先级队列调度。
    
    Attributes:
        execute_time: 计划执行时间戳（秒）
        priority: 优先级（数值越小优先级越高）
        task_id: 任务ID
        task_name: 任务名称
        task_func: 任务执行函数
        task_params: 任务参数
        retry_count: 重试次数
        max_retries: 最大重试次数
        created_time: 创建时间
    """
    execute_time: float
    priority: int = 0
    task_id: str = field(compare=False)
    task_name: str = field(compare=False)
    task_func: Callable[[], Any] = field(compare=False)
    task_params: dict = field(default_factory=dict, compare=False)
    retry_count: int = field(default=0, compare=False)
    max_retries: int = field(default=3, compare=False)
    created_time: float = field(default_factory=time.time, compare=False)
    
    def to_dict(self) -> dict:
        """转换为字典格式"""
        return {
            "execute_time": self.execute_time,
            "priority": self.priority,
            "task_id": self.task_id,
            "task_name": self.task_name,
            "retry_count": self.retry_count,
            "max_retries": self.max_retries,
            "created_time": self.created_time,
        }


class TaskScheduler:
    """
    任务调度器
    
    实现基于优先级队列的时序任务调度，支持毫秒级精度控制。
    所有任务按执行时间和优先级排序，确保高优先级任务优先执行。
    """
    
    def __init__(self):
        """初始化任务调度器"""
        self._task_queue: List[ScheduledTask] = []
        self._lock = asyncio.Lock()
        self._running = False
        self._scheduler_task: Optional[asyncio.Task] = None
        self._task_count = 0
    
    async def schedule_task(
        self,
        task_name: str,
        task_func: Callable[[], Any],
        delay_ms: int,
        priority: int = 0,
        task_params: Optional[dict] = None,
        max_retries: int = 3
    ) -> str:
        """
        调度任务
        
        Args:
            task_name: 任务名称
            task_func: 任务执行函数
            delay_ms: 延迟时间（毫秒）
            priority: 优先级（数值越小优先级越高）
            task_params: 任务参数
            max_retries: 最大重试次数
        
        Returns:
            str: 任务ID
        
        Example:
            >>> scheduler = TaskScheduler()
            >>> task_id = await scheduler.schedule_task(
            ...     "motor_move",
            ...     motor_service.move,
            ...     delay_ms=100,
            ...     priority=1
            ... )
        """
        self._task_count += 1
        task_id = f"task_{datetime.now().strftime('%Y%m%d%H%M%S')}_{self._task_count}"
        
        execute_time = time.time() + delay_ms / 1000.0
        
        task = ScheduledTask(
            execute_time=execute_time,
            priority=priority,
            task_id=task_id,
            task_name=task_name,
            task_func=task_func,
            task_params=task_params or {},
            max_retries=max_retries,
        )
        
        async with self._lock:
            heapq.heappush(self._task_queue, task)
        
        return task_id
    
    async def cancel_task(self, task_id: str) -> bool:
        """
        取消任务
        
        Args:
            task_id: 任务ID
        
        Returns:
            bool: 取消是否成功
        """
        async with self._lock:
            for i, task in enumerate(self._task_queue):
                if task.task_id == task_id:
                    self._task_queue.pop(i)
                    heapq.heapify(self._task_queue)
                    return True
        return False
    
    async def start(self) -> None:
        """启动调度器"""
        if self._running:
            return
        
        self._running = True
        self._scheduler_task = asyncio.create_task(self._schedule_loop())
    
    async def stop(self) -> None:
        """停止调度器"""
        self._running = False
        
        if self._scheduler_task:
            self._scheduler_task.cancel()
            try:
                await self._scheduler_task
            except asyncio.CancelledError:
                pass
            self._scheduler_task = None
    
    async def _schedule_loop(self) -> None:
        """调度主循环"""
        while self._running:
            current_time = time.time()
            
            async with self._lock:
                if self._task_queue:
                    task = self._task_queue[0]
                    
                    # 检查任务是否到达执行时间
                    if task.execute_time <= current_time:
                        heapq.heappop(self._task_queue)
                        await self._execute_task(task)
            
            # 精度控制：1ms轮询间隔
            await asyncio.sleep(0.001)
    
    async def _execute_task(self, task: ScheduledTask) -> None:
        """
        执行任务
        
        Args:
            task: 待执行的任务
        """
        try:
            if asyncio.iscoroutinefunction(task.task_func):
                result = await task.task_func(**task.task_params)
            else:
                result = task.task_func(**task.task_params)
            
            # 执行失败且可重试
            if result is False and task.retry_count < task.max_retries:
                task.retry_count += 1
                # 指数退避重试
                retry_delay = 10 * (2 ** task.retry_count)
                task.execute_time = time.time() + retry_delay / 1000.0
                
                async with self._lock:
                    heapq.heappush(self._task_queue, task)
        
        except Exception as e:
            # 异常处理：记录日志
            print(f"[TaskScheduler] Task {task.task_name} error: {e}")
            
            # 可重试
            if task.retry_count < task.max_retries:
                task.retry_count += 1
                retry_delay = 10 * (2 ** task.retry_count)
                task.execute_time = time.time() + retry_delay / 1000.0
                
                async with self._lock:
                    heapq.heappush(self._task_queue, task)
    
    def get_pending_tasks(self) -> List[dict]:
        """
        获取待执行任务列表
        
        Returns:
            List[dict]: 任务列表
        """
        return [task.to_dict() for task in sorted(self._task_queue)]
    
    def get_task_count(self) -> int:
        """
        获取待执行任务数量
        
        Returns:
            int: 任务数量
        """
        return len(self._task_queue)
```

---

## 时间片分配

### 时间片分配策略

```python
from dataclasses import dataclass, field
from typing import Dict, List, Optional


@dataclass
class TimeSlot:
    """
    时间片数据结构
    
    Attributes:
        slot_id: 时间片ID
        device_id: 设备ID
        start_time_ms: 开始时间（毫秒）
        duration_ms: 持续时间（毫秒）
        priority: 优先级
        task_type: 任务类型
        reserved: 是否已预留
    """
    slot_id: str
    device_id: str
    start_time_ms: int
    duration_ms: int
    priority: int = 0
    task_type: str = "general"
    reserved: bool = False
    
    def to_dict(self) -> dict:
        """转换为字典格式"""
        return {
            "slot_id": self.slot_id,
            "device_id": self.device_id,
            "start_time_ms": self.start_time_ms,
            "duration_ms": self.duration_ms,
            "priority": self.priority,
            "task_type": self.task_type,
            "reserved": self.reserved,
        }


class TimeSlotAllocator:
    """
    时间片分配器
    
    为多设备分配时间片，避免资源冲突，确保时序同步。
    """
    
    def __init__(self, total_cycle_ms: int = 1000):
        """
        初始化时间片分配器
        
        Args:
            total_cycle_ms: 总周期时间（毫秒）
        """
        self._total_cycle_ms = total_cycle_ms
        self._slots: Dict[str, TimeSlot] = {}
        self._device_slots: Dict[str, List[str]] = {}
        self._slot_count = 0
    
    def allocate_slot(
        self,
        device_id: str,
        duration_ms: int,
        priority: int = 0,
        task_type: str = "general"
    ) -> Optional[TimeSlot]:
        """
        分配时间片
        
        Args:
            device_id: 设备ID
            duration_ms: 持续时间（毫秒）
            priority: 优先级
            task_type: 任务类型
        
        Returns:
            Optional[TimeSlot]: 分配的时间片，失败返回None
        """
        # 查找可用时间片
        available_start = self._find_available_slot(device_id, duration_ms, priority)
        
        if available_start is None:
            return None
        
        self._slot_count += 1
        slot_id = f"slot_{self._slot_count}"
        
        slot = TimeSlot(
            slot_id=slot_id,
            device_id=device_id,
            start_time_ms=available_start,
            duration_ms=duration_ms,
            priority=priority,
            task_type=task_type,
            reserved=True,
        )
        
        self._slots[slot_id] = slot
        
        if device_id not in self._device_slots:
            self._device_slots[device_id] = []
        self._device_slots[device_id].append(slot_id)
        
        return slot
    
    def _find_available_slot(
        self,
        device_id: str,
        duration_ms: int,
        priority: int
    ) -> Optional[int]:
        """
        查找可用时间片
        
        Args:
            device_id: 设备ID
            duration_ms: 持续时间
            priority: 优先级
        
        Returns:
            Optional[int]: 可用开始时间，失败返回None
        """
        # 获取设备已分配的时间片
        device_slots = [
            self._slots[slot_id]
            for slot_id in self._device_slots.get(device_id, [])
            if slot_id in self._slots
        ]
        
        # 按开始时间排序
        device_slots.sort(key=lambda s: s.start_time_ms)
        
        # 查找空闲时间段
        current_time = 0
        
        for slot in device_slots:
            # 检查当前时间到该时间片开始之间是否有足够空间
            if slot.start_time_ms - current_time >= duration_ms:
                return current_time
            
            # 更新当前时间为该时间片结束时间
            current_time = slot.start_time_ms + slot.duration_ms
        
        # 检查周期末尾是否有足够空间
        if self._total_cycle_ms - current_time >= duration_ms:
            return current_time
        
        return None
    
    def release_slot(self, slot_id: str) -> bool:
        """
        释放时间片
        
        Args:
            slot_id: 时间片ID
        
        Returns:
            bool: 释放是否成功
        """
        if slot_id not in self._slots:
            return False
        
        slot = self._slots[slot_id]
        
        # 从设备时间片列表中移除
        if slot.device_id in self._device_slots:
            if slot_id in self._device_slots[slot.device_id]:
                self._device_slots[slot.device_id].remove(slot_id)
        
        # 删除时间片
        del self._slots[slot_id]
        
        return True
    
    def get_device_slots(self, device_id: str) -> List[dict]:
        """
        获取设备的时间片列表
        
        Args:
            device_id: 设备ID
        
        Returns:
            List[dict]: 时间片列表
        """
        slot_ids = self._device_slots.get(device_id, [])
        return [
            self._slots[slot_id].to_dict()
            for slot_id in slot_ids
            if slot_id in self._slots
        ]
    
    def get_allocation_summary(self) -> dict:
        """
        获取分配摘要
        
        Returns:
            dict: 分配摘要信息
        """
        total_allocated = sum(slot.duration_ms for slot in self._slots.values())
        
        return {
            "total_cycle_ms": self._total_cycle_ms,
            "total_allocated_ms": total_allocated,
            "available_ms": self._total_cycle_ms - total_allocated,
            "utilization": total_allocated / self._total_cycle_ms if self._total_cycle_ms > 0 else 0.0,
            "slot_count": len(self._slots),
            "device_count": len(self._device_slots),
        }
```

---

## 时间戳对齐逻辑

### NTP时间同步

#### NTP同步架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        NTP时间同步架构                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────┐                                                      │
│  │ NTP服务器    │                                                      │
│  │ (时间源)     │                                                      │
│  └─────┬────────┘                                                      │
│        │                                                                │
│        ↓                                                                │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │                    NTP客户端 (NTP Client)                         │ │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐                 │ │
│  │  │ 时间请求   │  │ 延迟计算   │  │ 时钟校准   │                 │ │
│  │  └────────────┘  └────────────┘  └────────────┘                 │ │
│  └──────────────────────────┬───────────────────────────────────────┘ │
│                             │                                          │
│              ┌──────────────┼──────────────┐                          │
│              ↓              ↓              ↓                          │
│        ┌──────────┐  ┌──────────┐  ┌──────────┐                      │
│        │ 本地时钟 │  │ 偏移校正 │  │ 频率调整 │                      │
│        └──────────┘  └──────────┘  └──────────┘                      │
│                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

#### NTP同步实现

```python
import socket
import struct
import time
from dataclasses import dataclass
from typing import Optional, Tuple


@dataclass
class NTPTimeSync:
    """
    NTP时间同步结果数据结构
    
    Attributes:
        ntp_time: NTP时间戳
        local_time: 本地时间戳
        offset_ms: 时间偏移（毫秒）
        delay_ms: 网络延迟（毫秒）
        sync_time: 同步时间
        stratum: NTP层级
    """
    ntp_time: float
    local_time: float
    offset_ms: float
    delay_ms: float
    sync_time: float
    stratum: int = 0
    
    def to_dict(self) -> dict:
        """转换为字典格式"""
        return {
            "ntp_time": self.ntp_time,
            "local_time": self.local_time,
            "offset_ms": self.offset_ms,
            "delay_ms": self.delay_ms,
            "sync_time": self.sync_time,
            "stratum": self.stratum,
        }


class NTPTimeSynchronizer:
    """
    NTP时间同步器
    
    通过NTP协议与时间服务器同步，校准本地时钟。
    """
    
    # NTP默认端口
    NTP_PORT = 123
    
    # NTP时间戳起始时间（1900年1月1日）
    NTP_TIMESTAMP_DELTA = 2208988800
    
    def __init__(self, ntp_servers: Optional[list] = None):
        """
        初始化NTP时间同步器
        
        Args:
            ntp_servers: NTP服务器列表
        """
        self._ntp_servers = ntp_servers or [
            "pool.ntp.org",
            "time.nist.gov",
            "time.windows.com",
        ]
        self._last_sync: Optional[NTPTimeSync] = None
    
    def sync(self, timeout: float = 5.0) -> Optional[NTPTimeSync]:
        """
        执行NTP时间同步
        
        Args:
            timeout: 超时时间（秒）
        
        Returns:
            Optional[NTPTimeSync]: 同步结果，失败返回None
        
        Example:
            >>> synchronizer = NTPTimeSynchronizer()
            >>> result = synchronizer.sync()
            >>> if result:
            ...     print(f"时间偏移: {result.offset_ms}ms")
        """
        for server in self._ntp_servers:
            try:
                result = self._query_ntp_server(server, timeout)
                if result:
                    self._last_sync = result
                    return result
            except Exception:
                continue
        
        return None
    
    def _query_ntp_server(
        self,
        server: str,
        timeout: float
    ) -> Optional[NTPTimeSync]:
        """
        查询NTP服务器
        
        Args:
            server: NTP服务器地址
            timeout: 超时时间
        
        Returns:
            Optional[NTPTimeSync]: 同步结果
        """
        # 创建NTP请求包
        ntp_packet = self._create_ntp_request()
        
        # 记录发送时间
        send_time = time.time()
        
        # 发送请求
        with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
            sock.settimeout(timeout)
            sock.sendto(ntp_packet, (server, self.NTP_PORT))
            
            # 接收响应
            response, _ = sock.recvfrom(1024)
        
        # 记录接收时间
        recv_time = time.time()
        
        # 解析NTP响应
        ntp_time = self._parse_ntp_response(response)
        
        # 计算网络延迟和时间偏移
        delay_ms = (recv_time - send_time) * 1000 / 2  # 往返延迟的一半
        offset_ms = (ntp_time - (send_time + recv_time) / 2) * 1000
        
        return NTPTimeSync(
            ntp_time=ntp_time,
            local_time=recv_time,
            offset_ms=offset_ms,
            delay_ms=delay_ms,
            sync_time=recv_time,
            stratum=response[0],
        )
    
    def _create_ntp_request(self) -> bytes:
        """
        创建NTP请求包
        
        Returns:
            bytes: NTP请求包
        """
        # NTP请求包格式：48字节
        # 第一个字节：LI=0, VN=3, Mode=3 (client)
        packet = bytearray(48)
        packet[0] = 0x1B  # LI=0, VN=3, Mode=3
        
        return bytes(packet)
    
    def _parse_ntp_response(self, response: bytes) -> float:
        """
        解析NTP响应
        
        Args:
            response: NTP响应包
        
        Returns:
            float: NTP时间戳
        """
        # 提取传输时间戳（字节40-47）
        ntp_timestamp = struct.unpack("!Q", response[40:48])[0]
        
        # 转换为Unix时间戳
        unix_timestamp = ntp_timestamp - self.NTP_TIMESTAMP_DELTA
        
        return unix_timestamp
    
    def get_last_sync(self) -> Optional[NTPTimeSync]:
        """
        获取最后一次同步结果
        
        Returns:
            Optional[NTPTimeSync]: 同步结果
        """
        return self._last_sync
    
    def get_corrected_time(self) -> float:
        """
        获取校准后的时间
        
        Returns:
            float: 校准后的时间戳
        """
        current_time = time.time()
        
        if self._last_sync:
            # 应用时间偏移校正
            corrected_time = current_time + self._last_sync.offset_ms / 1000
            return corrected_time
        
        return current_time
```

### 本地时钟校准

#### 时钟漂移补偿

```python
from dataclasses import dataclass, field
from typing import List, Optional
from datetime import datetime


@dataclass
class ClockCalibration:
    """
    时钟校准数据结构
    
    Attributes:
        calibration_id: 校准ID
        reference_time: 参考时间戳
        local_time: 本地时间戳
        offset_ms: 时间偏移（毫秒）
        drift_rate_ppm: 漂移率（ppm）
        calibration_time: 校准时间
    """
    calibration_id: str
    reference_time: float
    local_time: float
    offset_ms: float
    drift_rate_ppm: float = 0.0
    calibration_time: float = 0.0
    
    def to_dict(self) -> dict:
        """转换为字典格式"""
        return {
            "calibration_id": self.calibration_id,
            "reference_time": self.reference_time,
            "local_time": self.local_time,
            "offset_ms": self.offset_ms,
            "drift_rate_ppm": self.drift_rate_ppm,
            "calibration_time": self.calibration_time,
        }


class LocalClockCalibrator:
    """
    本地时钟校准器
    
    测量和补偿本地时钟漂移，提高时间戳精度。
    """
    
    def __init__(self, history_size: int = 10):
        """
        初始化本地时钟校准器
        
        Args:
            history_size: 历史记录大小
        """
        self._history_size = history_size
        self._calibration_history: List[ClockCalibration] = []
        self._calibration_count = 0
        self._current_offset_ms: float = 0.0
        self._drift_rate_ppm: float = 0.0
    
    def calibrate(
        self,
        reference_time: float,
        local_time: Optional[float] = None
    ) -> ClockCalibration:
        """
        执行时钟校准
        
        Args:
            reference_time: 参考时间戳
            local_time: 本地时间戳（None则使用当前时间）
        
        Returns:
            ClockCalibration: 校准结果
        
        Example:
            >>> calibrator = LocalClockCalibrator()
            >>> ntp_time = synchronizer.get_corrected_time()
            >>> result = calibrator.calibrate(ntp_time)
            >>> print(f"时间偏移: {result.offset_ms}ms")
        """
        if local_time is None:
            local_time = time.time()
        
        self._calibration_count += 1
        calibration_id = f"cal_{datetime.now().strftime('%Y%m%d%H%M%S')}_{self._calibration_count}"
        
        # 计算时间偏移
        offset_ms = (reference_time - local_time) * 1000
        
        # 计算漂移率
        drift_rate_ppm = self._calculate_drift_rate(reference_time, local_time)
        
        calibration = ClockCalibration(
            calibration_id=calibration_id,
            reference_time=reference_time,
            local_time=local_time,
            offset_ms=offset_ms,
            drift_rate_ppm=drift_rate_ppm,
            calibration_time=time.time(),
        )
        
        # 更新历史记录
        self._calibration_history.append(calibration)
        if len(self._calibration_history) > self._history_size:
            self._calibration_history.pop(0)
        
        # 更新当前偏移和漂移率
        self._current_offset_ms = offset_ms
        self._drift_rate_ppm = drift_rate_ppm
        
        return calibration
    
    def _calculate_drift_rate(
        self,
        reference_time: float,
        local_time: float
    ) -> float:
        """
        计算时钟漂移率
        
        Args:
            reference_time: 参考时间
            local_time: 本地时间
        
        Returns:
            float: 漂移率（ppm）
        """
        if len(self._calibration_history) < 2:
            return 0.0
        
        # 使用最近两次校准计算漂移率
        prev = self._calibration_history[-1]
        
        time_elapsed = local_time - prev.local_time
        if time_elapsed == 0:
            return 0.0
        
        # 计算偏移变化
        current_offset = reference_time - local_time
        prev_offset = prev.reference_time - prev.local_time
        offset_change = current_offset - prev_offset
        
        # 漂移率（ppm）= 偏移变化 / 时间间隔 * 1e6
        drift_rate = (offset_change / time_elapsed) * 1e6
        
        return drift_rate
    
    def get_corrected_time(self) -> float:
        """
        获取校准后的时间
        
        Returns:
            float: 校准后的时间戳
        """
        current_time = time.time()
        
        # 应用当前偏移
        corrected_time = current_time + self._current_offset_ms / 1000
        
        # 应用漂移补偿
        if self._calibration_history:
            last_calibration = self._calibration_history[-1]
            time_since_calibration = current_time - last_calibration.calibration_time
            
            # 漂移补偿 = 漂移率 * 时间间隔 / 1e6
            drift_compensation = self._drift_rate_ppm * time_since_calibration / 1e6
            corrected_time += drift_compensation
        
        return corrected_time
    
    def get_calibration_status(self) -> dict:
        """
        获取校准状态
        
        Returns:
            dict: 校准状态信息
        """
        return {
            "calibration_count": len(self._calibration_history),
            "current_offset_ms": self._current_offset_ms,
            "drift_rate_ppm": self._drift_rate_ppm,
            "last_calibration": self._calibration_history[-1].to_dict() if self._calibration_history else None,
        }
```

### 时间戳修正

#### 时间戳对齐算法

```python
from dataclasses import dataclass
from typing import Dict, List, Optional, Tuple
import statistics


@dataclass
class TimestampAlignment:
    """
    时间戳对齐结果数据结构
    
    Attributes:
        device_id: 设备ID
        original_timestamp: 原始时间戳
        aligned_timestamp: 对齐后时间戳
        offset_ms: 偏移量（毫秒）
        alignment_method: 对齐方法
    """
    device_id: str
    original_timestamp: float
    aligned_timestamp: float
    offset_ms: float
    alignment_method: str
    
    def to_dict(self) -> dict:
        """转换为字典格式"""
        return {
            "device_id": self.device_id,
            "original_timestamp": self.original_timestamp,
            "aligned_timestamp": self.aligned_timestamp,
            "offset_ms": self.offset_ms,
            "alignment_method": self.alignment_method,
        }


class TimestampAligner:
    """
    时间戳对齐器
    
    实现多设备时间戳对齐，支持多种对齐策略。
    """
    
    def __init__(self):
        """初始化时间戳对齐器"""
        self._device_offsets: Dict[str, float] = {}
    
    def align_by_reference(
        self,
        device_timestamps: Dict[str, float],
        reference_device_id: str
    ) -> Dict[str, TimestampAlignment]:
        """
        参考设备对齐
        
        以指定设备的时间戳为基准，对齐其他设备时间戳。
        
        Args:
            device_timestamps: 设备时间戳字典 {device_id: timestamp}
            reference_device_id: 参考设备ID
        
        Returns:
            Dict[str, TimestampAlignment]: 对齐结果
        
        Example:
            >>> aligner = TimestampAligner()
            >>> timestamps = {"motor": 1000.0, "picoammeter": 1005.0}
            >>> result = aligner.align_by_reference(timestamps, "motor")
        """
        if reference_device_id not in device_timestamps:
            return {}
        
        reference_timestamp = device_timestamps[reference_device_id]
        alignments = {}
        
        for device_id, timestamp in device_timestamps.items():
            offset_ms = (timestamp - reference_timestamp) * 1000
            
            alignments[device_id] = TimestampAlignment(
                device_id=device_id,
                original_timestamp=timestamp,
                aligned_timestamp=reference_timestamp,
                offset_ms=offset_ms,
                alignment_method="reference",
            )
        
        return alignments
    
    def align_by_average(
        self,
        device_timestamps: Dict[str, float]
    ) -> Dict[str, TimestampAlignment]:
        """
        平均值对齐
        
        计算所有设备时间戳的平均值作为基准时间。
        
        Args:
            device_timestamps: 设备时间戳字典
        
        Returns:
            Dict[str, TimestampAlignment]: 对齐结果
        """
        if not device_timestamps:
            return {}
        
        # 计算平均时间戳
        average_timestamp = sum(device_timestamps.values()) / len(device_timestamps)
        
        alignments = {}
        
        for device_id, timestamp in device_timestamps.items():
            offset_ms = (timestamp - average_timestamp) * 1000
            
            alignments[device_id] = TimestampAlignment(
                device_id=device_id,
                original_timestamp=timestamp,
                aligned_timestamp=average_timestamp,
                offset_ms=offset_ms,
                alignment_method="average",
            )
        
        return alignments
    
    def align_by_weighted(
        self,
        device_timestamps: Dict[str, float],
        device_weights: Dict[str, float]
    ) -> Dict[str, TimestampAlignment]:
        """
        加权对齐
        
        按设备权重计算加权平均值作为基准时间。
        
        Args:
            device_timestamps: 设备时间戳字典
            device_weights: 设备权重字典
        
        Returns:
            Dict[str, TimestampAlignment]: 对齐结果
        """
        if not device_timestamps or not device_weights:
            return {}
        
        # 计算加权平均时间戳
        total_weight = 0.0
        weighted_sum = 0.0
        
        for device_id, timestamp in device_timestamps.items():
            weight = device_weights.get(device_id, 1.0)
            weighted_sum += timestamp * weight
            total_weight += weight
        
        if total_weight == 0:
            return {}
        
        weighted_timestamp = weighted_sum / total_weight
        
        alignments = {}
        
        for device_id, timestamp in device_timestamps.items():
            offset_ms = (timestamp - weighted_timestamp) * 1000
            
            alignments[device_id] = TimestampAlignment(
                device_id=device_id,
                original_timestamp=timestamp,
                aligned_timestamp=weighted_timestamp,
                offset_ms=offset_ms,
                alignment_method="weighted",
            )
        
        return alignments
    
    def apply_offset_correction(
        self,
        device_id: str,
        timestamp: float
    ) -> float:
        """
        应用偏移校正
        
        Args:
            device_id: 设备ID
            timestamp: 原始时间戳
        
        Returns:
            float: 校正后的时间戳
        """
        offset = self._device_offsets.get(device_id, 0.0)
        return timestamp - offset / 1000
    
    def update_device_offset(
        self,
        device_id: str,
        offset_ms: float
    ) -> None:
        """
        更新设备时间偏移
        
        Args:
            device_id: 设备ID
            offset_ms: 时间偏移（毫秒）
        """
        self._device_offsets[device_id] = offset_ms
    
    def get_device_offset(self, device_id: str) -> float:
        """
        获取设备时间偏移
        
        Args:
            device_id: 设备ID
        
        Returns:
            float: 时间偏移（毫秒）
        """
        return self._device_offsets.get(device_id, 0.0)
```

---

## 完整代码示例

### 示例：多设备同步采集系统

```python
"""
多设备同步采集系统示例

实现电机运动与皮安表采集的精确同步，包含时序控制、时间戳对齐、数据缓存等功能。
"""

import asyncio
import time
from dataclasses import dataclass, field
from typing import Any, Dict, List, Optional
from datetime import datetime


# ==================== 数据结构定义 ====================

@dataclass
class SyncAcquisitionConfig:
    """同步采集配置"""
    experiment_id: str
    devices: List[str]
    sample_rate_hz: float = 100.0
    sync_precision_ms: int = 10
    enable_hardware_trigger: bool = False
    trigger_source: str = "motor_io_1"


@dataclass
class SyncDataPoint:
    """同步数据点"""
    timestamp: float
    device_id: str
    position: float
    current: float
    temperature: float
    metadata: Dict[str, Any] = field(default_factory=dict)


# ==================== 同步采集管理器 ====================

class SyncAcquisitionManager:
    """
    多设备同步采集管理器
    
    实现电机、皮安表、温度控制器的同步数据采集。
    支持硬件触发和软件时序控制两种同步模式。
    
    Example:
        >>> manager = SyncAcquisitionManager()
        >>> manager.register_device("motor", motor_service)
        >>> manager.register_device("picoammeter", picoammeter_service)
        >>> manager.register_device("temperature", temperature_service)
        >>> 
        >>> config = SyncAcquisitionConfig(
        ...     experiment_id="exp_001",
        ...     devices=["motor", "picoammeter", "temperature"],
        ...     sample_rate_hz=100.0
        ... )
        >>> 
        >>> await manager.start_acquisition(config)
    """
    
    def __init__(self):
        """初始化同步采集管理器"""
        self._devices: Dict[str, Any] = {}
        self._device_offsets: Dict[str, float] = {}
        self._data_buffer: List[SyncDataPoint] = []
        self._running = False
        self._acquisition_task: Optional[asyncio.Task] = None
        
        # 时间戳对齐器
        self._timestamp_aligner = TimestampAligner()
        
        # 时钟校准器
        self._clock_calibrator = LocalClockCalibrator()
    
    def register_device(self, device_id: str, device: Any) -> None:
        """
        注册设备
        
        Args:
            device_id: 设备ID
            device: 设备实例
        """
        self._devices[device_id] = device
    
    async def calibrate_timing(self) -> Dict[str, float]:
        """
        校准时序
        
        测量各设备的时间偏移，用于时间戳对齐。
        
        Returns:
            Dict[str, float]: 设备时间偏移字典
        """
        # 同步所有设备
        reference_time = time.time()
        
        for device_id, device in self._devices.items():
            try:
                # 获取设备时间戳
                device_time = time.time()  # 简化处理
                
                # 计算偏移
                offset_ms = (device_time - reference_time) * 1000
                self._device_offsets[device_id] = offset_ms
                
                # 更新对齐器
                self._timestamp_aligner.update_device_offset(device_id, offset_ms)
            
            except Exception as e:
                print(f"[SyncAcquisition] Calibrate device {device_id} error: {e}")
                self._device_offsets[device_id] = 0.0
        
        return dict(self._device_offsets)
    
    async def start_acquisition(self, config: SyncAcquisitionConfig) -> bool:
        """
        启动同步采集
        
        Args:
            config: 采集配置
        
        Returns:
            bool: 启动是否成功
        """
        if self._running:
            return False
        
        # 校准时序
        await self.calibrate_timing()
        
        self._running = True
        self._data_buffer = []
        
        # 启动采集任务
        self._acquisition_task = asyncio.create_task(
            self._acquisition_loop(config)
        )
        
        return True
    
    async def stop_acquisition(self) -> List[SyncDataPoint]:
        """
        停止采集
        
        Returns:
            List[SyncDataPoint]: 采集的数据列表
        """
        if not self._running:
            return []
        
        self._running = False
        
        if self._acquisition_task:
            self._acquisition_task.cancel()
            try:
                await self._acquisition_task
            except asyncio.CancelledError:
                pass
        
        return self._data_buffer
    
    async def _acquisition_loop(self, config: SyncAcquisitionConfig) -> None:
        """
        采集主循环
        
        Args:
            config: 采集配置
        """
        sample_interval = 1.0 / config.sample_rate_hz
        
        try:
            while self._running:
                # 获取校准后的时间
                timestamp = self._clock_calibrator.get_corrected_time()
                
                # 并行采集各设备数据
                device_data = await self._collect_all_devices(timestamp)
                
                # 创建同步数据点
                data_point = self._create_sync_data_point(timestamp, device_data)
                
                # 存储数据
                self._data_buffer.append(data_point)
                
                # 等待下一个采样周期
                await asyncio.sleep(sample_interval)
        
        except asyncio.CancelledError:
            pass
        except Exception as e:
            print(f"[SyncAcquisition] Acquisition loop error: {e}")
            self._running = False
    
    async def _collect_all_devices(
        self,
        timestamp: float
    ) -> Dict[str, Dict[str, Any]]:
        """
        并行采集所有设备数据
        
        Args:
            timestamp: 时间戳
        
        Returns:
            Dict[str, Dict[str, Any]]: 设备数据字典
        """
        tasks = []
        
        for device_id, device in self._devices.items():
            tasks.append(self._collect_device_data(device_id, device))
        
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        device_data = {}
        for i, result in enumerate(results):
            device_id = list(self._devices.keys())[i]
            if isinstance(result, Exception):
                device_data[device_id] = {"error": str(result)}
            else:
                device_data[device_id] = result
        
        return device_data
    
    async def _collect_device_data(
        self,
        device_id: str,
        device: Any
    ) -> Dict[str, Any]:
        """
        采集单个设备数据
        
        Args:
            device_id: 设备ID
            device: 设备实例
        
        Returns:
            Dict[str, Any]: 设备数据
        """
        try:
            # 根据设备类型获取数据
            if hasattr(device, 'get_status'):
                status = await device.get_status() if asyncio.iscoroutinefunction(device.get_status) else device.get_status()
                return status
            elif hasattr(device, 'read_current'):
                current = await device.read_current() if asyncio.iscoroutinefunction(device.read_current) else device.read_current()
                return {"current": current}
            else:
                return {}
        
        except Exception as e:
            return {"error": str(e)}
    
    def _create_sync_data_point(
        self,
        timestamp: float,
        device_data: Dict[str, Dict[str, Any]]
    ) -> SyncDataPoint:
        """
        创建同步数据点
        
        Args:
            timestamp: 时间戳
            device_data: 设备数据
        
        Returns:
            SyncDataPoint: 同步数据点
        """
        # 提取各设备数据
        motor_data = device_data.get("motor", {})
        picoammeter_data = device_data.get("picoammeter", {})
        temperature_data = device_data.get("temperature", {})
        
        return SyncDataPoint(
            timestamp=timestamp,
            device_id="sync_acquisition",
            position=motor_data.get("position", 0.0),
            current=picoammeter_data.get("current", 0.0),
            temperature=temperature_data.get("temperature", 0.0),
            metadata={
                "motor_status": motor_data.get("status", "unknown"),
                "picoammeter_range": picoammeter_data.get("range", "unknown"),
                "temperature_unit": temperature_data.get("unit", "celsius"),
            },
        )
    
    def get_sync_status(self) -> dict:
        """
        获取同步状态
        
        Returns:
            dict: 同步状态信息
        """
        return {
            "running": self._running,
            "device_count": len(self._devices),
            "data_count": len(self._data_buffer),
            "device_offsets": dict(self._device_offsets),
        }
```

---

## 相关文档

- [时序同步机制概述](./README.md) - 同步架构与精度标准
- [硬件触发同步机制](./hardware-sync.md) - 外部/内部触发同步
- [设备互锁保护](../设备互锁保护.md) - 互锁规则与状态机设计
- [自动化实验流程编排](../自动化实验流程编排.md) - 流程模板与执行引擎
- [数据采集服务](../../04-核心模块/数据采集服务.md) - 数据采集流程管理

---

## 版本历史

| 版本 | 日期 | 修改内容 | 作者 |
|-----|------|---------|------|
| v1.0.0 | 2026-03-27 | 初始版本，创建文档框架 | Agent |
| v2.0.0 | 2026-03-28 | 从主文档拆分，完善软件时序控制机制 | Agent |
