# 自动化实验流程编排

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#流程编排 #流程模板 #节点类型 #执行引擎 #异常处理 #自动化实验
- 关联模块：时序同步机制、设备互锁保护、硬件抽象层
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 文档导航

- **[README.md](./README.md)** - 流程编排概述（当前文档）
- **[workflow-definition.md](./workflow-definition.md)** - 流程定义
- **[workflow-execution.md](./workflow-execution.md)** - 流程执行

---

## 概述

**自动化实验流程编排**是CAUC-SEP项目的核心功能模块，实现复杂实验流程的可视化配置、自动化执行、异常处理、数据记录。通过**流程模板化**设计，支持**磁电阻效应测量**、**铁磁共振测量**、**压电响应测量**等典型实验场景的快速复用与精确复现。

### 核心功能

| 功能模块 | 描述 | 关键技术 |
|---------|------|---------|
| **流程可视化配置** | 拖拽式流程节点配置，支持节点连线、参数编辑 | Vue Flow + JSON Schema |
| **流程模板管理** | 流程模板存储、版本管理、权限控制、模板复用 | SQLite + JSON配置 |
| **自动化执行** | 流程节点自动调度执行，支持并行、条件分支、循环 | 执行引擎 + 拓扑排序 |
| **异常处理** | 流程异常捕获、重试、回滚、恢复、通知 | 异常处理中间件 |
| **数据记录** | 流程执行日志、实验数据记录、断点续存 | HDF5 + SQLite |
| **状态监控** | 实时执行状态、进度跟踪、设备状态同步 | WebSocket + 事件订阅 |

---

## 核心能力矩阵

| 能力项 | 描述 | 技术实现 | 性能指标 |
|-------|------|---------|---------|
| **流程可视化配置** | 拖拽式流程节点配置，支持节点连线、参数编辑 | Vue Flow图形编辑器 + JSON Schema | 节点渲染延迟 < 50ms |
| **流程模板管理** | 流程模板存储、版本管理、权限控制、模板复用 | SQLite + JSON配置 + 版本控制 | 模板加载时间 < 100ms |
| **自动化执行** | 流程节点自动调度执行，支持并行、条件分支、循环 | 流程执行引擎 + 拓扑排序 | 节点调度延迟 < 10ms |
| **异常处理** | 流程异常捕获、重试、回滚、恢复、通知 | 异常处理中间件 + 回滚机制 | 异常响应时间 < 100ms |
| **数据记录** | 流程执行日志、实验数据记录、断点续存 | HDF5 + SQLite + WAL模式 | 数据写入吞吐 > 1000条/s |
| **状态监控** | 实时执行状态、进度跟踪、设备状态同步 | WebSocket + 事件订阅 | 状态推送延迟 < 50ms |

---

## 典型应用场景

| 场景名称 | 流程描述 | 设备组合 | 典型参数 |
|---------|---------|---------|---------|
| **磁电阻效应测量** | 温度扫描 + 磁场扫描 + 电流采集 | 温控器 + 电磁铁 + 皮安表 + 电机 | 温度范围: 10K-300K, 磁场范围: -1T~1T |
| **铁磁共振测量** | 频率扫描 + 磁场扫描 + 信号采集 | 信号源 + 电磁铁 + 频谱仪 | 频率范围: 1GHz-10GHz |
| **压电响应测量** | 电压扫描 + 位移采集 | 压电控制器 + 位移传感器 | 电压范围: -100V~100V |
| **温度特性测量** | 温度阶梯变化 + 多参数采集 | 温控器 + 皮安表 + 电压源 | 温度精度: 0.1K |

---

## 设计原则

1. **安全性优先**：所有设备控制操作必须包含参数校验、限位检查、异常兜底逻辑
2. **可追溯性**：所有流程执行操作必须记录完整日志，支持执行过程回放
3. **可恢复性**：流程执行中断后支持断点续存、状态恢复
4. **可扩展性**：节点类型、执行器、异常处理策略支持插件化扩展
5. **高性能**：支持大规模数据处理、高频状态更新、并行节点执行

---

## 文档结构说明

### 流程定义 (workflow-definition.md)

详见 [workflow-definition.md](./workflow-definition.md)，包含：

- **模板数据结构** - **FlowTemplate**、**FlowTemplateMetadata**完整定义
- **流程节点结构** - **FlowNodeBase**基类与各节点类型数据结构
- **节点连接结构** - **FlowEdge**边数据结构定义
- **参数配置结构** - 全局配置、执行约束、数据存储、安全配置
- **模板存储结构** - SQLite数据库表结构设计
- **节点类型详解** - **DeviceControlNode**、**ConditionNode**、**LoopNode**等

### 流程执行 (workflow-execution.md)

详见 [workflow-execution.md](./workflow-execution.md)，包含：

- **执行引擎架构** - **FlowExecutionEngine**核心组件设计
- **流程解析器** - **FlowParser**模板解析、拓扑排序、循环依赖检测
- **节点调度器** - **NodeScheduler**优先级调度、并发控制、重试机制
- **状态管理器** - **StateManager**状态持久化、状态恢复、检查点管理
- **变量管理器** - **VariableManager**变量定义、作用域管理、类型检查
- **异常处理机制** - **FlowException**异常类型定义、处理策略、回滚机制

---

## 快速开始

### 1. 创建流程模板

```python
from backend.schemas.flow_template import (
    FlowTemplate,
    FlowTemplateMetadata,
    FlowTemplateCategory,
)

template = FlowTemplate(
    metadata=FlowTemplateMetadata(
        template_name="磁电阻测量流程",
        category=FlowTemplateCategory.MAGNETIC,
    ),
    nodes=[
        {
            "node_id": "node_001",
            "node_type": "device_control",
            "node_name": "初始化设备",
            "device_type": "motor",
            "device_id": "stepper_01",
            "action": "initialize",
        }
    ],
    edges=[],
)

is_valid, errors = template.validate()
```

### 2. 启动流程执行

```python
from backend.services.flow_engine import FlowExecutionEngine

engine = FlowExecutionEngine(device_manager=device_manager)

execution_id = await engine.start_execution(
    template=template,
    initial_variables={"temperature": 300}
)

print(f"执行ID: {execution_id}")
```

### 3. 监控执行状态

```python
state = await engine.state_manager.get_state(execution_id)

print(f"状态: {state.status.value}")
print(f"进度: {state.progress:.1f}%")
print(f"当前节点: {state.current_node_id}")
```

---

## 安全约束

- 所有设备控制相关代码必须包含异常兜底逻辑、参数合法性校验
- **急停**相关代码必须保障最高执行优先级
- 高危操作必须包含二次校验、日志审计逻辑
- 流程执行失败时必须触发安全回滚机制

---

## 关联上下文

- → 关联：[流程定义](./workflow-definition.md) - 模板结构与节点类型定义
- → 关联：[流程执行](./workflow-execution.md) - 执行引擎与异常处理机制
- → 关联：[多设备协同](../README.md) - 多设备协同控制概述
- → 关联：[时序同步机制](../timing-sync/README.md) - 时序同步控制
- → 关联：[设备互锁保护](../interlock-protection/README.md) - 互锁保护机制
- → 关联：[硬件抽象层](../../04-核心模块/硬件抽象层.md) - 设备统一抽象接口

---

## 版本历史

| 版本 | 日期 | 修改内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，从原大文件拆分创建 | Agent |
| v2.0.0 | 2026-03-28 | 优化元数据、加粗关键术语、增补关联上下文 | Agent |
