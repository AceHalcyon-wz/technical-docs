<!--

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#高危操作 #安全操作 #二次确认 #操作审计 #风险控制
- 关联模块：安全防护体系、急停机制设计、异常处理
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

文件名: hazardous-operations.md
路径: docs/technical-docs/13-security-protection/hazardous-ops/hazardous-operations.md
功能: 高危操作清单定义，包含操作分级标准、P1/P2/P3级操作清单、类型枚举定义
作者: Agent
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.1.0
检索标签: 高危操作清单, 操作分级, P1级操作, P2级操作, P3级操作, 极高危操作, HighRiskOperationType
关联模块: 04-core-modules, 07-api-reference, 13-security-protection
适用范围: 高危设备操作场景安全防护

安全约束:
- 高危操作必须经过二次确认，前端和后端双重校验，不可绕过
- 高危操作必须经过权限校验，无权限用户禁止执行
- 所有高危操作必须记录完整审计日志，包含操作人、时间、参数、结果
- 高危操作失败时必须触发安全兜底逻辑，确保系统安全
-->

# 高危操作清单

> **文档版本**: v2.1.0  
> **最后更新**: 2026-03-28  
> **所属模块**: [高危操作防护体系](./README.md)

---

## 元数据

| 项目 | 内容 |
|------|------|
| 文档版本 | v2.1.0 |
| 最后更新 | 2026-03-28 |
| 检索标签 | 高危操作清单, 操作分级, P1级操作, P2级操作, P3级操作, 极高危操作, HighRiskOperationType |
| 关联模块 | 04-core-modules, 07-api-reference, 13-security-protection |
| 适用范围 | 高危设备操作场景安全防护 |

---

## 目录

