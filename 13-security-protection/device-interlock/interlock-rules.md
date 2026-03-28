<!--

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#设备互锁 #互锁规则 #安全规则 #规则引擎 #优先级
- 关联模块：设备互锁实现、安全防护体系、异常处理
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

文件名: interlock-rules.md
路径: docs/technical-docs/13-security-protection/device-interlock/interlock-rules.md
功能: 设备互锁规则定义，包含互锁规则分类、规则定义、规则配置、规则详细说明
关键词: 互锁规则, 位置互锁, 温度互锁, 运动互锁, 采集互锁
作者: Agent
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.0.0
依赖: backend.constants.interlock_rules, backend.schemas.interlock
-->

# 互锁规则定义

[返回上级](./README.md) | [查看实现](./interlock-implementation.md)

## 目录

- [互锁规则分类](#互锁规则分类)
- [互锁规则定义](#互锁规则定义)
- [互锁规则配置](#互锁规则配置)
- [互锁规则详细说明](#互锁规则详细说明)

---

## 互锁规则分类

```
┌─────────────────────────────────────────────────────────────────┐
│                      互锁规则分类体系                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │ 位置互锁    │    │ 温度互锁    │    │ 运动互锁    │         │
│  │ POSITION    │    │ TEMPERATURE │    │ MOTION      │         │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘         │
│         │                  │                  │                 │
│         ▼                  ▼                  ▼                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │ 采集互锁    │    │ 条件互锁    │    │ 顺序互锁    │         │
│  │ ACQUISITION │    │ CONDITION   │    │ SEQUENCE    │         │
│  └─────────────┘    └─────────────┘    └─────────────┘         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

| 互锁类型 | 枚举值 | 应用场景 | 触发机制 |
|----------|--------|----------|----------|
| **位置互锁** | `POSITION` | 步进电机与压电陶瓷联动 | 电机位置变化时触发 |
| **温度互锁** | `TEMPERATURE` | 温度控制与电磁铁联动 | 温度超阈值时触发 |
| **运动互锁** | `MOTION` | 多电机联动控制 | 任意电机运动时触发 |
| **采集互锁** | `ACQUISITION` | 数据采集与设备控制联动 | 采集开始/结束时触发 |
| **条件互锁** | `CONDITION` | 复杂条件判断场景 | 条件表达式为真时触发 |
| **顺序互锁** | `SEQUENCE` | 设备操作顺序控制 | 前序设备未完成时触发 |

---

## 互锁规则定义

```python
# backend/constants/interlock_rules.py

"""
文件名: interlock_rules.py
路径: backend/constants/
功能: 设备互锁规则常量定义，包含所有互锁规则配置
作者: Agent
创建日期: 2026-03-27
版本: v1.0.0

安全约束:
- 互锁规则ID必须全局唯一
- 规则优先级范围: 0-100，数值越大优先级越高
- 所有规则必须在系统启动时加载验证
"""

from dataclasses import dataclass, field
from enum import Enum
from typing import Any


class InterlockType(str, Enum):
    """
    互锁类型枚举。

    Attributes:
        POSITION: 位置互锁，基于设备位置状态触发
        TEMPERATURE: 温度互锁，基于温度阈值触发
        MOTION: 运动互锁，基于设备运动状态触发
        ACQUISITION: 采集互锁，基于数据采集状态触发
        CONDITION: 条件互锁，基于复杂条件表达式触发
        SEQUENCE: 顺序互锁，基于设备操作顺序触发
    """

    POSITION = "position"
    TEMPERATURE = "temperature"
    MOTION = "motion"
    ACQUISITION = "acquisition"
    CONDITION = "condition"
    SEQUENCE = "sequence"


class InterlockAction(str, Enum):
    """
    互锁动作枚举。

    Attributes:
        LOCK: 锁定设备，禁止所有操作
        DISABLE: 禁用设备，禁止控制操作但允许状态查询
        STOP: 停止设备，立即执行停止操作
        WARN: 警告，仅记录日志和发送告警
    """

    LOCK = "lock"
    DISABLE = "disable"
    STOP = "stop"
    WARN = "warn"


@dataclass
class InterlockCondition:
    """
    互锁条件数据类。

    定义互锁触发的条件表达式。

    Attributes:
        device_id: 设备ID
        parameter: 参数名称（如 status, temperature, position）
        operator: 比较操作符（eq, ne, gt, lt, gte, lte, in, contains）
        value: 期望值或阈值
        description: 条件描述
    """

    device_id: str
    parameter: str
    operator: str
    value: Any
    description: str = ""


@dataclass
class InterlockRule:
    """
    互锁规则数据类。

    定义完整的互锁规则配置。

    Attributes:
        rule_id: 规则唯一标识，格式: {type}_{master}_{slave}_{index}
        rule_name: 规则名称，中文描述
        interlock_type: 互锁类型
        master_devices: 主设备ID列表（触发互锁的设备）
        slave_devices: 从设备ID列表（被互锁的设备）
        conditions: 触发条件列表，所有条件需同时满足（AND逻辑）
        action: 互锁动作
        priority: 优先级（0-100），数值越大优先级越高
        enabled: 是否启用
        auto_release: 是否自动解除
        description: 规则详细描述

    安全约束:
        - rule_id 必须全局唯一
        - master_devices 和 slave_devices 不能有交集
        - priority 范围必须为 0-100
    """

    rule_id: str
    rule_name: str
    interlock_type: InterlockType
    master_devices: list[str] = field(default_factory=list)
    slave_devices: list[str] = field(default_factory=list)
    conditions: list[InterlockCondition] = field(default_factory=list)
    action: InterlockAction = InterlockAction.LOCK
    priority: int = 50
    enabled: bool = True
    auto_release: bool = True
    description: str = ""
```

---

## 互锁规则配置

```python
# backend/constants/interlock_rules.py (续)

# ==================== 互锁规则配置 ====================

# 规则优先级常量
PRIORITY_CRITICAL = 100  # 关键规则，最高优先级
PRIORITY_HIGH = 80       # 高优先级
PRIORITY_NORMAL = 50     # 普通优先级
PRIORITY_LOW = 20        # 低优先级

# 互锁规则配置字典
INTERLOCK_RULES: dict[str, InterlockRule] = {
    # ==================== 位置互锁规则 ====================
    
    # 规则1: 步进电机运动时，压电陶瓷禁止调整
    "position_motor_piezo_001": InterlockRule(
        rule_id="position_motor_piezo_001",
        rule_name="步进电机-压电陶瓷位置互锁",
        interlock_type=InterlockType.POSITION,
        master_devices=["motor_1"],
        slave_devices=["piezo_1"],
        conditions=[
            InterlockCondition(
                device_id="motor_1",
                parameter="is_moving",
                operator="eq",
                value=True,
                description="步进电机正在运动"
            )
        ],
        action=InterlockAction.DISABLE,
        priority=PRIORITY_HIGH,
        enabled=True,
        auto_release=True,
        description="步进电机运动期间，压电陶瓷禁止调整位置，避免机械干涉"
    ),
    
    # 规则2: 压电陶瓷调整时，步进电机禁止启动
    "position_piezo_motor_001": InterlockRule(
        rule_id="position_piezo_motor_001",
        rule_name="压电陶瓷-步进电机位置互锁",
        interlock_type=InterlockType.POSITION,
        master_devices=["piezo_1"],
        slave_devices=["motor_1"],
        conditions=[
            InterlockCondition(
                device_id="piezo_1",
                parameter="is_adjusting",
                operator="eq",
                value=True,
                description="压电陶瓷正在调整"
            )
        ],
        action=InterlockAction.LOCK,
        priority=PRIORITY_HIGH,
        enabled=True,
        auto_release=True,
        description="压电陶瓷调整期间，步进电机禁止启动，避免位置冲突"
    ),
    
    # ==================== 温度互锁规则 ====================
    
    # 规则3: 温度过高时，电磁铁禁止通电
    "temperature_magnet_001": InterlockRule(
        rule_id="temperature_magnet_001",
        rule_name="温度-电磁铁互锁",
        interlock_type=InterlockType.TEMPERATURE,
        master_devices=["temperature_controller_1"],
        slave_devices=["electromagnet_1"],
        conditions=[
            InterlockCondition(
                device_id="temperature_controller_1",
                parameter="temperature",
                operator="gt",
                value=50.0,
                description="温度超过50°C"
            )
        ],
        action=InterlockAction.DISABLE,
        priority=PRIORITY_CRITICAL,
        enabled=True,
        auto_release=True,
        description="温度超过安全阈值时，电磁铁禁止通电，防止过热损坏"
    ),
    
    # 规则4: 温度变化中时，禁止进行磁场测量
    "temperature_measurement_001": InterlockRule(
        rule_id="temperature_measurement_001",
        rule_name="温度变化-测量互锁",
        interlock_type=InterlockType.TEMPERATURE,
        master_devices=["temperature_controller_1"],
        slave_devices=["picoammeter_1"],
        conditions=[
            InterlockCondition(
                device_id="temperature_controller_1",
                parameter="is_stabilized",
                operator="eq",
                value=False,
                description="温度未稳定"
            )
        ],
        action=InterlockAction.LOCK,
        priority=PRIORITY_HIGH,
        enabled=True,
        auto_release=True,
        description="温度变化期间禁止进行磁场测量，确保测量数据准确性"
    ),
    
    # ==================== 运动互锁规则 ====================
    
    # 规则5: 多电机联动互锁（同一时刻只能有一个电机运动）
    "motion_multi_motor_001": InterlockRule(
        rule_id="motion_multi_motor_001",
        rule_name="多电机运动互锁",
        interlock_type=InterlockType.MOTION,
        master_devices=["motor_1"],
        slave_devices=["motor_2", "motor_3"],
        conditions=[
            InterlockCondition(
                device_id="motor_1",
                parameter="is_moving",
                operator="eq",
                value=True,
                description="电机1正在运动"
            )
        ],
        action=InterlockAction.LOCK,
        priority=PRIORITY_NORMAL,
        enabled=True,
        auto_release=True,
        description="同一时刻只能有一个电机运动，避免电源过载"
    ),
    
    # 规则6: 电机2运动时，电机1和电机3禁止运动
    "motion_multi_motor_002": InterlockRule(
        rule_id="motion_multi_motor_002",
        rule_name="多电机运动互锁-电机2",
        interlock_type=InterlockType.MOTION,
        master_devices=["motor_2"],
        slave_devices=["motor_1", "motor_3"],
        conditions=[
            InterlockCondition(
                device_id="motor_2",
                parameter="is_moving",
                operator="eq",
                value=True,
                description="电机2正在运动"
            )
        ],
        action=InterlockAction.LOCK,
        priority=PRIORITY_NORMAL,
        enabled=True,
        auto_release=True,
        description="电机2运动期间，其他电机禁止运动"
    ),
    
    # ==================== 采集互锁规则 ====================
    
    # 规则7: 数据采集时，设备禁止运动
    "acquisition_motion_001": InterlockRule(
        rule_id="acquisition_motion_001",
        rule_name="数据采集-运动互锁",
        interlock_type=InterlockType.ACQUISITION,
        master_devices=["picoammeter_1"],
        slave_devices=["motor_1", "motor_2", "piezo_1"],
        conditions=[
            InterlockCondition(
                device_id="picoammeter_1",
                parameter="is_sampling",
                operator="eq",
                value=True,
                description="皮安表正在采集数据"
            )
        ],
        action=InterlockAction.LOCK,
        priority=PRIORITY_CRITICAL,
        enabled=True,
        auto_release=True,
        description="数据采集期间禁止设备运动，确保测量数据准确性"
    ),
    
    # 规则8: 数据采集时，电磁铁禁止调整电流
    "acquisition_electromagnet_001": InterlockRule(
        rule_id="acquisition_electromagnet_001",
        rule_name="数据采集-电磁铁互锁",
        interlock_type=InterlockType.ACQUISITION,
        master_devices=["picoammeter_1"],
        slave_devices=["electromagnet_1"],
        conditions=[
            InterlockCondition(
                device_id="picoammeter_1",
                parameter="is_sampling",
                operator="eq",
                value=True,
                description="皮安表正在采集数据"
            )
        ],
        action=InterlockAction.DISABLE,
        priority=PRIORITY_HIGH,
        enabled=True,
        auto_release=True,
        description="数据采集期间禁止调整电磁铁电流，避免测量干扰"
    ),
    
    # ==================== 顺序互锁规则 ====================
    
    # 规则9: 电磁铁通电前，温度控制器必须先启动
    "sequence_temp_magnet_001": InterlockRule(
        rule_id="sequence_temp_magnet_001",
        rule_name="温度控制器-电磁铁顺序互锁",
        interlock_type=InterlockType.SEQUENCE,
        master_devices=["temperature_controller_1"],
        slave_devices=["electromagnet_1"],
        conditions=[
            InterlockCondition(
                device_id="temperature_controller_1",
                parameter="status",
                operator="ne",
                value="ready",
                description="温度控制器未就绪"
            )
        ],
        action=InterlockAction.LOCK,
        priority=PRIORITY_HIGH,
        enabled=True,
        auto_release=True,
        description="电磁铁通电前，温度控制器必须先启动并达到稳定状态"
    ),
}


def get_interlock_rules_by_type(
    interlock_type: InterlockType
) -> list[InterlockRule]:
    """
    按类型获取互锁规则列表。

    Args:
        interlock_type: 互锁类型

    Returns:
        List[InterlockRule]: 规则列表
    """
    return [
        rule for rule in INTERLOCK_RULES.values()
        if rule.interlock_type == interlock_type
    ]


def get_interlock_rules_by_device(
    device_id: str
) -> tuple[list[InterlockRule], list[InterlockRule]]:
    """
    按设备ID获取相关互锁规则。

    Args:
        device_id: 设备ID

    Returns:
        Tuple[List[InterlockRule], List[InterlockRule]]:
            (作为主设备的规则列表, 作为从设备的规则列表)
    """
    as_master = []
    as_slave = []
    
    for rule in INTERLOCK_RULES.values():
        if device_id in rule.master_devices:
            as_master.append(rule)
        if device_id in rule.slave_devices:
            as_slave.append(rule)
    
    return as_master, as_slave


def validate_interlock_rules() -> tuple[bool, list[str]]:
    """
    验证互锁规则配置有效性。

    Returns:
        Tuple[bool, List[str]]: (是否有效, 错误消息列表)
    """
    errors = []
    
    for rule_id, rule in INTERLOCK_RULES.items():
        # 检查rule_id一致性
        if rule.rule_id != rule_id:
            errors.append(f"规则ID不一致: 配置key={rule_id}, 规则ID={rule.rule_id}")
        
        # 检查主从设备交集
        intersection = set(rule.master_devices) & set(rule.slave_devices)
        if intersection:
            errors.append(
                f"规则 {rule_id} 主从设备存在交集: {intersection}"
            )
        
        # 检查优先级范围
        if not 0 <= rule.priority <= 100:
            errors.append(
                f"规则 {rule_id} 优先级超出范围: {rule.priority}"
            )
        
        # 检查条件列表非空
        if not rule.conditions:
            errors.append(
                f"规则 {rule_id} 条件列表为空"
            )
    
    return len(errors) == 0, errors
```

---

## 互锁规则详细说明

### 位置互锁（Position Interlock）

**应用场景**：步进电机与压电陶瓷联动控制

```
┌─────────────────────────────────────────────────────────────────┐
│                    位置互锁工作流程                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐    运动开始    ┌──────────┐                       │
│  │ 步进电机 │ ────────────▶ │ 触发互锁 │                       │
│  │ (主设备) │               │          │                       │
│  └──────────┘               └────┬─────┘                       │
│       │                          │                              │
│       │                          ▼                              │
│       │                    ┌──────────┐                         │
│       │                    │ 压电陶瓷 │ ◀─── 禁止调整           │
│       │                    │ (从设备) │                         │
│       │                    └──────────┘                         │
│       │                          │                              │
│       │     运动结束             │                              │
│       └──────────────────────────┘                              │
│                    │                                            │
│                    ▼                                            │
│              ┌──────────┐                                       │
│              │ 自动解除 │                                       │
│              └──────────┘                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

| 属性 | 值 |
|------|-----|
| **互锁类型** | `POSITION` |
| **主设备** | `motor_1`（步进电机） |
| **从设备** | `piezo_1`（压电陶瓷） |
| **触发条件** | `motor_1.is_moving == True` |
| **互锁动作** | `DISABLE`（禁用控制） |
| **自动解除** | 是 |

**安全约束**：
- 步进电机停止运动后，压电陶瓷自动解锁
- 压电陶瓷调整位置时，步进电机禁止启动（反向互锁）

### 温度互锁（Temperature Interlock）

**应用场景**：温度控制与电磁铁联动

| 属性 | 值 |
|------|-----|
| **互锁类型** | `TEMPERATURE` |
| **主设备** | `temperature_controller_1`（温度控制器） |
| **从设备** | `electromagnet_1`（电磁铁） |
| **触发条件** | `temperature_controller_1.temperature > 50.0` |
| **互锁动作** | `DISABLE`（禁用控制） |
| **自动解除** | 是 |

**安全约束**：
- 温度降低到安全范围后，电磁铁自动解锁
- 电磁铁通电时，温度控制器禁止加热（反向互锁）
- 温度变化期间禁止进行磁场测量

### 运动互锁（Motion Interlock）

**应用场景**：多电机联动控制

| 属性 | 值 |
|------|-----|
| **互锁类型** | `MOTION` |
| **主设备** | `motor_1`（任意电机） |
| **从设备** | `motor_2`, `motor_3`（其他电机） |
| **触发条件** | `motor_X.is_moving == True` |
| **互锁动作** | `LOCK`（锁定） |
| **自动解除** | 是 |

**安全约束**：
- 运动电机停止后，其他电机自动解锁
- 电机启动前必须检查其他电机状态
- 同一时刻只能有一个电机运动

### 采集互锁（Acquisition Interlock）

**应用场景**：数据采集与设备控制联动

| 属性 | 值 |
|------|-----|
| **互锁类型** | `ACQUISITION` |
| **主设备** | `picoammeter_1`（皮安表） |
| **从设备** | `motor_1`, `motor_2`, `piezo_1`（运动设备） |
| **触发条件** | `picoammeter_1.is_sampling == True` |
| **互锁动作** | `LOCK`（锁定） |
| **自动解除** | 是 |

**安全约束**：
- 数据采集停止后，运动设备自动解锁
- 运动设备启动前必须检查采集状态
- 采集期间禁止调整电磁铁电流

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本，定义互锁规则分类与配置 |

---

[返回上级](./README.md) | [查看实现](./interlock-implementation.md)
