# 设备通用功能模块

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#BaseDevice #设备状态机 #急停控制 #设备连接 #状态轮询 #设备校准 #DeviceStatus
- 关联模块：硬件抽象层、步进电机控制、急停机制设计
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 模块概述

设备通用功能模块定义了CAUC-SEP项目中所有硬件设备的标准操作流程，涵盖**连接管理**、**状态查询**、**急停控制**、**设备复位**、**设备校准**等核心功能。该模块基于**硬件抽象层（HAL）**设计，为所有设备驱动提供统一的行为规范。

### 设计目标

| 目标 | 描述 |
|------|------|
| **统一流程** | 所有设备操作遵循统一的标准流程，确保行为一致性 |
| **安全优先** | 所有操作包含异常兜底逻辑、参数合法性校验，**急停保障最高优先级** |
| **状态可追溯** | 所有状态变化记录完整日志，支持审计追踪 |
| **可扩展性** | 支持新设备类型扩展，遵循相同的操作规范 |

---

## 文档索引

本模块文档按功能领域拆分为以下子文档：

| 文档 | 说明 | 主要内容 |
|------|------|----------|
| [device-status.md](./device-status.md) | **设备状态管理** | 连接管理、状态查询、状态缓存、状态推送 |
| [device-control.md](./device-control.md) | **设备控制通用功能** | 急停控制、设备复位、设备校准、通用服务类 |

---

## 核心模块位置

```
backend/core/hardware/
├── base_device.py                 # BaseDevice抽象基类
├── device_types.py                # 设备类型、状态、配置数据类
├── device_common_service.py       # 设备通用功能服务类
└── device_operation_validator.py  # 设备操作校验器

backend/services/
├── device_connection_service.py   # 设备连接服务
├── device_status_service.py       # 设备状态服务
└── device_emergency_service.py    # 设备急停服务
```

---

## 设备状态机模型

```
                    ┌─────────────────┐
                    │  DISCONNECTED   │
                    └────────┬────────┘
                             │ connect()
                             ▼
                    ┌─────────────────┐
                    │   CONNECTING    │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
     ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
     │INITIALIZING │ │    READY    │ │    ERROR    │
     └──────┬──────┘ └──────┬──────┘ └─────────────┘
            │               │
            │         ┌─────┴─────┐
            │         │           │
            ▼         ▼           ▼
     ┌─────────────┐ ┌─────┐ ┌──────────────┐
     │CALIBRATING  │ │BUSY │ │EMERGENCY_STOP│
     └─────────────┘ └─────┘ └──────────────┘
                            │
                            ▼
                    ┌─────────────┐
                    │    ALARM    │
                    └─────────────┘
```

---

## 快速导航

### 按功能查找

