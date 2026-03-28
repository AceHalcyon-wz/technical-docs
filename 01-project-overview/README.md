# 项目概述

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#项目概述 #项目背景 #技术栈 #架构评估 #设备支持
- 关联模块：快速入门、系统架构、核心模块
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 模块概述

项目概述模块提供CAUC-SEP自旋电子器件实验平台的整体介绍，涵盖项目背景、技术栈选型、架构设计评估、支持设备清单等核心信息。

---

## 文档索引

| 文档 | 说明 | 主要内容 |
|------|------|----------|
| [project-background-goals.md](./project-background-goals.md) | **项目背景与目标** | 项目定位、设计目标、核心特性、架构决策 |
| [tech-stack.md](./tech-stack.md) | **技术栈说明** | 前端技术栈、后端技术栈、数据库选型、工具链 |
| [supported-devices.md](./supported-devices.md) | **支持设备清单** | 步进电机、压电陶瓷、电磁铁、温度控制器、皮安表 |
| [project-directory-structure.md](./project-directory-structure.md) | **项目目录结构** | 前端目录、后端目录、配置目录、文档目录 |
| [architecture-evaluation.md](./architecture-evaluation.md) | **架构评估报告** | 架构设计评估、性能评估、安全评估 |
| [tech-stack-evaluation.md](./tech-stack-evaluation.md) | **技术栈评估** | 技术选型合理性、版本兼容性、维护成本 |
| [security-evaluation.md](./security-evaluation.md) | **安全评估报告** | 安全机制评估、风险分析、改进建议 |
| [documentation-evaluation.md](./documentation-evaluation.md) | **文档评估报告** | 文档完整性、规范性、可维护性评估 |
| [project-evaluation-index.md](./project-evaluation-index.md) | **评估索引** | 各类评估报告汇总索引 |

---

## 核心信息速查

### 项目定位

**CAUC-SEP** (CAUC Spintronic Experiment Platform) 是一套**科研级精密测控实验平台**，专为**自旋电子器件**/**材料特性采集**与分析而设计。

### 技术栈概览

| 层级 | 技术选型 |
|------|----------|
| **前端** | Vue 3.4+ / TypeScript 5.3+ / Element Plus / Ant Design Vue |
| **后端** | FastAPI 0.109+ / Python 3.13+ / Pydantic 2.5+ |
| **数据库** | SQLite 3.40+ / HDF5 |
| **通信** | PyModbus 3.5+ / WebSocket |

### 支持设备类型

| 设备类型 | 型号/系列 | 通信协议 |
|----------|-----------|----------|
| 步进电机 | 雷赛DM2C-RS556 | Modbus RTU |
| 压电陶瓷 | 纳米定位器 | 模拟电压 |
| 电磁铁 | 东方电机 | Modbus RTU |
| 温度控制器 | 多品牌支持 | RS485/TCP |
| 皮安表 | Keithley 6485/6487 | GPIB/RS232 |

---

## 相关文档

- [快速入门](../02-quick-start/README.md) - 环境配置与安装指南
- [系统架构](../03-system-architecture/README.md) - 架构设计详细说明
- [核心模块](../04-core-modules/README.md) - 设备控制模块文档

---

## 关联上下文

→ 关联：[02-quick-start-环境要求]
→ 关联：[03-system-architecture-六层架构]
→ 关联：[04-core-modules-设备通用功能]

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Tech Writer | 初始版本，创建模块索引文档 |
