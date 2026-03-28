# 长时程无人值守实验

## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#无人值守实验 #异常处理 #远程监控 #断点续存 #自动保存 #WebSocket #邮件通知 #短信告警
- 关联模块：异常处理、监控服务、快照管理、自动保存
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 模块概述

**长时程无人值守实验模块** 为 **CAUC-SEP平台** 提供自动化实验执行能力，支持连续运行72小时以上的无人值守实验，具备完善的 **异常分级处理**、**远程监控**、**断点续存** 和 **数据安全保障** 机制。

### 核心特性

| 特性 | 说明 | 实现技术 |
|------|------|----------|
| **异常分级处理** | **预警级告警**、**报警级降额**、**致命级停机** 三级处理 | 异常分类、自动降额、安全停机 |
| **远程监控** | **WebSocket实时推送**、**邮件通知**、**短信告警** | WebSocket、SMTP、SMS API |
| **断点续存** | **数据缓存**、**断点恢复**、**完整性校验** | 状态快照、HDF5增量写入、SHA256校验 |
| **自动保存** | **实验状态保存**、**设备状态保存**、**数据备份** | 异步写入、多级备份、版本管理 |

### 应用场景

```
长时程无人值守实验场景
├── 温度依赖性测量
│   ├── 变温磁滞回线测量 (4K-400K, 72小时+)
│   ├── 变温电阻测量 (自动升降温)
│   └── 热处理工艺 (恒温保持)
├── 时间依赖性测量
│   ├── 磁弛豫测量 (长时间衰减曲线)
│   ├── 老化效应研究 (数天连续监测)
│   └── 长期稳定性测试 (设备耐久性)
├── 参数扫描测量
│   ├── 多样品批量测量 (自动换样)
│   ├── 多参数组合扫描 (正交实验)
│   └── 自动化表征流程 (全流程无人值守)
└── 特殊环境测量
    ├── 夜间无人值守 (自动异常处理)
    ├── 周末连续实验 (远程监控告警)
    └── 远程实验室操作 (云端监控)
```

### 系统架构

```
长时程无人值守实验系统架构
├── 任务调度层
│   ├── APScheduler定时任务
│   ├── 实验队列管理
│   └── 任务优先级调度
├── 异常处理层
│   ├── 预警级告警处理 (INFO/WARNING)
│   ├── 报警级降额处理 (ERROR)
│   └── 致命级停机处理 (CRITICAL/FATAL)
├── 监控告警层
│   ├── WebSocket实时推送 (100ms刷新)
│   ├── 邮件通知服务 (SMTP)
│   └── 短信告警服务 (SMS API)
├── 数据保障层
│   ├── 数据缓存 (内存缓冲)
│   ├── 断点恢复 (快照机制)
│   └── 完整性校验 (SHA256)
├── 自动保存层
│   ├── 实验状态保存 (SQLite)
│   ├── 设备状态保存 (快照)
│   └── 数据备份 (多级备份)
└── 安全兜底层
    ├── 硬件急停 (最高优先级)
    ├── 安全停机 (降额停机)
    └── 异常日志审计 (完整记录)
```

---

## 文档索引

本模块文档按功能划分为以下子文档：

| 文档 | 说明 | 主要内容 |
|------|------|---------|
| [自动监控与异常处理](./auto-monitoring.md) | **异常分级处理机制** | **预警级**/**报警级**/**致命级** 处理流程 |
| [远程监控与控制](./remote-control.md) | **远程监控服务** | **WebSocket推送**、**邮件通知**、**短信告警** |
| [数据缓存机制](./data-cache.md) | **数据缓存与存储** | **内存缓冲**、**增量存储**、**完整性校验** |
| [断点恢复机制](./snapshot-recovery.md) | **断点恢复与自动保存** | **实验快照**、**状态恢复**、**自动保存** |

### 文档导航

#### 1. 自动监控与异常处理 ([auto-monitoring.md](./auto-monitoring.md))

- **异常等级定义**: 三级异常分类体系（**预警级**、**报警级**、**致命级**）
- **预警级告警处理**: 自动重试、告警通知、不影响实验运行
- **报警级降额处理**: 降额运行、暂停实验、自动恢复
- **致命级停机处理**: 紧急停机、数据保存、实验锁定
- **统一异常处理器**: 分级处理、异常统计

#### 2. 远程监控与控制 ([remote-control.md](./remote-control.md))

- **WebSocket实时推送**: 实验状态、监控指标实时推送
- **邮件通知服务**: SMTP邮件发送、模板渲染
- **短信告警服务**: 阿里云/腾讯云短信API、频率限制
- **统一告警服务**: 多渠道告警整合

#### 3. 数据缓存机制 ([data-cache.md](./data-cache.md))

