<!--

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#异常处理 #异常分类 #错误码 #异常类型 #安全异常
- 关联模块：安全防护体系、异常兜底机制、工程化基础设施
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

文件名: exception-classification.md
路径: docs/technical-docs/13-security-protection/exception-handling/exception-classification.md
功能: 异常分级系统详细说明，包含异常等级划分、判定标准、典型场景与代码实现
作者: Agent
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.1.0
检索标签: 异常等级, 预警级, 报警级, 致命级, 异常分类, ExceptionLevel, WarningException, AlarmException, FatalException
关联模块: 04-core-modules, 07-api-reference, 13-security-protection
适用范围: 全系统异常分级与处理

安全约束:
- 异常分级必须准确，不可将致命级异常降级处理
- 异常等级判定必须基于异常类型和上下文信息
- 未知异常默认为报警级，确保安全优先
- 异常等级比较必须遵循优先级规则
-->

# 异常分级系统

> **文档版本**: v2.1.0  
> **最后更新**: 2026-03-28  
> **所属模块**: [异常分级处理模块](./README.md)

---

## 元数据

| 项目 | 内容 |
|------|------|
| 文档版本 | v2.1.0 |
| 最后更新 | 2026-03-28 |
| 检索标签 | 异常等级, 预警级, 报警级, 致命级, 异常分类, ExceptionLevel, WarningException, AlarmException, FatalException |
| 关联模块 | 04-core-modules, 07-api-reference, 13-security-protection |
| 适用范围 | 全系统异常分级与处理 |

---

## 目录

