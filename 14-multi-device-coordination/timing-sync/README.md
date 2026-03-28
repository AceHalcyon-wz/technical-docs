# 时序同步机制

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#时序同步 #时间戳 #硬件触发 #软件同步 #NTP同步 #四级精度
- 关联模块：设备互锁保护、自动化实验流程编排
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 文档导航

- **[README.md](./README.md)** - 时序同步概述（当前文档）
- **[hardware-sync.md](./hardware-sync.md)** - 硬件触发同步
- **[software-sync.md](./software-sync.md)** - 软件时序控制

---

## 概述

**时序同步机制**是CAUC-SEP项目多设备协同控制的核心技术基础，确保步进电机、皮安表、温度控制器、电磁铁等设备在复杂实验场景中实现精确的时序协同。本章节详细阐述四级精度标准、硬件触发同步机制、软件时序控制方法。

### 四级精度标准

| 精度等级 | 同步误差 | 适用场景 | 实现方式 |
|---------|---------|---------|---------|
| **Level 1** | **±1ms** | 硬件触发同步、高速采集触发 | 外部硬件触发线 |
| **Level 2** | **±5ms** | 多设备联动控制、精密测量 | 内部硬件触发 |
| **Level 3** | **±10ms** | 常规协同操作、温度-运动联动 | 软件定时器同步 |
| **Level 4** | **±100ms** | 低速状态监控、日志记录 | NTP时间同步 |

### 时序同步架构

```
┌─────────────────────────────────────────────────────────────┐
│                    时序同步架构                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  硬件层同步                                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  外部触发 → 内部触发 → 触发延迟校准                     │  │
│  │  - Level 1精度 (±1ms)                                 │  │
│  │  - Level 2精度 (±5ms)                                 │  │
│  └──────────────────────────────────────────────────────┘  │
│                           ↓                                 │
│  软件层同步                                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  定时器同步 → 任务调度 → 时隙分配                       │  │
│  │  - Level 3精度 (±10ms)                                │  │
│  └──────────────────────────────────────────────────────┘  │
│                           ↓                                 │
│  网络层同步                                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  NTP时间同步 → 本地时钟校准 → 时间戳对齐                │  │
│  │  - Level 4精度 (±100ms)                               │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 核心数据结构

### 统一时间戳结构

```python
# backend/services/timing_sync/unified_timestamp.py

"""
文件名: unified_timestamp.py
路径: backend/services/timing_sync/unified_timestamp.py
功能: 统一时间戳定义与转换
"""

from dataclasses import dataclass
from typing import Optional
import time


@dataclass
class UnifiedTimestamp:
    """
    统一时间戳结构
    
    Attributes:
        device_id: 设备ID
        timestamp_ms: 毫秒级时间戳
        source: 时间戳来源 (hardware/software/ntp)
        precision_level: 精度等级 (1-4)
        sync_group_id: 同步组ID
        offset_ms: 与参考时间的偏差（毫秒）
    """
    device_id: str
    timestamp_ms: int
    source: str
    precision_level: int
    sync_group_id: Optional[int] = None
    offset_ms: float = 0.0
    
    @classmethod
    def now(cls, device_id: str, precision_level: int = 3) -> "UnifiedTimestamp":
        """
        创建当前时间戳
        
        Args:
            device_id: 设备ID
            precision_level: 精度等级
            
        Returns:
            统一时间戳实例
        """
        return cls(
            device_id=device_id,
            timestamp_ms=int(time.time() * 1000),
            source="software",
            precision_level=precision_level
        )
```

### 同步状态结构

```python
# backend/services/timing_sync/sync_status.py

from dataclasses import dataclass
from typing import List
from enum import Enum


class SyncStatus(Enum):
    """同步状态枚举"""
    UNSYNCHRONIZED = "unsynchronized"
    SYNCHRONIZING = "synchronizing"
    SYNCHRONIZED = "synchronized"
    ERROR = "error"


@dataclass
class SyncStatusInfo:
    """
    同步状态信息
    
    Attributes:
        status: 当前同步状态
        precision_level: 当前精度等级
        last_sync_time: 最后同步时间
        sync_error_ms: 同步误差（毫秒）
        device_count: 已同步设备数
        device_ids: 已同步设备ID列表
    """
    status: SyncStatus
    precision_level: int
    last_sync_time: float
    sync_error_ms: float
    device_count: int
    device_ids: List[str]
```

---

## 文档结构说明

### 1. 硬件触发同步

详见 [hardware-sync.md](./hardware-sync.md)，包含：

- **外部触发架构** - **ExternalTriggerConfig**配置、触发信号路由、多设备级联
- **内部触发架构** - **InternalTriggerConfig**配置、主从设备同步
- **触发延迟校准** - **TriggerDelayCalibrator**校准器、延迟补偿算法

### 2. 软件时序控制

详见 [software-sync.md](./software-sync.md)，包含：

- **定时器同步** - **SynchronizedTimer**同步定时器、**TimerTask**任务定义
- **任务调度** - **TaskScheduler**调度器、**ScheduledTask**调度任务
- **时隙分配** - **TimeSlotAllocator**时隙分配器、冲突检测
- **NTP时间同步** - **NTPTimeSynchronizer**同步器、**LocalClockCalibrator**校准器

---

## 同步监控服务

```python
# backend/services/timing_sync/sync_monitor.py

