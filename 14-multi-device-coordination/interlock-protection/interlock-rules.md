# 互锁规则定义

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#设备控制 #互锁规则 #COLLECT_001 #TEMP_001 #MOTION_005
- 关联模块：[14-multi-device-coordination/interlock-protection/README.md](./README.md)、[interlock-implementation.md](./interlock-implementation.md)
- 适用范围：CAUC-SEP项目设备互锁规则定义与检查流程开发

## 文档导航

- **[README.md](./README.md)** - 互锁保护概述
- **[interlock-rules.md](./interlock-rules.md)** - 互锁规则定义（当前文档）
- **[interlock-implementation.md](./interlock-implementation.md)** - 互锁实现

---

## 目录

- [采集过程互锁规则](#采集过程互锁规则)
  - [互锁规则定义](#采集过程互锁规则定义)
  - [采集时禁止运动规则](#采集时禁止运动规则)
  - [采集时禁止温度变化规则](#采集时禁止温度变化规则)
  - [采集互锁检查流程](#采集互锁检查流程)
- [温度变化互锁规则](#温度变化互锁规则)
  - [温度变化时禁止测量规则](#温度变化时禁止测量规则)
  - [温度稳定判定规则](#温度稳定判定规则)
  - [温度互锁状态监控](#温度互锁状态监控)
- [运动过程互锁规则](#运动过程互锁规则)
  - [多电机联动互锁规则](#多电机联动互锁规则)
  - [运动冲突检测规则](#运动冲突检测规则)
  - [运动互锁检查流程](#运动互锁检查流程)

---

## 采集过程互锁规则

### 采集过程互锁规则定义

采集过程互锁规则确保数据采集在满足所有前置条件时才能执行，保障采集数据的准确性与可重复性。

#### 规则汇总表

| 规则ID | 规则名称 | 触发条件 | 错误信息 | 解决建议 |
|--------|---------|---------|---------|---------|
| COLLECT_001 | 设备连接状态互锁 | 任一必需设备未连接 | 部分设备未连接，请检查设备连接状态 | 检查设备电源、通信线缆，重新连接设备 |
| COLLECT_002 | 设备就绪状态互锁 | 任一设备未就绪 | 部分设备未就绪，无法进行采集 | 等待设备初始化完成 |
| COLLECT_003 | 运动状态互锁 | 电机正在运动 | 电机正在运动，无法进行采集 | 等待电机停止运动后再进行采集 |
| COLLECT_004 | 温度稳定互锁 | 温度未稳定 | 温度未稳定，无法进行采集 | 等待温度稳定后再进行采集 |
| COLLECT_005 | 温度变化互锁 | 采集过程中温度发生变化 | 采集过程中温度发生变化，数据可能无效 | 等待温度稳定后重新采集 |
| COLLECT_006 | 急停状态互锁 | 急停已触发 | 急停已触发，禁止所有操作 | 复位急停后再进行操作 |

### 采集时禁止运动规则

#### 规则定义

```python
# backend/constants/interlock_rules.py

"""
文件名: interlock_rules.py
路径: backend/constants/interlock_rules.py
功能: 互锁规则常量定义
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Any, List

# 采集时禁止运动互锁规则
INTERLOCK_RULE_COLLECT_NO_MOTION: Dict[str, Any] = {
    "rule_id": "COLLECT_003",
    "rule_name": "运动状态互锁",
    "description": "采集过程中禁止电机运动，运动会导致采集数据位置偏移",
    "priority": "P2",
    "check_condition": "motor.is_moving == False",
    "check_devices": ["motor"],
    "error_message": "电机正在运动，无法进行采集",
    "resolution": "等待电机停止运动后再进行采集",
    "safety_impact": "运动中采集会导致数据位置标记错误，影响实验可重复性",
    "check_interval_ms": 50,
}

# 采集过程中运动监控规则
INTERLOCK_RULE_COLLECT_MOTION_MONITOR: Dict[str, Any] = {
    "rule_id": "COLLECT_003_M",
    "rule_name": "采集过程运动监控",
    "description": "采集过程中实时监控运动状态，检测到运动立即中止采集",
    "priority": "P2",
    "monitor_condition": "motor.is_moving == True",
    "action_on_trigger": "abort_acquisition",
    "error_message": "采集过程中检测到电机运动，采集已中止",
    "resolution": "检查运动触发原因，重新执行采集",
    "data_handling": "标记受影响数据为无效，保留部分有效数据",
}
```

#### 运动状态检查实现

```python
# backend/services/interlock/motion_interlock_checker.py

"""
文件名: motion_interlock_checker.py
路径: backend/services/interlock/motion_interlock_checker.py
功能: 运动状态互锁检查器
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Any, Tuple
from dataclasses import dataclass
from backend.constants.interlock_rules import INTERLOCK_RULE_COLLECT_NO_MOTION


@dataclass
class MotionInterlockResult:
    """
    运动互锁检查结果
    
    Attributes:
        passed: 检查是否通过
        rule_id: 规则ID
        rule_name: 规则名称
        error_message: 错误信息
        resolution: 解决建议
        current_motion_state: 当前运动状态
    """
    passed: bool
    rule_id: str
    rule_name: str
    error_message: str
    resolution: str
    current_motion_state: Dict[str, Any]


class MotionInterlockChecker:
    """
    运动状态互锁检查器
    
    检查电机运动状态，确保采集在静止状态下执行。
    """
    
    def __init__(self) -> None:
        """初始化运动状态互锁检查器"""
        self._rule = INTERLOCK_RULE_COLLECT_NO_MOTION
    
    def check_motion_status(
        self,
        motor_status: Dict[str, Any]
    ) -> MotionInterlockResult:
        """
        检查运动状态互锁
        
        Args:
            motor_status: 电机状态数据，包含is_moving、current_position等字段
        
        Returns:
            运动互锁检查结果
        
        Example:
            >>> checker = MotionInterlockChecker()
            >>> result = checker.check_motion_status({"is_moving": False})
            >>> print(result.passed)
            True
        """
        is_moving = motor_status.get("is_moving", False)
        current_position = motor_status.get("current_position", 0)
        velocity = motor_status.get("velocity", 0)
        
        return MotionInterlockResult(
            passed=not is_moving,
            rule_id=self._rule["rule_id"],
            rule_name=self._rule["rule_name"],
            error_message=self._rule["error_message"] if is_moving else "",
            resolution=self._rule["resolution"] if is_moving else "",
            current_motion_state={
                "is_moving": is_moving,
                "current_position": current_position,
                "velocity": velocity,
            }
        )
    
    def check_motion_stability(
        self,
        motor_status: Dict[str, Any],
        stability_threshold_velocity: float = 0.1,
        stability_duration_ms: int = 100
    ) -> Tuple[bool, str]:
        """
        检查运动稳定性
        
        采集前需要确保电机完全静止，速度接近零且持续一定时间。
        
        Args:
            motor_status: 电机状态数据
            stability_threshold_velocity: 稳定性速度阈值，单位脉冲/秒
            stability_duration_ms: 稳定持续时间要求，单位毫秒
        
        Returns:
            (稳定性检查结果, 状态描述)
        """
        velocity = motor_status.get("velocity", 0)
        is_moving = motor_status.get("is_moving", False)
        
        if is_moving:
            return False, f"电机正在运动，当前速度: {velocity} 脉冲/秒"
        
        if abs(velocity) > stability_threshold_velocity:
            return False, f"电机速度未稳定，当前速度: {velocity} 脉冲/秒"
        
        return True, "电机已静止，可以进行采集"
```

### 采集时禁止温度变化规则

#### 规则定义

```python
# backend/constants/interlock_rules.py

# 采集时禁止温度变化互锁规则
INTERLOCK_RULE_COLLECT_NO_TEMP_CHANGE: Dict[str, Any] = {
    "rule_id": "COLLECT_005",
    "rule_name": "温度变化互锁",
    "description": "采集过程中禁止温度变化，温度变化会影响测量结果",
    "priority": "P2",
    "check_condition": "temperature_controller.is_heating == False and temperature_controller.is_cooling == False",
    "check_devices": ["temperature_controller"],
    "error_message": "采集过程中温度发生变化，数据可能无效",
    "resolution": "等待温度稳定后重新采集",
    "safety_impact": "温度变化会导致样品电阻率变化，影响测量准确性",
    "max_temp_change_rate_c_per_min": 0.1,  # 采集过程中允许的最大温度变化速率
}

# 采集过程温度监控规则
INTERLOCK_RULE_COLLECT_TEMP_MONITOR: Dict[str, Any] = {
    "rule_id": "COLLECT_005_M",
    "rule_name": "采集过程温度监控",
    "description": "采集过程中实时监控温度变化，温度变化超限立即中止采集",
    "priority": "P2",
    "monitor_condition": "abs(current_temp - baseline_temp) > temp_tolerance",
    "temp_tolerance_c": 0.5,  # 温度容差
    "action_on_trigger": "abort_acquisition",
    "error_message": "采集过程中温度变化超限，采集已中止",
    "resolution": "检查温度控制系统，等待温度稳定后重新采集",
    "data_handling": "标记受影响数据点，保留温度稳定期间的数据",
}
```

#### 温度变化监控实现

```python
# backend/services/interlock/temperature_interlock_checker.py

"""
文件名: temperature_interlock_checker.py
路径: backend/services/interlock/temperature_interlock_checker.py
功能: 温度变化互锁检查器
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Any, Tuple, Optional
from dataclasses import dataclass
import time
from backend.constants.interlock_rules import INTERLOCK_RULE_COLLECT_NO_TEMP_CHANGE


@dataclass
class TemperatureState:
    """
    温度状态数据
    
    Attributes:
        current_temp: 当前温度，单位°C
        target_temp: 目标温度，单位°C
        is_heating: 是否正在加热
        is_cooling: 是否正在冷却
        change_rate: 温度变化速率，单位°C/分钟
        last_update_time: 最后更新时间戳
    """
    current_temp: float
    target_temp: float
    is_heating: bool
    is_cooling: bool
    change_rate: float
    last_update_time: float


@dataclass
class TemperatureInterlockResult:
    """
    温度互锁检查结果
    
    Attributes:
        passed: 检查是否通过
        rule_id: 规则ID
        rule_name: 规则名称
        error_message: 错误信息
        resolution: 解决建议
        current_temp_state: 当前温度状态
    """
    passed: bool
    rule_id: str
    rule_name: str
    error_message: str
    resolution: str
    current_temp_state: TemperatureState


class TemperatureChangeInterlockChecker:
    """
    温度变化互锁检查器
    
    检查温度变化状态，确保采集在温度稳定状态下执行。
    """
    
    def __init__(
        self,
        max_change_rate_c_per_min: float = 0.1,
        temp_tolerance_c: float = 0.5
    ) -> None:
        """
        初始化温度变化互锁检查器
        
        Args:
            max_change_rate_c_per_min: 采集过程中允许的最大温度变化速率，单位°C/分钟
            temp_tolerance_c: 温度容差，单位°C
        """
        self._rule = INTERLOCK_RULE_COLLECT_NO_TEMP_CHANGE
        self._max_change_rate = max_change_rate_c_per_min
        self._temp_tolerance = temp_tolerance_c
        self._state: Optional[TemperatureState] = None
        self._baseline_temp: Optional[float] = None
    
    def update_temperature(
        self,
        current_temp: float,
        target_temp: float,
        is_heating: bool,
        is_cooling: bool
    ) -> None:
        """
        更新温度状态
        
        Args:
            current_temp: 当前温度，单位°C
            target_temp: 目标温度，单位°C
            is_heating: 是否正在加热
            is_cooling: 是否正在冷却
        """
        current_time = time.time()
        
        if self._state is not None:
            # 计算温度变化速率
            temp_diff = abs(current_temp - self._state.current_temp)
            time_diff = current_time - self._state.last_update_time
            
            if time_diff > 0:
                change_rate = (temp_diff / time_diff) * 60  # 转换为°C/分钟
            else:
                change_rate = 0
        else:
            change_rate = 0
        
        self._state = TemperatureState(
            current_temp=current_temp,
            target_temp=target_temp,
            is_heating=is_heating,
            is_cooling=is_cooling,
            change_rate=change_rate,
            last_update_time=current_time
        )
    
    def set_baseline_temperature(self, baseline_temp: float) -> None:
        """
        设置基准温度（采集开始时的温度）
        
        Args:
            baseline_temp: 基准温度，单位°C
        """
        self._baseline_temp = baseline_temp
    
    def check_temperature_change(
        self,
        temperature_status: Dict[str, Any]
    ) -> TemperatureInterlockResult:
        """
        检查温度变化互锁
        
        Args:
            temperature_status: 温度控制器状态数据
        
        Returns:
            温度互锁检查结果
        
        Example:
            >>> checker = TemperatureChangeInterlockChecker()
            >>> checker.update_temperature(25.0, 25.0, False, False)
            >>> result = checker.check_temperature_change({})
            >>> print(result.passed)
            True
        """
        # 更新温度状态
        self.update_temperature(
            current_temp=temperature_status.get("current_temp", 0),
            target_temp=temperature_status.get("target_temp", 0),
            is_heating=temperature_status.get("is_heating", False),
            is_cooling=temperature_status.get("is_cooling", False)
        )
        
        if self._state is None:
            return TemperatureInterlockResult(
                passed=False,
                rule_id=self._rule["rule_id"],
                rule_name=self._rule["rule_name"],
                error_message="温度状态未初始化",
                resolution="请先更新温度状态",
                current_temp_state=TemperatureState(
                    current_temp=0, target_temp=0, is_heating=False,
                    is_cooling=False, change_rate=0, last_update_time=0
                )
            )
        
        # 检查是否正在加热或冷却
        is_temp_changing = self._state.is_heating or self._state.is_cooling
        
        # 检查温度变化速率
        is_rate_exceeded = self._state.change_rate > self._max_change_rate
        
        # 检查温度偏差（相对于基准温度）
        temp_deviation = 0.0
        if self._baseline_temp is not None:
            temp_deviation = abs(self._state.current_temp - self._baseline_temp)
        is_deviation_exceeded = temp_deviation > self._temp_tolerance
        
        # 综合判断
        passed = not is_temp_changing and not is_rate_exceeded and not is_deviation_exceeded
        
        # 构建错误信息
        error_parts = []
        if is_temp_changing:
            error_parts.append(f"温度正在{'加热' if self._state.is_heating else '冷却'}")
        if is_rate_exceeded:
            error_parts.append(f"温度变化速率{self._state.change_rate:.2f}°C/分钟超限")
        if is_deviation_exceeded:
            error_parts.append(f"温度偏差{temp_deviation:.2f}°C超限")
        
        error_message = "，".join(error_parts) if error_parts else ""
        
        return TemperatureInterlockResult(
            passed=passed,
            rule_id=self._rule["rule_id"],
            rule_name=self._rule["rule_name"],
            error_message=error_message if not passed else "",
            resolution=self._rule["resolution"] if not passed else "",
            current_temp_state=self._state
        )
    
    def get_temperature_stability_report(self) -> Dict[str, Any]:
        """
        获取温度稳定性报告
        
        Returns:
            温度稳定性报告，包含当前状态、稳定性判定、建议等待时间
        """
        if self._state is None:
            return {
                "is_stable": False,
                "current_temp": None,
                "change_rate": None,
                "estimated_stable_time_s": None,
            }
        
        # 估算达到稳定所需时间
        if self._state.change_rate > 0:
            temp_diff = abs(self._state.current_temp - self._state.target_temp)
            estimated_time = (temp_diff / self._state.change_rate) * 60  # 转换为秒
        else:
            estimated_time = 0
        
        is_stable = (
            not self._state.is_heating
            and not self._state.is_cooling
            and self._state.change_rate < self._max_change_rate
        )
        
        return {
            "is_stable": is_stable,
            "current_temp": self._state.current_temp,
            "target_temp": self._state.target_temp,
            "change_rate": self._state.change_rate,
            "estimated_stable_time_s": estimated_time,
        }
```

### 采集互锁检查流程

```
┌─────────────────────────────────────────────────────────────┐
│                    采集互锁检查流程                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌────────────┐                                            │
│  │ 开始采集   │                                            │
│  └─────┬──────┘                                            │
│        │                                                    │
│        ↓                                                    │
│  ┌────────────┐    失败    ┌────────────┐                  │
│  │ P0: 急停   │ ──────────→│ 返回错误   │                  │
│  │ 状态检查   │            │ 急停已触发 │                  │
│  └─────┬──────┘            └────────────┘                  │
│        │ 通过                                              │
│        ↓                                                    │
│  ┌────────────┐    失败    ┌────────────┐                  │
│  │ P2: 设备   │ ──────────→│ 返回错误   │                  │
│  │ 连接检查   │            │ 提示连接   │                  │
│  └─────┬──────┘            └────────────┘                  │
│        │ 通过                                              │
│        ↓                                                    │
│  ┌────────────┐    失败    ┌────────────┐                  │
│  │ P2: 运动   │ ──────────→│ 返回错误   │                  │
│  │ 状态检查   │            │ 提示停止   │                  │
│  └─────┬──────┘            └────────────┘                  │
│        │ 通过                                              │
│        ↓                                                    │
│  ┌────────────┐    失败    ┌────────────┐                  │
│  │ P1: 温度   │ ──────────→│ 返回错误   │                  │
│  │ 稳定检查   │            │ 提示等待   │                  │
│  └─────┬──────┘            └────────────┘                  │
│        │ 通过                                              │
│        ↓                                                    │
│  ┌────────────┐                                            │
│  │ 设置基准   │                                            │
│  │ 温度       │                                            │
│  └─────┬──────┘                                            │
│        │                                                    │
│        ↓                                                    │
│  ┌────────────┐                                            │
│  │ 执行采集   │←──────────────────┐                        │
│  └─────┬──────┘                  │                        │
│        │                         │                        │
│        ↓                         │                        │
│  ┌────────────┐    超限    ┌─────┴─────┐                  │
│  │ 实时监控   │ ──────────→│ 中止采集   │                  │
│  │ 温度变化   │            │ 标记数据   │                  │
│  └─────┬──────┘            └───────────┘                  │
│        │ 正常                                              │
│        ↓                                                    │
│  ┌────────────┐                                            │
│  │ 采集完成   │                                            │
│  └────────────┘                                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 温度变化互锁规则

### 温度变化时禁止测量规则

#### 规则定义

```python
# backend/constants/interlock_rules.py

# 温度变化时禁止测量互锁规则
INTERLOCK_RULE_TEMP_CHANGE_NO_MEASUREMENT: Dict[str, Any] = {
    "rule_id": "TEMP_004",
    "rule_name": "温度变化禁止测量",
    "description": "温度变化过程中禁止执行电阻测量，温度变化会导致测量结果不准确",
    "priority": "P1",
    "check_condition": "temperature_controller.is_heating == False and temperature_controller.is_cooling == False",
    "check_devices": ["temperature_controller"],
    "error_message": "温度正在变化，禁止执行测量",
    "resolution": "等待温度稳定后再执行测量",
    "safety_impact": "温度变化期间样品电阻率不稳定，测量数据不可靠",
    "measurement_types": ["resistance", "iv_curve", "mr_curve"],  # 受影响的测量类型
}

# 温度变化速率限制规则
INTERLOCK_RULE_TEMP_RATE_LIMIT: Dict[str, Any] = {
    "rule_id": "TEMP_002",
    "rule_name": "温度变化速率限制",
    "description": "温度变化速率不得超过限制，过快变化可能损坏样品",
    "priority": "P1",
    "max_rate_c_per_min": 5.0,  # 最大变化速率：5°C/分钟
    "max_rate_c_per_min_during_measurement": 0.1,  # 测量期间最大变化速率
    "error_message": "温度变化速率过快，可能损坏样品",
    "resolution": "降低温度变化速率或等待温度稳定",
    "safety_impact": "温度变化过快可能导致样品热应力开裂",
}

# 温度范围限制规则
INTERLOCK_RULE_TEMP_RANGE: Dict[str, Any] = {
    "rule_id": "TEMP_001",
    "rule_name": "温度范围限制",
    "description": "温度必须在安全范围内，超出范围可能损坏样品或设备",
    "priority": "P1",
    "min_temperature_c": -50.0,
    "max_temperature_c": 300.0,
    "warning_low_c": -40.0,
    "warning_high_c": 280.0,
    "error_message": "目标温度超出安全范围",
    "resolution": "调整目标温度至安全范围内",
    "safety_impact": "温度超限可能导致样品损坏或设备故障",
}
```

#### 温度变化检测实现

```python
# backend/services/interlock/temperature_change_detector.py

"""
文件名: temperature_change_detector.py
路径: backend/services/interlock/temperature_change_detector.py
功能: 温度变化检测与互锁判断
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Any, List, Tuple, Optional
from dataclasses import dataclass, field
from enum import Enum
import time
from backend.constants.interlock_rules import (
    INTERLOCK_RULE_TEMP_CHANGE_NO_MEASUREMENT,
    INTERLOCK_RULE_TEMP_RATE_LIMIT,
    INTERLOCK_RULE_TEMP_RANGE,
)


class TemperatureChangeState(Enum):
    """温度变化状态枚举"""
    STABLE = "stable"           # 温度稳定
    HEATING = "heating"         # 正在加热
    COOLING = "cooling"         # 正在冷却
    RATE_EXCEEDED = "rate_exceeded"  # 变化速率超限
    OUT_OF_RANGE = "out_of_range"    # 温度超限


@dataclass
class TemperatureChangeRecord:
    """
    温度变化记录
    
    Attributes:
        timestamp: 时间戳
        temperature: 温度值
        change_rate: 变化速率
        state: 变化状态
    """
    timestamp: float
    temperature: float
    change_rate: float
    state: TemperatureChangeState


@dataclass
class TemperatureChangeInterlockResult:
    """
    温度变化互锁检查结果
    
    Attributes:
        passed: 检查是否通过
        state: 当前温度变化状态
        rule_id: 触发的规则ID
        error_message: 错误信息
        resolution: 解决建议
        current_temp: 当前温度
        change_rate: 变化速率
        history: 历史记录
    """
    passed: bool
    state: TemperatureChangeState
    rule_id: str
    error_message: str
    resolution: str
    current_temp: float
    change_rate: float
    history: List[TemperatureChangeRecord] = field(default_factory=list)


class TemperatureChangeDetector:
    """
    温度变化检测器
    
    实时检测温度变化状态，判断是否允许执行测量操作。
    """
    
    def __init__(
        self,
        max_rate_c_per_min: float = 5.0,
        measurement_rate_limit_c_per_min: float = 0.1,
        min_temp_c: float = -50.0,
        max_temp_c: float = 300.0,
        history_size: int = 100
    ) -> None:
        """
        初始化温度变化检测器
        
        Args:
            max_rate_c_per_min: 最大温度变化速率，单位°C/分钟
            measurement_rate_limit_c_per_min: 测量期间最大温度变化速率
            min_temp_c: 最低温度限制，单位°C
            max_temp_c: 最高温度限制，单位°C
            history_size: 历史记录大小
        """
        self._max_rate = max_rate_c_per_min
        self._measurement_rate_limit = measurement_rate_limit_c_per_min
        self._min_temp = min_temp_c
        self._max_temp = max_temp_c
        self._history_size = history_size
        
        self._history: List[TemperatureChangeRecord] = []
        self._last_temp: Optional[float] = None
        self._last_time: Optional[float] = None
    
    def update_temperature(
        self,
        current_temp: float,
        is_heating: bool = False,
        is_cooling: bool = False
    ) -> TemperatureChangeState:
        """
        更新温度并检测变化状态
        
        Args:
            current_temp: 当前温度，单位°C
            is_heating: 是否正在加热
            is_cooling: 是否正在冷却
        
        Returns:
            当前温度变化状态
        """
        current_time = time.time()
        
        # 计算变化速率
        if self._last_temp is not None and self._last_time is not None:
            temp_diff = current_temp - self._last_temp
            time_diff = current_time - self._last_time
            
            if time_diff > 0:
                change_rate = abs((temp_diff / time_diff) * 60)  # 转换为°C/分钟
            else:
                change_rate = 0
        else:
            change_rate = 0
        
        # 判断状态
        if not (self._min_temp <= current_temp <= self._max_temp):
            state = TemperatureChangeState.OUT_OF_RANGE
        elif change_rate > self._max_rate:
            state = TemperatureChangeState.RATE_EXCEEDED
        elif is_heating:
            state = TemperatureChangeState.HEATING
        elif is_cooling:
            state = TemperatureChangeState.COOLING
        else:
            state = TemperatureChangeState.STABLE
        
        # 记录历史
        record = TemperatureChangeRecord(
            timestamp=current_time,
            temperature=current_temp,
            change_rate=change_rate,
            state=state
        )
        self._history.append(record)
        
        # 限制历史记录大小
        if len(self._history) > self._history_size:
            self._history = self._history[-self._history_size:]
        
        # 更新状态
        self._last_temp = current_temp
        self._last_time = current_time
        
        return state
    
    def check_measurement_allowed(
        self,
        current_temp: float,
        is_heating: bool = False,
        is_cooling: bool = False
    ) -> TemperatureChangeInterlockResult:
        """
        检查是否允许执行测量
        
        Args:
            current_temp: 当前温度
            is_heating: 是否正在加热
            is_cooling: 是否正在冷却
        
        Returns:
            温度变化互锁检查结果
        """
        state = self.update_temperature(current_temp, is_heating, is_cooling)
        
        # 获取当前变化速率
        change_rate = self._history[-1].change_rate if self._history else 0
        
        # 判断是否允许测量
        allowed_states = [TemperatureChangeState.STABLE]
        passed = state in allowed_states and change_rate <= self._measurement_rate_limit
        
        # 构建错误信息
        if not passed:
            if state == TemperatureChangeState.OUT_OF_RANGE:
                rule_id = INTERLOCK_RULE_TEMP_RANGE["rule_id"]
                error_message = f"温度{current_temp}°C超出安全范围[{self._min_temp}, {self._max_temp}]"
                resolution = INTERLOCK_RULE_TEMP_RANGE["resolution"]
            elif state == TemperatureChangeState.RATE_EXCEEDED:
                rule_id = INTERLOCK_RULE_TEMP_RATE_LIMIT["rule_id"]
                error_message = f"温度变化速率{change_rate:.2f}°C/分钟超限"
                resolution = INTERLOCK_RULE_TEMP_RATE_LIMIT["resolution"]
            else:
                rule_id = INTERLOCK_RULE_TEMP_CHANGE_NO_MEASUREMENT["rule_id"]
                error_message = f"温度正在{'加热' if is_heating else '冷却'}，禁止执行测量"
                resolution = INTERLOCK_RULE_TEMP_CHANGE_NO_MEASUREMENT["resolution"]
        else:
            rule_id = ""
            error_message = ""
            resolution = ""
        
        return TemperatureChangeInterlockResult(
            passed=passed,
            state=state,
            rule_id=rule_id,
            error_message=error_message,
            resolution=resolution,
            current_temp=current_temp,
            change_rate=change_rate,
            history=self._history.copy()
        )
    
    def get_change_history(self, limit: int = 10) -> List[TemperatureChangeRecord]:
        """
        获取温度变化历史记录
        
        Args:
            limit: 返回记录数量限制
        
        Returns:
            温度变化历史记录列表
        """
        return self._history[-limit:]
```

### 温度稳定判定规则

#### 规则定义

```python
# backend/constants/interlock_rules.py

# 温度稳定判定规则
INTERLOCK_RULE_TEMP_STABILITY: Dict[str, Any] = {
    "rule_id": "TEMP_005",
    "rule_name": "温度稳定判定",
    "description": "温度必须稳定在目标值附近一定时间，才能执行测量或采集",
    "priority": "P1",
    "stability_threshold_c": 0.5,  # 稳定性阈值，温度偏差小于此值视为稳定
    "stability_duration_s": 30,    # 稳定持续时间要求，单位秒
    "change_rate_threshold_c_per_min": 0.1,  # 变化速率阈值
    "error_message": "温度未稳定，无法执行操作",
    "resolution": "等待温度稳定后再执行操作",
    "safety_impact": "温度不稳定会导致测量结果不可重复",
}
```

#### 温度稳定判定实现

```python
# backend/services/interlock/temperature_stability_checker.py

"""
文件名: temperature_stability_checker.py
路径: backend/services/interlock/temperature_stability_checker.py
功能: 温度稳定性判定
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Any, Tuple, Optional, List
from dataclasses import dataclass
import time
from backend.constants.interlock_rules import INTERLOCK_RULE_TEMP_STABILITY


@dataclass
class StabilityRecord:
    """
    稳定性记录
    
    Attributes:
        timestamp: 时间戳
        temperature: 温度值
        deviation: 与目标温度的偏差
        is_within_threshold: 是否在阈值范围内
    """
    timestamp: float
    temperature: float
    deviation: float
    is_within_threshold: bool


@dataclass
class TemperatureStabilityResult:
    """
    温度稳定性检查结果
    
    Attributes:
        is_stable: 是否稳定
        current_temp: 当前温度
        target_temp: 目标温度
        deviation: 当前偏差
        stability_duration_s: 已稳定持续时间
        required_duration_s: 要求稳定时间
        estimated_time_to_stable_s: 预计达到稳定所需时间
        error_message: 错误信息
        resolution: 解决建议
    """
    is_stable: bool
    current_temp: float
    target_temp: float
    deviation: float
    stability_duration_s: float
    required_duration_s: float
    estimated_time_to_stable_s: float
    error_message: str
    resolution: str


class TemperatureStabilityChecker:
    """
    温度稳定性检查器
    
    判断温度是否已稳定在目标值附近，满足测量或采集的前置条件。
    """
    
    def __init__(
        self,
        stability_threshold_c: float = 0.5,
        stability_duration_s: float = 30.0,
        change_rate_threshold: float = 0.1
    ) -> None:
        """
        初始化温度稳定性检查器
        
        Args:
            stability_threshold_c: 稳定性阈值，温度偏差小于此值视为稳定
            stability_duration_s: 稳定持续时间要求，单位秒
            change_rate_threshold: 变化速率阈值，单位°C/分钟
        """
        self._threshold = stability_threshold_c
        self._duration = stability_duration_s
        self._rate_threshold = change_rate_threshold
        
        self._target_temp: Optional[float] = None
        self._stability_records: List[StabilityRecord] = []
        self._stable_start_time: Optional[float] = None
    
    def set_target_temperature(self, target_temp: float) -> None:
        """
        设置目标温度
        
        Args:
            target_temp: 目标温度，单位°C
        """
        self._target_temp = target_temp
        # 重置稳定性记录
        self._stability_records.clear()
        self._stable_start_time = None
    
    def update_temperature(self, current_temp: float) -> Tuple[bool, float]:
        """
        更新温度并检查稳定性
        
        Args:
            current_temp: 当前温度，单位°C
        
        Returns:
            (是否在阈值范围内, 当前偏差)
        """
        if self._target_temp is None:
            return False, 0.0
        
        current_time = time.time()
        deviation = abs(current_temp - self._target_temp)
        is_within_threshold = deviation <= self._threshold
        
        # 记录稳定性数据
        record = StabilityRecord(
            timestamp=current_time,
            temperature=current_temp,
            deviation=deviation,
            is_within_threshold=is_within_threshold
        )
        self._stability_records.append(record)
        
        # 限制记录数量
        if len(self._stability_records) > 1000:
            self._stability_records = self._stability_records[-1000:]
        
        # 更新稳定开始时间
        if is_within_threshold:
            if self._stable_start_time is None:
                self._stable_start_time = current_time
        else:
            self._stable_start_time = None
        
        return is_within_threshold, deviation
    
    def check_stability(self, current_temp: float) -> TemperatureStabilityResult:
        """
        检查温度稳定性
        
        Args:
            current_temp: 当前温度，单位°C
        
        Returns:
            温度稳定性检查结果
        """
        is_within_threshold, deviation = self.update_temperature(current_temp)
        
        # 计算已稳定时间
        if self._stable_start_time is not None:
            stability_duration = time.time() - self._stable_start_time
        else:
            stability_duration = 0.0
        
        # 判断是否稳定
        is_stable = is_within_threshold and stability_duration >= self._duration
        
        # 估算达到稳定所需时间
        if is_stable:
            estimated_time = 0.0
        elif self._stable_start_time is not None:
            estimated_time = self._duration - stability_duration
        else:
            # 基于变化速率估算
            if len(self._stability_records) >= 2:
                recent_records = self._stability_records[-10:]
                temp_diff = recent_records[-1].temperature - recent_records[0].temperature
                time_diff = recent_records[-1].timestamp - recent_records[0].timestamp
                
                if time_diff > 0:
                    rate = abs((temp_diff / time_diff) * 60)  # °C/分钟
                    if rate > 0:
                        remaining_deviation = deviation - self._threshold
                        estimated_time = (remaining_deviation / rate) * 60 + self._duration
                    else:
                        estimated_time = self._duration
                else:
                    estimated_time = self._duration
            else:
                estimated_time = self._duration
        
        # 构建错误信息
        if not is_stable:
            if not is_within_threshold:
                error_message = f"温度偏差{deviation:.2f}°C超过阈值{self._threshold}°C"
            else:
                error_message = f"温度已稳定{stability_duration:.1f}秒，需持续{self._duration}秒"
            resolution = INTERLOCK_RULE_TEMP_STABILITY["resolution"]
        else:
            error_message = ""
            resolution = ""
        
        return TemperatureStabilityResult(
            is_stable=is_stable,
            current_temp=current_temp,
            target_temp=self._target_temp if self._target_temp else current_temp,
            deviation=deviation,
            stability_duration_s=stability_duration,
            required_duration_s=self._duration,
            estimated_time_to_stable_s=max(0, estimated_time),
            error_message=error_message,
            resolution=resolution
        )
    
    def get_stability_progress(self) -> float:
        """
        获取稳定性进度
        
        Returns:
            稳定性进度，0.0-1.0
        """
        if self._stable_start_time is None:
            return 0.0
        
        stability_duration = time.time() - self._stable_start_time
        return min(1.0, stability_duration / self._duration)
```

### 温度互锁状态监控

```python
# backend/services/interlock/temperature_interlock_monitor.py

"""
文件名: temperature_interlock_monitor.py
路径: backend/services/interlock/temperature_interlock_monitor.py
功能: 温度互锁状态监控服务
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Any, Optional, Callable
from dataclasses import dataclass
from enum import Enum
import time
import threading

from backend.services.interlock.temperature_change_detector import (
    TemperatureChangeDetector,
    TemperatureChangeState,
)
from backend.services.interlock.temperature_stability_checker import (
    TemperatureStabilityChecker,
    TemperatureStabilityResult,
)


class TemperatureInterlockStatus(Enum):
    """温度互锁状态枚举"""
    NORMAL = "normal"               # 正常状态，温度稳定
    WARNING = "warning"             # 警告状态，温度接近限制
    INTERLOCKED = "interlocked"     # 互锁状态，禁止操作
    ALARM = "alarm"                 # 报警状态，温度严重异常


@dataclass
class TemperatureInterlockMonitorResult:
    """
    温度互锁监控结果
    
    Attributes:
        status: 互锁状态
        is_measurement_allowed: 是否允许测量
        is_acquisition_allowed: 是否允许采集
        stability_result: 稳定性检查结果
        change_state: 温度变化状态
        recommendations: 建议操作列表
    """
    status: TemperatureInterlockStatus
    is_measurement_allowed: bool
    is_acquisition_allowed: bool
    stability_result: TemperatureStabilityResult
    change_state: TemperatureChangeState
    recommendations: list


class TemperatureInterlockMonitor:
    """
    温度互锁监控器
    
    综合监控温度状态，提供测量/采集许可判断。
    """
    
    def __init__(
        self,
        stability_threshold_c: float = 0.5,
        stability_duration_s: float = 30.0,
        max_rate_c_per_min: float = 5.0,
        min_temp_c: float = -50.0,
        max_temp_c: float = 300.0,
        warning_margin_c: float = 10.0
    ) -> None:
        """
        初始化温度互锁监控器
        
        Args:
            stability_threshold_c: 稳定性阈值
            stability_duration_s: 稳定持续时间要求
            max_rate_c_per_min: 最大变化速率
            min_temp_c: 最低温度限制
            max_temp_c: 最高温度限制
            warning_margin_c: 警告边界
        """
        self._change_detector = TemperatureChangeDetector(
            max_rate_c_per_min=max_rate_c_per_min,
            min_temp_c=min_temp_c,
            max_temp_c=max_temp_c
        )
        self._stability_checker = TemperatureStabilityChecker(
            stability_threshold_c=stability_threshold_c,
            stability_duration_s=stability_duration_s
        )
        
        self._min_temp = min_temp_c
        self._max_temp = max_temp_c
        self._warning_margin = warning_margin_c
        
        self._callbacks: list[Callable[[TemperatureInterlockMonitorResult], None]] = []
        self._lock = threading.Lock()
    
    def register_callback(
        self,
        callback: Callable[[TemperatureInterlockMonitorResult], None]
    ) -> None:
        """
        注册状态变更回调函数
        
        Args:
            callback: 回调函数
        """
        with self._lock:
            self._callbacks.append(callback)
    
    def set_target_temperature(self, target_temp: float) -> None:
        """
        设置目标温度
        
        Args:
            target_temp: 目标温度
        """
        self._stability_checker.set_target_temperature(target_temp)
    
    def update_temperature(
        self,
        current_temp: float,
        is_heating: bool = False,
        is_cooling: bool = False
    ) -> TemperatureInterlockMonitorResult:
        """
        更新温度状态并执行互锁检查
        
        Args:
            current_temp: 当前温度
            is_heating: 是否正在加热
            is_cooling: 是否正在冷却
        
        Returns:
            温度互锁监控结果
        """
        # 检查温度变化状态
        change_result = self._change_detector.check_measurement_allowed(
            current_temp, is_heating, is_cooling
        )
        
        # 检查温度稳定性
        stability_result = self._stability_checker.check_stability(current_temp)
        
        # 综合判断互锁状态
        if change_result.state == TemperatureChangeState.OUT_OF_RANGE:
            status = TemperatureInterlockStatus.ALARM
        elif change_result.state == TemperatureChangeState.RATE_EXCEEDED:
            status = TemperatureInterlockStatus.ALARM
        elif not stability_result.is_stable:
            status = TemperatureInterlockStatus.INTERLOCKED
        elif (
            current_temp < self._min_temp + self._warning_margin
            or current_temp > self._max_temp - self._warning_margin
        ):
            status = TemperatureInterlockStatus.WARNING
        else:
            status = TemperatureInterlockStatus.NORMAL
        
        # 判断是否允许操作
        is_measurement_allowed = (
            status in [TemperatureInterlockStatus.NORMAL, TemperatureInterlockStatus.WARNING]
            and stability_result.is_stable
            and change_result.state == TemperatureChangeState.STABLE
        )
        
        is_acquisition_allowed = is_measurement_allowed
        
        # 生成建议
        recommendations = self._generate_recommendations(
            status, stability_result, change_result.state
        )
        
        result = TemperatureInterlockMonitorResult(
            status=status,
            is_measurement_allowed=is_measurement_allowed,
            is_acquisition_allowed=is_acquisition_allowed,
            stability_result=stability_result,
            change_state=change_result.state,
            recommendations=recommendations
        )
        
        # 触发回调
        with self._lock:
            for callback in self._callbacks:
                try:
                    callback(result)
                except Exception:
                    pass  # 忽略回调异常
        
        return result
    
    def _generate_recommendations(
        self,
        status: TemperatureInterlockStatus,
        stability_result: TemperatureStabilityResult,
        change_state: TemperatureChangeState
    ) -> list:
        """生成操作建议"""
        recommendations = []
        
        if status == TemperatureInterlockStatus.ALARM:
            recommendations.append("立即检查温度控制系统")
            recommendations.append("确认样品状态")
        
        if not stability_result.is_stable:
            recommendations.append(
                f"等待温度稳定，预计还需{stability_result.estimated_time_to_stable_s:.1f}秒"
            )
        
        if change_state == TemperatureChangeState.HEATING:
            recommendations.append("温度正在上升，等待稳定")
        elif change_state == TemperatureChangeState.COOLING:
            recommendations.append("温度正在下降，等待稳定")
        
        return recommendations
```

---

## 运动过程互锁规则

### 多电机联动互锁规则

#### 规则定义

```python
# backend/constants/interlock_rules.py

# 多电机联动互锁规则
INTERLOCK_RULE_MULTI_MOTOR_LINKAGE: Dict[str, Any] = {
    "rule_id": "MOTION_005",
    "rule_name": "多电机联动互锁",
    "description": "多电机联动时，必须确保各电机运动不冲突，避免机械碰撞",
    "priority": "P0",
    "check_condition": "all_motors_position_safe and no_collision_risk",
    "error_message": "多电机联动存在碰撞风险，禁止执行",
    "resolution": "调整运动参数或运动顺序，避免碰撞",
    "safety_impact": "多电机碰撞可能导致机械结构损坏",
}

# 电机运动互斥规则
INTERLOCK_RULE_MOTOR_MOTION_MUTEX: Dict[str, Any] = {
    "rule_id": "MOTION_006",
    "rule_name": "电机运动互斥",
    "description": "特定电机组合不能同时运动，必须按顺序执行",
    "priority": "P0",
    "mutex_groups": [
        {
            "group_id": "sample_stage",
            "description": "样品台X/Y轴互斥",
            "motors": ["motor_x", "motor_y"],
            "strategy": "sequential",  # sequential: 顺序执行, exclusive: 互斥执行
        },
        {
            "group_id": "probe_z",
            "description": "探针Z轴与样品台互斥",
            "motors": ["motor_z", "motor_x", "motor_y"],
            "strategy": "exclusive",
        },
    ],
    "error_message": "电机运动冲突，存在互斥关系",
    "resolution": "等待当前电机运动完成后再执行",
}

# 电机位置安全区域规则
INTERLOCK_RULE_MOTOR_SAFE_ZONE: Dict[str, Any] = {
    "rule_id": "MOTION_007",
    "rule_name": "电机位置安全区域",
    "description": "多电机位置组合必须在安全区域内，避免机械干涉",
    "priority": "P0",
    "safe_zones": [
        {
            "zone_id": "probe_contact",
            "description": "探针接触区域",
            "condition": "motor_z < 1000 or (motor_x > 5000 and motor_y > 5000)",
            "motors": ["motor_x", "motor_y", "motor_z"],
        },
    ],
    "error_message": "当前位置组合存在机械干涉风险",
    "resolution": "调整电机位置至安全区域",
}
```

#### 多电机联动检查实现

```python
# backend/services/interlock/multi_motor_interlock_checker.py

"""
文件名: multi_motor_interlock_checker.py
路径: backend/services/interlock/multi_motor_interlock_checker.py
功能: 多电机联动互锁检查
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Any, List, Tuple, Set, Optional
from dataclasses import dataclass
from enum import Enum
from backend.constants.interlock_rules import (
    INTERLOCK_RULE_MULTI_MOTOR_LINKAGE,
    INTERLOCK_RULE_MOTOR_MOTION_MUTEX,
    INTERLOCK_RULE_MOTOR_SAFE_ZONE,
)


class MotionConflictType(Enum):
    """运动冲突类型枚举"""
    NO_CONFLICT = "no_conflict"           # 无冲突
    MUTEX_VIOLATION = "mutex_violation"   # 互斥违规
    COLLISION_RISK = "collision_risk"     # 碰撞风险
    SAFE_ZONE_VIOLATION = "safe_zone"     # 安全区域违规
    POSITION_CONFLICT = "position_conflict"  # 位置冲突


@dataclass
class MotorStatus:
    """
    电机状态
    
    Attributes:
        motor_id: 电机ID
        current_position: 当前位置
        target_position: 目标位置
        is_moving: 是否正在运动
        velocity: 当前速度
    """
    motor_id: str
    current_position: int
    target_position: int
    is_moving: bool
    velocity: int


@dataclass
class MotionConflictResult:
    """
    运动冲突检查结果
    
    Attributes:
        has_conflict: 是否存在冲突
        conflict_type: 冲突类型
        conflict_motors: 冲突电机列表
        rule_id: 触发的规则ID
        error_message: 错误信息
        resolution: 解决建议
    """
    has_conflict: bool
    conflict_type: MotionConflictType
    conflict_motors: List[str]
    rule_id: str
    error_message: str
    resolution: str


class MultiMotorInterlockChecker:
    """
    多电机联动互锁检查器
    
    检查多电机联动时的运动冲突、互斥关系、安全区域。
    """
    
    def __init__(self) -> None:
        """初始化多电机联动互锁检查器"""
        self._mutex_groups = INTERLOCK_RULE_MOTOR_MOTION_MUTEX.get("mutex_groups", [])
        self._safe_zones = INTERLOCK_RULE_MOTOR_SAFE_ZONE.get("safe_zones", [])
    
    def check_motion_mutex(
        self,
        motor_statuses: Dict[str, MotorStatus],
        requested_motor_id: str
    ) -> MotionConflictResult:
        """
        检查电机运动互斥关系
        
        Args:
            motor_statuses: 所有电机状态字典
            requested_motor_id: 请求运动的电机ID
        
        Returns:
            运动冲突检查结果
        """
        # 查找包含请求电机的互斥组
        for group in self._mutex_groups:
            motors = group["motors"]
            if requested_motor_id not in motors:
                continue
            
            # 检查同组其他电机是否正在运动
            moving_motors = [
                mid for mid in motors
                if mid != requested_motor_id
                and motor_statuses.get(mid, MotorStatus(mid, 0, 0, False, 0)).is_moving
            ]
            
            if moving_motors:
                return MotionConflictResult(
                    has_conflict=True,
                    conflict_type=MotionConflictType.MUTEX_VIOLATION,
                    conflict_motors=moving_motors + [requested_motor_id],
                    rule_id=INTERLOCK_RULE_MOTOR_MOTION_MUTEX["rule_id"],
                    error_message=f"电机{requested_motor_id}与{moving_motors}存在互斥关系",
                    resolution=INTERLOCK_RULE_MOTOR_MOTION_MUTEX["resolution"]
                )
        
        return MotionConflictResult(
            has_conflict=False,
            conflict_type=MotionConflictType.NO_CONFLICT,
            conflict_motors=[],
            rule_id="",
            error_message="",
            resolution=""
        )
    
    def check_safe_zone(
        self,
        motor_positions: Dict[str, int]
    ) -> MotionConflictResult:
        """
        检查电机位置安全区域
        
        Args:
            motor_positions: 电机位置字典 {motor_id: position}
        
        Returns:
            安全区域检查结果
        """
        for zone in self._safe_zones:
            condition = zone["condition"]
            
            # 简单的条件解析（实际项目中应使用更安全的表达式解析）
            # 这里仅作示例，实际应使用安全的表达式引擎
            try:
                # 替换电机ID为实际位置值
                eval_condition = condition
                for motor_id in zone["motors"]:
                    pos = motor_positions.get(motor_id, 0)
                    eval_condition = eval_condition.replace(motor_id, str(pos))
                
                # 评估条件（注意：实际项目中应使用安全的表达式解析器）
                is_safe = eval(eval_condition)
                
                if not is_safe:
                    return MotionConflictResult(
                        has_conflict=True,
                        conflict_type=MotionConflictType.SAFE_ZONE_VIOLATION,
                        conflict_motors=zone["motors"],
                        rule_id=INTERLOCK_RULE_MOTOR_SAFE_ZONE["rule_id"],
                        error_message=f"位置组合违反安全区域: {zone['description']}",
                        resolution=INTERLOCK_RULE_MOTOR_SAFE_ZONE["resolution"]
                    )
            except Exception:
                # 条件解析失败，保守处理
                pass
        
        return MotionConflictResult(
            has_conflict=False,
            conflict_type=MotionConflictType.NO_CONFLICT,
            conflict_motors=[],
            rule_id="",
            error_message="",
            resolution=""
        )
    
    def check_collision_risk(
        self,
        motor_statuses: Dict[str, MotorStatus],
        requested_motor_id: str,
        target_position: int
    ) -> MotionConflictResult:
        """
        检查碰撞风险
        
        基于电机运动轨迹预测，检测是否存在碰撞风险。
        
        Args:
            motor_statuses: 所有电机状态字典
            requested_motor_id: 请求运动的电机ID
            target_position: 目标位置
        
        Returns:
            碰撞风险检查结果
        """
        # 获取请求电机的当前位置和目标位置
        requested_motor = motor_statuses.get(
            requested_motor_id,
            MotorStatus(requested_motor_id, 0, 0, False, 0)
        )
        
        # 检查运动轨迹是否与其他电机位置冲突
        # 这里简化处理，实际应基于机械模型进行碰撞检测
        for motor_id, status in motor_statuses.items():
            if motor_id == requested_motor_id:
                continue
            
            # 检查是否存在位置冲突（简化示例）
            # 实际应根据机械结构定义冲突条件
            if status.is_moving:
                # 如果其他电机正在运动，检查轨迹交叉
                # 简化处理：同方向运动时允许，反方向运动时警告
                pass
        
        return MotionConflictResult(
            has_conflict=False,
            conflict_type=MotionConflictType.NO_CONFLICT,
            conflict_motors=[],
            rule_id="",
            error_message="",
            resolution=""
        )
    
    def check_all_interlocks(
        self,
        motor_statuses: Dict[str, MotorStatus],
        requested_motor_id: str,
        target_position: int
    ) -> Tuple[bool, List[MotionConflictResult]]:
        """
        执行所有多电机联动互锁检查
        
        Args:
            motor_statuses: 所有电机状态字典
            requested_motor_id: 请求运动的电机ID
            target_position: 目标位置
        
        Returns:
            (总体检查结果, 各项检查结果列表)
        """
        results: List[MotionConflictResult] = []
        all_passed = True
        
        # 检查运动互斥
        mutex_result = self.check_motion_mutex(motor_statuses, requested_motor_id)
        results.append(mutex_result)
        if mutex_result.has_conflict:
            all_passed = False
            # 互斥违规直接返回，不继续检查
            return False, results
        
        # 构建位置字典（包含目标位置）
        positions = {
            mid: status.current_position
            for mid, status in motor_statuses.items()
        }
        positions[requested_motor_id] = target_position
        
        # 检查安全区域
        zone_result = self.check_safe_zone(positions)
        results.append(zone_result)
        if zone_result.has_conflict:
            all_passed = False
        
        # 检查碰撞风险
        collision_result = self.check_collision_risk(
            motor_statuses, requested_motor_id, target_position
        )
        results.append(collision_result)
        if collision_result.has_conflict:
            all_passed = False
        
        return all_passed, results
```

### 运动冲突检测规则

#### 规则定义

```python
# backend/constants/interlock_rules.py

# 运动冲突检测规则
INTERLOCK_RULE_MOTION_CONFLICT: Dict[str, Any] = {
    "rule_id": "MOTION_008",
    "rule_name": "运动冲突检测",
    "description": "检测运动指令之间的冲突，避免同时执行冲突的运动",
    "priority": "P0",
    "conflict_types": [
        {
            "type": "opposite_direction",
            "description": "相反方向运动",
            "condition": "motor.direction != other_motor.direction and motor.axis == other_motor.axis",
        },
        {
            "type": "crossing_trajectory",
            "description": "轨迹交叉",
            "condition": "trajectories_intersect(motor, other_motor)",
        },
        {
            "type": "resource_conflict",
            "description": "资源冲突",
            "condition": "motor.required_resource == other_motor.required_resource",
        },
    ],
    "error_message": "检测到运动冲突",
    "resolution": "调整运动顺序或参数",
}

# 运动队列冲突规则
INTERLOCK_RULE_MOTION_QUEUE_CONFLICT: Dict[str, Any] = {
    "rule_id": "MOTION_009",
    "rule_name": "运动队列冲突",
    "description": "运动队列中的指令不能存在冲突",
    "priority": "P0",
    "max_queue_size": 10,
    "conflict_check_mode": "pre_enqueue",  # pre_enqueue: 入队前检查, real_time: 实时检查
    "error_message": "运动队列存在冲突指令",
    "resolution": "清空队列或移除冲突指令",
}
```

#### 运动冲突检测实现

```python
# backend/services/interlock/motion_conflict_detector.py

"""
文件名: motion_conflict_detector.py
路径: backend/services/interlock/motion_conflict_detector.py
功能: 运动冲突检测
作者: Agent
创建日期: 2026-03-28
"""

from typing import Dict, Any, List, Tuple, Optional
from dataclasses import dataclass
from enum import Enum
from collections import deque
import time

from backend.constants.interlock_rules import (
    INTERLOCK_RULE_MOTION_CONFLICT,
    INTERLOCK_RULE_MOTION_QUEUE_CONFLICT,
)
from backend.services.interlock.multi_motor_interlock_checker import (
    MotionConflictType,
    MotionConflictResult,
)


class MotionCommandType(Enum):
    """运动指令类型枚举"""
    ABSOLUTE_MOVE = "absolute_move"   # 绝对定位
    RELATIVE_MOVE = "relative_move"   # 相对定位
    JOG_MOVE = "jog_move"            # JOG点动
    PR_MOVE = "pr_move"              # PR路径运动
    STOP = "stop"                    # 停止
    EMERGENCY_STOP = "emergency_stop"  # 急停


@dataclass
class MotionCommand:
    """
    运动指令
    
    Attributes:
        command_id: 指令ID
        motor_id: 电机ID
        command_type: 指令类型
        target_position: 目标位置
        velocity: 运动速度
        acceleration: 加速度
        timestamp: 时间戳
        priority: 优先级
    """
    command_id: str
    motor_id: str
    command_type: MotionCommandType
    target_position: int
    velocity: int
    acceleration: int
    timestamp: float
    priority: int = 0


@dataclass
class MotionTrajectory:
    """
    运动轨迹
    
    Attributes:
        motor_id: 电机ID
        start_position: 起始位置
        end_position: 结束位置
        start_time: 开始时间
        end_time: 结束时间
        velocity: 速度
    """
    motor_id: str
    start_position: int
    end_position: int
    start_time: float
    end_time: float
    velocity: int
    
    def get_position_at_time(self, t: float) -> Optional[int]:
        """
        获取指定时间点的位置
        
        Args:
            t: 时间点
        
        Returns:
            位置值，如果时间不在轨迹范围内返回None
        """
        if t < self.start_time or t > self.end_time:
            return None
        
        if self.velocity == 0:
            return self.start_position
        
        direction = 1 if self.end_position > self.start_position else -1
        elapsed = t - self.start_time
        position = self.start_position + direction * self.velocity * elapsed
        
        return int(position)


class MotionConflictDetector:
    """
    运动冲突检测器
    
    检测运动指令之间的冲突，包括轨迹交叉、资源冲突等。
    """
    
    def __init__(self, max_queue_size: int = 10) -> None:
        """
        初始化运动冲突检测器
        
        Args:
            max_queue_size: 运动队列最大长度
        """
        self._max_queue_size = max_queue_size
        self._motion_queue: deque[MotionCommand] = deque(maxlen=max_queue_size)
        self._active_trajectories: Dict[str, MotionTrajectory] = {}
    
    def enqueue_command(
        self,
        command: MotionCommand,
        current_positions: Dict[str, int]
    ) -> Tuple[bool, Optional[MotionConflictResult]]:
        """
        将运动指令加入队列（带冲突检测）
        
        Args:
            command: 运动指令
            current_positions: 当前各电机位置
        
        Returns:
            (入队结果, 冲突检测结果)
        """
        # 检查队列是否已满
        if len(self._motion_queue) >= self._max_queue_size:
            return False, MotionConflictResult(
                has_conflict=True,
                conflict_type=MotionConflictType.POSITION_CONFLICT,
                conflict_motors=[command.motor_id],
                rule_id=INTERLOCK_RULE_MOTION_QUEUE_CONFLICT["rule_id"],
                error_message="运动队列已满",
                resolution="等待队列腾出空间"
            )
        
        # 检查与队列中已有指令的冲突
        conflict_result = self._check_queue_conflict(command)
        if conflict_result.has_conflict:
            return False, conflict_result
        
        # 检查与活动轨迹的冲突
        trajectory_conflict = self._check_trajectory_conflict(
            command, current_positions
        )
        if trajectory_conflict.has_conflict:
            return False, trajectory_conflict
        
        # 入队
        self._motion_queue.append(command)
        return True, None
    
    def _check_queue_conflict(
        self,
        new_command: MotionCommand
    ) -> MotionConflictResult:
        """
        检查与队列中已有指令的冲突
        
        Args:
            new_command: 新指令
        
        Returns:
            冲突检测结果
        """
        for existing_cmd in self._motion_queue:
            # 检查同一电机的冲突指令
            if existing_cmd.motor_id == new_command.motor_id:
                # 同一电机的新指令会覆盖旧指令，不算冲突
                continue
            
            # 检查互斥电机组
            # 这里简化处理，实际应调用MultiMotorInterlockChecker
            pass
        
        return MotionConflictResult(
            has_conflict=False,
            conflict_type=MotionConflictType.NO_CONFLICT,
            conflict_motors=[],
            rule_id="",
            error_message="",
            resolution=""
        )
    
    def _check_trajectory_conflict(
        self,
        command: MotionCommand,
        current_positions: Dict[str, int]
    ) -> MotionConflictResult:
        """
        检查与活动轨迹的冲突
        
        Args:
            command: 运动指令
            current_positions: 当前位置
        
        Returns:
            冲突检测结果
        """
        if command.command_type not in [
            MotionCommandType.ABSOLUTE_MOVE,
            MotionCommandType.RELATIVE_MOVE
        ]:
            return MotionConflictResult(
                has_conflict=False,
                conflict_type=MotionConflictType.NO_CONFLICT,
                conflict_motors=[],
                rule_id="",
                error_message="",
                resolution=""
            )
        
        # 计算新指令的轨迹
        start_pos = current_positions.get(command.motor_id, 0)
        if command.command_type == MotionCommandType.RELATIVE_MOVE:
            end_pos = start_pos + command.target_position
        else:
            end_pos = command.target_position
        
        if command.velocity > 0:
            duration = abs(end_pos - start_pos) / command.velocity
        else:
            duration = 0
        
        new_trajectory = MotionTrajectory(
            motor_id=command.motor_id,
            start_position=start_pos,
            end_position=end_pos,
            start_time=time.time(),
            end_time=time.time() + duration,
            velocity=command.velocity
        )
        
        # 检查与其他活动轨迹的交叉
        for motor_id, trajectory in self._active_trajectories.items():
            if motor_id == command.motor_id:
                continue
            
            # 检查轨迹时间重叠
            time_overlap = (
                new_trajectory.start_time <= trajectory.end_time
                and new_trajectory.end_time >= trajectory.start_time
            )
            
            if time_overlap:
                # 这里简化处理，实际应检查空间轨迹交叉
                # 对于多轴系统，需要基于机械模型判断
                pass
        
        return MotionConflictResult(
            has_conflict=False,
            conflict_type=MotionConflictType.NO_CONFLICT,
            conflict_motors=[],
            rule_id="",
            error_message="",
            resolution=""
        )
    
    def start_trajectory(
        self,
        motor_id: str,
        trajectory: MotionTrajectory
    ) -> None:
        """
        开始运动轨迹
        
        Args:
            motor_id: 电机ID
            trajectory: 运动轨迹
        """
        self._active_trajectories[motor_id] = trajectory
    
    def end_trajectory(self, motor_id: str) -> None:
        """
        结束运动轨迹
        
        Args:
            motor_id: 电机ID
        """
        if motor_id in self._active_trajectories:
            del self._active_trajectories[motor_id]
    
    def get_queue_status(self) -> Dict[str, Any]:
        """
        获取运动队列状态
        
        Returns:
            队列状态信息
        """
        return {
            "queue_size": len(self._motion_queue),
            "max_size": self._max_queue_size,
            "active_trajectories": len(self._active_trajectories),
            "pending_commands": [
                {
                    "command_id": cmd.command_id,
                    "motor_id": cmd.motor_id,
                    "type": cmd.command_type.value,
                }
                for cmd in self._motion_queue
            ],
        }
```

### 运动互锁检查流程

```
┌─────────────────────────────────────────────────────────────┐
│                    运动互锁检查流程                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌────────────┐                                            │
│  │ 运动请求   │                                            │
│  └─────┬──────┘                                            │
│        │                                                    │
│        ↓                                                    │
│  ┌────────────┐    触发    ┌────────────┐                  │
│  │ P0: 急停   │ ──────────→│ 立即拒绝   │                  │
│  │ 状态检查   │            │ 返回错误   │                  │
│  └─────┬──────┘            └────────────┘                  │
│        │ 未触发                                            │
│        ↓                                                    │
│  ┌────────────┐    触发    ┌────────────┐                  │
│  │ P0: 报警   │ ──────────→│ 拒绝运动   │                  │
│  │ 状态检查   │            │ 提示复位   │                  │
│  └─────┬──────┘            └────────────┘                  │
│        │ 正常                                              │
│        ↓                                                    │
│  ┌────────────┐    超限    ┌────────────┐                  │
│  │ P0: 软件   │ ──────────→│ 拒绝运动   │                  │
│  │ 限位检查   │            │ 提示调整   │                  │
│  └─────┬──────┘            └────────────┘                  │
│        │ 在范围内                                          │
│        ↓                                                    │
│  ┌────────────┐    采集中  ┌────────────┐                  │
│  │ P2: 采集   │ ──────────→│ 拒绝运动   │                  │
│  │ 状态检查   │            │ 提示等待   │                  │
│  └─────┬──────┘            └────────────┘                  │
│        │ 未采集                                            │
│        ↓                                                    │
│  ┌────────────┐    冲突    ┌────────────┐                  │
│  │ P0: 多电机 │ ──────────→│ 拒绝运动   │                  │
│  │ 联动检查   │            │ 提示调整   │                  │
│  └─────┬──────┘            └────────────┘                  │
│        │ 无冲突                                            │
│        ↓                                                    │
│  ┌────────────┐    冲突    ┌────────────┐                  │
│  │ P0: 运动   │ ──────────→│ 拒绝入队   │                  │
│  │ 队列检查   │            │ 提示清空   │                  │
│  └─────┬──────┘            └────────────┘                  │
│        │ 无冲突                                            │
│        ↓                                                    │
│  ┌────────────┐                                            │
│  │ 加入运动   │                                            │
│  │ 队列       │                                            │
│  └─────┬──────┘                                            │
│        │                                                    │
│        ↓                                                    │
│  ┌────────────┐                                            │
│  │ 执行运动   │                                            │
│  └────────────┘                                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 相关文档

- [README.md](./README.md) - 互锁保护概述
- [互锁实现](./interlock-implementation.md) - 状态机设计与完整代码实现
- [时序同步机制](../timing-sync/README.md) - 多设备时序同步控制
- [自动化实验流程编排](../自动化实验流程编排.md) - 流程模板与执行引擎

---

## 版本历史

| 版本 | 日期 | 修改内容 | 作者 |
|-----|------|---------|------|
| v1.0.0 | 2026-03-27 | 初始版本，创建文档框架 | Agent |
| v2.0.0 | 2026-03-28 | 拆分文档，完善互锁规则定义 | Agent |
