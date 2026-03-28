<!--
元数据
文档编号：DOC-19-TS-000
版本号：v1.0.0
创建日期：2026-03-28
最后更新：2026-03-28
维护者：Agent
关键词：[故障排除, 索引导航, 系统诊断]
检索标签：#故障排除 #系统诊断 #索引
-->

# 故障排除指南索引

本目录包含CAUC-SEP系统故障排除指南的完整内容，按问题类型拆分为多个子文档。

---

## 文档结构

| 序号 | 文档名称 | 内容概述 | 行数 |
|------|---------|---------|------|
| 01 | [系统启动故障](./01-system-startup.md) | 端口占用、数据库连接、依赖安装、前端启动 | ~120行 |
| 02 | [设备连接故障](./02-device-connection.md) | 设备连接、Modbus通信、电机控制、限位保护 | ~150行 |
| 03 | [网络通信故障](./03-network-communication.md) | WebSocket、连接超时、CORS、代理配置 | ~120行 |
| 04 | [数据处理与性能问题](./04-data-performance.md) | 数据采集、温度控制、CPU/内存、响应时间 | ~180行 |
| 05 | [前端常见问题](./05-frontend-issues.md) | Vue兼容性、API响应处理、硬件监控 | ~150行 |
| 06 | [错误代码与日志分析](./06-error-codes.md) | HTTP状态码、业务错误码、设备报警、日志分析 | ~150行 |

---

## 快速导航

### 按症状导航

| 症状 | 推荐文档 |
|------|---------|
| 服务启动失败 | [系统启动故障](./01-system-startup.md) |
| 设备无法连接 | [设备连接故障](./02-device-connection.md) |
| WebSocket断开 | [网络通信故障](./03-network-communication.md) |
| 页面空白/卡顿 | [前端常见问题](./05-frontend-issues.md) |
| 数据不刷新 | [前端常见问题](./05-frontend-issues.md#三硬件监控数据不更新) |
| CPU/内存过高 | [数据处理与性能问题](./04-data-performance.md) |
| 查看错误码含义 | [错误代码与日志分析](./06-error-codes.md) |

### 按角色导航

| 角色 | 推荐阅读顺序 |
|------|-------------|
| **开发人员** | 系统启动 → 网络通信 → 错误代码 |
| **运维人员** | 系统启动 → 性能问题 → 日志分析 |
| **用户** | 前端问题 → 设备连接 |

---

## 核心问题快速解决

### 前端页面空白

**最常见原因**: Vue 3.5 + Element Plus 兼容性问题

**解决方案**:
```bash
cd frontend
npm install element-plus@2.13.5 --save
```

详见: [前端常见问题](./05-frontend-issues.md#一vue-35--element-plus-兼容性问题)

### API响应数据访问失败

**最常见原因**: 未使用 `unwrapResponse` 解包响应

**解决方案**:
```javascript
import { unwrapResponse } from '@/utils/request'
const data = unwrapResponse(response)
```

详见: [前端常见问题](./05-frontend-issues.md#二api-调用响应处理问题)

### WebSocket频繁断开

**解决方案**:
```javascript
const { connect } = useWebSocket({
  heartbeatInterval: 15000,
  reconnectInterval: 2000,
})
```

详见: [网络通信故障](./03-network-communication.md#二websocket频繁断开)

---

## 版本历史

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|---------|------|
| v1.0.0 | 2026-03-28 | 从troubleshooting.md拆分创建索引 | Agent |

---

## 原始文档

本文档集由 `../troubleshooting.md` 拆分而来，原始文档保留作为参考。
