<!--

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#限位保护 #软件限位 #限位配置 #安全限位 #参数配置
- 关联模块：安全防护体系、步进电机控制、限位实现
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

文件名: limit-configuration.md
路径: docs/technical-docs/13-security-protection/limit-protection/limit-configuration.md
功能: 软件限位配置定义，包含限位参数定义、设备限位配置、限位类型枚举
关键词: 限位配置, 位置限位, 电压限位, 温度限位, 电流限位
作者: Agent
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.0.0
依赖: backend.constants.limit_config, backend.schemas.limit
-->

# 限位配置

[返回上级](./README.md) | [查看实现](./limit-implementation.md)

## 目录

- [限位类型枚举定义](#限位类型枚举定义)
- [限位参数模型定义](#限位参数模型定义)
- [设备限位配置](#设备限位配置)
- [限位配置管理](#限位配置管理)

---

## 限位类型枚举定义

```python
# backend/schemas/limit.py

"""
文件名: limit.py
路径: backend/schemas/
功能: 软件限位Schema定义，包含限位类型枚举、限位参数模型、限位状态模型
作者: Agent
创建日期: 2026-03-27
版本: v1.0.0
"""

from datetime import datetime
from enum import Enum
from typing import Any, Optional

from pydantic import BaseModel, Field, field_validator


class LimitType(str, Enum):
    """
    限位类型枚举。
    
    定义不同类型的软件限位。
    
    Attributes:
        POSITION: 位置限位，用于步进电机等位置控制设备
        VOLTAGE: 电压限位，用于压电陶瓷等电压控制设备
        TEMPERATURE: 温度限位，用于温度控制器
        CURRENT: 电流限位，用于电磁铁等电流控制设备
    """
    
    POSITION = "position"
    VOLTAGE = "voltage"
    TEMPERATURE = "temperature"
    CURRENT = "current"


class LimitStatus(str, Enum):
    """
    限位状态枚举。
    
    定义设备当前的限位状态。
    
    Attributes:
        NORMAL: 正常状态，位置在安全范围内
        WARNING: 预警状态，位置接近限位边界（≥90%）
        TRIGGERED: 触发状态，位置达到或超出限位
        DISABLED: 禁用状态，限位保护已禁用
    """
    
    NORMAL = "normal"
    WARNING = "warning"
    TRIGGERED = "triggered"
    DISABLED = "disabled"


class LimitTriggerDirection(str, Enum):
    """
    限位触发方向枚举。
    
    Attributes:
        POSITIVE: 正向限位触发（达到最大限位）
        NEGATIVE: 负向限位触发（达到最小限位）
        BOTH: 双向限位触发
    """
    
    POSITIVE = "positive"
    NEGATIVE = "negative"
    BOTH = "both"
```

---

## 限位参数模型定义

```python
# backend/schemas/limit.py (续)


class LimitConfig(BaseModel):
    """
    限位配置模型。
    
    定义单个设备的限位参数配置。
    
    Attributes:
        device_id: 设备唯一标识
        limit_type: 限位类型
        min_value: 最小限位值
        max_value: 最大限位值
        warning_threshold: 预警阈值百分比（默认0.9，即90%）
        enabled: 是否启用限位保护
        auto_stop: 触发限位时是否自动停止
        auto_rollback: 触发限位时是否自动回退
        rollback_distance: 回退距离（单位与限位值相同）
        created_at: 创建时间
        updated_at: 更新时间
        updated_by: 最后更新人
    
    安全约束:
        - min_value 必须小于 max_value
        - warning_threshold 范围必须为 0.5-1.0
    """
    
    device_id: str = Field(..., description="设备唯一标识")
    limit_type: LimitType = Field(..., description="限位类型")
    min_value: float = Field(..., description="最小限位值")
    max_value: float = Field(..., description="最大限位值")
    warning_threshold: float = Field(
        default=0.9,
        ge=0.5,
        le=1.0,
        description="预警阈值百分比"
    )
    enabled: bool = Field(default=True, description="是否启用限位保护")
    auto_stop: bool = Field(default=True, description="触发限位时是否自动停止")
    auto_rollback: bool = Field(default=False, description="触发限位时是否自动回退")
    rollback_distance: float = Field(default=0.0, description="回退距离")
    created_at: datetime = Field(
        default_factory=datetime.now,
        description="创建时间"
    )
    updated_at: datetime = Field(
        default_factory=datetime.now,
        description="更新时间"
    )
    updated_by: str | None = Field(default=None, description="最后更新人")
    
    @field_validator('max_value')
    @classmethod
    def validate_max_value(cls, v: float, info: Any) -> float:
        min_value = info.data.get('min_value')
        if min_value is not None and v <= min_value:
            raise ValueError('max_value 必须大于 min_value')
        return v
    
    def get_range(self) -> float:
        """获取限位范围。"""
        return self.max_value - self.min_value
    
    def get_warning_min(self) -> float:
        """获取预警最小值。"""
        range_val = self.get_range()
        return self.min_value + range_val * (1 - self.warning_threshold)
    
    def get_warning_max(self) -> float:
        """获取预警最大值。"""
        range_val = self.get_range()
        return self.max_value - range_val * (1 - self.warning_threshold)
    
    def check_value(self, value: float) -> LimitStatus:
        """
        检查值是否在限位范围内。
        
        Args:
            value: 待检查的值
        
        Returns:
            LimitStatus: 限位状态
        """
        if not self.enabled:
            return LimitStatus.DISABLED
        
        if value < self.min_value or value > self.max_value:
            return LimitStatus.TRIGGERED
        
        if value < self.get_warning_min() or value > self.get_warning_max():
            return LimitStatus.WARNING
        
        return LimitStatus.NORMAL


class DeviceLimitState(BaseModel):
    """
    设备限位状态模型。
    
    描述设备当前的限位状态信息。
    
    Attributes:
        device_id: 设备唯一标识
        current_value: 当前值
        limit_status: 限位状态
        trigger_direction: 触发方向
        trigger_time: 触发时间
        trigger_value: 触发时的值
        last_check_time: 最后检查时间
    """
    
    device_id: str = Field(..., description="设备唯一标识")
    current_value: float = Field(default=0.0, description="当前值")
    limit_status: LimitStatus = Field(
        default=LimitStatus.NORMAL,
        description="限位状态"
    )
    trigger_direction: LimitTriggerDirection | None = Field(
        default=None,
        description="触发方向"
    )
    trigger_time: datetime | None = Field(default=None, description="触发时间")
    trigger_value: float | None = Field(default=None, description="触发时的值")
    last_check_time: datetime | None = Field(default=None, description="最后检查时间")
```

---

## 设备限位配置

```python
# backend/constants/limit_config.py

"""
文件名: limit_config.py
路径: backend/constants/
功能: 设备限位配置常量定义
作者: Agent
创建日期: 2026-03-27
版本: v1.0.0

安全约束:
- 软件限位范围必须在机械限位范围内
- 所有限位配置必须在系统启动时加载验证
"""

from backend.schemas.limit import LimitConfig, LimitType


# ==================== 步进电机限位配置 ====================

# 步进电机1限位配置
MOTOR_1_LIMIT_CONFIG = LimitConfig(
    device_id="motor_1",
    limit_type=LimitType.POSITION,
    min_value=0,
    max_value=50000,
    warning_threshold=0.9,
    enabled=True,
    auto_stop=True,
    auto_rollback=True,
    rollback_distance=1000,
)

# 步进电机2限位配置
MOTOR_2_LIMIT_CONFIG = LimitConfig(
    device_id="motor_2",
    limit_type=LimitType.POSITION,
    min_value=0,
    max_value=50000,
    warning_threshold=0.9,
    enabled=True,
    auto_stop=True,
    auto_rollback=True,
    rollback_distance=1000,
)

# 步进电机3限位配置
MOTOR_3_LIMIT_CONFIG = LimitConfig(
    device_id="motor_3",
    limit_type=LimitType.POSITION,
    min_value=0,
    max_value=50000,
    warning_threshold=0.9,
    enabled=True,
    auto_stop=True,
    auto_rollback=True,
    rollback_distance=1000,
)


# ==================== 压电陶瓷限位配置 ====================

# 压电陶瓷1限位配置
PIEZO_1_LIMIT_CONFIG = LimitConfig(
    device_id="piezo_1",
    limit_type=LimitType.VOLTAGE,
    min_value=0.0,
    max_value=150.0,
    warning_threshold=0.9,
    enabled=True,
    auto_stop=True,
    auto_rollback=False,
    rollback_distance=0.0,
)


# ==================== 温度控制器限位配置 ====================

# 温度控制器1限位配置
TEMPERATURE_CONTROLLER_1_LIMIT_CONFIG = LimitConfig(
    device_id="temperature_controller_1",
    limit_type=LimitType.TEMPERATURE,
    min_value=-10.0,
    max_value=200.0,
    warning_threshold=0.9,
    enabled=True,
    auto_stop=True,
    auto_rollback=False,
    rollback_distance=0.0,
)


# ==================== 电磁铁限位配置 ====================

# 电磁铁1限位配置
ELECTROMAGNET_1_LIMIT_CONFIG = LimitConfig(
    device_id="electromagnet_1",
    limit_type=LimitType.CURRENT,
    min_value=0.0,
    max_value=5.0,
    warning_threshold=0.9,
    enabled=True,
    auto_stop=True,
    auto_rollback=False,
    rollback_distance=0.0,
)


# ==================== 限位配置字典 ====================

DEVICE_LIMIT_CONFIGS: dict[str, LimitConfig] = {
    "motor_1": MOTOR_1_LIMIT_CONFIG,
    "motor_2": MOTOR_2_LIMIT_CONFIG,
    "motor_3": MOTOR_3_LIMIT_CONFIG,
    "piezo_1": PIEZO_1_LIMIT_CONFIG,
    "temperature_controller_1": TEMPERATURE_CONTROLLER_1_LIMIT_CONFIG,
    "electromagnet_1": ELECTROMAGNET_1_LIMIT_CONFIG,
}


def get_limit_config(device_id: str) -> LimitConfig | None:
    """
    获取设备限位配置。
    
    Args:
        device_id: 设备ID
    
    Returns:
        LimitConfig | None: 限位配置，不存在返回None
    """
    return DEVICE_LIMIT_CONFIGS.get(device_id)


def get_all_limit_configs() -> dict[str, LimitConfig]:
    """获取所有设备限位配置。"""
    return dict(DEVICE_LIMIT_CONFIGS)


def validate_limit_config(config: LimitConfig) -> tuple[bool, str]:
    """
    验证限位配置有效性。
    
    Args:
        config: 限位配置
    
    Returns:
        Tuple[bool, str]: (是否有效, 错误消息)
    """
    if config.min_value >= config.max_value:
        return False, "最小限位值必须小于最大限位值"
    
    if not 0.5 <= config.warning_threshold <= 1.0:
        return False, "预警阈值必须在0.5-1.0范围内"
    
    return True, ""
```

---

## 限位配置管理

### 配置存储结构

```
┌─────────────────────────────────────────────────────────────────┐
│                    限位配置存储结构                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    SQLite 数据库                         │   │
│  │                                                         │   │
│  │  device_limits 表:                                      │   │
│  │  ┌─────────────┬─────────────┬─────────────┐           │   │
│  │  │ device_id   │ limit_type  │ min_value   │           │   │
│  │  ├─────────────┼─────────────┼─────────────┤           │   │
│  │  │ motor_1     │ position    │ 0           │           │   │
│  │  │ motor_2     │ position    │ 0           │           │   │
│  │  │ piezo_1     │ voltage     │ 0.0         │           │   │
│  │  └─────────────┴─────────────┴─────────────┘           │   │
│  │                                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    内存缓存                              │   │
│  │                                                         │   │
│  │  DEVICE_LIMIT_CONFIGS: Dict[str, LimitConfig]          │   │
│  │                                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 配置加载流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    限位配置加载流程                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  系统启动                                                        │
│         │                                                       │
│         ▼                                                       │
│  ┌──────────────────┐                                           │
│  │ 加载数据库配置   │                                           │
│  └──────────────────┘                                           │
│         │                                                       │
│         ▼                                                       │
│  ┌──────────────────┐     无数据   ┌──────────────────┐        │
│  │ 数据库有配置？   │ ───────────▶ │ 加载默认配置     │        │
│  └──────────────────┘             └──────────────────┘        │
│         │ 有数据                                                │
│         ▼                                                       │
│  ┌──────────────────┐                                           │
│  │ 验证配置有效性   │                                           │
│  └──────────────────┘                                           │
│         │                                                       │
│         ├─ 检查 min_value < max_value                           │
│         ├─ 检查 warning_threshold 范围                          │
│         └─ 检查软件限位在机械限位范围内                          │
│         │                                                       │
│         ▼                                                       │
│  ┌──────────────────┐     失败   ┌──────────────────┐          │
│  │ 验证通过？       │ ─────────▶ │ 使用默认配置     │          │
│  └──────────────────┘           │ 记录错误日志     │          │
│         │ 通过                  └──────────────────┘          │
│         ▼                                                       │
│  ┌──────────────────┐                                           │
│  │ 写入内存缓存     │                                           │
│  └──────────────────┘                                           │
│         │                                                       │
│         ▼                                                       │
│  配置加载完成                                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 配置修改流程

| 步骤 | 操作 | 说明 |
|------|------|------|
| 1 | 权限校验 | 检查用户是否有修改限位的权限 |
| 2 | 参数验证 | 验证新限位参数的有效性 |
| 3 | 二次确认 | 高危操作，需要二次确认 |
| 4 | 更新数据库 | 将新配置写入数据库 |
| 5 | 更新缓存 | 更新内存中的配置缓存 |
| 6 | 记录日志 | 记录配置变更审计日志 |

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本，定义限位配置参数与存储结构 |

---

[返回上级](./README.md) | [查看实现](./limit-implementation.md)
