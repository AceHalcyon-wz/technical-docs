# 数据存储方案设计规范

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#数据库设计 #存储架构 #SQLite #HDF5 #数据备份 #数据恢复 #混合存储
- 关联模块：[HDF5数据存储方案](./hdf5-storage.md)、[SQLite性能优化](./sqlite-performance.md)、[SQLite并发控制](./sqlite-concurrency.md)、[数据模型](../data-model/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

<!--
文件名: README.md
路径: docs/technical-docs/05-database-design/storage/README.md
功能: CAUC-SEP项目数据存储方案概述与索引
关键词: 存储架构, SQLite, HDF5, 数据备份, 数据恢复
作者: CAUC-SEP开发团队
创建日期: 2026-03-15
更新日期: 2026-03-28
版本: v2.0
-->

> **文档版本**: v2.0
> **最后更新**: 2026-03-28
> **维护者**: CAUC-SEP 开发团队

## 概述

CAUC-SEP 自旋电子器件实验平台采用**混合存储架构**，结合 **SQLite关系型数据库**和**HDF5科学数据格式**，实现元数据管理与时序数据存储的分离，确保系统在单文件部署模式下的高效运行。

### 存储架构概览

```
CAUC-SEP 存储架构
├── 元数据存储 (SQLite)
│   ├── 用户信息
│   ├── 设备配置
│   ├── 实验记录
│   └── 操作日志
├── 时序数据存储 (SQLite + HDF5)
│   ├── 热数据 (内存缓冲)
│   ├── 温数据 (SQLite)
│   └── 冷数据 (HDF5压缩归档)
└── 文件存储
    ├── 实验数据导出 (CSV/JSON)
    ├── 配置文件 (YAML/JSON)
    └── 日志文件 (文本)
```

### 存储选型依据

| 存储类型 | 技术选型 | 选型依据 | 适用场景 |
|----------|----------|----------|----------|
| **元数据** | **SQLite** | 零配置、单文件部署、事务支持 | 用户、设备、实验配置 |
| **时序数据** | **SQLite + HDF5** | 高效压缩、科学计算支持、大数据量处理 | 实验采集数据 |
| **配置文件** | **YAML/JSON** | 人类可读、易于编辑、跨平台兼容 | 系统配置、实验模板 |
| **日志文件** | 文本格式 | 简单可靠、易于排查问题 | 运行日志、审计日志 |

### 技术栈约束

| 组件 | 版本要求 | 说明 |
|------|----------|------|
| **HDF5** | >= 1.14.0 | 高性能科学数据格式 |
| **h5py** | >= 3.10.0 | Python HDF5接口 |
| **NumPy** | >= 1.26.0 | 数值计算基础库 |
| **SQLite** | >= 3.35.0 | 嵌入式关系数据库 |

---

## 文档索引

本存储方案文档拆分为以下四个部分：

### 1. [HDF5数据存储方案](./hdf5-storage.md)

详细说明**HDF5科学数据格式**的使用规范，包括：

- **HDF5文件结构规范**
- **分块存储策略**
- **压缩配置**
- **元数据管理**
- **数据读写接口**

**适用场景**: 大规模时序数据存储、实验数据归档、科学计算数据管理

### 2. [SQLite性能优化](./sqlite-performance.md)

详细说明**SQLite数据库性能优化**策略，包括：

- **数据归档策略与流程**
- **数据备份机制**
- **数据恢复流程**
- **完整性校验**
- **性能优化配置**

**适用场景**: 元数据管理、配置存储、中小规模时序数据缓存

### 3. [SQLite并发控制](./sqlite-concurrency.md)

详细说明**SQLite数据库并发控制**机制，包括：

- **WAL模式配置**
- **并发读写策略**
- **锁机制管理**
- **事务隔离级别**
- **死锁检测与处理**

**适用场景**: 多线程访问、高并发场景、实时数据采集

---

## 快速导航

### 按功能模块

| 功能模块 | 文档位置 | 说明 |
|----------|----------|------|
| **HDF5文件结构** | [hdf5-storage.md#21-hdf5存储概述](./hdf5-storage.md#21-hdf5存储概述) | 文件组织结构规范 |
| **分块存储** | [hdf5-storage.md#23-分块存储规范](./hdf5-storage.md#23-分块存储规范) | 大数据分块策略 |
| **压缩配置** | [hdf5-storage.md#24-压缩规范](./hdf5-storage.md#24-压缩规范) | 压缩算法选择 |
| **数据归档** | [sqlite-performance.md#3-实验数据归档规范](./sqlite-performance.md#3-实验数据归档规范) | 归档触发与流程 |
| **数据备份** | [sqlite-performance.md#4-数据备份策略](./sqlite-performance.md#4-数据备份策略) | 备份类型与实现 |
| **数据恢复** | [sqlite-performance.md#5-数据恢复流程](./sqlite-performance.md#5-数据恢复流程) | 恢复策略与流程 |

### 按开发场景

| 开发场景 | 推荐阅读 |
|----------|----------|
| 新增实验数据存储 | [HDF5文件结构规范](./hdf5-storage.md#22-hdf5文件结构规范) |
| 优化大数据读写性能 | [分块存储规范](./hdf5-storage.md#23-分块存储规范) |
| 实现自动归档 | [归档策略](./sqlite-performance.md#31-归档策略) |
| 配置定时备份 | [备份配置](./sqlite-performance.md#41-备份类型) |
| 数据损坏恢复 | [恢复流程](./sqlite-performance.md#52-数据恢复流程) |

---

## 配置参数速查

```yaml
# HDF5存储配置
hdf5:
  compression: gzip
  compression_level: 4
  chunk_size: 10000
  shuffle: true
  fletcher32: true

# 归档配置
archive:
  retention_days: 365
  auto_archive: true
  archive_schedule: "0 3 * * *"  # 每天凌晨3点
  compression: gzip
  verify_integrity: true

# 备份配置
backup:
  full:
    schedule: "0 2 * * *"  # 每天凌晨2点
    retention_days: 30
    compress: true
    verify: true
  incremental:
    schedule: "0 * * * *"  # 每小时
    retention_days: 7
    compress: true
    verify: true
  differential:
    schedule: "0 3 * * 0"  # 每周日凌晨3点
    retention_days: 14
    compress: true
    verify: true

# 恢复配置
recovery:
  auto_verify: true
  max_retry_count: 3
  backup_selection: latest  # latest/earliest/manual
```

---

## 性能基准

| 操作 | 数据量 | 耗时 | 说明 |
|------|--------|------|------|
| **HDF5写入** | 100万条 | 2.5s | 压缩级别4 |
| **HDF5读取** | 100万条 | 0.8s | 分块读取 |
| **全量备份** | 1GB | 15s | 压缩备份 |
| **增量备份** | 10MB | 0.5s | 压缩备份 |
| **数据恢复** | 1GB | 20s | 含验证 |

---

## 相关文档

- [数据模型](file:///d:/cauc-sep/docs/technical-docs/05-数据库设计/数据模型.md) - 数据模型设计
- [后端架构](file:///d:/cauc-sep/docs/technical-docs/03-系统架构/后端架构.md) - 后端系统架构
- [数据流设计](file:///d:/cauc-sep/docs/technical-docs/03-系统架构/数据流设计.md) - 数据流转设计

---

## 关联上下文
→ 关联：数据模型-缓存机制设计
→ 关联：SQLite并发控制-WAL模式配置
→ 关联：后端架构-数据库层设计
→ 关联：数据流设计-时序数据处理

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本 |
| v2.0.0 | 2026-03-28 | Agent | 完善元数据规范，添加版本历史 |

---

> **文档维护**: 本文档随项目迭代持续更新，如有疑问请联系开发团队。