| 功能 | 文档位置 | 核心类/函数 |
|------|----------|-------------|
| 设备连接 | [device-status.md#设备连接标准流程](./device-status.md#2-设备连接标准流程) | `standard_device_connect()` |
| 设备断开 | [device-status.md#设备断开标准流程](./device-status.md#3-设备断开标准流程) | `standard_device_disconnect()` |
| 状态轮询 | [device-status.md#状态轮询机制](./device-status.md#41-状态轮询机制) | `DeviceStatusPollingService` |
| 状态缓存 | [device-status.md#状态缓存策略](./device-status.md#42-状态缓存策略) | `DeviceStatusCache` |
| 状态推送 | [device-status.md#状态推送机制](./device-status.md#43-状态推送机制) | `DeviceStatusPushService` |
| 急停控制 | [device-control.md#设备急停标准流程](./device-control.md#5-设备急停标准流程) | `DeviceEmergencyService` |
| 设备复位 | [device-control.md#设备复位标准流程](./device-control.md#6-设备复位标准流程) | `DeviceResetService` |
| 设备校准 | [device-control.md#设备校准标准流程](./device-control.md#7-设备校准标准流程) | `DeviceCalibrationService` |
| 通用服务 | [device-control.md#设备通用功能服务类](./device-control.md#8-设备通用功能服务类) | `DeviceCommonService` |

### 按场景查找

| 场景 | 推荐方案 | 文档位置 |
|------|----------|----------|
| 新设备接入 | 继承BaseDevice，实现标准流程 | [device-status.md](./device-status.md) |
| 高频状态监控 | 使用轮询+缓存+推送组合 | [device-status.md#4-设备状态查询标准流程](./device-status.md#4-设备状态查询标准流程) |
| 安全急停 | 使用急停服务，保障最高优先级 | [device-control.md#5-设备急停标准流程](./device-control.md#5-设备急停标准流程) |
| 设备异常恢复 | 使用复位服务，自动检查恢复 | [device-control.md#6-设备复位标准流程](./device-control.md#6-设备复位标准流程) |
| 精度校准 | 使用校准服务，支持多类型校准 | [device-control.md#7-设备校准标准流程](./device-control.md#7-设备校准标准流程) |

---

## 核心概念

### 1. 设备状态 (DeviceStatus)

设备状态是设备生命周期管理的核心，所有操作必须基于当前状态进行判断。

```python
from backend.core.hardware.device_types import DeviceStatus

# 检查设备状态
if device.status == DeviceStatus.READY:
    # 执行操作
    pass
elif device.status == DeviceStatus.EMERGENCY_STOP:
    # 处理急停状态
    pass
```

### 2. 设备连接 (Connection)

设备连接遵循标准流程：参数校验 → 状态检查 → 连接执行 → 状态确认。

```python
from backend.services.device_connection_service import standard_device_connect

success = await standard_device_connect(device, config)
```

### 3. 急停控制 (Emergency Stop)

急停是安全控制的核心，必须保障最高执行优先级。

```python
from backend.services.device_emergency_service import DeviceEmergencyService

emergency_service = DeviceEmergencyService(device)
result = await emergency_service.execute_emergency_stop()
```

### 4. 通用服务 (Common Service)

通用服务整合所有设备操作能力，提供统一接口。

```python
from backend.services.device_common_service import DeviceCommonService

common_service = DeviceCommonService(device)
await common_service.connect(config)
await common_service.start_monitoring()
status = await common_service.get_status()
```

---

## 最佳实践速查

### 连接管理

```python
# 推荐：连接前检查状态
if device.status == DeviceStatus.DISCONNECTED:
    await device.connect()

# 推荐：断开前停止所有操作
await device.stop()
await device.disconnect()
```

### 状态查询

```python
# 推荐：使用缓存减少查询频率
status = await status_service.get_status(use_cache=True)

# 推荐：订阅状态变化而非轮询
status_service.subscribe_status(on_status_change)
```

### 急停操作

```python
# 推荐：添加急停回调
emergency_service.add_emergency_callback(on_emergency)

# 推荐：急停后确认状态
result = await emergency_controller.emergency_stop(confirm=True)
```

### 复位操作

```python
# 推荐：复位前执行检查
pre_check = await pre_reset_check(device)
if pre_check.can_reset:
    await execute_device_reset(device)
```

### 校准操作

```python
# 推荐：设置进度回调
calibration_service.set_progress_callback(on_progress)

# 推荐：验证校准结果
validation = validate_calibration_result(result, strict=True)
```

---

## 相关文档

- [硬件抽象层](../硬件抽象层.md)
- [步进电机控制](../步进电机控制.md)
- [后端架构](../../03-系统架构/后端架构.md)
- [急停机制设计](../../14-安全防护体系/急停机制设计.md)

---

## 源代码参考

- [backend/core/hardware/base_device.py](../../../backend/core/hardware/base_device.py)
- [backend/core/hardware/device_types.py](../../../backend/core/hardware/device_types.py)
- [backend/services/device_common_service.py](../../../backend/services/device_common_service.py)
- [backend/services/device_connection_service.py](../../../backend/services/device_connection_service.py)
- [backend/services/device_status_service.py](../../../backend/services/device_status_service.py)
- [backend/services/device_emergency_service.py](../../../backend/services/device_emergency_service.py)

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| v1.0.0 | 2026-03-28 | Tech Writer Agent | 初始版本，模块文档拆分重构 |
