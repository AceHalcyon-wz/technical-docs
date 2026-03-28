# 系统监控 API

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#系统监控 #健康检查 #性能监控 #日志查询 #告警管理 #Prometheus指标 #系统状态 #设备状态
- 关联模块：设备控制API、数据分析API、实验管理API
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

**版本**: v1.0.0  
**最后更新**: 2026-03-28  
**作者**: CAUC-SEP Team

---

## 目录

- [概述](#概述)
- [通用规范](#通用规范)
- [健康检查 API](#健康检查-api)
- [性能监控 API](#性能监控-api)
- [日志查询 API](#日志查询-api)
- [告警管理 API](#告警管理-api)
- [Prometheus 指标 API](#prometheus-指标-api)
- [错误码参考](#错误码参考)
- [调用示例](#调用示例)

---

## 概述

系统监控 API 提供系统健康检查、性能监控、日志查询、告警管理等功能，支持 **Prometheus** 格式指标导出，便于与主流监控系统集成。所有监控数据实时采集，支持历史数据查询和趋势分析。

### 技术规格

| 项目 | 规格 |
|------|------|
| 基础路径 | `/api` |
| 请求格式 | `application/json` |
| 响应格式 | `application/json` |
| 指标格式 | **Prometheus** |
| 字符编码 | UTF-8 |

### 监控模块概览

| 模块 | 基础路径 | 描述 |
|------|----------|------|
| **健康检查** | `/api/health` | 系统、设备健康状态 |
| **性能监控** | `/api/performance` | CPU、内存、API 性能 |
| **日志查询** | `/api/logs` | 审计日志、系统日志 |
| **告警管理** | `/api/alerts` | 告警触发、确认、解决 |
| **Prometheus** | `/api/metrics` | Prometheus 格式指标 |

---

## 通用规范

### 健康状态枚举

| 状态值 | 描述 |
|--------|------|
| **`healthy`** | 健康 |
| **`degraded`** | 降级（部分功能不可用） |
| **`unhealthy`** | 不健康 |

### 告警级别枚举

| 级别 | 描述 |
|------|------|
| **`critical`** | 严重告警，需要立即处理 |
| **`warning`** | 警告告警，需要关注 |
| **`info`** | 信息告警，仅供参考 |

### 告警状态枚举

| 状态值 | 描述 |
|--------|------|
| **`active`** | 活跃告警 |
| **`acknowledged`** | 已确认告警 |
| **`resolved`** | 已解决告警 |

### 统一响应格式

```json
{
  "success": true,
  "message": "操作成功",
  "data": {
    // 响应数据
  }
}
```

---

## 健康检查 API

### GET /health

获取系统整体健康状态。

#### 触发条件
- 系统启动检查
- 负载均衡健康探测
- 监控系统集成

#### 执行步骤
1. 检查数据库连接
2. 检查设备连接状态
3. 检查系统资源使用率
4. 汇总健康状态
5. 返回健康报告

#### 输出标准
- 健康状态准确
- 各组件状态完整

#### 异常处理
- 组件异常时标记为 **`degraded`** 或 **`unhealthy`**

#### 请求

```http
GET /api/health
```

#### 响应

```json
{
  "status": "healthy",
  "timestamp": "2026-03-28T10:30:00.000Z",
  "version": "1.0.0",
  "uptime_seconds": 86400,
  "components": {
    "database": {
      "status": "healthy",
      "latency_ms": 5.2
    },
    "devices": {
      "status": "healthy",
      "connected_count": 5,
      "total_count": 5
    },
    "storage": {
      "status": "healthy",
      "disk_usage_percent": 45.2,
      "available_gb": 275.8
    },
    "memory": {
      "status": "healthy",
      "usage_percent": 62.5,
      "available_mb": 6144
    }
  }
}
```

#### 响应字段说明

| 字段 | 类型 | 描述 |
|------|------|------|
| **`status`** | string | 整体健康状态 |
| **`timestamp`** | string | 检查时间（ISO 格式） |
| **`version`** | string | 系统版本 |
| **`uptime_seconds`** | int | 系统运行时间（秒） |
| **`components`** | object | 各组件健康状态 |

---

### GET /health/devices

获取设备健康状态。

#### 触发条件
- 设备状态检查
- 设备故障排查
- 实验前设备验证

#### 执行步骤
1. 遍历所有设备
2. 检查连接状态
3. 检查通信状态
4. 检查报警状态
5. 返回设备健康报告

#### 输出标准
- 设备状态完整
- 故障信息准确

#### 异常处理
- 设备通信失败时标记为 **`unhealthy`**

#### 请求

```http
GET /api/health/devices
```

#### 响应

```json
{
  "success": true,
  "message": "设备健康检查完成",
  "data": {
    "overall_status": "healthy",
    "devices": [
      {
        "device_id": "stepper_01",
        "device_type": "motor",
        "status": "healthy",
        "connected": true,
        "last_communication": "2026-03-28T10:29:55.000Z",
        "alarm_active": false,
        "details": {
          "position_mm": 50.0,
          "is_moving": false
        }
      },
      {
        "device_id": "electromagnet_01",
        "device_type": "electromagnet",
        "status": "healthy",
        "connected": true,
        "last_communication": "2026-03-28T10:29:55.000Z",
        "alarm_active": false,
        "details": {
          "current_a": 2.5,
          "is_scanning": false
        }
      }
    ]
  }
}
```

---

### GET /health/database

获取数据库健康状态。

#### 触发条件
- 数据库状态检查
- 性能问题排查
- 数据库维护

#### 执行步骤
1. 检查数据库连接
2. 测试读写性能
3. 检查数据库大小
4. 检查 WAL 模式状态
5. 返回数据库健康报告

#### 输出标准
- 连接状态准确
- 性能数据完整

#### 异常处理
- 数据库连接失败时返回 **`unhealthy`**

#### 请求

```http
GET /api/health/database
```

#### 响应

```json
{
  "success": true,
  "message": "数据库健康检查完成",
  "data": {
    "status": "healthy",
    "connected": true,
    "database_type": "SQLite",
    "database_path": "data/cauc_sep.db",
    "database_size_mb": 125.5,
    "wal_mode": true,
    "latency_ms": 2.5,
    "tables": {
      "experiments": 150,
      "data_points": 150000,
      "device_states": 500
    }
  }
}
```

---

## 性能监控 API

### GET /performance

获取系统性能概览。

#### 触发条件
- 性能监控
- 资源使用分析
- 容量规划

#### 执行步骤
1. 采集 CPU 使用率
2. 采集内存使用率
3. 采集磁盘使用率
4. 采集网络流量
5. 返回性能报告

#### 输出标准
- 性能数据准确
- 时间戳完整

#### 异常处理
- 采集失败时返回错误

#### 请求

```http
GET /api/performance
```

#### 响应

```json
{
  "success": true,
  "message": "性能数据获取成功",
  "data": {
    "timestamp": "2026-03-28T10:30:00.000Z",
    "cpu": {
      "usage_percent": 35.2,
      "cores": 8,
      "load_average": [1.5, 1.2, 1.0]
    },
    "memory": {
      "total_mb": 16384,
      "used_mb": 10240,
      "available_mb": 6144,
      "usage_percent": 62.5
    },
    "disk": {
      "total_gb": 512,
      "used_gb": 236.2,
      "available_gb": 275.8,
      "usage_percent": 46.1
    },
    "network": {
      "bytes_sent_mb": 1024,
      "bytes_recv_mb": 2048,
      "connections": 15
    }
  }
}
```

---

### GET /performance/api

获取 API 性能统计。

#### 触发条件
- API 性能分析
- 接口优化
- 性能问题排查

#### 执行步骤
1. 查询 API 调用统计
2. 计算响应时间分布
3. 计算错误率
4. 返回性能统计

#### 输出标准
- 统计数据准确
- 接口分类清晰

#### 异常处理
- 无异常

#### 请求

```http
GET /api/performance/api?period=1h
```

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`period`** | string | 否 | 统计周期：**`1h`**、**`6h`**、**`24h`**、**`7d`**，默认 `1h` |

#### 响应

```json
{
  "success": true,
  "message": "API性能统计获取成功",
  "data": {
    "period": "1h",
    "total_requests": 15234,
    "total_errors": 12,
    "error_rate_percent": 0.08,
    "avg_response_time_ms": 45.2,
    "p50_response_time_ms": 25.0,
    "p95_response_time_ms": 150.0,
    "p99_response_time_ms": 350.0,
    "endpoints": [
      {
        "path": "/api/v1/motor/status",
        "method": "GET",
        "request_count": 5000,
        "avg_response_time_ms": 15.2,
        "error_count": 0,
        "error_rate_percent": 0.0
      },
      {
        "path": "/api/v1/electromagnet/scan",
        "method": "POST",
        "request_count": 150,
        "avg_response_time_ms": 125.5,
        "error_count": 5,
        "error_rate_percent": 3.33
      }
    ]
  }
}
```

#### 响应字段说明

| 字段 | 类型 | 描述 |
|------|------|------|
| **`total_requests`** | int | 总请求数 |
| **`total_errors`** | int | 总错误数 |
| **`error_rate_percent`** | float | 错误率（%） |
| **`avg_response_time_ms`** | float | 平均响应时间（ms） |
| **`p50_response_time_ms`** | float | P50 响应时间（ms） |
| **`p95_response_time_ms`** | float | P95 响应时间（ms） |
| **`p99_response_time_ms`** | float | P99 响应时间（ms） |

---

### GET /performance/history

获取性能历史数据。

#### 触发条件
- 性能趋势分析
- 容量规划
- 性能报告

#### 执行步骤
1. 查询历史性能数据
2. 按时间聚合
3. 返回历史数据

#### 输出标准
- 时间序列完整
- 数据点间隔一致

#### 异常处理
- 无数据时返回空数组

#### 请求

```http
GET /api/performance/history?start_time=2026-03-28T00:00:00Z&end_time=2026-03-28T10:30:00Z&interval=5m
```

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`start_time`** | string | 否 | 开始时间（ISO 格式），默认 24 小时前 |
| **`end_time`** | string | 否 | 结束时间（ISO 格式），默认当前时间 |
| **`interval`** | string | 否 | 数据间隔：**`1m`**、**`5m`**、**`15m`**、**`1h`**，默认 `5m` |

#### 响应

```json
{
  "success": true,
  "message": "性能历史数据获取成功",
  "data": {
    "start_time": "2026-03-28T00:00:00.000Z",
    "end_time": "2026-03-28T10:30:00.000Z",
    "interval": "5m",
    "data_points": [
      {
        "timestamp": "2026-03-28T00:00:00.000Z",
        "cpu_usage_percent": 25.5,
        "memory_usage_percent": 60.2,
        "disk_usage_percent": 45.0,
        "network_bytes_sent_mb": 10.5,
        "network_bytes_recv_mb": 20.3
      }
    ]
  }
}
```

---

## 日志查询 API

### GET /logs

查询系统日志。

#### 触发条件
- 日志查看
- 问题排查
- 审计追溯

#### 执行步骤
1. 解析查询条件
2. 检索日志数据
3. 应用过滤条件
4. 返回日志列表

#### 输出标准
- 日志格式统一
- 时间排序正确

#### 异常处理
- 无数据时返回空数组

#### 请求

```http
GET /api/logs?level=ERROR&start_time=2026-03-28T00:00:00Z&limit=100
```

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`level`** | string | 否 | 日志级别：**`DEBUG`**、**`INFO`**、**`WARNING`**、**`ERROR`**、**`CRITICAL`** |
| **`source`** | string | 否 | 日志来源 |
| **`start_time`** | string | 否 | 开始时间（ISO 格式） |
| **`end_time`** | string | 否 | 结束时间（ISO 格式） |
| **`search`** | string | 否 | 搜索关键词 |
| **`limit`** | int | 否 | 返回数量限制，默认 100，最大 1000 |
| **`offset`** | int | 否 | 偏移量，默认 0 |

#### 响应

```json
{
  "success": true,
  "message": "日志查询成功",
  "data": {
    "total": 500,
    "logs": [
      {
        "id": 1,
        "timestamp": "2026-03-28T10:30:00.000Z",
        "level": "ERROR",
        "source": "motor_service",
        "message": "电机通信超时，设备ID: stepper_01",
        "details": {
          "device_id": "stepper_01",
          "timeout_ms": 5000
        }
      },
      {
        "id": 2,
        "timestamp": "2026-03-28T10:25:00.000Z",
        "level": "WARNING",
        "source": "electromagnet_service",
        "message": "电流接近过流保护阈值",
        "details": {
          "current_a": 9.5,
          "limit_a": 10.0
        }
      }
    ]
  }
}
```

#### 日志级别说明

| 级别 | 描述 |
|------|------|
| **`DEBUG`** | 调试信息 |
| **`INFO`** | 一般信息 |
| **`WARNING`** | 警告信息 |
| **`ERROR`** | 错误信息 |
| **`CRITICAL`** | 严重错误 |

---

### GET /logs/audit

查询审计日志。

#### 触发条件
- 操作审计
- 安全追溯
- 合规检查

#### 执行步骤
1. 解析查询条件
2. 检索审计日志
3. 返回审计记录

#### 输出标准
- 审计信息完整
- 操作详情准确

#### 异常处理
- 无数据时返回空数组

#### 请求

```http
GET /api/logs/audit?user=admin&action=device_control&start_time=2026-03-28T00:00:00Z&limit=100
```

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`user`** | string | 否 | 操作用户 |
| **`action`** | string | 否 | 操作类型：**`device_control`**、**`experiment`**、**`config_change`**、**`login`** |
| **`device_id`** | string | 否 | 设备 ID |
| **`start_time`** | string | 否 | 开始时间（ISO 格式） |
| **`end_time`** | string | 否 | 结束时间（ISO 格式） |
| **`limit`** | int | 否 | 返回数量限制，默认 100 |

#### 响应

```json
{
  "success": true,
  "message": "审计日志查询成功",
  "data": {
    "total": 200,
    "logs": [
      {
        "id": 1,
        "timestamp": "2026-03-28T10:30:00.000Z",
        "user": "admin",
        "action": "device_control",
        "device_id": "stepper_01",
        "operation": "motor_move",
        "parameters": {
          "position_mm": 50.0,
          "velocity_mm_s": 100.0
        },
        "result": "success",
        "ip_address": "192.168.1.100"
      }
    ]
  }
}
```

---

### GET /logs/export

导出日志文件。

#### 触发条件
- 日志归档
- 日志分析
- 合规存档

#### 执行步骤
1. 查询日志数据
2. 生成日志文件
3. 返回文件下载

#### 输出标准
- 文件格式正确
- 内容完整

#### 异常处理
- 导出失败时返回错误

#### 请求

```http
GET /api/logs/export?format=json&start_time=2026-03-01T00:00:00Z&end_time=2026-03-28T00:00:00Z
```

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`format`** | string | 否 | 导出格式：**`json`**、**`csv`**，默认 `json` |
| **`start_time`** | string | 否 | 开始时间（ISO 格式） |
| **`end_time`** | string | 否 | 结束时间（ISO 格式） |
| **`level`** | string | 否 | 日志级别过滤 |

#### 响应

返回文件下载响应：

```
Content-Type: application/json
Content-Disposition: attachment; filename="logs_20260301_20260328.json"
```

---

## 告警管理 API

### GET /alerts

获取告警列表。

#### 触发条件
- 告警查看
- 告警处理
- 告警统计

#### 执行步骤
1. 解析查询条件
2. 检索告警数据
3. 返回告警列表

#### 输出标准
- 告警信息完整
- 状态准确

#### 异常处理
- 无数据时返回空数组

#### 请求

```http
GET /api/alerts?status=active&severity=critical&limit=50
```

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`status`** | string | 否 | 告警状态：**`active`**、**`acknowledged`**、**`resolved`** |
| **`severity`** | string | 否 | 告警级别：**`critical`**、**`warning`**、**`info`** |
| **`source`** | string | 否 | 告警来源 |
| **`start_time`** | string | 否 | 开始时间（ISO 格式） |
| **`end_time`** | string | 否 | 结束时间（ISO 格式） |
| **`limit`** | int | 否 | 返回数量限制，默认 50 |

#### 响应

```json
{
  "success": true,
  "message": "告警列表查询成功",
  "data": {
    "total": 10,
    "alerts": [
      {
        "id": 1,
        "timestamp": "2026-03-28T10:30:00.000Z",
        "severity": "critical",
        "status": "active",
        "source": "motor_service",
        "title": "电机通信中断",
        "message": "电机设备 stepper_01 通信中断超过 30 秒",
        "details": {
          "device_id": "stepper_01",
          "last_communication": "2026-03-28T10:29:30.000Z"
        },
        "acknowledged_by": null,
        "acknowledged_at": null,
        "resolved_at": null
      }
    ]
  }
}
```

---

### POST /alerts/{alert_id}/acknowledge

确认告警。

#### 触发条件
- 告警确认
- 告警处理流程

#### 执行步骤
1. 验证告警存在
2. 更新告警状态
3. 记录确认信息
4. 返回确认结果

#### 输出标准
- 告警状态更新为 **`acknowledged`**
- 确认信息记录完整

#### 异常处理
- 告警不存在时返回 **`EB001`** 错误
- 状态不允许时返回 **`E4006`** 错误

#### 请求

```http
POST /api/alerts/1/acknowledge
Content-Type: application/json

{
  "note": "已安排工程师现场检查"
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`note`** | string | 否 | 确认备注 |

#### 响应

```json
{
  "success": true,
  "message": "告警已确认",
  "data": {
    "id": 1,
    "status": "acknowledged",
    "acknowledged_by": "admin",
    "acknowledged_at": "2026-03-28T10:35:00.000Z"
  }
}
```

---

### POST /alerts/{alert_id}/resolve

解决告警。

#### 触发条件
- 告警解决
- 问题修复确认

#### 执行步骤
1. 验证告警存在
2. 更新告警状态
3. 记录解决信息
4. 返回解决结果

#### 输出标准
- 告警状态更新为 **`resolved`**
- 解决信息记录完整

#### 异常处理
- 告警不存在时返回 **`EB001`** 错误

#### 请求

```http
POST /api/alerts/1/resolve
Content-Type: application/json

{
  "resolution": "更换通信线缆后恢复正常"
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`resolution`** | string | 是 | 解决说明 |

#### 响应

```json
{
  "success": true,
  "message": "告警已解决",
  "data": {
    "id": 1,
    "status": "resolved",
    "resolved_by": "admin",
    "resolved_at": "2026-03-28T11:00:00.000Z"
  }
}
```

---

### GET /alerts/stats

获取告警统计。

#### 触发条件
- 告警统计
- 仪表盘展示
- 报告生成

#### 执行步骤
1. 统计各级别告警数量
2. 统计各状态告警数量
3. 计算告警趋势
4. 返回统计数据

#### 输出标准
- 统计数据准确
- 趋势数据完整

#### 异常处理
- 无异常

#### 请求

```http
GET /api/alerts/stats?period=24h
```

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`period`** | string | 否 | 统计周期：**`1h`**、**`6h`**、**`24h`**、**`7d`**，默认 `24h` |

#### 响应

```json
{
  "success": true,
  "message": "告警统计获取成功",
  "data": {
    "period": "24h",
    "total_alerts": 25,
    "by_severity": {
      "critical": 3,
      "warning": 15,
      "info": 7
    },
    "by_status": {
      "active": 5,
      "acknowledged": 8,
      "resolved": 12
    },
    "by_source": {
      "motor_service": 10,
      "electromagnet_service": 8,
      "temperature_service": 5,
      "system": 2
    },
    "trend": [
      {
        "timestamp": "2026-03-28T00:00:00.000Z",
        "count": 2
      },
      {
        "timestamp": "2026-03-28T06:00:00.000Z",
        "count": 5
      },
      {
        "timestamp": "2026-03-28T12:00:00.000Z",
        "count": 8
      }
    ]
  }
}
```

---

## Prometheus 指标 API

### GET /metrics

获取 **Prometheus** 格式指标。

#### 触发条件
- Prometheus 抓取
- 监控系统集成
- 指标导出

#### 执行步骤
1. 采集系统指标
2. 采集应用指标
3. 采集设备指标
4. 格式化为 Prometheus 格式
5. 返回指标数据

#### 输出标准
- 格式符合 Prometheus 规范
- 指标命名规范

#### 异常处理
- 采集失败时跳过该指标

#### 请求

```http
GET /api/metrics
```

#### 响应

返回 **Prometheus** 格式文本：

```
# HELP cauc_sep_system_cpu_usage_percent CPU usage percentage
# TYPE cauc_sep_system_cpu_usage_percent gauge
cauc_sep_system_cpu_usage_percent 35.2

# HELP cauc_sep_system_memory_usage_percent Memory usage percentage
# TYPE cauc_sep_system_memory_usage_percent gauge
cauc_sep_system_memory_usage_percent 62.5

# HELP cauc_sep_system_disk_usage_percent Disk usage percentage
# TYPE cauc_sep_system_disk_usage_percent gauge
cauc_sep_system_disk_usage_percent 46.1

# HELP cauc_sep_device_connected_total Total number of connected devices
# TYPE cauc_sep_device_connected_total gauge
cauc_sep_device_connected_total 5

# HELP cauc_sep_device_status Device connection status (1=connected, 0=disconnected)
# TYPE cauc_sep_device_status gauge
cauc_sep_device_status{device_id="stepper_01",device_type="motor"} 1
cauc_sep_device_status{device_id="electromagnet_01",device_type="electromagnet"} 1

# HELP cauc_sep_api_requests_total Total number of API requests
# TYPE cauc_sep_api_requests_total counter
cauc_sep_api_requests_total{method="GET",path="/api/v1/motor/status"} 5000
cauc_sep_api_requests_total{method="POST",path="/api/v1/electromagnet/scan"} 150

# HELP cauc_sep_api_request_duration_seconds API request duration in seconds
# TYPE cauc_sep_api_request_duration_seconds histogram
cauc_sep_api_request_duration_seconds_bucket{method="GET",path="/api/v1/motor/status",le="0.01"} 3000
cauc_sep_api_request_duration_seconds_bucket{method="GET",path="/api/v1/motor/status",le="0.05"} 4500
cauc_sep_api_request_duration_seconds_bucket{method="GET",path="/api/v1/motor/status",le="0.1"} 4800
cauc_sep_api_request_duration_seconds_bucket{method="GET",path="/api/v1/motor/status",le="+Inf"} 5000
cauc_sep_api_request_duration_seconds_sum{method="GET",path="/api/v1/motor/status"} 75.5
cauc_sep_api_request_duration_seconds_count{method="GET",path="/api/v1/motor/status"} 5000

# HELP cauc_sep_alerts_active_total Total number of active alerts
# TYPE cauc_sep_alerts_active_total gauge
cauc_sep_alerts_active_total{severity="critical"} 1
cauc_sep_alerts_active_total{severity="warning"} 4

# HELP cauc_sep_experiments_running_total Total number of running experiments
# TYPE cauc_sep_experiments_running_total gauge
cauc_sep_experiments_running_total 2

# HELP cauc_sep_database_size_bytes Database size in bytes
# TYPE cauc_sep_database_size_bytes gauge
cauc_sep_database_size_bytes 131602432
```

#### 指标命名规范

| 前缀 | 描述 |
|------|------|
| **`cauc_sep_system_*`** | 系统级指标 |
| **`cauc_sep_device_*`** | 设备相关指标 |
| **`cauc_sep_api_*`** | API 相关指标 |
| **`cauc_sep_alert_*`** | 告警相关指标 |
| **`cauc_sep_experiment_*`** | 实验相关指标 |
| **`cauc_sep_database_*`** | 数据库相关指标 |

---

## 错误码参考

### 健康检查错误 (E8xxx)

| 错误码 | 名称 | 描述 |
|--------|------|------|
| **E8001** | HEALTH_CHECK_FAILED | 健康检查失败 |
| **E8002** | COMPONENT_UNHEALTHY | 组件不健康 |
| **E8003** | DEVICE_HEALTH_CHECK_TIMEOUT | 设备健康检查超时 |

### 性能监控错误 (E9xxx)

| 错误码 | 名称 | 描述 |
|--------|------|------|
| **E9001** | PERFORMANCE_DATA_UNAVAILABLE | 性能数据不可用 |
| **E9002** | METRIC_COLLECTION_FAILED | 指标采集失败 |
| **E9003** | PERFORMANCE_HISTORY_NOT_FOUND | 性能历史数据不存在 |

### 日志错误 (EAxxx)

| 错误码 | 名称 | 描述 |
|--------|------|------|
| **EA001** | LOG_QUERY_FAILED | 日志查询失败 |
| **EA002** | LOG_EXPORT_FAILED | 日志导出失败 |
| **EA003** | LOG_NOT_FOUND | 日志不存在 |

### 告警错误 (EBxxx)

| 错误码 | 名称 | 描述 |
|--------|------|------|
| **EB001** | ALERT_NOT_FOUND | 告警不存在 |
| **EB002** | ALERT_ALREADY_ACKNOWLEDGED | 告警已确认 |
| **EB003** | ALERT_ALREADY_RESOLVED | 告警已解决 |
| **EB004** | ALERT_CREATE_FAILED | 告警创建失败 |

---

## 调用示例

### Python 示例

```python
import httpx
import asyncio

BASE_URL = "http://localhost:8000/api"

async def health_check_example():
    """健康检查示例"""
    async with httpx.AsyncClient(timeout=30.0) as client:
        # 1. 系统健康检查
        response = await client.get(f"{BASE_URL}/health")
        health = response.json()
        print(f"系统状态: {health['status']}")
        
        # 2. 设备健康检查
        response = await client.get(f"{BASE_URL}/health/devices")
        devices = response.json()
        for device in devices["data"]["devices"]:
            print(f"设备 {device['device_id']}: {device['status']}")

async def performance_monitoring_example():
    """性能监控示例"""
    async with httpx.AsyncClient(timeout=30.0) as client:
        # 1. 获取性能概览
        response = await client.get(f"{BASE_URL}/performance")
        perf = response.json()
        print(f"CPU使用率: {perf['data']['cpu']['usage_percent']}%")
        print(f"内存使用率: {perf['data']['memory']['usage_percent']}%")
        
        # 2. 获取API性能统计
        response = await client.get(f"{BASE_URL}/performance/api?period=1h")
        api_perf = response.json()
        print(f"总请求数: {api_perf['data']['total_requests']}")
        print(f"错误率: {api_perf['data']['error_rate_percent']}%")

async def alert_management_example():
    """告警管理示例"""
    async with httpx.AsyncClient(timeout=30.0) as client:
        # 1. 获取活跃告警
        response = await client.get(f"{BASE_URL}/alerts?status=active")
        alerts = response.json()
        print(f"活跃告警数: {alerts['data']['total']}")
        
        # 2. 确认告警
        if alerts['data']['total'] > 0:
            alert_id = alerts['data']['alerts'][0]['id']
            response = await client.post(
                f"{BASE_URL}/alerts/{alert_id}/acknowledge",
                json={"note": "正在处理"}
            )
            print(f"告警确认结果: {response.json()}")
        
        # 3. 获取告警统计
        response = await client.get(f"{BASE_URL}/alerts/stats?period=24h")
        stats = response.json()
        print(f"24小时告警统计: {stats['data']['by_severity']}")

async def prometheus_metrics_example():
    """Prometheus 指标示例"""
    async with httpx.AsyncClient(timeout=30.0) as client:
        response = await client.get(f"{BASE_URL}/metrics")
        metrics = response.text
        print("Prometheus 指标（前500字符）:")
        print(metrics[:500])

if __name__ == "__main__":
    asyncio.run(health_check_example())
```

### cURL 示例

```bash
# 系统健康检查
curl -X GET http://localhost:8000/api/health

# 设备健康检查
curl -X GET http://localhost:8000/api/health/devices

# 数据库健康检查
curl -X GET http://localhost:8000/api/health/database

# 性能概览
curl -X GET http://localhost:8000/api/performance

# API性能统计
curl -X GET "http://localhost:8000/api/performance/api?period=1h"

# 性能历史数据
curl -X GET "http://localhost:8000/api/performance/history?interval=5m"

# 查询日志
curl -X GET "http://localhost:8000/api/logs?level=ERROR&limit=100"

# 查询审计日志
curl -X GET "http://localhost:8000/api/logs/audit?action=device_control"

# 导出日志
curl -X GET "http://localhost:8000/api/logs/export?format=json" \
  -o logs_export.json

# 获取告警列表
curl -X GET "http://localhost:8000/api/alerts?status=active"

# 确认告警
curl -X POST http://localhost:8000/api/alerts/1/acknowledge \
  -H "Content-Type: application/json" \
  -d '{"note": "正在处理"}'

# 解决告警
curl -X POST http://localhost:8000/api/alerts/1/resolve \
  -H "Content-Type: application/json" \
  -d '{"resolution": "问题已修复"}'

# 告警统计
curl -X GET "http://localhost:8000/api/alerts/stats?period=24h"

# Prometheus 指标
curl -X GET http://localhost:8000/api/metrics
```

---

## 监控最佳实践

### 健康检查集成

1. **负载均衡器探测**: 配置负载均衡器定期调用 `/api/health` 进行健康探测
2. **容器编排**: Kubernetes 配置 `livenessProbe` 和 `readinessProbe`
3. **告警触发**: 健康状态变为 **`unhealthy`** 时自动触发告警

### Prometheus 集成

**Prometheus 配置示例**:

```yaml
scrape_configs:
  - job_name: 'cauc-sep'
    scrape_interval: 15s
    static_configs:
      - targets: ['localhost:8000']
    metrics_path: '/api/metrics'
```

### 告警规则示例

**Prometheus 告警规则**:

```yaml
groups:
  - name: cauc_sep_alerts
    rules:
      - alert: HighCPUUsage
        expr: cauc_sep_system_cpu_usage_percent > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "CPU 使用率过高"
          description: "CPU 使用率超过 80%，当前值: {{ $value }}%"
      
      - alert: DeviceDisconnected
        expr: cauc_sep_device_status == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "设备断开连接"
          description: "设备 {{ $labels.device_id }} 已断开连接"
      
      - alert: HighErrorRate
        expr: rate(cauc_sep_api_requests_total{status="error"}[5m]) > 0.1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "API 错误率过高"
          description: "API 错误率超过 10%"
```

---

## 关联上下文

→ 关联：[API概览 - 系统监控API](./00-api-overview.md#系统监控-api)
→ 关联：[设备控制API - 设备状态](./01-device-control-api.md#get-status)
→ 关联：[数据分析API - 历史数据查询](./02-data-analysis-api.md#历史数据查询-api)
→ 关联：[实验管理API - 实验状态](./03-experiment-management-api.md#get-experiment_idstatus)

---

## 📋 版本历史

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本发布，完成系统监控API文档 | CAUC-SEP Team |

---

**文档版本**: v1.0.0  
**API 版本**: v1  
**维护团队**: CAUC-SEP Team