- **内存数据缓存**: 数据缓冲区、快速写入
- **数据缓存服务**: 自动刷新、批量写入
- **完整性校验机制**: SHA256校验、HDF5完整性验证
- **增量数据存储**: HDF5增量写入、压缩存储

#### 4. 断点恢复机制 ([snapshot-recovery.md](./snapshot-recovery.md))

- **实验快照模型**: 快照数据结构、状态模型
- **快照管理服务**: 快照创建、加载、校验
- **实验恢复服务**: 断点恢复、状态恢复
- **异常自动保存机制**: 自动保存服务、备份策略

---

## 快速开始

### 核心依赖

```python
from backend.handlers.exception import (
    UnifiedExceptionHandler,
    ExperimentException,
    ExceptionLevel,
    ExceptionCategory
)
from backend.services.monitoring import (
    MonitoringWebSocketService,
    EmailAlertService,
    SmsAlertService,
    UnifiedAlertService
)
from backend.core.snapshot import (
    SnapshotService,
    ExperimentRecoveryService
)
from backend.core.storage import (
    DataBuffer,
    DataCacheService,
    IncrementalDataStorage
)
from backend.core.auto_save import (
    AutoSaveService,
    ExperimentStateService,
    DeviceStateManager,
    DataBackupService
)
```

### 典型应用场景

| 场景 | 温度范围 | 磁场范围 | 预计时长 | 数据量 |
|------|---------|---------|---------|--------|
| 变温磁滞回线测量 | 4K-400K | -1T~1T | 72小时+ | ~500MB |
| 变温电阻测量 | 10K-300K | - | 24小时 | ~100MB |
| 磁弛豫测量 | 恒温 | 固定磁场 | 48小时 | ~200MB |

---

## 性能指标

| 指标 | 目标值 | 说明 |
|------|--------|------|
| 最大连续运行时间 | ≥ 72小时 | 支持长时程实验 |
| 数据缓存刷新间隔 | ≤ 10秒 | 自动刷新机制 |
| 快照创建时间 | ≤ 1秒 | 完整状态保存 |
| 断点恢复时间 | ≤ 30秒 | 从快照恢复 |
| 数据完整性校验 | 100% | SHA256校验 |
| 异常响应时间 | ≤ 100ms | 分级处理 |

---

## 安全约束

- 所有设备操作必须包含异常处理和兜底逻辑
- **急停** 相关代码必须保障最高执行优先级
- 高危操作必须包含二次校验、日志审计逻辑
- 数据必须支持断点续存和完整性校验

---

## 相关文档

- [实验全生命周期管理](file:///d:/cauc-sep/docs/technical-docs/15-research-capabilities/experiment-lifecycle/README.md)
- [科研数据安全](file:///d:/cauc-sep/docs/technical-docs/15-research-capabilities/data-security/README.md)
- [监控告警](file:///d:/cauc-sep/docs/technical-docs/10-部署运维/监控告警.md)
- [WebSocket协议](file:///d:/cauc-sep/docs/technical-docs/06-通信协议/WebSocket协议.md)
- [异常处理机制](file:///d:/cauc-sep/docs/technical-docs/13-security-protection/exception-handling/)

---

## 关联上下文

### 上游依赖
- **设备控制层**：提供设备操作能力，详见 [设备控制API](file:///d:/cauc-sep/docs/technical-docs/07-API参考/设备控制API.md)
- **数据采集层**：提供实时数据流，详见 [数据采集流程](file:///d:/cauc-sep/docs/technical-docs/04-核心模块/数据采集流程.md)
- **安全保护层**：提供急停与安全机制，详见 [安全保护机制](file:///d:/cauc-sep/docs/technical-docs/13-security-protection/README.md)

### 下游应用
- **实验生命周期管理**：实验元数据与版本控制，详见 [实验全生命周期管理](file:///d:/cauc-sep/docs/technical-docs/15-research-capabilities/experiment-lifecycle/README.md)
- **数据安全模块**：数据备份与恢复，详见 [科研数据安全](file:///d:/cauc-sep/docs/technical-docs/15-research-capabilities/data-security/README.md)
- **前端监控面板**：实时监控界面，详见 [前端架构设计](file:///d:/cauc-sep/docs/technical-docs/03-架构设计/前端架构设计.md)

### 相关技能
- `cauc-sep-safety-guard`：安全防护与异常处理技能
- `cauc-sep-data-lifecycle`：实验生命周期管理技能

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v2.1.0 | 2026-03-28 | 增补元数据块、加粗核心术语、添加关联上下文 | Agent |
| v2.0.0 | 2026-03-28 | 更新文档索引，优化模块结构 | Agent |
| v1.0.0 | 2026-03-28 | 初始版本 | Tech Writer Agent |

---

*CAUC-SEP 自旋电子器件实验平台 | 科研能力*  
*版本 0.3.0 | (c) 2025-2026 版权所有*
