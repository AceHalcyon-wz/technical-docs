# 附录

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#附录 #术语表 #变更日志 #故障排除
- 关联模块：全项目文档
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 模块概述

附录模块提供CAUC-SEP项目的术语表、变更日志、故障排除指南等辅助信息，帮助用户快速查找参考信息。

---

## 文档索引

| 文档 | 说明 | 主要内容 |
|------|------|----------|
| [glossary.md](./glossary.md) | **术语表** | 项目术语定义、缩写对照、专业术语解释 |
| [changelog.md](./changelog.md) | **变更日志** | 版本变更记录、功能更新、Bug修复记录 |
| [troubleshooting.md](./troubleshooting.md) | **故障排除指南** | 常见问题诊断、错误代码说明、解决方案 |
| [troubleshooting-picoammeter-page-fix.md](./troubleshooting-picoammeter-page-fix.md) | **皮安表页面修复记录** | 特定问题的详细修复过程 |

---

## 术语表概览

### 核心术语

| 术语 | 英文 | 定义 |
|------|------|------|
| **CAUC-SEP** | CAUC Spintronic Experiment Platform | 中国民航大学自旋电子器件实验平台 |
| **急停** | Emergency Stop | 紧急停止所有设备的安全机制 |
| **PR路径** | PR Path | 可编程运动路径 |
| **JOG** | Jogging | 点动控制模式 |

### 设备术语

| 术语 | 英文 | 定义 |
|------|------|------|
| **DM2C** | Leadshine DM2C | 雷赛步进电机驱动器系列 |
| **皮安表** | Picoammeter | 微电流测量仪器 |
| **压电陶瓷** | Piezoelectric Ceramic | 纳米级位移控制元件 |

### 技术术语

| 术语 | 英文 | 定义 |
|------|------|------|
| **Modbus RTU** | Modbus Remote Terminal Unit | 串行通信协议 |
| **WAL** | Write-Ahead Logging | 数据库写前日志模式 |
| **HDF5** | Hierarchical Data Format 5 | 科学数据存储格式 |

---

## 变更日志概览

### 版本命名规范

```
v{MAJOR}.{MINOR}.{PATCH}
```

### 最近版本

| 版本 | 日期 | 主要变更 |
|------|------|----------|
| v0.3.0 | 2026-03-28 | 文档结构优化、索引文档完善 |
| v0.2.0 | 2026-03-15 | 核心功能完善 |
| v0.1.0 | 2026-01-15 | 初始版本 |

---

## 故障排除快速索引

### 按问题类型

| 问题类型 | 文档位置 |
|----------|----------|
| 安装问题 | [troubleshooting.md#安装问题](./troubleshooting.md) |
| 设备连接问题 | [troubleshooting.md#设备连接问题](./troubleshooting.md) |
| 运行时错误 | [troubleshooting.md#运行时错误](./troubleshooting.md) |
| 性能问题 | [troubleshooting.md#性能问题](./troubleshooting.md) |

### 按错误代码

| 错误代码 | 说明 | 解决方案 |
|----------|------|----------|
| E001 | 设备连接失败 | 检查串口配置 |
| E002 | 通信超时 | 检查波特率设置 |
| E003 | 参数非法 | 检查参数范围 |

---

## 相关文档

- [用户手册](../11-user-manual/README.md) - 用户操作指南
- [开发指南](../09-development-guide/README.md) - 开发规范
- [部署运维](../10-deployment-operations/README.md) - 运维指南

---

## 关联上下文

→ 关联：[11-user-manual-常见问题]
→ 关联：[09-development-guide-调试技巧]
→ 关联：[10-deployment-operations-监控告警]

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Tech Writer | 初始版本，创建模块索引文档 |
