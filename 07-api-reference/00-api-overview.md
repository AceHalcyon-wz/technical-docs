# CAUC-SEP API 参考文档

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#API参考 #RESTful接口 #统一规范 #设备控制 #数据分析 #实验管理 #系统监控
- 关联模块：设备控制API、数据分析API、实验管理API、系统监控API
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

**版本**: v1.0.0  
**最后更新**: 2026-03-28  
**作者**: CAUC-SEP Team

---

## 概述

CAUC-SEP（中国民航大学自旋电子器件实验平台）API 提供完整的实验设备控制、数据分析、实验管理和系统监控能力。所有 API 遵循 **RESTful** 设计规范，支持 **JSON** 数据格式。

### 技术栈

| 组件 | 技术 |
|------|------|
| 后端框架 | **FastAPI 0.109+** |
| 数据库 | **SQLite 3.40+** |
| 大数据存储 | **HDF5** |
| 设备通信 | **PyModbus 3.5+** |
| 数据验证 | **Pydantic 2.5+** |

---

## 文档目录

| 文档 | 描述 |
|------|------|
| [01-设备控制API](./01-device-control-api.md) | 电机、电磁铁、温度、压电、微电流采集设备控制 |
| [02-数据分析API](./02-data-analysis-api.md) | 信号处理、曲线拟合、磁滞回线分析、多模型拟合 |
| [03-实验管理API](./03-experiment-management-api.md) | 实验创建、流程控制、数据查询与导出 |
| [04-系统监控API](./04-system-monitoring-api.md) | 健康检查、性能监控、日志查询、告警管理 |

---

## API 基础信息

### 基础 URL

```
http://localhost:8000/api/v1
```

### 版本控制

所有 API 使用 URL 路径版本控制，当前版本为 **`v1`**。

```
/api/v1/{resource}
```

### 请求格式

| 项目 | 规格 |
|------|------|
| **Content-Type** | `application/json` |
| 字符编码 | UTF-8 |
| 请求体格式 | JSON |

### 响应格式

| 项目 | 规格 |
|------|------|
| **Content-Type** | `application/json` |
| 字符编码 | UTF-8 |
| 响应体格式 | JSON |

---

## 统一响应格式

### 成功响应

```json
{
  "success": true,
  "message": "操作成功",
  "data": {
    // 响应数据
  },
  "timestamp": "2026-03-28T10:30:00.000Z"
}
```

### 错误响应

```json
{
  "success": false,
  "message": "操作失败原因",
  "data": null,
  "error_code": "E1002",
  "detail": "详细错误信息",
  "timestamp": "2026-03-28T10:30:00.000Z"
}
```

### 响应字段说明

| 字段 | 类型 | 描述 |
|------|------|------|
| **`success`** | boolean | 操作是否成功 |
| **`message`** | string | 操作结果描述 |
| **`data`** | any | 响应数据（成功时） |
| **`error_code`** | string | 错误码（失败时） |
| **`detail`** | string | 详细错误信息（失败时） |
| **`timestamp`** | string | 响应时间（ISO 8601） |

---

## HTTP 状态码

### 成功状态码

| 状态码 | 描述 |
|--------|------|
| **200 OK** | 请求成功 |
| **201 Created** | 资源创建成功 |
| **204 No Content** | 删除成功（无响应体） |

### 客户端错误

| 状态码 | 描述 |
|--------|------|
| **400 Bad Request** | 请求参数错误 |
| **401 Unauthorized** | 未认证 |
| **403 Forbidden** | 无权限 |
| **404 Not Found** | 资源不存在 |
| **409 Conflict** | 资源冲突 |
| **422 Unprocessable Entity** | 参数验证失败 |
| **429 Too Many Requests** | 请求过于频繁 |

### 服务端错误

| 状态码 | 描述 |
|--------|------|
| **500 Internal Server Error** | 服务器内部错误 |
| **502 Bad Gateway** | 网关错误 |
| **503 Service Unavailable** | 服务不可用 |
| **504 Gateway Timeout** | 网关超时 |

---

## 认证与授权

### 认证方式

API 使用 **JWT Bearer Token** 认证：

```http
Authorization: Bearer <access_token>
```

