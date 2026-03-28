<!--
文件名: README.md
路径: docs/technical-docs/13-security-protection/emergency-stop/README.md
功能: 急停机制文档索引，提供文档导航与快速检索
作者: Agent
创建日期: 2026-03-28
-->

# 急停机制设计文档

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#急停机制 #单设备急停 #全局急停 #急停复位 #优先级队列 #三层兜底 #本地急停兜底
- 关联模块：核心模块、通信协议、API参考、安全防护
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 文档导航

本目录包含急停机制设计的完整文档，按功能模块拆分为以下子文档：

| 文档名称 | 功能描述 | 行数 |
|----------|----------|------|
| [emergency-stop-overview.md](./emergency-stop-overview.md) | 急停设计目标、适用范围、安全约束、术语定义 | ~150 |
| [single-device-emergency-stop.md](./single-device-emergency-stop.md) | 单设备独立急停能力规范、接口定义、状态管理 | ~200 |
| [priority-queue.md](./priority-queue.md) | 急停指令优先级保障机制、队列调度、跳过队列 | ~150 |
| [three-layer-fallback.md](./three-layer-fallback.md) | 三层兜底逻辑、前端拦截、API路由、驱动执行 | ~450 |
| [reset-verification.md](./reset-verification.md) | 急停复位安全校验流程、复位前置校验、流程图 | ~300 |
| [reliability-guarantee.md](./reliability-guarantee.md) | 急停可靠性保障机制、重试、持久化、日志审计 | ~200 |
| [code-examples.md](./code-examples.md) | 完整代码示例、前端组件、API路由、核心实现 | ~350 |
| [testing-verification.md](./testing-verification.md) | 测试验证、单元测试、集成测试 | ~150 |

---

## 核心设计目标

| 目标 | 描述 | 量化指标 |
|------|------|----------|
| **单设备独立急停** | 每个设备具备独立的急停能力，单设备急停不影响其他设备正常运行 | 设备隔离率 100% |
| **指令优先级最高保障** | 急停指令必须具备最高执行优先级，跳过所有通信队列、权限校验 | 下发延迟 < 100ms |
| **三层兜底防护** | 实现前端拦截、路由转发、驱动执行三层兜底逻辑，确保急停指令必达 | 可用性 99.99% |
| **复位安全校验** | 急停复位必须经过完整的安全校验流程，避免误操作导致设备损坏 | 校验覆盖率 100% |
| **可靠性保障** | 急停指令执行失败时自动重试、触发兜底逻辑、记录审计日志 | 成功率 99.9% |

---

## 安全约束总览

| 约束ID | 约束描述 | 验证方法 |
|--------|----------|----------|
| SC-001 | 急停指令执行时间必须 < 100ms（从用户触发到驱动器接收） | 性能测试 |
| SC-002 | 急停指令下发失败时必须触发本地急停兜底 | 故障注入测试 |
| SC-003 | 急停状态必须持久化存储，系统重启后自动恢复 | 重启测试 |
| SC-004 | 急停复位必须经过二次确认与安全校验 | 功能测试 |
| SC-005 | 全局急停状态下禁止单设备复位 | 状态检查 |
| SC-006 | 急停指令必须跳过通信队列，直接下发 | 队列监控 |

---

## 适用设备范围

| 设备类型 | 模块路径 | 急停寄存器地址 |
|----------|----------|----------------|
| 步进电机 | `backend/drivers/motor_driver.py` | `0x0200` |
| 压电陶瓷 | `backend/drivers/piezo_driver.py` | `0x0300` |
| 温度控制器 | `backend/drivers/temperature_driver.py` | `0x0400` |
| 电磁铁 | `backend/drivers/electromagnet_driver.py` | `0x0500` |
| 皮安表 | `backend/drivers/picoammeter_driver.py` | `0x0600` |

---

## 相关文档

| 文档名称 | 路径 | 说明 |
|----------|------|------|
| **软件限位保护** | [../limit-protection/README.md](../limit-protection/README.md) | 限位触发急停机制 |
| **异常分级处理** | [../exception-handling/README.md](../exception-handling/README.md) | 急停异常处理 |
| **高危操作防护** | [../hazardous-ops/README.md](../hazardous-ops/README.md) | 高危操作急停保护 |
| **设备互锁保护** | [../device-interlock/README.md](../device-interlock/README.md) | 互锁触发急停机制 |
| **安全防护测试** | [../security-protection-testing.md](../security-protection-testing.md) | 急停功能测试用例 |

---

## 变更历史

| 版本 | 日期 | 作者 | 变更内容 |
|------|------|------|----------|
| v1.0.0 | 2026-03-27 | Agent | 初始版本 |
| v2.0.0 | 2026-03-27 | Agent | 新增单设备独立急停、全局急停双轨制 |
| v2.1.0 | 2026-03-28 | Agent | 重构文档结构，添加完整代码示例，增强科研级精度 |
| v2.2.0 | 2026-03-28 | Agent | 拆分为子文档，优化文档元数据，增补检索标签与关联上下文 |

---

> **安全提示**：急停机制是安全防护体系的核心组件，所有修改必须经过安全评审，禁止擅自修改急停逻辑。
