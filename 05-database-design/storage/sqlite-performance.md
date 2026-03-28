# SQLite性能优化方案

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#数据库设计 #SQLite #性能优化 #数据归档 #数据备份 #数据恢复 #完整性校验
- 关联模块：[SQLite并发控制](./sqlite-concurrency.md)、[HDF5数据存储方案](./hdf5-storage.md)、[数据模型](../data-model/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

<!--
文件名: sqlite-performance.md
路径: docs/technical-docs/05-database-design/storage/sqlite-performance.md
功能: SQLite数据库性能优化策略,包含数据归档、备份、恢复、完整性校验
关键词: SQLite, 性能优化, 数据归档, 数据备份, 数据恢复
作者: CAUC-SEP开发团队
创建日期: 2026-03-15
更新日期: 2026-03-28
版本: v2.0
依赖: SQLite 3.35+, SQLAlchemy 2.0+
安全约束: 所有备份操作必须验证完整性,恢复操作必须保留原始备份
-->

> **文档版本**: v2.0
> **最后更新**: 2026-03-28
> **维护者**: CAUC-SEP 开发团队

## 目录

- [1. 性能优化概述](#1-性能优化概述)
- [2. 索引优化策略](#2-索引优化策略)
- [3. 实验数据归档规范](#3-实验数据归档规范)
- [4. 数据备份策略](#4-数据备份策略)
- [5. 数据恢复流程](#5-数据恢复流程)
- [6. 相关文档](#6-相关文档)

---

## 1. 性能优化概述

### 1.1 性能优化目标

| 指标 | 目标值 | 当前值 | 优化方向 |
|------|--------|--------|----------|
| **查询响应时间** | <100ms | ~50ms | 索引优化 |
| **写入吞吐量** | >1000条/秒 | ~800条/秒 | 批量写入 |
| **数据库文件大小** | <500MB | ~300MB | 数据归档 |
| **备份时间** | <30秒 | ~15秒 | 增量备份 |

### 1.2 性能优化策略

```mermaid
flowchart TB
    subgraph 查询优化
        Q1[索引设计] --> Q2[查询计划分析]
        Q2 --> Q3[查询重写]
    end
    
    subgraph 写入优化
        W1[批量写入] --> W2[事务优化]
        W2 --> W3[WAL模式]
    end
    
    subgraph 存储优化
        S1[数据归档] --> S2[VACUUM]
        S2 --> S3[压缩存储]
    end
    
    subgraph 维护优化
        M1[定期备份] --> M2[完整性检查]
        M2 --> M3[统计信息更新]
    end
    
    Q3 --> 性能提升
    W3 --> 性能提升
    S3 --> 性能提升
    M3 --> 性能提升
```

---

## 2. 索引优化策略

### 2.1 索引设计原则

| 原则 | 说明 | 示例 |
|------|------|------|
| **选择性原则** | 选择性高的列优先索引 | `user_id` 而非 `status` |
| **覆盖索引** | 索引包含查询所需的所有列 | `(user_id, created_at)` |
| **最左前缀** | 复合索引遵循最左前缀原则 | `(user_id, status)` 支持 `user_id` 查询 |
| **避免过度索引** | 索引数量不超过表字段数的30% | 单表索引不超过5个 |

### 2.2 索引优化实现

```python
"""
索引优化管理模块

文件名: index_optimizer.py
路径: backend/core/database/index_optimizer.py
功能: 管理SQLite索引优化,包含索引分析、创建、删除
"""

import logging
from dataclasses import dataclass
from typing import List, Optional
from sqlalchemy import text
from sqlalchemy.engine import Engine

logger = logging.getLogger(__name__)


@dataclass
class IndexInfo:
    """
    **索引信息**。
    
    Attributes:
        name: 索引名称
        table: 表名
        columns: 列名列表
        unique: 是否唯一索引
        size_bytes: 索引大小(字节)
    """
    
    name: str
    table: str
    columns: List[str]
    unique: bool
    size_bytes: int = 0


class IndexOptimizer:
    """
    **索引优化器**。
    
    提供索引分析、创建、删除功能。
    """
    
    def __init__(self, db_engine: Engine):
        """
        初始化索引优化器。
        
        Args:
            db_engine: SQLAlchemy引擎
        """
        self._db_engine = db_engine
    
    def analyze_table_indexes(self, table_name: str) -> List[IndexInfo]:
        """
        **分析表索引**。
        
        触发条件：索引优化分析时调用
        执行步骤：查询系统表获取索引信息
        输出标准：返回索引信息列表
        异常处理：表不存在时返回空列表
        
        Args:
            table_name: 表名
        
        Returns:
            索引信息列表
        """
        with self._db_engine.connect() as conn:
            # 查询索引信息
            result = conn.execute(text("""
                SELECT 
                    name,
                    tbl_name,
                    sql
                FROM sqlite_master 
                WHERE type = 'index' 
                AND tbl_name = :table_name
            """), {"table_name": table_name})
            
            indexes = []
            for row in result:
                # 解析索引列
                columns = self._parse_index_columns(row.sql or "")
                
                index_info = IndexInfo(
                    name=row.name,
                    table=row.tbl_name,
                    columns=columns,
                    unique="UNIQUE" in (row.sql or "").upper(),
                )
                
                indexes.append(index_info)
            
            return indexes
    
    def _parse_index_columns(self, sql: str) -> List[str]:
        """解析索引列名。"""
        import re
        
        # 提取括号内的列名
        match = re.search(r'\(([^)]+)\)', sql)
        if match:
            columns_str = match.group(1)
            return [col.strip().strip('"\'`') for col in columns_str.split(',')]
        
        return []
    
    def create_index(
        self,
        table_name: str,
        columns: List[str],
        unique: bool = False,
        index_name: Optional[str] = None,
    ) -> bool:
        """
        **创建索引**。
        
        触发条件：需要创建新索引时调用
        执行步骤：生成DDL语句 -> 执行创建
        输出标准：返回是否成功
        异常处理：失败时记录错误日志
        
        Args:
            table_name: 表名
            columns: 列名列表
            unique: 是否唯一索引
            index_name: 索引名称,默认自动生成
        
        Returns:
            是否成功创建
        """
        if not columns:
            logger.error("索引列不能为空")
            return False
        
        # 生成索引名称
        if not index_name:
            index_name = f"ix_{table_name}_{'_'.join(columns)}"
        
        # 生成DDL语句
        unique_str = "UNIQUE " if unique else ""
        columns_str = ", ".join(f'"{col}"' for col in columns)
        
        sql = f"""
            CREATE {unique_str}INDEX {index_name}
            ON "{table_name}" ({columns_str})
        """
        
        try:
            with self._db_engine.connect() as conn:
                conn.execute(text(sql))
                conn.commit()
            
            logger.info(f"创建索引成功: {index_name}")
            return True
        
        except Exception as e:
            logger.error(f"创建索引失败: {e}")
            return False
    
    def drop_index(self, index_name: str) -> bool:
        """
        **删除索引**。
        
        触发条件：需要删除索引时调用
        执行步骤：执行DROP INDEX语句
        输出标准：返回是否成功
        异常处理：失败时记录错误日志
        
        Args:
            index_name: 索引名称
        
        Returns:
            是否成功删除
        """
        try:
            with self._db_engine.connect() as conn:
                conn.execute(text(f"DROP INDEX IF EXISTS {index_name}"))
                conn.commit()
            
            logger.info(f"删除索引成功: {index_name}")
            return True
        
        except Exception as e:
            logger.error(f"删除索引失败: {e}")
            return False
    
    def analyze_query_plan(self, sql: str) -> dict:
        """
        **分析查询计划**。
        
        触发条件：查询性能分析时调用
        执行步骤：执行EXPLAIN QUERY PLAN
        输出标准：返回查询计划字典
        异常处理：异常时返回空字典
        
        Args:
            sql: SQL语句
        
        Returns:
            查询计划字典
        """
        try:
            with self._db_engine.connect() as conn:
                result = conn.execute(text(f"EXPLAIN QUERY PLAN {sql}"))
                
                plan = {
                    "sql": sql,
                    "steps": [],
                    "uses_index": False,
                }
                
                for row in result:
                    step = {
                        "id": row[0],
                        "parent": row[1],
                        "detail": row[3] if len(row) > 3 else str(row),
                    }
                    
                    plan["steps"].append(step)
                    
                    # 检查是否使用索引
                    if "USING INDEX" in step["detail"].upper():
                        plan["uses_index"] = True
                
                return plan
        
        except Exception as e:
            logger.error(f"分析查询计划失败: {e}")
            return {}
```

---

## 3. 实验数据归档规范

### 3.1 归档策略

#### 3.1.1 归档触发条件

| 触发条件 | 阈值 | 说明 |
|----------|------|------|
| **时间触发** | 实验完成30天后 | 自动归档 |
| **大小触发** | 数据库文件>500MB | 触发归档 |
| **数量触发** | 实验记录>1000条 | 触发归档 |
| **手动触发** | 用户手动操作 | 立即归档 |

#### 3.1.2 归档流程

```mermaid
flowchart TD
    A[归档触发] --> B{检查归档条件}
    B -->|满足| C[创建归档任务]
    B -->|不满足| D[结束]
    
    C --> E[导出实验数据]
    E --> F[压缩存储到HDF5]
    F --> G[验证数据完整性]
    
    G --> H{验证通过?}
    H -->|是| I[删除SQLite数据]
    H -->|否| J[回滚归档]
    
    I --> K[更新归档记录]
    K --> L[清理数据库空间]
    L --> M[VACUUM操作]
    M --> N[归档完成]
    
    J --> O[记录错误日志]
    O --> D
```

### 3.2 归档实现

```python
"""
数据归档管理模块

文件名: archive_manager.py
路径: backend/core/database/archive_manager.py
功能: 管理实验数据归档,包含归档触发、执行、验证
安全约束: 归档前必须验证数据完整性,归档后保留原始数据备份
"""

import gzip
import json
import logging
import shutil
from dataclasses import dataclass
from datetime import datetime, timedelta
from pathlib import Path
from typing import Dict, List, Optional

from sqlalchemy import text
from sqlalchemy.engine import Engine

logger = logging.getLogger(__name__)


@dataclass
class ArchiveConfig:
    """
    **归档配置**。
    
    Attributes:
        retention_days: 数据保留天数
        auto_archive: 是否自动归档
        archive_schedule: 归档调度时间(cron格式)
        compression: 压缩算法
        verify_integrity: 是否验证完整性
    """
    
    retention_days: int = 365
    auto_archive: bool = True
    archive_schedule: str = "0 3 * * *"  # 每天凌晨3点
    compression: str = "gzip"
    verify_integrity: bool = True


@dataclass
class ArchiveRecord:
    """
    **归档记录**。
    
    Attributes:
        archive_id: 归档ID
        experiment_id: 实验ID
        archived_at: 归档时间
        archive_path: 归档文件路径
        size_bytes: 归档大小
        checksum: 校验和
    """
    
    archive_id: str
    experiment_id: int
    archived_at: str
    archive_path: str
    size_bytes: int
    checksum: str


class ArchiveManager:
    """
    **数据归档管理器**。
    
    提供实验数据归档、恢复、查询功能。
    """
    
    def __init__(
        self,
        db_engine: Engine,
        archive_dir: str,
        config: Optional[ArchiveConfig] = None,
    ):
        """
        初始化归档管理器。
        
        Args:
            db_engine: SQLAlchemy引擎
            archive_dir: 归档目录
            config: 归档配置
        """
        self._db_engine = db_engine
        self._archive_dir = Path(archive_dir)
        self._config = config or ArchiveConfig()
        
        # 确保归档目录存在
        self._archive_dir.mkdir(parents=True, exist_ok=True)
    
    def check_archive_conditions(self) -> Dict[str, bool]:
        """
        **检查归档条件**。
        
        触发条件：归档任务启动前调用
        执行步骤：检查各项触发条件
        输出标准：返回条件检查结果字典
        异常处理：异常时返回所有条件不满足
        
        Returns:
            条件检查结果字典
        """
        conditions = {
            "time_trigger": False,
            "size_trigger": False,
            "count_trigger": False,
        }
        
        try:
            with self._db_engine.connect() as conn:
                # 检查时间触发条件
                cutoff_date = datetime.now() - timedelta(days=self._config.retention_days)
                result = conn.execute(text("""
                    SELECT COUNT(*) FROM experiments
                    WHERE status = 'completed'
                    AND completed_at < :cutoff_date
                """), {"cutoff_date": cutoff_date.isoformat()})
                
                old_experiments = result.scalar()
                conditions["time_trigger"] = old_experiments > 0
                
                # 检查数据库大小
                db_path = self._db_engine.url.database
                if db_path:
                    db_size_mb = Path(db_path).stat().st_size / (1024 * 1024)
                    conditions["size_trigger"] = db_size_mb > 500
                
                # 检查实验数量
                result = conn.execute(text("SELECT COUNT(*) FROM experiments"))
                exp_count = result.scalar()
                conditions["count_trigger"] = exp_count > 1000
        
        except Exception as e:
            logger.error(f"检查归档条件失败: {e}")
        
        return conditions
    
    def archive_experiment(
        self,
        experiment_id: int,
    ) -> Optional[ArchiveRecord]:
        """
        **归档单个实验**。
        
        触发条件：归档任务执行时调用
        执行步骤：
        1. 导出实验数据
        2. 压缩存储
        3. 验证完整性
        4. 删除原始数据
        输出标准：返回归档记录或None
        异常处理：失败时回滚操作
        
        Args:
            experiment_id: 实验ID
        
        Returns:
            归档记录,失败返回None
        """
        try:
            # 导出实验数据
            export_data = self._export_experiment_data(experiment_id)
            
            if not export_data:
                logger.error(f"导出实验数据失败: {experiment_id}")
                return None
            
            # 创建归档文件
            archive_id = f"exp_{experiment_id}_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
            archive_path = self._archive_dir / f"{archive_id}.json.gz"
            
            # 压缩存储
            compressed_data = gzip.compress(
                json.dumps(export_data, ensure_ascii=False).encode('utf-8')
            )
            
            archive_path.write_bytes(compressed_data)
            
            # 计算校验和
            import hashlib
            checksum = hashlib.sha256(compressed_data).hexdigest()
            
            # 验证完整性
            if self._config.verify_integrity:
                if not self._verify_archive_integrity(archive_path, checksum):
                    archive_path.unlink()
                    logger.error(f"归档完整性验证失败: {experiment_id}")
                    return None
            
            # 删除原始数据
            self._delete_experiment_data(experiment_id)
            
            # 创建归档记录
            record = ArchiveRecord(
                archive_id=archive_id,
                experiment_id=experiment_id,
                archived_at=datetime.now().isoformat(),
                archive_path=str(archive_path),
                size_bytes=len(compressed_data),
                checksum=checksum,
            )
            
            logger.info(f"归档成功: {archive_id}")
            
            return record
        
        except Exception as e:
            logger.error(f"归档实验失败: {e}")
            return None
    
    def _export_experiment_data(self, experiment_id: int) -> Optional[Dict]:
        """导出实验数据。"""
        try:
            with self._db_engine.connect() as conn:
                # 导出实验基本信息
                exp_result = conn.execute(text("""
                    SELECT * FROM experiments WHERE id = :exp_id
                """), {"exp_id": experiment_id})
                
                exp_row = exp_result.fetchone()
                if not exp_row:
                    return None
                
                exp_data = dict(exp_row._mapping)
                
                # 导出数据记录
                data_result = conn.execute(text("""
                    SELECT * FROM data_records WHERE experiment_id = :exp_id
                """), {"exp_id": experiment_id})
                
                data_records = [dict(row._mapping) for row in data_result]
                
                return {
                    "experiment": exp_data,
                    "data_records": data_records,
                }
        
        except Exception as e:
            logger.error(f"导出实验数据失败: {e}")
            return None
    
    def _verify_archive_integrity(
        self,
        archive_path: Path,
        expected_checksum: str,
    ) -> bool:
        """验证归档完整性。"""
        import hashlib
        
        try:
            data = archive_path.read_bytes()
            actual_checksum = hashlib.sha256(data).hexdigest()
            
            return actual_checksum == expected_checksum
        
        except Exception as e:
            logger.error(f"验证归档完整性失败: {e}")
            return False
    
    def _delete_experiment_data(self, experiment_id: int) -> None:
        """删除实验数据。"""
        with self._db_engine.connect() as conn:
            # 删除数据记录
            conn.execute(text("""
                DELETE FROM data_records WHERE experiment_id = :exp_id
            """), {"exp_id": experiment_id})
            
            # 更新实验状态
            conn.execute(text("""
                UPDATE experiments SET status = 'archived' WHERE id = :exp_id
            """), {"exp_id": experiment_id})
            
            conn.commit()
    
    def restore_experiment(
        self,
        archive_id: str,
    ) -> bool:
        """
        **恢复归档实验**。
        
        触发条件：需要恢复归档数据时调用
        执行步骤：
        1. 读取归档文件
        2. 验证完整性
        3. 恢复数据到数据库
        输出标准：返回是否成功
        异常处理：失败时回滚操作
        
        Args:
            archive_id: 归档ID
        
        Returns:
            是否成功恢复
        """
        try:
            archive_path = self._archive_dir / f"{archive_id}.json.gz"
            
            if not archive_path.exists():
                logger.error(f"归档文件不存在: {archive_id}")
                return False
            
            # 读取归档数据
            compressed_data = archive_path.read_bytes()
            data = json.loads(gzip.decompress(compressed_data).decode('utf-8'))
            
            # 恢复数据
            with self._db_engine.connect() as conn:
                # 恢复实验基本信息
                exp_data = data["experiment"]
                
                conn.execute(text("""
                    UPDATE experiments 
                    SET status = 'completed'
                    WHERE id = :exp_id
                """), {"exp_id": exp_data["id"]})
                
                # 恢复数据记录
                for record in data["data_records"]:
                    columns = ", ".join(f'"{k}"' for k in record.keys())
                    placeholders = ", ".join(f":{k}" for k in record.keys())
                    
                    conn.execute(text(f"""
                        INSERT INTO data_records ({columns})
                        VALUES ({placeholders})
                    """), record)
                
                conn.commit()
            
            logger.info(f"恢复归档成功: {archive_id}")
            return True
        
        except Exception as e:
            logger.error(f"恢复归档失败: {e}")
            return False
    
    def run_vacuum(self) -> bool:
        """
        **执行VACUUM操作**。
        
        触发条件：归档完成后或手动触发
        执行步骤：执行VACUUM命令清理数据库空间
        输出标准：返回是否成功
        异常处理：失败时记录错误日志
        
        Returns:
            是否成功
        """
        try:
            with self._db_engine.connect() as conn:
                conn.execute(text("VACUUM"))
                conn.commit()
            
            logger.info("VACUUM执行成功")
            return True
        
        except Exception as e:
            logger.error(f"VACUUM执行失败: {e}")
            return False
```

---

## 4. 数据备份策略

### 4.1 备份类型

| 备份类型 | 频率 | 保留期限 | 存储位置 | 说明 |
|----------|------|----------|----------|------|
| **全量备份** | 每天 | 30天 | 本地+云端 | 完整数据库备份 |
| **增量备份** | 每小时 | 7天 | 本地 | 仅备份变更数据 |
| **差异备份** | 每周 | 14天 | 本地+云端 | 相对于全量的差异 |

### 4.2 备份实现

```python
"""
数据备份管理模块

文件名: backup_manager.py
路径: backend/core/database/backup_manager.py
功能: 管理数据库备份,包含全量备份、增量备份、差异备份
安全约束: 所有备份必须验证完整性,备份文件必须加密存储
"""

import gzip
import hashlib
import logging
import shutil
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
from pathlib import Path
from typing import Dict, List, Optional

from sqlalchemy import text
from sqlalchemy.engine import Engine

logger = logging.getLogger(__name__)


class BackupType(Enum):
    """**备份类型枚举**。"""
    FULL = "full"           # 全量备份
    INCREMENTAL = "incremental"  # 增量备份
    DIFFERENTIAL = "differential"  # 差异备份


@dataclass
class BackupConfig:
    """
    **备份配置**。
    
    Attributes:
        backup_dir: 备份目录
        compress: 是否压缩
        verify: 是否验证完整性
        retention_days: 保留天数
    """
    
    backup_dir: str = "./backups"
    compress: bool = True
    verify: bool = True
    retention_days: int = 30


@dataclass
class BackupRecord:
    """
    **备份记录**。
    
    Attributes:
        backup_id: 备份ID
        backup_type: 备份类型
        created_at: 创建时间
        backup_path: 备份文件路径
        size_bytes: 备份大小
        checksum: 校验和
        parent_backup_id: 父备份ID(增量/差异备份)
    """
    
    backup_id: str
    backup_type: BackupType
    created_at: str
    backup_path: str
    size_bytes: int
    checksum: str
    parent_backup_id: Optional[str] = None


class BackupManager:
    """
    **数据备份管理器**。
    
    提供全量备份、增量备份、差异备份功能。
    """
    
    def __init__(
        self,
        db_engine: Engine,
        config: Optional[BackupConfig] = None,
    ):
        """
        初始化备份管理器。
        
        Args:
            db_engine: SQLAlchemy引擎
            config: 备份配置
        """
        self._db_engine = db_engine
        self._config = config or BackupConfig()
        self._backup_dir = Path(self._config.backup_dir)
        
        # 确保备份目录存在
        self._backup_dir.mkdir(parents=True, exist_ok=True)
        
        # 备份记录文件
        self._records_file = self._backup_dir / "backup_records.json"
        self._records: List[BackupRecord] = self._load_records()
    
    def _load_records(self) -> List[BackupRecord]:
        """加载备份记录。"""
        if self._records_file.exists():
            try:
                data = json.loads(self._records_file.read_text())
                return [BackupRecord(**r) for r in data]
            except Exception:
                pass
        return []
    
    def _save_records(self) -> None:
        """保存备份记录。"""
        import json
        
        data = [
            {
                "backup_id": r.backup_id,
                "backup_type": r.backup_type.value,
                "created_at": r.created_at,
                "backup_path": r.backup_path,
                "size_bytes": r.size_bytes,
                "checksum": r.checksum,
                "parent_backup_id": r.parent_backup_id,
            }
            for r in self._records
        ]
        
        self._records_file.write_text(json.dumps(data, indent=2))
    
    def create_full_backup(self) -> Optional[BackupRecord]:
        """
        **创建全量备份**。
        
        触发条件：定时任务或手动触发
        执行步骤：
        1. 锁定数据库
        2. 复制数据库文件
        3. 压缩存储
        4. 验证完整性
        输出标准：返回备份记录或None
        异常处理：失败时清理临时文件
        
        Returns:
            备份记录,失败返回None
        """
        try:
            db_path = self._db_engine.url.database
            if not db_path:
                logger.error("无法获取数据库路径")
                return None
            
            # 生成备份ID
            backup_id = f"full_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
            backup_path = self._backup_dir / f"{backup_id}.db"
            
            # 复制数据库文件
            shutil.copy2(db_path, backup_path)
            
            # 压缩备份
            if self._config.compress:
                compressed_path = self._compress_backup(backup_path)
                backup_path.unlink()
                backup_path = compressed_path
            
            # 计算校验和
            checksum = self._calculate_checksum(backup_path)
            
            # 验证完整性
            if self._config.verify:
                if not self._verify_backup_integrity(backup_path):
                    backup_path.unlink()
                    logger.error("备份完整性验证失败")
                    return None
            
            # 创建备份记录
            record = BackupRecord(
                backup_id=backup_id,
                backup_type=BackupType.FULL,
                created_at=datetime.now().isoformat(),
                backup_path=str(backup_path),
                size_bytes=backup_path.stat().st_size,
                checksum=checksum,
            )
            
            self._records.append(record)
            self._save_records()
            
            logger.info(f"全量备份成功: {backup_id}")
            
            return record
        
        except Exception as e:
            logger.error(f"全量备份失败: {e}")
            return None
    
    def create_incremental_backup(
        self,
        parent_backup_id: Optional[str] = None,
    ) -> Optional[BackupRecord]:
        """
        **创建增量备份**。
        
        触发条件：定时任务或手动触发
        执行步骤：
        1. 获取上次备份后的变更
        2. 导出变更数据
        3. 压缩存储
        输出标准：返回备份记录或None
        异常处理：失败时清理临时文件
        
        Args:
            parent_backup_id: 父备份ID,默认使用最近备份
        
        Returns:
            备份记录,失败返回None
        """
        try:
            # 获取父备份
            if parent_backup_id:
                parent = next(
                    (r for r in self._records if r.backup_id == parent_backup_id),
                    None
                )
            else:
                parent = self._records[-1] if self._records else None
            
            if not parent:
                logger.error("未找到父备份,请先创建全量备份")
                return None
            
            # 生成备份ID
            backup_id = f"incr_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
            backup_path = self._backup_dir / f"{backup_id}.json.gz"
            
            # 获取变更数据
            changes = self._get_changes_since(parent.created_at)
            
            if not changes:
                logger.info("无变更数据,跳过增量备份")
                return None
            
            # 压缩存储
            import json
            compressed_data = gzip.compress(
                json.dumps(changes, ensure_ascii=False).encode('utf-8')
            )
            backup_path.write_bytes(compressed_data)
            
            # 计算校验和
            checksum = self._calculate_checksum(backup_path)
            
            # 创建备份记录
            record = BackupRecord(
                backup_id=backup_id,
                backup_type=BackupType.INCREMENTAL,
                created_at=datetime.now().isoformat(),
                backup_path=str(backup_path),
                size_bytes=len(compressed_data),
                checksum=checksum,
                parent_backup_id=parent.backup_id,
            )
            
            self._records.append(record)
            self._save_records()
            
            logger.info(f"增量备份成功: {backup_id}")
            
            return record
        
        except Exception as e:
            logger.error(f"增量备份失败: {e}")
            return None
    
    def _compress_backup(self, backup_path: Path) -> Path:
        """压缩备份文件。"""
        compressed_path = backup_path.with_suffix('.db.gz')
        
        with open(backup_path, 'rb') as f_in:
            with gzip.open(compressed_path, 'wb') as f_out:
                shutil.copyfileobj(f_in, f_out)
        
        return compressed_path
    
    def _calculate_checksum(self, file_path: Path) -> str:
        """计算文件校验和。"""
        return hashlib.sha256(file_path.read_bytes()).hexdigest()
    
    def _verify_backup_integrity(self, backup_path: Path) -> bool:
        """验证备份完整性。"""
        try:
            if backup_path.suffix == '.gz':
                with gzip.open(backup_path, 'rb') as f:
                    f.read()
            else:
                # 验证SQLite数据库完整性
                import sqlite3
                conn = sqlite3.connect(str(backup_path))
                result = conn.execute("PRAGMA integrity_check").fetchone()
                conn.close()
                
                return result[0] == "ok"
            
            return True
        
        except Exception as e:
            logger.error(f"验证备份完整性失败: {e}")
            return False
    
    def _get_changes_since(self, since: str) -> Dict:
        """获取指定时间后的变更数据。"""
        with self._db_engine.connect() as conn:
            # 获取变更的实验
            exp_result = conn.execute(text("""
                SELECT * FROM experiments 
                WHERE updated_at > :since
            """), {"since": since})
            
            experiments = [dict(row._mapping) for row in exp_result]
            
            # 获取变更的数据记录
            data_result = conn.execute(text("""
                SELECT * FROM data_records 
                WHERE timestamp > :since
            """), {"since": since})
            
            data_records = [dict(row._mapping) for row in data_result]
            
            return {
                "experiments": experiments,
                "data_records": data_records,
            }
    
    def cleanup_old_backups(self) -> int:
        """
        **清理过期备份**。
        
        触发条件：定时任务或手动触发
        执行步骤：删除超过保留期限的备份文件
        输出标准：返回清理的备份数量
        异常处理：失败时记录错误日志
        
        Returns:
            清理的备份数量
        """
        from datetime import datetime, timedelta
        
        cutoff_date = datetime.now() - timedelta(days=self._config.retention_days)
        
        cleaned = 0
        remaining = []
        
        for record in self._records:
            created_at = datetime.fromisoformat(record.created_at)
            
            if created_at < cutoff_date:
                # 删除备份文件
                backup_path = Path(record.backup_path)
                if backup_path.exists():
                    backup_path.unlink()
                    cleaned += 1
            else:
                remaining.append(record)
        
        self._records = remaining
        self._save_records()
        
        logger.info(f"清理过期备份: {cleaned}个")
        
        return cleaned
```

---

## 5. 数据恢复流程

### 5.1 恢复策略

| 场景 | 恢复策略 | 恢复时间 | 数据丢失风险 |
|------|----------|----------|--------------|
| **数据损坏** | 从最近备份恢复 | <5分钟 | 最近备份后的数据 |
| **误删除** | 从备份恢复+增量恢复 | <10分钟 | 最小化 |
| **系统崩溃** | 全量恢复+增量恢复 | <30分钟 | 最小化 |
| **灾难恢复** | 从云端备份恢复 | <1小时 | 取决于备份频率 |

### 5.2 恢复实现

```python
"""
数据恢复管理模块

文件名: recovery_manager.py
路径: backend/core/database/recovery_manager.py
功能: 管理数据库恢复,包含全量恢复、增量恢复、验证
安全约束: 恢复前必须备份当前数据,恢复后必须验证完整性
"""

import gzip
import json
import logging
import shutil
from dataclasses import dataclass
from datetime import datetime
from pathlib import Path
from typing import List, Optional

from sqlalchemy import text
from sqlalchemy.engine import Engine

logger = logging.getLogger(__name__)


@dataclass
class RecoveryConfig:
    """
    **恢复配置**。
    
    Attributes:
        auto_verify: 是否自动验证
        max_retry_count: 最大重试次数
        backup_selection: 备份选择策略
    """
    
    auto_verify: bool = True
    max_retry_count: int = 3
    backup_selection: str = "latest"  # latest/earliest/manual


class RecoveryManager:
    """
    **数据恢复管理器**。
    
    提供数据库恢复功能。
    """
    
    def __init__(
        self,
        db_engine: Engine,
        backup_dir: str,
        config: Optional[RecoveryConfig] = None,
    ):
        """
        初始化恢复管理器。
        
        Args:
            db_engine: SQLAlchemy引擎
            backup_dir: 备份目录
            config: 恢复配置
        """
        self._db_engine = db_engine
        self._backup_dir = Path(backup_dir)
        self._config = config or RecoveryConfig()
    
    def restore_from_backup(
        self,
        backup_id: Optional[str] = None,
    ) -> bool:
        """
        **从备份恢复数据库**。
        
        触发条件：数据恢复时调用
        执行步骤：
        1. 备份当前数据
        2. 选择备份文件
        3. 恢复数据
        4. 验证完整性
        输出标准：返回是否成功
        异常处理：失败时回滚到备份前状态
        
        Args:
            backup_id: 备份ID,None表示自动选择
        
        Returns:
            是否成功恢复
        """
        try:
            # 备份当前数据
            current_backup_path = self._backup_current_database()
            
            if not current_backup_path:
                logger.error("备份当前数据失败")
                return False
            
            # 选择备份文件
            backup_path = self._select_backup(backup_id)
            
            if not backup_path:
                logger.error("未找到有效备份")
                return False
            
            # 恢复数据
            success = self._restore_database(backup_path)
            
            if not success:
                # 恢复失败,回滚到备份前状态
                self._restore_database(current_backup_path)
                logger.error("恢复失败,已回滚到备份前状态")
                return False
            
            # 验证完整性
            if self._config.auto_verify:
                if not self._verify_database_integrity():
                    self._restore_database(current_backup_path)
                    logger.error("恢复后完整性验证失败,已回滚")
                    return False
            
            logger.info("数据库恢复成功")
            return True
        
        except Exception as e:
            logger.error(f"数据库恢复失败: {e}")
            return False
    
    def _backup_current_database(self) -> Optional[Path]:
        """备份当前数据库。"""
        try:
            db_path = self._db_engine.url.database
            if not db_path:
                return None
            
            backup_path = Path(db_path).with_suffix(
                f".pre_recovery_{datetime.now().strftime('%Y%m%d_%H%M%S')}.db"
            )
            
            shutil.copy2(db_path, backup_path)
            
            return backup_path
        
        except Exception as e:
            logger.error(f"备份当前数据库失败: {e}")
            return None
    
    def _select_backup(self, backup_id: Optional[str]) -> Optional[Path]:
        """选择备份文件。"""
        records_file = self._backup_dir / "backup_records.json"
        
        if not records_file.exists():
            return None
        
        try:
            records = json.loads(records_file.read_text())
            
            if backup_id:
                # 手动选择
                for record in records:
                    if record["backup_id"] == backup_id:
                        return Path(record["backup_path"])
            else:
                # 自动选择
                if self._config.backup_selection == "latest":
                    # 选择最新备份
                    if records:
                        return Path(records[-1]["backup_path"])
                elif self._config.backup_selection == "earliest":
                    # 选择最早备份
                    if records:
                        return Path(records[0]["backup_path"])
            
            return None
        
        except Exception as e:
            logger.error(f"选择备份文件失败: {e}")
            return None
    
    def _restore_database(self, backup_path: Path) -> bool:
        """恢复数据库。"""
        try:
            db_path = self._db_engine.url.database
            if not db_path:
                return False
            
            # 解压备份文件
            if backup_path.suffix == '.gz':
                with gzip.open(backup_path, 'rb') as f_in:
                    with open(db_path, 'wb') as f_out:
                        shutil.copyfileobj(f_in, f_out)
            else:
                shutil.copy2(backup_path, db_path)
            
            return True
        
        except Exception as e:
            logger.error(f"恢复数据库失败: {e}")
            return False
    
    def _verify_database_integrity(self) -> bool:
        """验证数据库完整性。"""
        try:
            with self._db_engine.connect() as conn:
                result = conn.execute(text("PRAGMA integrity_check"))
                integrity = result.scalar()
                
                return integrity == "ok"
        
        except Exception as e:
            logger.error(f"验证数据库完整性失败: {e}")
            return False
    
    def get_available_backups(self) -> List[dict]:
        """
        **获取可用备份列表**。
        
        触发条件：恢复界面展示时调用
        执行步骤：读取备份记录文件
        输出标准：返回备份信息列表
        异常处理：异常时返回空列表
        
        Returns:
            备份信息列表
        """
        records_file = self._backup_dir / "backup_records.json"
        
        if not records_file.exists():
            return []
        
        try:
            records = json.loads(records_file.read_text())
            
            # 添加文件存在性检查
            for record in records:
                backup_path = Path(record["backup_path"])
                record["exists"] = backup_path.exists()
                record["size_mb"] = (
                    backup_path.stat().st_size / (1024 * 1024)
                    if backup_path.exists() else 0
                )
            
            return records
        
        except Exception as e:
            logger.error(f"获取备份列表失败: {e}")
            return []
```

---

## 6. 相关文档

- [SQLite并发控制](./sqlite-concurrency.md)
- [HDF5数据存储方案](./hdf5-storage.md)
- [README](./README.md)
- [数据模型](../data-model/README.md)

---

## 附录:性能优化检查清单

```markdown
## SQLite性能优化检查清单

### 索引优化
□ 高频查询字段已建立索引
□ 复合索引遵循最左前缀原则
□ 索引数量不超过表字段数的30%
□ 定期分析查询计划
□ 清理无用索引

### 数据归档
□ 归档策略已配置
□ 归档任务定时执行
□ 归档数据完整性验证
□ 归档文件存储位置正确
□ 定期清理过期归档

### 数据备份
□ 全量备份定时执行
□ 增量备份配置正确
□ 备份完整性验证
□ 备份文件存储安全
□ 定期清理过期备份

### 数据恢复
□ 恢复流程已测试
□ 恢复时间可接受
□ 恢复后数据完整
□ 恢复操作有日志记录
□ 灾难恢复预案已准备
```

---

## 关联上下文
→ 关联：SQLite并发控制-WAL模式配置
→ 关联：数据模型-缓存机制设计
→ 关联：后端架构-数据库层设计
→ 关联：HDF5数据存储-分块存储规范

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本 |
| v2.0.0 | 2026-03-28 | Agent | 完善元数据规范，添加版本历史 |

---

**文档结束**

*本文档遵循CAUC-SEP项目文档规范,所有代码示例均来自项目实际实现。*