### 获取 Token

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "password"
}
```

### Token 刷新

```http
POST /api/v1/auth/refresh
Authorization: Bearer <refresh_token>
```

### 权限列表

| 权限 | 描述 |
|------|------|
| **`device:control`** | 设备控制权限 |
| **`device:config`** | 设备配置权限 |
| **`experiment:create`** | 创建实验权限 |
| **`experiment:export`** | 导出数据权限 |
| **`analysis:run`** | 运行分析权限 |
| **`system:monitor`** | 系统监控权限 |
| **`system:config`** | 系统配置权限 |

---

## 分页规范

### 请求参数

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| **`page`** | int | 1 | 页码 |
| **`page_size`** | int | 50 | 每页数量（最大 200） |

### 响应格式

```json
{
  "success": true,
  "data": {
    "items": [...],
    "pagination": {
      "page": 1,
      "page_size": 50,
      "total": 500,
      "total_pages": 10
    }
  }
}
```

---

## 时间格式

### 时间戳格式

所有时间使用 **ISO 8601** 格式：

```
2026-03-28T10:30:00.000Z
```

### 时区

默认使用 UTC 时区，前端显示时转换为本地时区。

---

## 错误码体系

### 错误码格式

错误码为 5 位字符，格式为 **`Exxxx`**：

```
E1002
││└─── 序号
│└──── 类别
└───── 前缀
```

### 错误码分类

| 范围 | 类别 | 描述 |
|------|------|------|
| **E1xxx** | 设备错误 | 设备通信、状态相关错误 |
| **E2xxx** | 参数错误 | 参数验证、格式错误 |
| **E3xxx** | 限位错误 | 软件限位、硬件限位错误 |
| **E4xxx** | 操作错误 | 操作执行、状态转换错误 |
| **E5xxx** | 系统错误 | 内部错误、通信错误 |
| **E6xxx** | 实验错误 | 实验管理相关错误 |
| **E7xxx** | 存储错误 | 数据库、文件存储错误 |
| **E8xxx** | 健康检查错误 | 健康检查相关错误 |
| **E9xxx** | 性能监控错误 | 性能分析相关错误 |
| **EAxxx** | 日志错误 | 日志查询、导出错误 |
| **EBxxx** | 告警错误 | 告警管理相关错误 |

---

## API 模块概览

### 设备控制 API

| 模块 | 基础路径 | 描述 |
|------|----------|------|
| **电机控制** | `/api/v1/motor` | 步进电机定位、JOG、PR路径 |
| **电磁铁控制** | `/api/v1/electromagnet` | 电流设置、扫描模式、磁场控制 |
| **温度控制** | `/api/v1/temperature` | 温度设定、PID控制、程序控温 |
| **压电陶瓷** | `/api/v1/piezo` | 电压/位移控制、校准 |
| **微电流采集** | `/api/v1/ammeter` | 多通道采集、滤波、信噪比 |

### 数据分析 API

| 模块 | 基础路径 | 描述 |
|------|----------|------|
| **信号处理** | `/api/v1/analysis/smooth` | 平滑滤波 |
| **曲线拟合** | `/api/v1/analysis/fit` | Langevin、线性拟合 |
| **磁滞回线** | `/api/v1/analysis/hysteresis` | Hc、Mr、Ms 计算 |
| **多模型拟合** | `/api/v1/analysis/multi-fit` | 模型对比与推荐 |
| **报告生成** | `/api/v1/analysis/report` | 分析报告导出 |

### 实验管理 API

| 模块 | 基础路径 | 描述 |
|------|----------|------|
| **实验控制** | `/api/v1/experiment` | 创建、启动、停止实验 |
| **数据查询** | `/api/v1/experiment/{id}/data` | 查询实验数据 |
| **数据导出** | `/api/v1/experiment/{id}/export` | 导出 CSV/HDF5 |
| **模板管理** | `/api/v1/experiment/templates` | 实验模板 |

### 系统监控 API

| 模块 | 基础路径 | 描述 |
|------|----------|------|
| **健康检查** | `/api/health` | 系统、设备健康状态 |
| **性能监控** | `/api/performance` | CPU、内存、API 性能 |
| **日志查询** | `/api/logs` | 审计日志、系统日志 |
| **告警管理** | `/api/alerts` | 告警触发、确认、解决 |
| **Prometheus** | `/api/metrics` | Prometheus 格式指标 |

---

## 请求限制

### 频率限制

| 端点类型 | 限制 |
|----------|------|
| 设备控制 | 100 次/分钟 |
| 数据分析 | 30 次/分钟 |
| 数据导出 | 10 次/分钟 |
| 健康检查 | 120 次/分钟 |

### 数据大小限制

| 类型 | 限制 |
|------|------|
| 请求体大小 | 10 MB |
| 数据数组长度 | 100,000 点 |
| 文件上传 | 100 MB |

---

## 快速开始

### 1. 健康检查

```bash
curl http://localhost:8000/api/health
```

### 2. 连接设备

```bash
curl -X POST http://localhost:8000/api/v1/motor/connect
```

### 3. 执行操作

```bash
curl -X POST http://localhost:8000/api/v1/motor/move \
  -H "Content-Type: application/json" \
  -d '{"position_mm": 50.0, "velocity_mm_s": 100.0}'
```

### 4. 查询状态

```bash
curl http://localhost:8000/api/v1/motor/status
```

### 5. 数据分析

```bash
curl -X POST http://localhost:8000/api/v1/analysis/hysteresis \
  -H "Content-Type: application/json" \
  -d '{
    "x_field": [-1000, -500, 0, 500, 1000],
    "y_moment": [-0.95, -0.7, 0.0, 0.7, 0.95]
  }'
```

---

## 开发工具

### API 文档

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`
- **OpenAPI JSON**: `http://localhost:8000/openapi.json`

### 调试工具

推荐使用以下工具进行 API 调试：

- Postman
- Insomnia
- curl
- httpie

---

## 变更日志

### v1.0.0 (2026-03-28)

- 初始版本发布
- 完成设备控制 API 文档
- 完成数据分析 API 文档
- 完成实验管理 API 文档
- 完成系统监控 API 文档

---

## 联系方式

- **项目地址**: d:\cauc-sep
- **文档反馈**: 请在项目 Issues 中提交
- **维护团队**: CAUC-SEP Team

---

## 关联上下文

→ 关联：[设备控制API - 电机控制](./01-device-control-api.md#电机控制-api)
→ 关联：[数据分析API - 磁滞回线分析](./02-data-analysis-api.md#磁滞回线分析-api)
→ 关联：[实验管理API - 实验创建与启动](./03-experiment-management-api.md#实验创建与启动-api)
→ 关联：[系统监控API - 健康检查](./04-system-monitoring-api.md#健康检查-api)

---

## 📋 版本历史

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本发布，完成API概览文档 | CAUC-SEP Team |

---

**文档版本**: v1.0.0  
**API 版本**: v1  
**维护团队**: CAUC-SEP Team