- [操作分级标准](#操作分级标准)
- [P1-极高危操作清单](#p1-极高危操作清单)
- [P2-高危操作清单](#p2-高危操作清单)
- [P3-中危操作清单](#p3-中危操作清单)
- [高危操作类型枚举定义](#高危操作类型枚举定义)

---

## 操作分级标准

高危操作根据风险等级划分为三个级别：

| 级别 | 名称 | 风险程度 | 典型操作 | 倒计时时间 | 权限要求 |
|-----|------|---------|---------|-----------|---------|
| **P1-极高危** | 极高危操作 | 极高 | 全局急停复位、数据库重置、系统重启、固件更新 | 10秒 | super_admin/admin |
| **P2-高危** | 高危操作 | 高 | 单设备急停复位、限位参数修改、设备参数调整、数据删除 | 5秒 | operator |
| **P3-中危** | 中危操作 | 中 | 设备校准、配置修改、数据导出 | 3秒 | operator/user |

### 分级原则

| 原则 | 说明 |
|------|------|
| **不可恢复性** | 操作是否可逆，不可恢复的操作风险更高 |
| **影响范围** | 操作影响单个设备还是整个系统 |
| **数据重要性** | 操作是否涉及重要数据的删除或修改 |
| **安全风险** | 操作是否可能导致设备损坏或人员伤害 |

---

## P1-极高危操作清单

| 操作ID | 操作名称 | 风险描述 | 所需权限 | 倒计时 | 需填写原因 |
|--------|---------|---------|---------|--------|-----------|
| `factory_reset` | **恢复出厂设置** | 清除所有用户配置，设备将恢复到初始状态，不可恢复 | super_admin | 10秒 | 是 |
| `database_reset` | **数据库重置** | 清空数据库所有数据，不可恢复 | super_admin | 10秒 | 是 |
| `system_restart` | **系统重启** | 重启整个系统，所有设备将停止运行 | admin | 10秒 | 是 |
| `firmware_update` | **固件更新** | 更新设备固件，失败可能导致设备损坏 | super_admin | 10秒 | 是 |
| `global_emergency_reset` | **全局急停复位** | 复位全局急停状态，恢复所有设备运行 | admin | 3秒 | 否 |

### P1级操作详细说明

#### factory_reset - 恢复出厂设置

```
┌─────────────────────────────────────────────────────────────────┐
│                    恢复出厂设置操作流程                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 权限校验                                                    │
│     └─ 需要 super_admin 权限                                    │
│                                                                 │
│  2. 二次确认                                                    │
│     ├─ 显示警告：所有配置将被清除                                │
│     ├─ 用户填写操作原因                                          │
│     └─ 10秒倒计时确认                                            │
│                                                                 │
│  3. 执行操作                                                    │
│     ├─ 备份当前配置到日志                                        │
│     ├─ 清除所有用户配置                                          │
│     ├─ 恢复默认参数                                              │
│     └─ 重启系统                                                  │
│                                                                 │
│  4. 记录审计日志                                                │
│     └─ 记录操作人、时间、原因、结果                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**影响范围**：
- 所有设备参数恢复默认值
- 所有用户配置被清除
- 所有实验数据被保留（可选）
- 系统日志被保留

**安全约束**：
- 必须由超级管理员执行
- 必须填写操作原因
- 操作前自动备份当前配置

#### database_reset - 数据库重置

**影响范围**：
- 所有实验数据被清除
- 所有设备配置被清除
- 所有用户数据被清除
- 系统配置被保留

**安全约束**：
- 必须由超级管理员执行
- 必须填写操作原因
- 操作前自动备份数据库

#### system_restart - 系统重启

**影响范围**：
- 所有设备停止运行
- 所有进行中的操作被中断
- 所有连接被断开
- 系统服务重启

**安全约束**：
- 必须由管理员执行
- 必须填写操作原因
- 重启前通知所有在线用户

#### firmware_update - 固件更新

**影响范围**：
- 设备固件版本变更
- 更新期间设备不可用
- 更新失败可能导致设备损坏

**安全约束**：
- 必须由超级管理员执行
- 必须填写操作原因
- 更新前验证固件文件完整性
- 更新失败自动回滚

#### global_emergency_reset - 全局急停复位

**影响范围**：
- 所有设备急停状态被清除
- 所有设备恢复可操作状态
- 可能导致设备立即恢复运动

**安全约束**：
- 必须由管理员执行
- 复位前检查所有设备状态
- 确认无安全隐患后才能复位

---

## P2-高危操作清单

| 操作ID | 操作名称 | 风险描述 | 所需权限 | 倒计时 | 需填写原因 |
|--------|---------|---------|---------|--------|-----------|
| `emergency_reset` | **单设备急停复位** | 复位单设备急停状态，恢复设备运行 | operator | 3秒 | 否 |
| `modify_safety_limit` | **修改安全限位** | 修改设备软件限位参数，可能导致机械撞机 | operator | 5秒 | 是 |
| `clear_experiment_data` | **清除实验数据** | 删除实验数据，不可恢复 | user | 8秒 | 是 |
| `modify_communication_config` | **修改通信配置** | 修改通信配置可能导致设备无法连接 | operator | 5秒 | 是 |
| `parameter_init` | **参数初始化** | 重置部分参数到默认值 | operator | 5秒 | 是 |

### P2级操作详细说明

#### emergency_reset - 单设备急停复位

**适用设备**：
- 步进电机
- 压电陶瓷
- 电磁铁
- 温度控制器

**安全约束**：
- 复位前检查设备状态
- 确认无报警状态
- 确认设备位置安全

#### modify_safety_limit - 修改安全限位

**可修改参数**：
- 最小位置限位
- 最大位置限位
- 最小电压限位
- 最大电压限位
- 最小温度限位
- 最大温度限位

**安全约束**：
- 新限位必须在机械限位范围内
- 修改后立即生效
- 必须记录修改前后的值

#### clear_experiment_data - 清除实验数据

**可清除数据**：
- 指定实验的数据
- 指定时间范围的数据
- 指定设备的数据
- 所有实验数据

**安全约束**：
- 清除前显示数据统计
- 支持数据导出备份
- 清除后不可恢复

---

## P3-中危操作清单

| 操作ID | 操作名称 | 风险描述 | 所需权限 | 倒计时 | 需填写原因 |
|--------|---------|---------|---------|--------|-----------|
| `device_calibration` | **设备校准** | 执行设备校准操作，可能影响测量精度 | operator | 3秒 | 否 |
| `clear_alarm_history` | **清除报警历史** | 删除所有报警记录，可能影响故障排查 | operator | 3秒 | 否 |
| `system_config_modify` | **系统配置修改** | 修改系统配置参数 | operator | 5秒 | 是 |

### P3级操作详细说明

#### device_calibration - 设备校准

**适用设备**：
- 步进电机（位置校准）
- 压电陶瓷（电压校准）
- 温度控制器（温度校准）
- 电磁铁（磁场校准）

**校准流程**：
1. 进入校准模式
2. 执行校准操作
3. 记录校准结果
4. 更新校准参数

#### clear_alarm_history - 清除报警历史

**影响范围**：
- 所有报警记录被删除
- 报警统计数据被重置
- 故障排查信息丢失

**安全约束**：
- 清除前支持导出
- 清除后不可恢复

---

## 高危操作类型枚举定义

```python
# backend/schemas/high_risk.py

"""
文件名: high_risk.py
路径: backend/schemas/
功能: 高危操作类型Schema定义，包含操作类型枚举、类别枚举、配置映射
作者: Agent
创建日期: 2026-03-27
版本: v1.0.0
"""

from enum import Enum
from typing import Any, Dict


class HighRiskOperationType(str, Enum):
    """
    高危操作类型枚举。
    
    定义所有需要二次确认的高危操作类型。
    
    Attributes:
        FACTORY_RESET: 恢复出厂设置
        MODIFY_SAFETY_LIMIT: 修改安全限位
        DEVICE_CALIBRATION: 设备校准
        CLEAR_EXPERIMENT_DATA: 清除实验数据
        CLEAR_ALARM_HISTORY: 清除报警历史
        MODIFY_COMMUNICATION_CONFIG: 修改通信配置
        EMERGENCY_RESET: 急停复位
        PARAMETER_INIT: 参数初始化
    """
    
    FACTORY_RESET = "factory_reset"
    MODIFY_SAFETY_LIMIT = "modify_safety_limit"
    DEVICE_CALIBRATION = "device_calibration"
    CLEAR_EXPERIMENT_DATA = "clear_experiment_data"
    CLEAR_ALARM_HISTORY = "clear_alarm_history"
    MODIFY_COMMUNICATION_CONFIG = "modify_communication_config"
    EMERGENCY_RESET = "emergency_reset"
    PARAMETER_INIT = "parameter_init"


class HighRiskOperationCategory(str, Enum):
    """
    高危操作类别枚举。
    
    Attributes:
        DEVICE: 设备相关操作
        DATA: 数据相关操作
        SAFETY: 安全相关操作
        CONFIG: 配置相关操作
    """
    
    DEVICE = "device"
    DATA = "data"
    SAFETY = "safety"
    CONFIG = "config"


# 高危操作类型到类别的映射
HIGH_RISK_OPERATION_CATEGORIES: Dict[HighRiskOperationType, HighRiskOperationCategory] = {
    HighRiskOperationType.FACTORY_RESET: HighRiskOperationCategory.DEVICE,
    HighRiskOperationType.MODIFY_SAFETY_LIMIT: HighRiskOperationCategory.SAFETY,
    HighRiskOperationType.DEVICE_CALIBRATION: HighRiskOperationCategory.DEVICE,
    HighRiskOperationType.CLEAR_EXPERIMENT_DATA: HighRiskOperationCategory.DATA,
    HighRiskOperationType.CLEAR_ALARM_HISTORY: HighRiskOperationCategory.DATA,
    HighRiskOperationType.MODIFY_COMMUNICATION_CONFIG: HighRiskOperationCategory.CONFIG,
    HighRiskOperationType.EMERGENCY_RESET: HighRiskOperationCategory.SAFETY,
    HighRiskOperationType.PARAMETER_INIT: HighRiskOperationCategory.CONFIG,
}

# 高危操作描述映射
HIGH_RISK_OPERATION_DESCRIPTIONS: Dict[HighRiskOperationType, str] = {
    HighRiskOperationType.FACTORY_RESET: "恢复出厂设置将清除所有用户配置，设备将恢复到初始状态",
    HighRiskOperationType.MODIFY_SAFETY_LIMIT: "修改安全限位可能导致设备超出安全范围，造成机械损坏",
    HighRiskOperationType.DEVICE_CALIBRATION: "设备校准将修改设备参数，可能影响测量精度",
    HighRiskOperationType.CLEAR_EXPERIMENT_DATA: "清除实验数据将永久删除所有实验记录，无法恢复",
    HighRiskOperationType.CLEAR_ALARM_HISTORY: "清除报警历史将删除所有报警记录，可能影响故障排查",
    HighRiskOperationType.MODIFY_COMMUNICATION_CONFIG: "修改通信配置可能导致设备无法连接",
    HighRiskOperationType.EMERGENCY_RESET: "急停复位将解除急停状态，设备可能立即恢复运动",
    HighRiskOperationType.PARAMETER_INIT: "参数初始化将重置部分参数到默认值",
}

# 高危操作风险等级
HIGH_RISK_OPERATION_RISK_LEVELS: Dict[HighRiskOperationType, str] = {
    HighRiskOperationType.FACTORY_RESET: "critical",
    HighRiskOperationType.MODIFY_SAFETY_LIMIT: "high",
    HighRiskOperationType.DEVICE_CALIBRATION: "medium",
    HighRiskOperationType.CLEAR_EXPERIMENT_DATA: "high",
    HighRiskOperationType.CLEAR_ALARM_HISTORY: "medium",
    HighRiskOperationType.MODIFY_COMMUNICATION_CONFIG: "medium",
    HighRiskOperationType.EMERGENCY_RESET: "high",
    HighRiskOperationType.PARAMETER_INIT: "medium",
}

# 高危操作所需权限映射
HIGH_RISK_OPERATION_PERMISSIONS: Dict[HighRiskOperationType, str] = {
    HighRiskOperationType.FACTORY_RESET: "operation:factory_reset",
    HighRiskOperationType.MODIFY_SAFETY_LIMIT: "device:calibrate",
    HighRiskOperationType.DEVICE_CALIBRATION: "device:calibrate",
    HighRiskOperationType.CLEAR_EXPERIMENT_DATA: "experiment:delete",
    HighRiskOperationType.CLEAR_ALARM_HISTORY: "system:logs",
    HighRiskOperationType.MODIFY_COMMUNICATION_CONFIG: "system:config",
    HighRiskOperationType.EMERGENCY_RESET: "operation:emergency_stop",
    HighRiskOperationType.PARAMETER_INIT: "system:config",
}

# 高危操作倒计时配置（秒）
HIGH_RISK_OPERATION_COUNTDOWN: Dict[HighRiskOperationType, int] = {
    HighRiskOperationType.FACTORY_RESET: 10,
    HighRiskOperationType.MODIFY_SAFETY_LIMIT: 5,
    HighRiskOperationType.DEVICE_CALIBRATION: 3,
    HighRiskOperationType.CLEAR_EXPERIMENT_DATA: 8,
    HighRiskOperationType.CLEAR_ALARM_HISTORY: 3,
    HighRiskOperationType.MODIFY_COMMUNICATION_CONFIG: 5,
    HighRiskOperationType.EMERGENCY_RESET: 3,
    HighRiskOperationType.PARAMETER_INIT: 5,
}

# 高危操作是否需要填写原因备注
HIGH_RISK_OPERATION_REQUIRE_REMARK: Dict[HighRiskOperationType, bool] = {
    HighRiskOperationType.FACTORY_RESET: True,
    HighRiskOperationType.MODIFY_SAFETY_LIMIT: True,
    HighRiskOperationType.DEVICE_CALIBRATION: False,
    HighRiskOperationType.CLEAR_EXPERIMENT_DATA: True,
    HighRiskOperationType.CLEAR_ALARM_HISTORY: False,
    HighRiskOperationType.MODIFY_COMMUNICATION_CONFIG: True,
    HighRiskOperationType.EMERGENCY_RESET: False,
    HighRiskOperationType.PARAMETER_INIT: True,
}
```

---

## 相关文档

| 文档名称 | 说明 |
|---------|------|
| [模块概述](./README.md) | 高危操作防护体系概述 |
| [保护机制实现](./protection-mechanisms.md) | 二次确认流程、权限校验、审计日志 |
| [急停机制设计](../emergency-stop-design.md) | 急停复位操作详细说明 |
| [软件限位保护](../limit-protection/README.md) | 限位修改操作详细说明 |

---

**安全提示**：高危操作可能导致设备损坏或数据丢失，所有操作必须经过二次确认和权限校验，禁止绕过安全机制执行高危操作。

---

## 变更历史

| 版本 | 日期 | 作者 | 修改内容 |
|------|------|------|---------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本 |
| v2.0.0 | 2026-03-28 | Agent | 重构文档结构，添加完整代码示例 |
| v2.1.0 | 2026-03-28 | Agent | 优化文档元数据，增补检索标签与关联上下文 |

---

→ 关联：[13-security-protection-高危操作防护体系] | [13-security-protection-急停机制设计] | [13-security-protection-软件限位保护] | [07-api-reference-设备控制API]