- [1. 等级定义](#1-等级定义)
- [2. 预警级异常（Warning）](#2-预警级异常warning)
- [3. 报警级异常（Alarm）](#3-报警级异常alarm)
- [4. 致命级异常（Fatal）](#4-致命级异常fatal)
- [5. 异常等级判定流程](#5-异常等级判定流程)
- [6. 相关文档](#6-相关文档)

---

## 1. 等级定义

异常等级根据严重程度与影响范围划分为三个等级：

| 等级 | 名称 | 严重程度 | 影响范围 | 保护动作 | 典型场景 |
|-----|------|---------|---------|---------|---------|
| **预警级（Warning）** | 轻微异常 | 低 | 单设备功能降级 | 告警通知 | 参数接近限位、通信延迟、温度偏高 |
| **报警级（Alarm）** | 中等异常 | 中 | 单设备停止运行 | 降额运行/自动停机 | 限位触发、通信中断、设备故障 |
| **致命级（Fatal）** | 严重异常 | 高 | 全系统停止运行 | 立即停机/数据保存 | 硬件故障、安全机制失效、数据丢失 |

### 等级判定维度

| 判定维度 | 说明 | 预警级 | 报警级 | 致命级 |
|---------|------|--------|--------|--------|
| **影响范围** | 异常影响的设备数量 | 单设备部分功能 | 单设备全部功能 | 全系统 |
| **持续时间** | 异常持续的时间 | 短暂，可自动恢复 | 持续，需人工干预 | 持续，需系统重启 |
| **安全风险** | 对设备和人员的安全威胁 | 无直接风险 | 中等风险 | 严重风险 |
| **业务影响** | 对核心业务流程的影响 | 不影响核心业务 | 影响单设备业务 | 影响全系统业务 |

---

## 2. 预警级异常（Warning）

### 2.1 定义

**预警级异常**是指不影响设备正常运行，但需要引起注意的轻微异常。此类异常通常表示设备参数接近临界值，需要提前预警。

### 2.2 判定标准

| 判定维度 | 判定标准 | 示例 |
|---------|---------|------|
| **影响范围** | 仅影响单设备部分功能 | 位置接近限位，但未触发限位 |
| **持续时间** | 短暂出现，可自动恢复 | 通信延迟短暂超标后恢复 |
| **安全风险** | 无直接安全风险 | 温度偏高但未达到危险值 |
| **业务影响** | 不影响核心业务流程 | 参数接近限位，仍可继续运行 |

### 2.3 典型场景

#### 2.3.1 位置接近限位预警

当设备位置接近软件限位边界时触发，提示操作人员注意。

```python
# backend/exceptions/exceptions.py

from typing import Optional
from enum import Enum


class ExceptionLevel(Enum):
    """异常等级枚举"""
    WARNING = "warning"   # 预警级
    ALARM = "alarm"       # 报警级
    FATAL = "fatal"       # 致命级


class WarningException(Exception):
    """
    预警级异常基类
    
    预警级异常不影响设备正常运行，但需要引起注意。
    触发预警级异常后，系统会发送告警通知，但不会停止设备。
    """
    
    level: ExceptionLevel = ExceptionLevel.WARNING
    
    def __init__(self, message: str, device_id: Optional[str] = None):
        self.device_id = device_id
        super().__init__(message)


class PositionNearLimitWarning(WarningException):
    """
    位置接近限位预警
    
    当设备位置接近软件限位边界时触发，提示操作人员注意。
    
    Attributes:
        position: 当前位置（脉冲）
        limit: 限位值（脉冲）
        distance: 距离限位的距离（脉冲）
        threshold: 预警阈值（脉冲）
    """
    
    def __init__(
        self, 
        position: int, 
        limit: int, 
        distance: int,
        threshold: int = 1000,
        device_id: Optional[str] = None
    ):
        self.position = position
        self.limit = limit
        self.distance = distance
        self.threshold = threshold
        super().__init__(
            f"位置 {position} 接近限位 {limit}，距离 {distance} 脉冲 "
            f"（预警阈值: {threshold} 脉冲）",
            device_id=device_id
        )
```

#### 2.3.2 通信延迟预警

当通信延迟超过阈值但未达到中断程度时触发。

```python
# backend/exceptions/exceptions.py

class CommunicationDelayWarning(WarningException):
    """
    通信延迟预警
    
    当通信延迟超过阈值但未达到中断程度时触发。
    
    Attributes:
        delay_ms: 实际延迟（毫秒）
        threshold_ms: 延迟阈值（毫秒）
        max_delay_ms: 最大允许延迟（毫秒）
    """
    
    def __init__(
        self, 
        delay_ms: float, 
        threshold_ms: float,
        max_delay_ms: float = 1000.0,
        device_id: Optional[str] = None
    ):
        self.delay_ms = delay_ms
        self.threshold_ms = threshold_ms
        self.max_delay_ms = max_delay_ms
        super().__init__(
            f"通信延迟 {delay_ms:.1f}ms 超过预警阈值 {threshold_ms:.1f}ms "
            f"（最大允许延迟: {max_delay_ms:.1f}ms）",
            device_id=device_id
        )
```

#### 2.3.3 温度偏高预警

当设备温度接近危险值时触发。

```python
# backend/exceptions/exceptions.py

class TemperatureHighWarning(WarningException):
    """
    温度偏高预警
    
    当设备温度接近危险值时触发。
    
    Attributes:
        temperature: 当前温度（°C）
        threshold: 预警阈值（°C）
        max_temperature: 最大允许温度（°C）
    """
    
    def __init__(
        self, 
        temperature: float, 
        threshold: float,
        max_temperature: float = 80.0,
        device_id: Optional[str] = None
    ):
        self.temperature = temperature
        self.threshold = threshold
        self.max_temperature = max_temperature
        super().__init__(
            f"温度 {temperature:.1f}°C 超过预警阈值 {threshold:.1f}°C "
            f"（最大允许温度: {max_temperature:.1f}°C）",
            device_id=device_id
        )
```

### 2.4 预警级异常汇总

| 异常类型 | 触发条件 | 处理方式 |
|---------|---------|---------|
| `PositionNearLimitWarning` | 位置距离限位小于预警阈值 | 发送预警通知，设备继续运行 |
| `CommunicationDelayWarning` | 通信延迟超过预警阈值 | 发送预警通知，尝试优化通信 |
| `TemperatureHighWarning` | 温度超过预警阈值 | 发送预警通知，启动散热措施 |

---

## 3. 报警级异常（Alarm）

### 3.1 定义

**报警级异常**是指影响单设备正常运行，需要立即停止设备并处理的异常。此类异常需要执行降额运行或自动停机保护动作。

### 3.2 判定标准

| 判定维度 | 判定标准 | 示例 |
|---------|---------|------|
| **影响范围** | 影响单设备正常运行 | 限位触发，设备无法继续运动 |
| **持续时间** | 持续存在，无法自动恢复 | 通信中断，需要手动恢复 |
| **安全风险** | 存在中等安全风险 | 设备故障可能导致设备损坏 |
| **业务影响** | 影响单设备核心业务流程 | 设备报警导致无法执行运动指令 |

### 3.3 典型场景

#### 3.3.1 位置超限报警

当设备位置超出软件限位范围时触发，需要立即停止设备。

```python
# backend/exceptions/exceptions.py

class AlarmException(Exception):
    """
    报警级异常基类
    
    报警级异常影响单设备正常运行，需要立即停止设备并处理。
    触发报警级异常后，系统会执行降额运行或自动停机保护动作。
    """
    
    level: ExceptionLevel = ExceptionLevel.ALARM
    
    def __init__(self, message: str, device_id: Optional[str] = None):
        self.device_id = device_id
        super().__init__(message)


class PositionLimitError(AlarmException):
    """
    位置超限报警
    
    当设备位置超出软件限位范围时触发，需要立即停止设备。
    
    Attributes:
        position: 当前位置（脉冲）
        min_limit: 最小限位（脉冲）
        max_limit: 最大限位（脉冲）
        limit_type: 超限类型（min/max）
    """
    
    def __init__(
        self, 
        position: int, 
        min_limit: int, 
        max_limit: int,
        device_id: Optional[str] = None
    ):
        self.position = position
        self.min_limit = min_limit
        self.max_limit = max_limit
        self.limit_type = "min" if position < min_limit else "max"
        super().__init__(
            f"位置 {position} 超出限位范围 [{min_limit}, {max_limit}] "
            f"（超限类型: {self.limit_type}）",
            device_id=device_id
        )
```

#### 3.3.2 通信中断报警

当设备通信中断时触发，需要立即停止设备并执行安全兜底逻辑。

```python
# backend/exceptions/exceptions.py

class CommunicationError(AlarmException):
    """
    通信中断报警
    
    当设备通信中断时触发，需要立即停止设备并执行安全兜底逻辑。
    
    Attributes:
        error_type: 错误类型（timeout/disconnect/crc_error）
        error_detail: 错误详情
        retry_count: 已重试次数
        max_retries: 最大重试次数
    """
    
    def __init__(
        self, 
        device_id: str, 
        error_type: str,
        error_detail: str,
        retry_count: int = 0,
        max_retries: int = 3
    ):
        self.error_type = error_type
        self.error_detail = error_detail
        self.retry_count = retry_count
        self.max_retries = max_retries
        super().__init__(
            f"设备 {device_id} 通信中断（类型: {error_type}）: {error_detail} "
            f"（重试次数: {retry_count}/{max_retries}）",
            device_id=device_id
        )
```

#### 3.3.3 设备故障报警

当设备自身检测到故障时触发，需要立即停止设备。

```python
# backend/exceptions/exceptions.py

class DeviceAlarmError(AlarmException):
    """
    设备故障报警
    
    当设备自身检测到故障时触发，需要立即停止设备。
    
    Attributes:
        alarm_code: 报警代码
        alarm_msg: 报警消息
        alarm_level: 报警等级（设备驱动器定义）
        recoverable: 是否可自动恢复
    """
    
    def __init__(
        self, 
        device_id: str, 
        alarm_code: int, 
        alarm_msg: str,
        alarm_level: int = 1,
        recoverable: bool = False
    ):
        self.alarm_code = alarm_code
        self.alarm_msg = alarm_msg
        self.alarm_level = alarm_level
        self.recoverable = recoverable
        super().__init__(
            f"设备 {device_id} 故障报警（代码: {alarm_code}，等级: {alarm_level}）: {alarm_msg} "
            f"（可恢复: {recoverable}）",
            device_id=device_id
        )
```

### 3.4 报警级异常汇总

| 异常类型 | 触发条件 | 处理方式 |
|---------|---------|---------|
| `PositionLimitError` | 位置超出软件限位范围 | 自动停机，发送报警通知 |
| `CommunicationError` | 通信中断或连续失败 | 自动停机，触发安全兜底逻辑 |
| `DeviceAlarmError` | 设备自身检测到故障 | 自动停机，发送报警通知 |

---

## 4. 致命级异常（Fatal）

### 4.1 定义

**致命级异常**是指影响全系统正常运行，需要立即停止所有设备并处理的严重异常。此类异常需要执行立即停机和数据保存保护动作。

### 4.2 判定标准

| 判定维度 | 判定标准 | 示例 |
|---------|---------|------|
| **影响范围** | 影响全系统正常运行 | 硬件故障导致系统无法运行 |
| **持续时间** | 持续存在，需要人工干预 | 安全机制失效，需要人工修复 |
| **安全风险** | 存在严重安全风险 | 数据丢失可能导致实验失败 |
| **业务影响** | 影响全系统核心业务流程 | 系统锁止，所有设备停止运行 |

### 4.3 典型场景

#### 4.3.1 硬件故障致命异常

当检测到硬件故障时触发，需要立即停止所有设备。

```python
# backend/exceptions/exceptions.py

class FatalException(Exception):
    """
    致命级异常基类
    
    致命级异常影响全系统正常运行，需要立即停止所有设备并处理。
    触发致命级异常后，系统会执行立即停机和数据保存保护动作。
    """
    
    level: ExceptionLevel = ExceptionLevel.FATAL
    
    def __init__(self, message: str, device_id: Optional[str] = None):
        self.device_id = device_id
        super().__init__(message)


class HardwareFailureError(FatalException):
    """
    硬件故障致命异常
    
    当检测到硬件故障时触发，需要立即停止所有设备。
    
    Attributes:
        failure_type: 故障类型（motor/sensor/controller）
        failure_detail: 故障详情
        affected_devices: 受影响的设备列表
    """
    
    def __init__(
        self, 
        device_id: str, 
        failure_type: str,
        failure_detail: str,
        affected_devices: Optional[list] = None
    ):
        self.failure_type = failure_type
        self.failure_detail = failure_detail
        self.affected_devices = affected_devices or [device_id]
        super().__init__(
            f"设备 {device_id} 硬件故障（类型: {failure_type}）: {failure_detail} "
            f"（受影响设备: {affected_devices}）",
            device_id=device_id
        )
```

#### 4.3.2 安全机制失效致命异常

当安全机制失效时触发，需要立即停止所有设备并锁止系统。

```python
# backend/exceptions/exceptions.py

class SafetyMechanismFailureError(FatalException):
    """
    安全机制失效致命异常
    
    当安全机制失效时触发，需要立即停止所有设备并锁止系统。
    
    Attributes:
        mechanism: 失效的安全机制名称
        error_detail: 错误详情
        risk_level: 风险等级（high/critical）
    """
    
    def __init__(
        self, 
        mechanism: str, 
        error_detail: str,
        risk_level: str = "critical"
    ):
        self.mechanism = mechanism
        self.error_detail = error_detail
        self.risk_level = risk_level
        super().__init__(
            f"安全机制 {mechanism} 失效: {error_detail} "
            f"（风险等级: {risk_level}）"
        )
```

#### 4.3.3 数据丢失致命异常

当检测到数据丢失时触发，需要立即保存现有数据并停止系统。

```python
# backend/exceptions/exceptions.py

class DataLossError(FatalException):
    """
    数据丢失致命异常
    
    当检测到数据丢失时触发，需要立即保存现有数据并停止系统。
    
    Attributes:
        data_type: 丢失的数据类型
        affected_count: 受影响的记录数量
        recoverable: 是否可恢复
    """
    
    def __init__(
        self, 
        data_type: str, 
        affected_count: int,
        recoverable: bool = False
    ):
        self.data_type = data_type
        self.affected_count = affected_count
        self.recoverable = recoverable
        super().__init__(
            f"{data_type} 数据丢失，影响 {affected_count} 条记录 "
            f"（可恢复: {recoverable}）"
        )
```

### 4.4 致命级异常汇总

| 异常类型 | 触发条件 | 处理方式 |
|---------|---------|---------|
| `HardwareFailureError` | 检测到硬件故障 | 全局急停，保存数据，系统锁止 |
| `SafetyMechanismFailureError` | 安全机制失效 | 全局急停，系统锁止，需人工干预 |
| `DataLossError` | 检测到数据丢失 | 保存现有数据，全局急停，系统锁止 |

---

## 5. 异常等级判定流程

### 5.1 判定器实现

异常等级分类器根据异常类型、上下文信息自动判定异常等级。

```python
# backend/services/exception_classifier.py

from typing import Type, Dict, Any
from backend.exceptions.exceptions import (
    ExceptionLevel,
    WarningException,
    AlarmException,
    FatalException
)


class ExceptionClassifier:
    """
    异常等级分类器
    
    根据异常类型、上下文信息自动判定异常等级。
    """
    
    # 异常等级映射表
    EXCEPTION_LEVEL_MAP: Dict[Type[Exception], ExceptionLevel] = {
        WarningException: ExceptionLevel.WARNING,
        AlarmException: ExceptionLevel.ALARM,
        FatalException: ExceptionLevel.FATAL,
    }
    
    # 异常等级优先级（数值越大优先级越高）
    LEVEL_PRIORITY: Dict[ExceptionLevel, int] = {
        ExceptionLevel.WARNING: 1,
        ExceptionLevel.ALARM: 2,
        ExceptionLevel.FATAL: 3,
    }
    
    @classmethod
    def classify(cls, exception: Exception) -> ExceptionLevel:
        """
        判定异常等级
        
        Args:
            exception: 异常对象
        
        Returns:
            ExceptionLevel: 异常等级
        
        判定规则：
        1. 根据异常类型判定基础等级
        2. 根据上下文信息调整等级
        3. 返回最终等级
        """
        # 第一步：根据异常类型判定基础等级
        base_level = cls._get_base_level(exception)
        
        # 第二步：根据上下文信息调整等级
        adjusted_level = cls._adjust_level_by_context(exception, base_level)
        
        return adjusted_level
    
    @classmethod
    def _get_base_level(cls, exception: Exception) -> ExceptionLevel:
        """根据异常类型获取基础等级"""
        for exc_type, level in cls.EXCEPTION_LEVEL_MAP.items():
            if isinstance(exception, exc_type):
                return level
        
        # 未知异常默认为报警级
        return ExceptionLevel.ALARM
    
    @classmethod
    def _adjust_level_by_context(
        cls, 
        exception: Exception, 
        base_level: ExceptionLevel
    ) -> ExceptionLevel:
        """根据上下文信息调整等级"""
        # 如果异常已有等级属性，直接使用
        if hasattr(exception, 'level'):
            return exception.level
        
        # 根据异常上下文调整等级
        if hasattr(exception, 'device_id') and exception.device_id:
            # 有设备ID的异常，检查设备重要性
            # 重要设备的异常可能需要提升等级
            pass
        
        return base_level
    
    @classmethod
    def compare_levels(
        cls, 
        level1: ExceptionLevel, 
        level2: ExceptionLevel
    ) -> int:
        """
        比较两个异常等级
        
        Args:
            level1: 第一个异常等级
            level2: 第二个异常等级
        
        Returns:
            int: 比较结果（>0: level1更高, <0: level2更高, =0: 相同）
        """
        priority1 = cls.LEVEL_PRIORITY.get(level1, 0)
        priority2 = cls.LEVEL_PRIORITY.get(level2, 0)
        return priority1 - priority2
```

### 5.2 判定流程图

```
┌─────────────────────────────────────────────────────────────┐
│                    异常等级判定流程                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐                                            │
│  │ 异常发生    │                                            │
│  └──────┬──────┘                                            │
│         │                                                   │
│         ▼                                                   │
│  ┌─────────────────────────────────────────┐                │
│  │ 第一步：根据异常类型判定基础等级         │                │
│  │ - WarningException → 预警级             │                │
│  │ - AlarmException → 报警级               │                │
│  │ - FatalException → 致命级               │                │
│  │ - 未知异常 → 报警级（默认）             │                │
│  └──────────────────┬──────────────────────┘                │
│                     │                                       │
│                     ▼                                       │
│  ┌─────────────────────────────────────────┐                │
│  │ 第二步：根据上下文信息调整等级           │                │
│  │ - 检查异常是否有level属性               │                │
│  │ - 检查设备重要性                        │                │
│  │ - 检查异常发生频率                      │                │
│  └──────────────────┬──────────────────────┘                │
│                     │                                       │
│                     ▼                                       │
│  ┌─────────────────────────────────────────┐                │
│  │ 第三步：返回最终异常等级                 │                │
│  │ - ExceptionLevel.WARNING                │                │
│  │ - ExceptionLevel.ALARM                  │                │
│  │ - ExceptionLevel.FATAL                  │                │
│  └─────────────────────────────────────────┘                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 等级比较规则

```python
# 使用示例
from backend.services.exception_classifier import ExceptionClassifier
from backend.exceptions.exceptions import ExceptionLevel

# 比较两个异常等级
result = ExceptionClassifier.compare_levels(
    ExceptionLevel.WARNING,
    ExceptionLevel.ALARM
)
# result = -1，表示 WARNING 低于 ALARM

# 判定异常等级
from backend.exceptions.exceptions import PositionLimitError

exception = PositionLimitError(
    position=60000,
    min_limit=0,
    max_limit=50000,
    device_id="motor_01"
)

level = ExceptionClassifier.classify(exception)
# level = ExceptionLevel.ALARM
```

---

## 6. 相关文档

| 文档名称 | 说明 |
|---------|------|
| [模块概述](./README.md) | 异常分级处理模块概述 |
| [分级处理逻辑](./handling-logic.md) | 保护动作与异常处理器详细说明 |
| [兜底机制](./fallback-mechanisms.md) | 通信中断兜底与异常事件追溯详细说明 |
| [急停机制设计](../emergency-stop-design.md) | 异常触发急停机制 |
| [软件限位保护](../limit-protection/README.md) | 限位异常处理 |
| [高危操作防护](../hazardous-ops/README.md) | 高危操作异常处理 |

---

**安全提示**：异常分级处理是全局安全机制，所有修改必须经过安全评审，禁止擅自修改异常处理逻辑。

---

## 变更历史

| 版本 | 日期 | 作者 | 修改内容 |
|------|------|------|---------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本，从原大文件拆分创建 |
| v2.1.0 | 2026-03-28 | Agent | 优化文档元数据，增补检索标签与关联上下文 |

---

→ 关联：[13-security-protection-异常分级处理模块] | [13-security-protection-急停机制设计] | [13-security-protection-软件限位保护] | [13-security-protection-高危操作防护]