"""
文件名: sync_monitor.py
路径: backend/services/timing_sync/sync_monitor.py
功能: 时序同步监控服务
"""

from typing import Dict, List, Callable, Optional
from dataclasses import dataclass, field
import threading
import time

from backend.services.timing_sync.unified_timestamp import UnifiedTimestamp
from backend.services.timing_sync.sync_status import SyncStatus, SyncStatusInfo


@dataclass
class SyncMonitorConfig:
    """
    同步监控配置
    
    Attributes:
        check_interval_ms: 检查间隔（毫秒）
        max_tolerance_ms: 最大容差（毫秒）
        alert_threshold_ms: 告警阈值（毫秒）
    """
    check_interval_ms: int = 100
    max_tolerance_ms: float = 10.0
    alert_threshold_ms: float = 15.0


class SyncMonitor:
    """
    同步监控器
    
    实时监控设备时序同步状态，生成告警，记录同步历史。
    """
    
    def __init__(self, config: Optional[SyncMonitorConfig] = None) -> None:
        """
        初始化同步监控器
        
        Args:
            config: 监控配置
        """
        self._config = config or SyncMonitorConfig()
        self._device_timestamps: Dict[str, UnifiedTimestamp] = {}
        self._sync_status = SyncStatusInfo(
            status=SyncStatus.UNSYNCHRONIZED,
            precision_level=4,
            last_sync_time=0.0,
            sync_error_ms=0.0,
            device_count=0,
            device_ids=[]
        )
        self._callbacks: List[Callable[[SyncStatusInfo], None]] = []
        self._lock = threading.Lock()
    
    def register_device(self, device_id: str) -> None:
        """
        注册设备
        
        Args:
            device_id: 设备ID
        """
        with self._lock:
            if device_id not in self._device_timestamps:
                self._device_timestamps[device_id] = UnifiedTimestamp.now(device_id)
    
    def update_timestamp(self, timestamp: UnifiedTimestamp) -> None:
        """
        更新设备时间戳
        
        Args:
            timestamp: 统一时间戳
        """
        with self._lock:
            self._device_timestamps[timestamp.device_id] = timestamp
            self._check_sync_status()
    
    def _check_sync_status(self) -> None:
        """
        检查同步状态
        
        计算所有设备时间戳的最大偏差，更新同步状态。
        """
        if len(self._device_timestamps) < 2:
            return
        
        timestamps = [ts.timestamp_ms for ts in self._device_timestamps.values()]
        max_spread = max(timestamps) - min(timestamps)
        
        if max_spread <= self._config.max_tolerance_ms:
            new_status = SyncStatus.SYNCHRONIZED
        elif max_spread <= self._config.alert_threshold_ms:
            new_status = SyncStatus.SYNCHRONIZING
        else:
            new_status = SyncStatus.ERROR
        
        self._sync_status = SyncStatusInfo(
            status=new_status,
            precision_level=self._determine_precision_level(max_spread),
            last_sync_time=time.time(),
            sync_error_ms=float(max_spread),
            device_count=len(self._device_timestamps),
            device_ids=list(self._device_timestamps.keys())
        )
        
        self._notify_callbacks()
    
    def _determine_precision_level(self, spread_ms: float) -> int:
        """
        根据时间偏差确定精度等级
        
        Args:
            spread_ms: 时间偏差（毫秒）
            
        Returns:
            精度等级 (1-4)
        """
        if spread_ms <= 1:
            return 1
        elif spread_ms <= 5:
            return 2
        elif spread_ms <= 10:
            return 3
        else:
            return 4
    
    def _notify_callbacks(self) -> None:
        """
        通知所有注册的回调函数
        """
        for callback in self._callbacks:
            try:
                callback(self._sync_status)
            except Exception:
                pass
    
    def get_sync_status(self) -> SyncStatusInfo:
        """
        获取当前同步状态
        
        Returns:
            同步状态信息
        """
        with self._lock:
            return self._sync_status
```

---

## 关联上下文

- → 关联：[硬件触发同步](./hardware-sync.md) - 外部/内部触发架构与延迟校准
- → 关联：[软件时序控制](./software-sync.md) - 定时器同步、任务调度、NTP同步
- → 关联：[设备互锁保护](../interlock-protection/README.md) - 互锁规则与状态机设计
- → 关联：[自动化实验流程编排](../experiment-orchestration/README.md) - 流程模板与执行引擎
- → 关联：[协同测试](../coordination-testing/README.md) - 时序精度测试方法

---

## 版本历史

| 版本 | 日期 | 修改内容 | 作者 |
|-----|------|---------|------|
| v1.0.0 | 2026-03-27 | 初始版本，创建文档框架 | Agent |
| v2.0.0 | 2026-03-28 | 优化元数据、加粗关键术语、增补关联上下文 | Agent |
