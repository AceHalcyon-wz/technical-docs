# 科研数据安全模块

## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#数据安全 #HDF5 #备份 #恢复 #校验 #完整性 #分块存储 #压缩算法
- 关联模块：HDF5存储、备份服务、校验服务、恢复服务
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 模块概述

**科研数据安全模块** 为 **CAUC-SEP平台** 提供完整的数据安全保障能力，涵盖 **数据分块存储**、**自动备份**、**损坏恢复**、**完整性校验** 等核心功能，确保实验数据的安全性、完整性和可恢复性。

### 核心特性

| 特性 | 说明 | 实现技术 | 精度要求 |
|------|------|----------|----------|
| **分块存储** | **HDF5分块压缩存储**，支持增量写入 | h5py, 分块压缩 | 分块大小误差 < 5% |
| **自动备份** | 定时备份、增量备份、多副本存储 | APScheduler, 文件复制 | **RPO** < 1小时 |
| **损坏恢复** | 数据校验、损坏检测、自动恢复 | 校验和、冗余备份 | **RTO** < 10分钟 |
| **完整性校验** | **SHA256校验和**、实时校验、定期校验 | hashlib | 误报率 < 0.01% |

---

## 文档索引

| 文档 | 说明 | 行数 |
|------|------|------|
| [**HDF5分块存储**](./hdf5-storage.md) | **HDF5分块存储机制**、**压缩算法**、**元数据管理** | ~1000 |
| [**数据备份**](./backup.md) | **增量备份**、**全量备份**、**备份验证** | ~900 |
| [**恢复与校验**](./recovery-checksum.md) | **损坏检测**、**数据恢复**、**校验和计算**、**定期校验**、**异常告警** | ~1700 |

---

## 数据安全架构

```
科研数据安全体系
├── 数据存储层
│   ├── HDF5分块存储
│   │   ├── 自动分块策略
│   │   ├── 多级压缩
│   │   └── 增量写入
│   ├── 压缩编码
│   │   ├── gzip (通用)
│   │   ├── lzf (高速)
│   │   └── szip (科学数据)
│   └── 元数据管理
│       ├── 实验元数据
│       ├── 设备配置
│       └── 校验信息
├── 备份保障层
│   ├── 定时全量备份
│   │   ├── 每日全量备份
│   │   ├── 压缩存储
│   │   └── 校验验证
│   ├── 增量备份
│   │   ├── 每小时增量
│   │   ├── 文件变更追踪
│   │   └── 差异压缩
│   └── 远程备份
│       ├── SFTP传输
│       ├── 加密传输
│       └── 异地容灾
├── 恢复保障层
│   ├── 损坏检测
│   │   ├── 文件完整性
│   │   ├── 数据集完整性
│   │   └── 校验和验证
│   ├── 自动恢复
│   │   ├── 备份查找
│   │   ├── 自动还原
│   │   └── 恢复验证
│   └── 手动恢复
│       ├── 备份选择
│       ├── 部分恢复
│       └── 恢复日志
├── 校验保障层
│   ├── 实时校验
│   │   ├── 写入校验
│   │   ├── 校验和存储
│   │   └── 异常拦截
│   ├── 定期校验
│   │   ├── 每日校验
│   │   ├── 全量扫描
│   │   └── 报告生成
│   └── 校验报告
│       ├── 详细报告
│       ├── 异常统计
│       └── 趋势分析
└── 安全管理层
    ├── 访问控制
    │   ├── 权限管理
    │   ├── 操作审计
    │   └── 敏感数据脱敏
    ├── 操作审计
    │   ├── 操作日志
    │   ├── 变更追踪
    │   └── 审计报告
    └── 安全策略
        ├── 备份策略
        ├── 保留策略
        └── 清理策略
```

---

## 数据安全原则

1. **数据优先原则**：实验数据是科研工作的核心资产，必须优先保障数据安全
2. **多重备份原则**：重要数据必须保留多个备份副本，防止单点故障
3. **实时校验原则**：数据写入时必须进行 **完整性校验**，及时发现损坏
4. **快速恢复原则**：数据损坏时必须能够快速恢复，最小化数据丢失
5. **精度优先原则**：所有校验、备份、恢复操作必须保证数据精度无损

---

## 核心模块说明

### 1. HDF5分块存储模块

**文档**: [hdf5-storage.md](./hdf5-storage.md)

