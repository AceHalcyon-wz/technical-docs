<!--
文件名: stepper-motor-control.md
路径: docs/technical-docs/04-core-modules/stepper-motor-control.md
功能: 步进电机控制模块索引重定向文档
作者: Tech Writer
创建日期: 2026-03-28
说明: 本文档已拆分为多个子文档，请访问新目录
-->

# 步进电机控制模块 (DM2C)

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#步进电机控制 #DM2C #PR路径编程 #回零操作 #软件限位 #DI联动 #ModbusRTU #运动控制
- 关联模块：硬件抽象层、串口通信管理器、设备通用功能
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 文档重构通知

本文档已重构为多个子文档，以便于阅读和维护。请访问新的文档目录：

**新文档目录**：[stepper-motor/](./stepper-motor/)

---

## 新文档结构

### 索引文档

| 文档 | 说明 |
|------|------|
| [README.md](./stepper-motor/README.md) | 步进电机控制模块索引文档 |

### 核心功能文档

| 文档 | 说明 | 主要内容 |
|------|------|---------|
| [motor-control-basics.md](./stepper-motor/motor-control-basics.md) | 运动控制基础 | 绝对定位、相对定位、JOG点动、停止运动 |
| [pr-path-programming.md](./stepper-motor/pr-path-programming.md) | PR路径编程 | 16段路径配置、循环执行、条件跳转 |
| [homing-operations.md](./stepper-motor/homing-operations.md) | 回零操作 | 回零模式、安全兜底、参数配置、完成校验 |
| [software-limits.md](./stepper-motor/software-limits.md) | 软件限位 | 双层保护、写入校验、读取校验、限位保护 |

### IO与状态管理

| 文档 | 说明 | 主要内容 |
|------|------|---------|
| [di-port-logic.md](./stepper-motor/di-port-logic.md) | DI端口联动 | DI信号触发、限位信号处理、软件模拟DI |
| [alarm-management.md](./stepper-motor/alarm-management.md) | 报警管理 | 报警代码映射、IO端口配置、参数管理 |

### 示例与最佳实践

| 文档 | 说明 | 主要内容 |
|------|------|---------|
| [code-examples.md](./stepper-motor/code-examples.md) | 代码示例 | 安全运动控制、PR路径执行、回零操作、DI联动 |

---

## 快速导航

### 我想了解...

- **基础运动控制** → [运动控制基础](./stepper-motor/motor-control-basics.md)
- **PR路径编程** → [PR路径编程](./stepper-motor/pr-path-programming.md)
- **回零操作** → [回零操作](./stepper-motor/homing-operations.md)
- **软件限位保护** → [软件限位](./stepper-motor/software-limits.md)
- **DI端口联动** → [DI端口联动](./stepper-motor/di-port-logic.md)
- **报警处理** → [报警管理](./stepper-motor/alarm-management.md)
- **完整代码示例** → [代码示例](./stepper-motor/code-examples.md)

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| v1.0.0 | 2024-01-15 | CAUC-SEP团队 | 初始版本，基础运动控制功能 |
| v2.0.0 | 2026-03-25 | Backend Engineer Agent | 新增PR路径联动、回零完善、位置校验、DI联动 |
| v2.1.0 | 2026-03-28 | Tech Writer | 重构文档结构，补充安全约束说明，添加完整示例代码 |
| v2.2.0 | 2026-03-28 | Tech Writer | 拆分为多个子文档，优化文档结构 |
