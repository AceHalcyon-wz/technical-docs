# 硬件触发同步机制

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#设备控制 #硬件同步 #ExternalTriggerConfig #InternalTriggerConfig #TriggerDelayCalibrator
- 关联模块：[14-multi-device-coordination/timing-sync/README.md](./README.md)、[software-sync.md](./software-sync.md)
- 适用范围：CAUC-SEP项目硬件触发同步机制开发与延迟校准

## 文档导航

- **[README.md](./README.md)** - 时序同步概述
- **[hardware-sync.md](./hardware-sync.md)** - 硬件触发同步（当前文档）
- **[software-sync.md](./software-sync.md)** - 软件时序控制

## 目录

- [概述](#概述)
- [触发源类型](#触发源类型)
- [外部触发同步](#外部触发同步)
  - [外部触发架构](#外部触发架构)
  - [外部触发配置](#外部触发配置)
- [内部触发同步](#内部触发同步)
  - [内部触发架构](#内部触发架构)
  - [内部触发配置](#内部触发配置)
- [触发延迟校准](#触发延迟校准)
  - [延迟校准原理](#延迟校准原理)
  - [延迟校准实现](#延迟校准实现)
- [完整代码示例](#完整代码示例)
- [相关文档](#相关文档)
- [版本历史](#版本历史)

## 概述

硬件触发同步是CAUC-SEP项目实现Level 1高精度同步（±1ms）的核心技术。通过硬件触发信号实现设备间的精确同步，适用于皮安表外部触发采集、压电控制器快速响应、电磁铁开关同步等高精度场景。

**返回导航**: [时序同步机制概述](./README.md)

---

## 触发源类型

CAUC-SEP项目支持三类硬件触发源，满足不同同步场景需求：

### 触发源分类表

| 触发源类型 | 触发信号 | 延迟特性 | 适用场景 | 精度等级 |
|-----------|---------|---------|---------|---------|
| 电机IO输出 | 上升沿/下降沿 | <1ms | 位置触发采集 | Level 1 |
| 外部信号发生器 | TTL电平 | <0.1ms | 精密时序控制 | Level 1 |
| 手动触发按钮 | 开关信号 | 不定 | 调试测试 | Level 3 |

---

## 外部触发同步

### 外部触发架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        外部触发同步架构                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────┐                                                      │
│  │ 外部信号源   │ ──────┐                                              │
│  │ (信号发生器) │       │                                              │
│  └──────────────┘       │                                              │
│                         ↓                                              │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │                    触发分配器 (Trigger Distributor)                │ │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐ │ │
│  │  │ 信号调理   │  │ 延迟控制   │  │ 信号分配   │  │ 状态监控   │ │ │
│  │  └────────────┘  └────────────┘  └────────────┘  └────────────┘ │ │
│  └──────────────────────────┬───────────────────────────────────────┘ │
│                             │                                          │
│              ┌──────────────┼──────────────┐                          │
│              ↓              ↓              ↓                          │
│        ┌──────────┐  ┌──────────┐  ┌──────────┐                      │
│        │ 皮安表   │  │ 压电控制 │  │ 电磁铁   │                      │
│        │ 外部触发 │  │ 器触发   │  │ 触发     │                      │
│        └──────────┘  └──────────┘  └──────────┘                      │
│                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

### 外部触发配置

```python
from dataclasses import dataclass, field
from enum import Enum
from typing import Any, Dict, List, Optional


class TriggerEdge(Enum):
    """触发边沿类型枚举"""
    RISING = "rising"    # 上升沿触发
    FALLING = "falling"  # 下降沿触发
    BOTH = "both"        # 双边沿触发


class TriggerMode(Enum):
    """触发模式枚举"""
    IMMEDIATE = "immediate"    # 立即触发
    DELAYED = "delayed"        # 延迟触发
    CONDITIONAL = "conditional"  # 条件触发


@dataclass
class ExternalTriggerConfig:
    """
    外部触发配置数据结构
    
    Attributes:
        trigger_id: 触发器ID
        trigger_source: 触发源（external_generator/motor_io/manual）
        trigger_edge: 触发边沿类型
        trigger_mode: 触发模式
        trigger_delay_ms: 触发延迟（毫秒）
        target_devices: 目标设备列表
        signal_level: 信号电平（TTL/CMOS）
        pulse_width_us: 脉冲宽度（微秒）
    """
    trigger_id: str
    trigger_source: str
    trigger_edge: TriggerEdge = TriggerEdge.RISING
    trigger_mode: TriggerMode = TriggerMode.IMMEDIATE
    trigger_delay_ms: int = 0
    target_devices: List[str] = field(default_factory=list)
    signal_level: str = "TTL"
    pulse_width_us: int = 100
    
    def to_dict(self) -> dict:
        """转换为字典格式"""
        return {
            "trigger_id": self.trigger_id,
            "trigger_source": self.trigger_source,
            "trigger_edge": self.trigger_edge.value,
            "trigger_mode": self.trigger_mode.value,
            "trigger_delay_ms": self.trigger_delay_ms,
            "target_devices": self.target_devices,
            "signal_level": self.signal_level,
            "pulse_width_us": self.pulse_width_us,
        }


@dataclass
class TriggerResponse:
    """
    触发响应数据结构
    
    Attributes:
        device_id: 设备ID
        response_time_ms: 响应时间（毫秒）
        actual_delay_ms: 实际延迟（毫秒）
        success: 是否成功
        error_message: 错误信息
        timestamp: 时间戳
    """
    device_id: str
    response_time_ms: float
    actual_delay_ms: float
    success: bool
    error_message: str = ""
    timestamp: float = 0.0
    
    def to_dict(self) -> dict:
        """转换为字典格式"""
        return {
            "device_id": self.device_id,
            "response_time_ms": self.response_time_ms,
            "actual_delay_ms": self.actual_delay_ms,
            "success": self.success,
            "error_message": self.error_message,
            "timestamp": self.timestamp,
        }


class ExternalTriggerManager:
    """
    外部触发管理器
    
    管理外部触发信号的配置、分发和监控。
    """
    
    def __init__(self):
        """初始化外部触发管理器"""
        self._trigger_configs: Dict[str, ExternalTriggerConfig] = {}
        self._trigger_responses: Dict[str, List[TriggerResponse]] = {}
        self._trigger_count = 0
    
    def configure_trigger(self, config: ExternalTriggerConfig) -> bool:
        """
        配置外部触发器
        
        Args:
            config: 触发器配置
        
        Returns:
            bool: 配置是否成功
        """
        if config.trigger_id in self._trigger_configs:
            return False
        
        self._trigger_configs[config.trigger_id] = config
        self._trigger_responses[config.trigger_id] = []
        
        return True
    
    def get_trigger_config(self, trigger_id: str) -> Optional[ExternalTriggerConfig]:
        """
        获取触发器配置
        
        Args:
            trigger_id: 触发器ID
        
        Returns:
            Optional[ExternalTriggerConfig]: 触发器配置
        """
        return self._trigger_configs.get(trigger_id)
    
    def record_trigger_response(self, response: TriggerResponse) -> None:
        """
        记录触发响应
        
        Args:
            response: 触发响应
        """
        trigger_id = f"trigger_{response.device_id}"
        if trigger_id not in self._trigger_responses:
            self._trigger_responses[trigger_id] = []
        
        self._trigger_responses[trigger_id].append(response)
    
    def get_trigger_statistics(self, trigger_id: str) -> dict:
        """
        获取触发统计信息
        
        Args:
            trigger_id: 触发器ID
        
        Returns:
            dict: 统计信息
        """
        responses = self._trigger_responses.get(trigger_id, [])
        
        if not responses:
            return {
                "trigger_id": trigger_id,
                "total_count": 0,
                "success_count": 0,
                "success_rate": 0.0,
                "avg_response_time_ms": 0.0,
                "avg_delay_ms": 0.0,
            }
        
        successful = [r for r in responses if r.success]
        
        return {
            "trigger_id": trigger_id,
            "total_count": len(responses),
            "success_count": len(successful),
            "success_rate": len(successful) / len(responses),
            "avg_response_time_ms": sum(r.response_time_ms for r in successful) / len(successful) if successful else 0.0,
            "avg_delay_ms": sum(r.actual_delay_ms for r in successful) / len(successful) if successful else 0.0,
        }
```

---

## 内部触发同步

### 内部触发架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        内部触发同步架构                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │                    内部触发控制器 (Internal Trigger Controller)    │ │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐ │ │
│  │  │ 定时器     │  │ 条件判断   │  │ 事件监听   │  │ 状态机     │ │ │
│  │  └────────────┘  └────────────┘  └────────────┘  └────────────┘ │ │
│  └──────────────────────────┬───────────────────────────────────────┘ │
│                             │                                          │
│         ┌───────────────────┼───────────────────┐                     │
│         ↓                   ↓                   ↓                     │
│   ┌──────────┐        ┌──────────┐        ┌──────────┐               │
│   │ 定时触发 │        │ 条件触发 │        │ 事件触发 │               │
│   └────┬─────┘        └────┬─────┘        └────┬─────┘               │
│        │                   │                   │                      │
│        ↓                   ↓                   ↓                      │
│   ┌──────────┐        ┌──────────┐        ┌──────────┐               │
│   │ 周期采集 │        │ 位置触发 │        │ 报警触发 │               │
│   └──────────┘        └──────────┘        └──────────┘               │
│                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

### 内部触发配置

```python
from dataclasses import dataclass, field
from enum import Enum
from typing import Any, Callable, Dict, List, Optional


class InternalTriggerType(Enum):
    """内部触发类型枚举"""
    TIMER = "timer"           # 定时触发
    CONDITION = "condition"   # 条件触发
    EVENT = "event"           # 事件触发
    POSITION = "position"     # 位置触发


@dataclass
class InternalTriggerConfig:
    """
    内部触发配置数据结构
    
    Attributes:
        trigger_id: 触发器ID
        trigger_type: 触发类型
        interval_ms: 触发间隔（毫秒）
        condition: 触发条件表达式
        target_devices: 目标设备列表
        enabled: 是否启用
        max_triggers: 最大触发次数（0表示无限）
    """
    trigger_id: str
    trigger_type: InternalTriggerType
    interval_ms: int = 1000
    condition: str = ""
    target_devices: List[str] = field(default_factory=list)
    enabled: bool = True
    max_triggers: int = 0
    
    def to_dict(self) -> dict:
        """转换为字典格式"""
        return {
            "trigger_id": self.trigger_id,
            "trigger_type": self.trigger_type.value,
            "interval_ms": self.interval_ms,
            "condition": self.condition,
            "target_devices": self.target_devices,
            "enabled": self.enabled,
            "max_triggers": self.max_triggers,
        }


class InternalTriggerManager:
    """
    内部触发管理器
    
    管理内部触发信号的配置、执行和监控。
    """
    
    def __init__(self):
        """初始化内部触发管理器"""
        self._trigger_configs: Dict[str, InternalTriggerConfig] = {}
        self._trigger_callbacks: Dict[str, Callable] = {}
        self._trigger_counts: Dict[str, int] = {}
    
    def register_trigger(
        self,
        config: InternalTriggerConfig,
        callback: Callable
    ) -> bool:
        """
        注册内部触发器
        
        Args:
            config: 触发器配置
            callback: 触发回调函数
        
        Returns:
            bool: 注册是否成功
        """
        if config.trigger_id in self._trigger_configs:
            return False
        
        self._trigger_configs[config.trigger_id] = config
        self._trigger_callbacks[config.trigger_id] = callback
        self._trigger_counts[config.trigger_id] = 0
        
        return True
    
    def check_trigger_condition(self, trigger_id: str, context: dict) -> bool:
        """
        检查触发条件
        
        Args:
            trigger_id: 触发器ID
            context: 上下文数据
        
        Returns:
            bool: 是否满足触发条件
        """
        config = self._trigger_configs.get(trigger_id)
        if not config or not config.enabled:
            return False
        
        # 检查最大触发次数
        if config.max_triggers > 0:
            if self._trigger_counts.get(trigger_id, 0) >= config.max_triggers:
                return False
        
        # 根据触发类型检查条件
        if config.trigger_type == InternalTriggerType.CONDITION:
            try:
                return bool(eval(config.condition, {"__builtins__": {}}, context))
            except Exception:
                return False
        
        return True
    
    def execute_trigger(self, trigger_id: str) -> bool:
        """
        执行触发
        
        Args:
            trigger_id: 触发器ID
        
        Returns:
            bool: 执行是否成功
        """
        callback = self._trigger_callbacks.get(trigger_id)
        if not callback:
            return False
        
        try:
            callback()
            self._trigger_counts[trigger_id] = self._trigger_counts.get(trigger_id, 0) + 1
            return True
        except Exception:
            return False
```

---

## 触发延迟校准

### 延迟校准原理

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        触发延迟校准流程                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────┐                                                      │
│  │ 发送测试触发 │                                                      │
│  └─────┬────────┘                                                      │
│        │                                                                │
│        ↓                                                                │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │                    测量各设备响应时间                              │ │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐                 │ │
│  │  │ 设备A      │  │ 设备B      │  │ 设备C      │                 │ │
│  │  │ 延迟: 2ms  │  │ 延迟: 5ms  │  │ 延迟: 3ms  │                 │ │
│  │  └────────────┘  └────────────┘  └────────────┘                 │ │
│  └──────────────────────────┬───────────────────────────────────────┘ │
│                             │                                          │
│                             ↓                                          │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │                    计算补偿延迟                                    │ │
│  │  最大延迟: 5ms (设备B)                                            │ │
│  │  补偿延迟: 设备A = 5-2 = 3ms, 设备B = 0ms, 设备C = 5-3 = 2ms     │ │
│  └──────────────────────────┬───────────────────────────────────────┘ │
│                             │                                          │
│                             ↓                                          │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │                    应用延迟补偿                                    │ │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐                 │ │
│  │  │ 设备A      │  │ 设备B      │  │ 设备C      │                 │ │
│  │  │ 补偿: 3ms  │  │ 补偿: 0ms  │  │ 补偿: 2ms  │                 │ │
│  │  └────────────┘  └────────────┘  └────────────┘                 │ │
│  └──────────────────────────┬───────────────────────────────────────┘ │
│                             │                                          │
│                             ↓                                          │
│  ┌──────────────┐                                                      │
│  │ 同步触发完成 │                                                      │
│  └──────────────┘                                                      │
│                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

### 延迟校准实现

```python
import asyncio
import time
from dataclasses import dataclass, field
from typing import Dict, List, Optional, Tuple


@dataclass
class DelayCalibrationResult:
    """
    延迟校准结果数据结构
    
    Attributes:
        device_id: 设备ID
        measured_delay_ms: 测量延迟（毫秒）
        compensation_delay_ms: 补偿延迟（毫秒）
        calibration_time: 校准时间
        calibration_count: 校准次数
        std_dev_ms: 标准差（毫秒）
    """
    device_id: str
    measured_delay_ms: float
    compensation_delay_ms: float
    calibration_time: float
    calibration_count: int = 1
    std_dev_ms: float = 0.0
    
    def to_dict(self) -> dict:
        """转换为字典格式"""
        return {
            "device_id": self.device_id,
            "measured_delay_ms": self.measured_delay_ms,
            "compensation_delay_ms": self.compensation_delay_ms,
            "calibration_time": self.calibration_time,
            "calibration_count": self.calibration_count,
            "std_dev_ms": self.std_dev_ms,
        }


class TriggerDelayCalibrator:
    """
    触发延迟校准器
    
    测量和补偿各设备的触发响应延迟，确保多设备同步触发精度。
    """
    
    def __init__(self, calibration_samples: int = 10):
        """
        初始化延迟校准器
        
        Args:
            calibration_samples: 校准采样次数
        """
        self._calibration_samples = calibration_samples
        self._calibration_results: Dict[str, DelayCalibrationResult] = {}
    
    async def calibrate_device(
        self,
        device_id: str,
        trigger_func: callable,
        response_check_func: callable
    ) -> DelayCalibrationResult:
        """
        校准单个设备的触发延迟
        
        Args:
            device_id: 设备ID
            trigger_func: 触发函数
            response_check_func: 响应检查函数
        
        Returns:
            DelayCalibrationResult: 校准结果
        """
        delays = []
        
        for _ in range(self._calibration_samples):
            start_time = time.time()
            await trigger_func()
            
            # 等待设备响应
            while not await response_check_func():
                await asyncio.sleep(0.0001)  # 100μs检查间隔
            
            end_time = time.time()
            delay_ms = (end_time - start_time) * 1000
            delays.append(delay_ms)
            
            # 等待设备复位
            await asyncio.sleep(0.1)
        
        # 计算统计数据
        avg_delay = sum(delays) / len(delays)
        std_dev = (sum((d - avg_delay) ** 2 for d in delays) / len(delays)) ** 0.5
        
        result = DelayCalibrationResult(
            device_id=device_id,
            measured_delay_ms=avg_delay,
            compensation_delay_ms=0.0,  # 后续计算
            calibration_time=time.time(),
            calibration_count=len(delays),
            std_dev_ms=std_dev,
        )
        
        self._calibration_results[device_id] = result
        return result
    
    async def calibrate_all_devices(
        self,
        device_configs: Dict[str, Tuple[callable, callable]]
    ) -> Dict[str, DelayCalibrationResult]:
        """
        校准所有设备的触发延迟
        
        Args:
            device_configs: 设备配置字典 {device_id: (trigger_func, response_check_func)}
        
        Returns:
            Dict[str, DelayCalibrationResult]: 校准结果字典
        """
        results = {}
        
        for device_id, (trigger_func, response_check_func) in device_configs.items():
            result = await self.calibrate_device(
                device_id,
                trigger_func,
                response_check_func
            )
            results[device_id] = result
        
        # 计算补偿延迟
        self._calculate_compensation_delays(results)
        
        return results
    
    def _calculate_compensation_delays(
        self,
        results: Dict[str, DelayCalibrationResult]
    ) -> None:
        """
        计算补偿延迟
        
        Args:
            results: 校准结果字典
        """
        if not results:
            return
        
        # 找到最大延迟
        max_delay = max(r.measured_delay_ms for r in results.values())
        
        # 计算每个设备的补偿延迟
        for device_id, result in results.items():
            result.compensation_delay_ms = max_delay - result.measured_delay_ms
    
    def get_compensation_delay(self, device_id: str) -> float:
        """
        获取设备补偿延迟
        
        Args:
            device_id: 设备ID
        
        Returns:
            float: 补偿延迟（毫秒）
        """
        result = self._calibration_results.get(device_id)
        return result.compensation_delay_ms if result else 0.0
    
    def get_calibration_summary(self) -> dict:
        """
        获取校准摘要
        
        Returns:
            dict: 校准摘要信息
        """
        if not self._calibration_results:
            return {
                "device_count": 0,
                "max_delay_ms": 0.0,
                "min_delay_ms": 0.0,
                "avg_delay_ms": 0.0,
            }
        
        delays = [r.measured_delay_ms for r in self._calibration_results.values()]
        
        return {
            "device_count": len(self._calibration_results),
            "max_delay_ms": max(delays),
            "min_delay_ms": min(delays),
            "avg_delay_ms": sum(delays) / len(delays),
            "devices": {
                device_id: result.to_dict()
                for device_id, result in self._calibration_results.items()
            },
        }
```

---

## 完整代码示例

### 示例：硬件触发同步采集

```python
"""
硬件触发同步采集示例

实现电机位置触发皮安表采集的精确同步。
"""

import asyncio
import time
from typing import Optional


class HardwareTriggeredAcquisition:
    """
    硬件触发同步采集控制器
    
    实现电机运动到指定位置时，自动触发皮安表采集数据。
    时序精度要求：±1ms
    
    Example:
        >>> controller = HardwareTriggeredAcquisition()
        >>> controller.configure(
        ...     motor_device=motor_service,
        ...     picoammeter_device=picoammeter_service,
        ...     trigger_positions=[1000, 2000, 3000, 4000, 5000]
        ... )
        >>> await controller.start()
    """
    
    def __init__(self):
        """初始化硬件触发采集控制器"""
        self._motor_device = None
        self._picoammeter_device = None
        self._trigger_positions: list[int] = []
        self._is_running = False
        self._monitor_task: Optional[asyncio.Task] = None
        
        # 延迟校准器
        self._delay_calibrator = TriggerDelayCalibrator()
        
        # 触发管理器
        self._trigger_manager = ExternalTriggerManager()
    
    def configure(
        self,
        motor_device: Any,
        picoammeter_device: Any,
        trigger_positions: list[int],
        sample_interval_ms: int = 100
    ) -> None:
        """
        配置触发采集参数
        
        Args:
            motor_device: 电机设备实例
            picoammeter_device: 皮安表设备实例
            trigger_positions: 触发位置列表（脉冲单位）
            sample_interval_ms: 采集间隔（毫秒）
        """
        self._motor_device = motor_device
        self._picoammeter_device = picoammeter_device
        self._trigger_positions = sorted(trigger_positions)
        self._sample_interval_ms = sample_interval_ms
    
    async def calibrate_trigger_delay(self) -> dict:
        """
        校准触发延迟
        
        Returns:
            dict: 校准结果
        """
        if not self._motor_device or not self._picoammeter_device:
            return {}
        
        # 校准电机触发延迟
        motor_result = await self._delay_calibrator.calibrate_device(
            device_id="motor",
            trigger_func=lambda: self._motor_device.trigger_io(1),
            response_check_func=lambda: self._motor_device.get_io_status(1)
        )
        
        # 校准皮安表响应延迟
        picoammeter_result = await self._delay_calibrator.calibrate_device(
            device_id="picoammeter",
            trigger_func=lambda: self._picoammeter_device.start_measurement(),
            response_check_func=lambda: self._picoammeter_device.is_measuring()
        )
        
        return self._delay_calibrator.get_calibration_summary()
    
    async def start(self) -> bool:
        """
        启动位置触发采集
        
        Returns:
            bool: 启动是否成功
        """
        if self._is_running:
            return False
        
        # 校准触发延迟
        await self.calibrate_trigger_delay()
        
        self._is_running = True
        
        # 启动位置监控任务
        self._monitor_task = asyncio.create_task(self._position_monitor_loop())
        
        return True
    
    async def stop(self) -> None:
        """停止触发采集"""
        self._is_running = False
        
        if self._monitor_task:
            self._monitor_task.cancel()
            try:
                await self._monitor_task
            except asyncio.CancelledError:
                pass
    
    async def _position_monitor_loop(self) -> None:
        """位置监控主循环"""
        trigger_index = 0
        last_trigger_time = 0
        
        try:
            while self._is_running and trigger_index < len(self._trigger_positions):
                current_time = time.time()
                
                # 获取电机当前位置
                current_position = await self._get_motor_position()
                target_position = self._trigger_positions[trigger_index]
                
                # 检查是否到达触发位置（±10脉冲容差）
                if abs(current_position - target_position) <= 10:
                    # 检查采集间隔
                    if (current_time - last_trigger_time) * 1000 >= self._sample_interval_ms:
                        # 触发皮安表采集
                        await self._trigger_picoammeter_sample(target_position)
                        last_trigger_time = current_time
                        trigger_index += 1
                
                # 1ms轮询间隔（高精度同步）
                await asyncio.sleep(0.001)
        
        except asyncio.CancelledError:
            pass
        except Exception as e:
            print(f"[HardwareTrigger] Monitor loop error: {e}")
        finally:
            self._is_running = False
    
    async def _get_motor_position(self) -> int:
        """
        获取电机当前位置
        
        Returns:
            int: 当前位置（脉冲）
        """
        if hasattr(self._motor_device, 'get_current_position'):
            if asyncio.iscoroutinefunction(self._motor_device.get_current_position):
                return await self._motor_device.get_current_position()
            else:
                return self._motor_device.get_current_position()
        return 0
    
    async def _trigger_picoammeter_sample(self, position: int) -> None:
        """
        触发皮安表采集
        
        Args:
            position: 触发位置
        """
        # 获取补偿延迟
        compensation_delay = self._delay_calibrator.get_compensation_delay("picoammeter")
        
        # 应用延迟补偿
        if compensation_delay > 0:
            await asyncio.sleep(compensation_delay / 1000.0)
        
        # 记录触发时间
        timestamp = time.time()
        
        # 执行采集
        try:
            if hasattr(self._picoammeter_device, 'read_current'):
                if asyncio.iscoroutinefunction(self._picoammeter_device.read_current):
                    current_value = await self._picoammeter_device.read_current()
                else:
                    current_value = self._picoammeter_device.read_current()
                
                # 记录采集数据
                self._record_sample(position, current_value, timestamp)
        
        except Exception as e:
            print(f"[HardwareTrigger] Sample error: {e}")
    
    def _record_sample(
        self,
        position: int,
        current: float,
        timestamp: float
    ) -> None:
        """
        记录采集数据
        
        Args:
            position: 位置
            current: 电流值
            timestamp: 时间戳
        """
        # 实现数据记录逻辑
        print(f"[Sample] Position: {position}, Current: {current:.6f}A, Time: {timestamp:.3f}")
```

---

## 相关文档

- [时序同步机制概述](./README.md) - 同步架构与精度标准
- [软件时序控制机制](./software-sync.md) - 定时器同步、任务调度
- [设备互锁保护](../设备互锁保护.md) - 互锁规则与状态机设计
- [硬件抽象层](../../04-核心模块/硬件抽象层.md) - 设备统一抽象接口

---

## 版本历史

| 版本 | 日期 | 修改内容 | 作者 |
|-----|------|---------|------|
| v1.0.0 | 2026-03-27 | 初始版本，创建文档框架 | Agent |
| v2.0.0 | 2026-03-28 | 从主文档拆分，完善硬件触发同步机制 | Agent |