**功能范围**:
- **分块策略** 计算与优化
- **压缩算法** 选择与配置
- **元数据管理** 规范
- **增量写入** 实现

**关键类**:
- `HDF5ChunkStrategy`: **分块策略计算器**
- `HDF5ChunkedWriter`: **分块写入器**
- `CompressionConfig`: **压缩配置**
- `HDF5MetadataManager`: **元数据管理器**

### 2. 数据备份模块

**文档**: [backup.md](./backup.md)

**功能范围**:
- **增量备份** 策略与实现
- **全量备份** 策略与实现
- **备份验证** 服务

**关键类**:
- `IncrementalBackupService`: **增量备份服务**
- `FullBackupService`: **全量备份服务**
- `BackupVerificationService`: **备份验证服务**

### 3. 恢复与校验模块

**文档**: [recovery-checksum.md](./recovery-checksum.md)

**功能范围**:
- **数据校验** 服务
- **损坏检测** 服务
- **数据恢复** 服务
- **校验和计算** 服务
- **定期校验** 服务
- **异常告警** 服务

**关键类**:
- `DataVerificationService`: **数据校验服务**
- `CorruptionDetector`: **损坏检测器**
- `DataRecoveryService`: **数据恢复服务**
- `ChecksumService`: **校验和计算服务**
- `PeriodicVerificationService`: **定期校验服务**
- `ChecksumAlertService`: **告警服务**

---

## 快速开始

### HDF5分块存储示例

```python
from backend.storage.hdf5_chunked_writer import HDF5ChunkedWriter
import numpy as np

writer = HDF5ChunkedWriter(
    filepath="experiment.h5",
    dataset_name="measurement/field",
    dtype=np.float64,
    compression="gzip",
    compression_level=4
)

for i in range(10):
    data = np.random.randn(1000)
    writer.append(data)

writer.close()
```

### 数据备份示例

```python
from backend.services.backup.full_backup import FullBackupService, FullBackupConfig
from pathlib import Path

config = FullBackupConfig(
    backup_dir="backups/full",
    compress=True,
    verify_after_backup=True
)

service = FullBackupService(config)
backup_path = service.execute_backup(
    [Path("data/experiments")],
    "BACKUP_FULL_20260328"
)
```

---

## 相关文档

- [实验全生命周期管理](../实验全生命周期管理.md)
- [长时程无人值守实验](../长时程无人值守实验.md)
- [数据库设计](../../05-数据库设计/存储方案.md)
- [监控告警](../../10-部署运维/监控告警.md)

---

## 关联上下文

### 上游依赖
- **数据采集层**：提供实验数据流，详见 [数据采集流程](file:///d:/cauc-sep/docs/technical-docs/04-核心模块/数据采集流程.md)
- **实验管理层**：提供实验元数据，详见 [实验全生命周期管理](file:///d:/cauc-sep/docs/technical-docs/15-research-capabilities/experiment-lifecycle/README.md)
- **设备控制层**：提供设备配置信息，详见 [设备控制API](file:///d:/cauc-sep/docs/technical-docs/07-API参考/设备控制API.md)

### 下游应用
- **数据分析层**：消费存储的实验数据，详见 [数据分析引擎](file:///d:/cauc-sep/docs/technical-docs/04-核心模块/数据分析引擎.md)
- **实验报告生成**：读取存储数据生成报告，详见 [实验报告生成](file:///d:/cauc-sep/docs/technical-docs/04-核心模块/实验报告生成.md)
- **监控告警系统**：接收校验异常告警，详见 [监控告警](file:///d:/cauc-sep/docs/technical-docs/10-部署运维/监控告警.md)

### 相关技能
- `cauc-sep-data-lifecycle`：实验生命周期管理技能，包含数据版本控制
- `cauc-sep-safety-guard`：安全防护技能，包含数据完整性校验

---

## 版本信息

| 项目 | 版本 |
|------|------|
| 文档版本 | v2.1.0 |
| 最后更新 | 2026-03-28 |
| 维护团队 | CAUC-SEP 开发团队 |
| 技术栈 | h5py 3.10+, Pydantic 2.5+, APScheduler 3.10+ |

---

## 更新日志

| 版本 | 日期 | 说明 |
|------|------|------|
| v2.1.0 | 2026-03-28 | 增补元数据块、加粗核心术语、添加关联上下文 |
| v2.0.0 | 2026-03-28 | 初始版本，建立科研数据安全文档框架 |
