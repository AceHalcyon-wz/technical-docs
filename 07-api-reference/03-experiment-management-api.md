# 实验管理 API

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#实验管理 #实验创建 #流程控制 #数据查询 #数据导出 #模板管理 #实验配置 #HDF5存储
- 关联模块：设备控制API、数据分析API、系统监控API
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

**版本**: v1.0.0  
**最后更新**: 2026-03-28  
**作者**: CAUC-SEP Team

---

## 目录

- [概述](#概述)
- [通用规范](#通用规范)
- [实验创建与启动 API](#实验创建与启动-api)
- [实验流程控制 API](#实验流程控制-api)
- [实验数据查询 API](#实验数据查询-api)
- [实验数据导出 API](#实验数据导出-api)
- [实验模板管理 API](#实验模板管理-api)
- [实验配置管理 API](#实验配置管理-api)
- [错误码参考](#错误码参考)
- [调用示例](#调用示例)

---

## 概述

实验管理 API 提供实验全生命周期管理能力，包括实验创建、流程控制、数据查询、数据导出、模板管理等功能。支持多种实验类型的自动化执行，数据以 **HDF5** 格式存储，支持大规模实验数据的高效管理。

### 技术规格

| 项目 | 规格 |
|------|------|
| 基础路径 | `/api/v1/experiment` |
| 请求格式 | `application/json` |
| 响应格式 | `application/json` |
| 数据存储 | **HDF5** |
| 最大实验数 | 无限制 |
| 字符编码 | UTF-8 |

### 支持的实验类型

| 实验类型 | 描述 |
|----------|------|
| **`hysteresis`** | 磁滞回线测量实验 |
| **`field_scan`** | 磁场扫描实验 |
| **`temperature_scan`** | 温度扫描实验 |
| **`custom`** | 自定义实验 |

### 实验状态流转

```mermaid
stateDiagram-v2
    [*] --> created: 创建实验
    created --> configured: 配置参数
    configured --> running: 启动实验
    running --> paused: 暂停实验
    paused --> running: 恢复实验
    running --> completed: 正常完成
    running --> failed: 执行失败
    running --> cancelled: 取消实验
    completed --> [*]
    failed --> [*]
    cancelled --> [*]
```

---

## 通用规范

### 实验状态枚举

| 状态值 | 描述 |
|--------|------|
| **`created`** | 已创建，未配置 |
| **`configured`** | 已配置，未启动 |
| **`running`** | 运行中 |
| **`paused`** | 已暂停 |
| **`completed`** | 已完成 |
| **`failed`** | 失败 |
| **`cancelled`** | 已取消 |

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

## 实验创建与启动 API

### POST /

创建新实验。

#### 触发条件
- 新实验创建
- 实验流程初始化

#### 执行步骤
1. 验证实验参数
2. 生成实验 ID
3. 创建实验记录
4. 初始化 HDF5 数据文件
5. 返回实验信息

#### 输出标准
- 实验记录已创建
- HDF5 文件已初始化
- 返回完整实验信息

#### 异常处理
- 参数非法时返回 **`E2001`** 错误
- 创建失败时返回 **`E7002`** 错误

#### 请求

```http
POST /api/v1/experiment/
Content-Type: application/json

{
  "name": "磁滞回线测量实验_001",
  "description": "室温下铁磁薄膜磁滞回线测量",
  "experiment_type": "hysteresis"
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`name`** | string | 是 | 实验名称，最大 200 字符 |
| **`description`** | string | 否 | 实验描述，最大 2000 字符 |
| **`experiment_type`** | string | 是 | 实验类型 |

#### 响应

```json
{
  "success": true,
  "message": "实验创建成功",
  "data": {
    "id": 1,
    "name": "磁滞回线测量实验_001",
    "description": "室温下铁磁薄膜磁滞回线测量",
    "experiment_type": "hysteresis",
    "status": "created",
    "created_at": "2026-03-15T10:30:00.000Z",
    "updated_at": "2026-03-15T10:30:00.000Z"
  }
}
```

---

### POST /{experiment_id}/start

启动实验。

#### 触发条件
- 实验配置完成
- 开始实验执行

#### 执行步骤
1. 验证实验状态（必须为 **`configured`**）
2. 验证实验配置完整性
3. 启动实验执行任务
4. 更新实验状态为 **`running`**
5. 返回启动结果

#### 输出标准
- 实验状态更新为 **`running`**
- 执行任务已启动

#### 异常处理
- 实验不存在时返回 **`E6001`** 错误
- 状态不允许时返回 **`E4006`** 错误
- 配置不完整时返回 **`E6003`** 错误

#### 请求

```http
POST /api/v1/experiment/1/start
```

#### 路径参数

| 参数 | 类型 | 描述 |
|------|------|------|
| **`experiment_id`** | int | 实验 ID |

#### 响应

```json
{
  "success": true,
  "message": "实验已启动",
  "data": {
    "id": 1,
    "status": "running",
    "started_at": "2026-03-15T10:35:00.000Z"
  }
}
```

---

### POST /{experiment_id}/configure

配置实验参数。

#### 触发条件
- 实验创建后配置
- 参数调整

#### 执行步骤
1. 验证实验状态（必须为 **`created`** 或 **`configured`**）
2. 验证配置参数
3. 更新实验配置
4. 更新实验状态为 **`configured`**
5. 返回配置结果

#### 输出标准
- 配置参数已存储
- 实验状态更新

#### 异常处理
- 实验不存在时返回 **`E6001`** 错误
- 参数非法时返回 **`E2001`** 错误

#### 请求

```http
POST /api/v1/experiment/1/configure
Content-Type: application/json

{
  "devices": {
    "motor": {
      "start_position_mm": 0.0,
      "end_position_mm": 100.0,
      "step_mm": 1.0
    },
    "electromagnet": {
      "start_current_a": -5.0,
      "end_current_a": 5.0,
      "scan_rate_a_s": 0.1
    }
  },
  "data_collection": {
    "sample_rate_hz": 100,
    "channels": [0, 1, 2, 3]
  },
  "metadata": {
    "sample_id": "FeCo_001",
    "temperature_k": 298.15,
    "operator": "张三"
  }
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`devices`** | object | 是 | 设备配置 |
| **`data_collection`** | object | 是 | 数据采集配置 |
| **`metadata`** | object | 否 | 实验元数据 |

#### 响应

```json
{
  "success": true,
  "message": "实验配置已更新",
  "data": {
    "id": 1,
    "status": "configured",
    "updated_at": "2026-03-15T10:32:00.000Z"
  }
}
```

---

## 实验流程控制 API

### POST /{experiment_id}/pause

暂停实验。

#### 触发条件
- 需要暂停实验
- 临时中断

#### 执行步骤
1. 验证实验状态（必须为 **`running`**）
2. 发送暂停信号
3. 等待设备停止
4. 更新实验状态为 **`paused`**
5. 返回暂停结果

#### 输出标准
- 实验状态更新为 **`paused`**
- 设备已停止

#### 异常处理
- 状态不允许时返回 **`E4006`** 错误

#### 请求

```http
POST /api/v1/experiment/1/pause
```

#### 响应

```json
{
  "success": true,
  "message": "实验已暂停",
  "data": {
    "id": 1,
    "status": "paused",
    "paused_at": "2026-03-15T11:00:00.000Z"
  }
}
```

---

### POST /{experiment_id}/resume

恢复暂停的实验。

#### 触发条件
- 恢复暂停的实验
- 继续执行

#### 执行步骤
1. 验证实验状态（必须为 **`paused`**）
2. 恢复设备状态
3. 继续实验执行
4. 更新实验状态为 **`running`**
5. 返回恢复结果

#### 输出标准
- 实验状态更新为 **`running`**
- 从暂停点继续执行

#### 异常处理
- 状态不允许时返回 **`E4006`** 错误

#### 请求

```http
POST /api/v1/experiment/1/resume
```

#### 响应

```json
{
  "success": true,
  "message": "实验已恢复",
  "data": {
    "id": 1,
    "status": "running",
    "resumed_at": "2026-03-15T11:05:00.000Z"
  }
}
```

---

### POST /{experiment_id}/stop

停止实验。

#### 触发条件
- 提前终止实验
- 实验取消

#### 执行步骤
1. 验证实验状态
2. 发送停止信号
3. 停止所有设备
4. 保存已采集数据
5. 更新实验状态为 **`cancelled`**
6. 返回停止结果

#### 输出标准
- 实验状态更新为 **`cancelled`**
- 已采集数据已保存

#### 异常处理
- 状态不允许时返回 **`E4006`** 错误

#### 请求

```http
POST /api/v1/experiment/1/stop
```

#### 响应

```json
{
  "success": true,
  "message": "实验已停止",
  "data": {
    "id": 1,
    "status": "cancelled",
    "stopped_at": "2026-03-15T11:10:00.000Z",
    "data_points_collected": 5000
  }
}
```

---

### GET /{experiment_id}/status

获取实验状态。

#### 触发条件
- 状态查询
- 进度监控

#### 执行步骤
1. 查询实验记录
2. 获取执行进度
3. 返回状态信息

#### 输出标准
- 状态信息完整
- 进度数据准确

#### 异常处理
- 实验不存在时返回 **`E6001`** 错误

#### 请求

```http
GET /api/v1/experiment/1/status
```

#### 响应

```json
{
  "success": true,
  "message": "状态查询成功",
  "data": {
    "id": 1,
    "name": "磁滞回线测量实验_001",
    "status": "running",
    "progress": {
      "current_step": 50,
      "total_steps": 100,
      "percentage": 50.0,
      "estimated_remaining_time_s": 300
    },
    "started_at": "2026-03-15T10:35:00.000Z",
    "data_points_collected": 5000,
    "current_device_states": {
      "motor": {
        "position_mm": 50.0,
        "is_moving": false
      },
      "electromagnet": {
        "current_a": 2.5,
        "is_scanning": true
      }
    }
  }
}
```

---

## 实验数据查询 API

### GET /{experiment_id}/data

查询实验数据。

#### 触发条件
- 数据查看
- 数据分析
- 结果验证

#### 执行步骤
1. 验证实验存在
2. 从 **HDF5** 文件读取数据
3. 应用筛选条件
4. 返回数据列表

#### 输出标准
- 数据格式正确
- 时间戳准确

#### 异常处理
- 实验不存在时返回 **`E6001`** 错误
- 数据不存在时返回空数据

#### 请求

```http
GET /api/v1/experiment/1/data?data_types=field,current&start_time=2026-03-15T10:00:00Z&limit=1000
```

#### 路径参数

| 参数 | 类型 | 描述 |
|------|------|------|
| **`experiment_id`** | int | 实验 ID |

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`data_types`** | string | 否 | 数据类型列表：**`field`**、**`current`**、**`temperature`**、**`position`**、**`moment`** |
| **`start_time`** | string | 否 | 开始时间（ISO 格式） |
| **`end_time`** | string | 否 | 结束时间（ISO 格式） |
| **`limit`** | int | 否 | 返回数据点数量限制，默认 1000，最大 10000 |
| **`offset`** | int | 否 | 数据偏移量，默认 0 |

#### 响应

```json
{
  "success": true,
  "message": "数据查询成功",
  "data": {
    "experiment_id": 1,
    "total_points": 10000,
    "returned_points": 1000,
    "data": [
      {
        "timestamp": "2026-03-15T10:35:01.000Z",
        "field_t": 0.5,
        "current_a": 2.5,
        "position_mm": 50.0,
        "temperature_k": 298.15,
        "moment_emu": 0.85
      }
    ]
  }
}
```

---

### GET /{experiment_id}/data/summary

获取实验数据摘要统计。

#### 触发条件
- 快速数据概览
- 统计分析

#### 执行步骤
1. 验证实验存在
2. 计算统计指标
3. 返回摘要数据

#### 输出标准
- 统计指标准确
- 数据范围正确

#### 异常处理
- 实验不存在时返回 **`E6001`** 错误

#### 请求

```http
GET /api/v1/experiment/1/data/summary
```

#### 响应

```json
{
  "success": true,
  "message": "摘要数据查询成功",
  "data": {
    "experiment_id": 1,
    "total_points": 10000,
    "time_range": {
      "start": "2026-03-15T10:35:00.000Z",
      "end": "2026-03-15T11:05:00.000Z",
      "duration_s": 1800
    },
    "statistics": {
      "field_t": {
        "min": -1.0,
        "max": 1.0,
        "avg": 0.0,
        "std": 0.5
      },
      "current_a": {
        "min": -5.0,
        "max": 5.0,
        "avg": 0.0,
        "std": 2.5
      },
      "temperature_k": {
        "min": 298.0,
        "max": 298.5,
        "avg": 298.15,
        "std": 0.1
      }
    }
  }
}
```

---

## 实验数据导出 API

### GET /{experiment_id}/export

导出实验数据。

#### 触发条件
- 数据导出
- 数据存档
- 数据分享

#### 执行步骤
1. 验证实验存在
2. 读取实验数据
3. 转换为目标格式
4. 返回文件下载

#### 输出标准
- 文件格式正确
- 数据完整

#### 异常处理
- 实验不存在时返回 **`E6001`** 错误
- 导出失败时返回 **`E7002`** 错误

#### 请求

```http
GET /api/v1/experiment/1/export?format=csv&include_metadata=true
```

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`format`** | string | 否 | 导出格式：**`csv`**、**`json`**、**`hdf5`**，默认 `csv` |
| **`include_metadata`** | bool | 否 | 是否包含元数据，默认 true |

#### 支持的导出格式

| 格式 | MIME 类型 | 说明 |
|------|-----------|------|
| **`csv`** | text/csv | CSV 格式，通用表格数据 |
| **`json`** | application/json | JSON 格式，包含完整结构 |
| **`hdf5`** | application/x-hdf5 | HDF5 格式，原始数据文件 |

#### 响应

返回文件下载响应：

```
Content-Type: text/csv
Content-Disposition: attachment; filename="experiment_1_data.csv"
```

---

### GET /{experiment_id}/export/report

导出实验报告。

#### 触发条件
- 实验报告生成
- 结果存档

#### 执行步骤
1. 验证实验完成状态
2. 生成分析报告
3. 转换为目标格式
4. 返回文件下载

#### 输出标准
- 报告内容完整
- 格式正确

#### 异常处理
- 实验未完成时返回 **`E4006`** 错误

#### 请求

```http
GET /api/v1/experiment/1/export/report?format=pdf
```

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`format`** | string | 否 | 报告格式：**`pdf`**、**`html`**、**`json`**，默认 `pdf` |

#### 响应

返回报告文件下载响应。

---

## 实验模板管理 API

### GET /templates

获取实验模板列表。

#### 触发条件
- 模板浏览
- 模板选择

#### 执行步骤
1. 查询模板列表
2. 返回模板信息

#### 输出标准
- 模板列表完整
- 包含模板基本信息

#### 异常处理
- 无异常

#### 请求

```http
GET /api/v1/experiment/templates
```

#### 响应

```json
{
  "success": true,
  "message": "模板列表查询成功",
  "data": {
    "templates": [
      {
        "id": 1,
        "name": "标准磁滞回线测量",
        "description": "适用于铁磁材料的标准磁滞回线测量模板",
        "experiment_type": "hysteresis",
        "created_at": "2026-03-01T00:00:00.000Z"
      },
      {
        "id": 2,
        "name": "温度依赖性测量",
        "description": "变温条件下的磁性测量模板",
        "experiment_type": "temperature_scan",
        "created_at": "2026-03-01T00:00:00.000Z"
      }
    ]
  }
}
```

---

### POST /templates

创建实验模板。

#### 触发条件
- 模板创建
- 配置复用

#### 执行步骤
1. 验证模板参数
2. 创建模板记录
3. 返回模板信息

#### 输出标准
- 模板已创建
- 配置已存储

#### 异常处理
- 参数非法时返回 **`E2001`** 错误

#### 请求

```http
POST /api/v1/experiment/templates
Content-Type: application/json

{
  "name": "自定义磁滞回线模板",
  "description": "适用于特定样品的磁滞回线测量",
  "experiment_type": "hysteresis",
  "config": {
    "devices": {
      "electromagnet": {
        "start_current_a": -3.0,
        "end_current_a": 3.0,
        "scan_rate_a_s": 0.05
      }
    }
  }
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`name`** | string | 是 | 模板名称 |
| **`description`** | string | 否 | 模板描述 |
| **`experiment_type`** | string | 是 | 实验类型 |
| **`config`** | object | 是 | 默认配置 |

#### 响应

```json
{
  "success": true,
  "message": "模板创建成功",
  "data": {
    "id": 3,
    "name": "自定义磁滞回线模板",
    "description": "适用于特定样品的磁滞回线测量",
    "experiment_type": "hysteresis",
    "created_at": "2026-03-15T10:30:00.000Z"
  }
}
```

---

### GET /templates/{template_id}

获取模板详情。

#### 触发条件
- 模板查看
- 配置参考

#### 执行步骤
1. 查询模板记录
2. 返回完整配置

#### 输出标准
- 模板信息完整
- 配置数据完整

#### 异常处理
- 模板不存在时返回 **`E6004`** 错误

#### 请求

```http
GET /api/v1/experiment/templates/1
```

#### 响应

```json
{
  "success": true,
  "message": "模板查询成功",
  "data": {
    "id": 1,
    "name": "标准磁滞回线测量",
    "description": "适用于铁磁材料的标准磁滞回线测量模板",
    "experiment_type": "hysteresis",
    "config": {
      "devices": {
        "electromagnet": {
          "start_current_a": -5.0,
          "end_current_a": 5.0,
          "scan_rate_a_s": 0.1
        }
      },
      "data_collection": {
        "sample_rate_hz": 100,
        "channels": [0, 1, 2, 3]
      }
    },
    "created_at": "2026-03-01T00:00:00.000Z",
    "updated_at": "2026-03-01T00:00:00.000Z"
  }
}
```

---

### DELETE /templates/{template_id}

删除模板。

#### 触发条件
- 模板删除
- 模板清理

#### 执行步骤
1. 验证模板存在
2. 删除模板记录
3. 返回删除结果

#### 输出标准
- 模板已删除

#### 异常处理
- 模板不存在时返回 **`E6004`** 错误

#### 请求

```http
DELETE /api/v1/experiment/templates/1
```

#### 响应

```json
{
  "success": true,
  "message": "模板已删除"
}
```

---

## 实验配置管理 API

### GET /{experiment_id}/config

获取实验配置。

#### 触发条件
- 配置查看
- 配置验证

#### 执行步骤
1. 验证实验存在
2. 读取配置数据
3. 返回配置信息

#### 输出标准
- 配置数据完整

#### 异常处理
- 实验不存在时返回 **`E6001`** 错误

#### 请求

```http
GET /api/v1/experiment/1/config
```

#### 响应

```json
{
  "success": true,
  "message": "配置查询成功",
  "data": {
    "experiment_id": 1,
    "devices": {
      "motor": {
        "start_position_mm": 0.0,
        "end_position_mm": 100.0,
        "step_mm": 1.0
      },
      "electromagnet": {
        "start_current_a": -5.0,
        "end_current_a": 5.0,
        "scan_rate_a_s": 0.1
      }
    },
    "data_collection": {
      "sample_rate_hz": 100,
      "channels": [0, 1, 2, 3]
    },
    "metadata": {
      "sample_id": "FeCo_001",
      "temperature_k": 298.15,
      "operator": "张三"
    }
  }
}
```

---

### PUT /{experiment_id}/config

更新实验配置。

#### 触发条件
- 配置修改
- 参数调整

#### 执行步骤
1. 验证实验状态（必须为 **`created`** 或 **`configured`**）
2. 验证配置参数
3. 更新配置数据
4. 返回更新结果

#### 输出标准
- 配置已更新

#### 异常处理
- 状态不允许时返回 **`E4006`** 错误
- 参数非法时返回 **`E2001`** 错误

#### 请求

```http
PUT /api/v1/experiment/1/config
Content-Type: application/json

{
  "devices": {
    "electromagnet": {
      "start_current_a": -3.0,
      "end_current_a": 3.0,
      "scan_rate_a_s": 0.05
    }
  }
}
```

#### 响应

```json
{
  "success": true,
  "message": "配置已更新",
  "data": {
    "experiment_id": 1,
    "updated_at": "2026-03-15T10:33:00.000Z"
  }
}
```

---

## 错误码参考

### 实验错误 (E6xxx)

| 错误码 | 名称 | 描述 |
|--------|------|------|
| **E6001** | EXPERIMENT_NOT_FOUND | 实验不存在 |
| **E6002** | EXPERIMENT_ALREADY_RUNNING | 实验已在运行 |
| **E6003** | EXPERIMENT_CONFIG_INCOMPLETE | 实验配置不完整 |
| **E6004** | TEMPLATE_NOT_FOUND | 模板不存在 |
| **E6005** | EXPERIMENT_DATA_NOT_FOUND | 实验数据不存在 |
| **E6006** | EXPERIMENT_TYPE_INVALID | 实验类型无效 |

### 存储错误 (E7xxx)

| 错误码 | 名称 | 描述 |
|--------|------|------|
| **E7001** | HDF5_FILE_ERROR | HDF5 文件错误 |
| **E7002** | DATA_EXPORT_ERROR | 数据导出错误 |
| **E7003** | DATA_IMPORT_ERROR | 数据导入错误 |
| **E7004** | STORAGE_QUOTA_EXCEEDED | 存储配额超限 |

---

## 调用示例

### Python 示例

```python
import httpx
import asyncio

BASE_URL = "http://localhost:8000/api/v1/experiment"

async def experiment_workflow_example():
    """完整实验流程示例"""
    async with httpx.AsyncClient(timeout=60.0) as client:
        # 1. 创建实验
        response = await client.post(
            f"{BASE_URL}/",
            json={
                "name": "磁滞回线测量实验_示例",
                "description": "Python API 调用示例",
                "experiment_type": "hysteresis"
            }
        )
        experiment = response.json()
        experiment_id = experiment["data"]["id"]
        print(f"实验已创建，ID: {experiment_id}")
        
        # 2. 配置实验
        response = await client.post(
            f"{BASE_URL}/{experiment_id}/configure",
            json={
                "devices": {
                    "electromagnet": {
                        "start_current_a": -5.0,
                        "end_current_a": 5.0,
                        "scan_rate_a_s": 0.1
                    }
                },
                "data_collection": {
                    "sample_rate_hz": 100,
                    "channels": [0, 1, 2, 3]
                }
            }
        )
        print(f"实验配置完成: {response.json()}")
        
        # 3. 启动实验
        response = await client.post(f"{BASE_URL}/{experiment_id}/start")
        print(f"实验已启动: {response.json()}")
        
        # 4. 监控实验状态
        for _ in range(10):
            response = await client.get(f"{BASE_URL}/{experiment_id}/status")
            status = response.json()
            progress = status["data"]["progress"]["percentage"]
            print(f"实验进度: {progress}%")
            if status["data"]["status"] == "completed":
                break
            await asyncio.sleep(5)
        
        # 5. 查询数据
        response = await client.get(
            f"{BASE_URL}/{experiment_id}/data",
            params={"limit": 100}
        )
        data = response.json()
        print(f"数据点数: {data['data']['returned_points']}")
        
        # 6. 导出数据
        response = await client.get(
            f"{BASE_URL}/{experiment_id}/export",
            params={"format": "csv"}
        )
        with open("experiment_data.csv", "w", encoding="utf-8") as f:
            f.write(response.text)
        print("数据已导出到 experiment_data.csv")

async def template_example():
    """模板使用示例"""
    async with httpx.AsyncClient(timeout=30.0) as client:
        # 1. 获取模板列表
        response = await client.get(f"{BASE_URL}/templates")
        templates = response.json()
        print(f"可用模板数: {len(templates['data']['templates'])}")
        
        # 2. 使用模板创建实验
        template_id = templates["data"]["templates"][0]["id"]
        response = await client.get(f"{BASE_URL}/templates/{template_id}")
        template = response.json()
        
        # 3. 创建自定义模板
        response = await client.post(
            f"{BASE_URL}/templates",
            json={
                "name": "我的模板",
                "description": "自定义模板",
                "experiment_type": "hysteresis",
                "config": template["data"]["config"]
            }
        )
        print(f"模板已创建: {response.json()}")

if __name__ == "__main__":
    asyncio.run(experiment_workflow_example())
```

### cURL 示例

```bash
# 创建实验
curl -X POST http://localhost:8000/api/v1/experiment/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "磁滞回线测量实验_001",
    "description": "室温下铁磁薄膜磁滞回线测量",
    "experiment_type": "hysteresis"
  }'

# 配置实验
curl -X POST http://localhost:8000/api/v1/experiment/1/configure \
  -H "Content-Type: application/json" \
  -d '{
    "devices": {
      "electromagnet": {
        "start_current_a": -5.0,
        "end_current_a": 5.0,
        "scan_rate_a_s": 0.1
      }
    },
    "data_collection": {
      "sample_rate_hz": 100,
      "channels": [0, 1, 2, 3]
    }
  }'

# 启动实验
curl -X POST http://localhost:8000/api/v1/experiment/1/start

# 查询状态
curl -X GET http://localhost:8000/api/v1/experiment/1/status

# 暂停实验
curl -X POST http://localhost:8000/api/v1/experiment/1/pause

# 恢复实验
curl -X POST http://localhost:8000/api/v1/experiment/1/resume

# 停止实验
curl -X POST http://localhost:8000/api/v1/experiment/1/stop

# 查询数据
curl -X GET "http://localhost:8000/api/v1/experiment/1/data?limit=100"

# 导出数据
curl -X GET "http://localhost:8000/api/v1/experiment/1/export?format=csv" \
  -o experiment_data.csv

# 获取模板列表
curl -X GET http://localhost:8000/api/v1/experiment/templates

# 创建模板
curl -X POST http://localhost:8000/api/v1/experiment/templates \
  -H "Content-Type: application/json" \
  -d '{
    "name": "自定义模板",
    "description": "我的自定义模板",
    "experiment_type": "hysteresis",
    "config": {
      "devices": {
        "electromagnet": {
          "start_current_a": -3.0,
          "end_current_a": 3.0,
          "scan_rate_a_s": 0.05
        }
      }
    }
  }'
```

---

## 关联上下文

→ 关联：[API概览 - 实验管理API](./00-api-overview.md#实验管理-api)
→ 关联：[设备控制API - 电磁铁扫描](./01-device-control-api.md#post-scan)
→ 关联：[数据分析API - 磁滞回线分析](./02-data-analysis-api.md#磁滞回线分析-api)
→ 关联：[系统监控API - 健康检查](./04-system-monitoring-api.md#健康检查-api)

---

## 📋 版本历史

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本发布，完成实验管理API文档 | CAUC-SEP Team |

---

**文档版本**: v1.0.0  
**API 版本**: v1  
**维护团队**: CAUC-SEP Team
