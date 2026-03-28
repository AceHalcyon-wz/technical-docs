# API 参考文档

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#API参考 #RESTful #设备控制 #数据分析 #实验管理 #系统监控
- 关联模块：核心模块、通信协议、前端组件
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 模块概述

API参考模块提供CAUC-SEP项目所有RESTful API接口的完整文档，涵盖设备控制、数据分析、实验管理、系统监控四大核心领域。

---

## 文档索引

| 文档 | 说明 | 主要内容 |
|------|------|----------|
| [00-api-overview.md](./00-api-overview.md) | **API概述** | 基础URL、版本控制、统一响应格式、错误码体系 |
| [01-device-control-api.md](./01-device-control-api.md) | **设备控制API** | 电机控制、电磁铁控制、温度控制、压电控制、皮安表采集 |
| [02-data-analysis-api.md](./02-data-analysis-api.md) | **数据分析API** | 信号处理、曲线拟合、磁滞回线分析、多模型拟合 |
| [03-experiment-management-api.md](./03-experiment-management-api.md) | **实验管理API** | 实验创建、流程控制、数据查询、数据导出 |
| [04-system-monitoring-api.md](./04-system-monitoring-api.md) | **系统监控API** | 健康检查、性能监控、日志查询、告警管理 |

---

## API 基础信息

### 基础 URL

```
http://localhost:8000/api/v1
```

### 版本控制

所有API使用URL路径版本控制，当前版本为 **`v1`**。

```
/api/v1/{resource}
```

### 统一响应格式

```json
{
  "code": 200,
  "data": { ... },
  "msg": "success"
}
```

### 请求格式

| 项目 | 规格 |
|------|------|
| **Content-Type** | `application/json` |
| 字符编码 | UTF-8 |
| 请求体格式 | JSON |

---

## API 分类概览

### 设备控制 API

| 接口分类 | 端点前缀 | 功能描述 |
|----------|----------|----------|
| 电机控制 | `/motor/*` | 绝对定位、JOG点动、回零、急停 |
| 电磁铁控制 | `/electromagnet/*` | 电流设置、磁场控制 |
| 温度控制 | `/temperature/*` | 温度设定、PID参数、程序控温 |
| 压电控制 | `/piezo/*` | 电压设置、位移控制、迟滞补偿 |
| 皮安表采集 | `/ammeter/*` | 电流采集、量程切换、零点校准 |

### 数据分析 API

| 接口分类 | 端点前缀 | 功能描述 |
|----------|----------|----------|
| 信号处理 | `/analysis/signal/*` | 滤波、平滑、去噪 |
| 曲线拟合 | `/analysis/fit/*` | 线性拟合、多项式拟合 |
| 磁滞分析 | `/analysis/hysteresis/*` | 磁滞回线分析、参数提取 |

### 实验管理 API

| 接口分类 | 端点前缀 | 功能描述 |
|----------|----------|----------|
| 实验创建 | `/experiment/create/*` | 创建实验、配置参数 |
| 流程控制 | `/experiment/control/*` | 启动、暂停、停止、恢复 |
| 数据查询 | `/experiment/data/*` | 查询实验数据、导出数据 |

### 系统监控 API

| 接口分类 | 端点前缀 | 功能描述 |
|----------|----------|----------|
| 健康检查 | `/monitor/health/*` | 系统状态、服务状态 |
| 性能监控 | `/monitor/performance/*` | CPU、内存、磁盘监控 |
| 日志查询 | `/monitor/logs/*` | 操作日志、错误日志 |

---

## 相关文档

- [核心模块](../04-core-modules/README.md) - 设备控制实现细节
- [通信协议](../06-communication-protocol/README.md) - WebSocket实时通信
- [前端组件](../08-frontend-components/README.md) - API调用封装

---

## 关联上下文

→ 关联：[04-core-modules-步进电机控制-API接口]
→ 关联：[06-communication-protocol-REST-API设计]
→ 关联：[08-frontend-components-设备控制组件]

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Tech Writer | 初始版本，创建模块索引文档 |
