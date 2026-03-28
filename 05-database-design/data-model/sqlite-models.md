# SQLite数据库模型设计

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#数据库设计 #SQLite #数据模型 #数据库设计 #表结构 #索引 #外键 #WAL模式
- 关联模块：[缓存机制与核心数据模型](./hdf5-models.md)、[数据库迁移与缓存机制](./migration-cache.md)、[存储方案](../storage/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发


> **文件名**: sqlite-models.md  
> **路径**: docs/technical-docs/05-database-design/data-model/sqlite-models.md  
> **功能**: SQLite WAL模式优化、表结构设计规范、索引设计规范、数据库迁移管理  
> **关键词**: SQLite、WAL模式、表结构、索引、迁移、Alembic  
> **作者**: CAUC-SEP开发团队  
> **创建日期**: 2026-03-28  
> **更新日期**: 2026-03-28  
> **版本**: v2.0  

---

## 目录

- [1. SQLite WAL模式优化](#1-sqlite-wal模式优化)
- [2. 表结构设计规范](#2-表结构设计规范)
- [3. 索引设计规范](#3-索引设计规范)
- [4. 数据库迁移管理](#4-数据库迁移管理)
- [5. 相关文档](#5-相关文档)

---

## 1. SQLite WAL模式优化

### 1.1 WAL模式概述

WAL(Write-Ahead Logging)是SQLite的日志模式,将修改操作写入独立的WAL文件而非主数据库文件,显著提升并发性能。

#### WAL模式优势

| 特性 | 说明 | 性能提升 |
|------|------|----------|
| **并发读取** | 读写操作不再互斥,支持多读者单写者 | 读取性能提升300%+ |
| **原子写入** | 写入操作原子性保证,崩溃恢复更可靠 | 数据安全性提升 |
| **性能优化** | 减少磁盘I/O,批量写入效率更高 | 写入性能提升200%+ |
| **文件完整性** | 主数据库文件保持稳定状态 | 备份效率提升 |

### 1.2 WAL模式配置规范

#### 1.2.1 核心PRAGMA配置

```python
"""
SQLite WAL模式配置模块

文件名: sqlite_config.py
路径: backend/core/database/sqlite_config.py
功能: SQLite数据库PRAGMA参数配置,优化并发性能与数据安全
安全约束: 所有配置参数必须经过性能测试验证,禁止随意修改
"""

from dataclasses import dataclass
from enum import Enum
from typing import Optional
import logging

logger = logging.getLogger(__name__)


class JournalMode(Enum):
    """SQLite日志模式枚举。"""
    DELETE = "DELETE"      # 默认模式,删除日志文件
    TRUNCATE = "TRUNCATE"  # 截断日志文件
    PERSIST = "PERSIST"    # 保留日志文件
    WAL = "WAL"            # 写前日志模式(推荐)
    WAL2 = "WAL2"          # WAL2模式(SQLite 3.35+,实验性)


class SynchronousMode(Enum):
    """
    SQLite同步模式枚举。
    
    安全性等级:
    - FULL: 最高安全性,每次写入都同步到磁盘
    - NORMAL: 平衡模式,关键检查点同步(推荐)
    - OFF: 最高性能,可能丢失最近事务
    """
    OFF = 0        # 不同步,最高性能,最低安全
    NORMAL = 1     # 平衡模式,推荐生产环境使用
    FULL = 2       # 最高安全性,性能较低
    EXTRA = 3      # 额外安全检查,性能最低


@dataclass
class SQLiteWALConfig:
    """
    SQLite WAL模式配置参数。
    
    Attributes:
        journal_mode: 日志模式,默认WAL
        synchronous: 同步模式,默认NORMAL
        cache_size: 缓存大小,负数表示KB,正数表示页数
        wal_autocheckpoint: WAL自动检查点阈值,单位页数
        busy_timeout: 忙等待超时时间,单位毫秒
        temp_store: 临时存储位置
        foreign_keys: 是否启用外键约束
        locking_mode: 锁定模式
    """
    
    # 日志与同步配置
    journal_mode: JournalMode = JournalMode.WAL
    synchronous: SynchronousMode = SynchronousMode.NORMAL
    
    # 缓存配置
    cache_size: int = -64000  # 64MB缓存(负数表示KB)
    
    # WAL检查点配置
    wal_autocheckpoint: int = 1000  # 每1000页执行一次检查点
    
    # 并发控制
    busy_timeout: int = 30000  # 30秒忙等待超时
    
    # 存储配置
    temp_store: str = "MEMORY"  # 临时表存储在内存
    
    # 约束配置
    foreign_keys: bool = True
    
    # 锁定模式
    locking_mode: str = "NORMAL"  # NORMAL或EXCLUSIVE
    
    def to_pragma_statements(self) -> list[str]:
        """
        转换为PRAGMA语句列表。
        
        Returns:
            PRAGMA语句列表
        """
        return [
            f"PRAGMA journal_mode={self.journal_mode.value}",
            f"PRAGMA synchronous={self.synchronous.value}",
            f"PRAGMA cache_size={self.cache_size}",
            f"PRAGMA wal_autocheckpoint={self.wal_autocheckpoint}",
            f"PRAGMA busy_timeout={self.busy_timeout}",
            f"PRAGMA temp_store={self.temp_store}",
            f"PRAGMA foreign_keys={'ON' if self.foreign_keys else 'OFF'}",
            f"PRAGMA locking_mode={self.locking_mode}",
        ]


# 生产环境推荐配置
PRODUCTION_WAL_CONFIG = SQLiteWALConfig(
    journal_mode=JournalMode.WAL,
    synchronous=SynchronousMode.NORMAL,
    cache_size=-64000,  # 64MB
    wal_autocheckpoint=1000,
    busy_timeout=30000,
    temp_store="MEMORY",
    foreign_keys=True,
    locking_mode="NORMAL",
)

# 开发环境配置
DEVELOPMENT_WAL_CONFIG = SQLiteWALConfig(
    journal_mode=JournalMode.WAL,
    synchronous=SynchronousMode.FULL,
    cache_size=-32000,  # 32MB
    wal_autocheckpoint=500,
    busy_timeout=60000,
    temp_store="MEMORY",
    foreign_keys=True,
    locking_mode="NORMAL",
)
```

#### 1.2.2 WAL模式初始化实现

```python
"""
SQLite数据库引擎初始化模块

文件名: engine_factory.py
路径: backend/core/database/engine_factory.py
功能: 创建SQLite数据库引擎,配置WAL模式与连接池
"""

from contextlib import contextmanager
from typing import Generator, Optional
from sqlalchemy import create_engine, event, text
from sqlalchemy.engine import Engine
from sqlalchemy.pool import QueuePool, StaticPool
import logging

from .sqlite_config import SQLiteWALConfig, PRODUCTION_WAL_CONFIG

logger = logging.getLogger(__name__)


def create_sqlite_engine(
    db_path: str,
    config: Optional[SQLiteWALConfig] = None,
    pool_size: int = 5,
    max_overflow: int = 10,
    echo: bool = False,
) -> Engine:
    """
    创建SQLite数据库引擎,配置WAL模式与连接池。
    
    Args:
        db_path: 数据库文件路径,":memory:"表示内存数据库
        config: WAL配置参数,默认使用生产环境配置
        pool_size: 连接池大小
        max_overflow: 最大溢出连接数
        echo: 是否打印SQL语句
    
    Returns:
        配置完成的SQLAlchemy引擎实例
    
    Raises:
        ValueError: 数据库路径无效
        RuntimeError: WAL模式初始化失败
    
    Example:
        >>> engine = create_sqlite_engine("/path/to/database.db")
        >>> with engine.connect() as conn:
        ...     result = conn.execute(text("SELECT 1"))
    """
    config = config or PRODUCTION_WAL_CONFIG
    
    # 连接参数配置
    connect_args = {
        "check_same_thread": False,  # 允许多线程访问
        "timeout": config.busy_timeout / 1000,  # 转换为秒
        "isolation_level": None,  # 自动提交模式,由SQLAlchemy管理事务
    }
    
    # 内存数据库使用StaticPool
    if db_path == ":memory:":
        pool_class = StaticPool
        pool_args = {}
    else:
        pool_class = QueuePool
        pool_args = {
            "pool_size": pool_size,
            "max_overflow": max_overflow,
            "pool_timeout": 30.0,
            "pool_recycle": 3600,
            "pool_pre_ping": True,  # 连接健康检查
            "echo_pool": False,
        }
    
    # 创建引擎
    engine = create_engine(
        f"sqlite:///{db_path}",
        connect_args=connect_args,
        poolclass=pool_class,
        echo=echo,
        **pool_args,
    )
    
    # 注册WAL模式初始化事件
    @event.listens_for(engine, "connect")
    def set_sqlite_pragma(
        dbapi_connection, 
        connection_record
    ) -> None:
        """
        连接建立时设置SQLite PRAGMA参数。
        
        每个连接独立配置,确保WAL模式生效。
        """
        cursor = dbapi_connection.cursor()
        
        try:
            # 按顺序执行PRAGMA语句
            for pragma_stmt in config.to_pragma_statements():
                cursor.execute(pragma_stmt)
            
            logger.debug(
                f"SQLite PRAGMA配置完成: journal_mode={config.journal_mode.value}"
            )
        except Exception as e:
            logger.error(f"SQLite PRAGMA配置失败: {e}")
            raise RuntimeError(f"WAL模式初始化失败: {e}")
        finally:
            cursor.close()
    
    return engine
```

### 1.3 同步模式详解

#### 1.3.1 同步模式对比

| 模式 | 安全性 | 性能 | 适用场景 | 推荐等级 |
|------|--------|------|----------|----------|
| `OFF (0)` | 低 | 最高 | 临时数据、缓存 | 不推荐 |
| `NORMAL (1)` | 中 | 高 | 生产环境、实验数据 | **强烈推荐** |
| `FULL (2)` | 高 | 中 | 关键业务数据 | 推荐 |
| `EXTRA (3)` | 最高 | 低 | 金融交易、审计日志 | 特殊场景 |

#### 1.3.2 同步模式选择策略

```python
"""
同步模式选择策略

根据数据重要性和性能需求选择合适的同步模式
"""

def select_synchronous_mode(
    data_importance: str,
    performance_priority: str,
    concurrent_writers: int,
) -> SynchronousMode:
    """
    根据业务场景选择同步模式。
    
    Args:
        data_importance: 数据重要性等级(critical/high/medium/low)
        performance_priority: 性能优先级(high/medium/low)
        concurrent_writers: 并发写入者数量
    
    Returns:
        推荐的同步模式
    
    Example:
        >>> mode = select_synchronous_mode("high", "medium", 1)
        >>> print(mode)  # SynchronousMode.NORMAL
    """
    # 关键数据必须使用FULL或EXTRA
    if data_importance == "critical":
        return SynchronousMode.FULL
    
    # 高并发写入场景使用NORMAL
    if concurrent_writers > 1 or performance_priority == "high":
        return SynchronousMode.NORMAL
    
    # 默认使用NORMAL
    return SynchronousMode.NORMAL
```

### 1.4 并发控制机制

#### 1.4.1 WAL并发模型

```mermaid
flowchart TB
    subgraph 写入流程
        W1[写入请求] --> W2{获取写锁}
        W2 -->|成功| W3[写入WAL文件]
        W2 -->|失败| W4[等待busy_timeout]
        W4 --> W2
        W3 --> W5[释放写锁]
        W5 --> W6[触发检查点]
    end
    
    subgraph 读取流程
        R1[读取请求] --> R2[读取WAL文件]
        R2 --> R3[读取数据库文件]
        R3 --> R4[返回结果]
    end
    
    subgraph 检查点流程
        C1[检查点触发] --> C2{WAL文件大小}
        C2 -->|>=阈值| C3[同步WAL到数据库]
        C2 -->|<阈值| C4[跳过检查点]
        C3 --> C5[清空WAL文件]
    end
    
    W6 --> C1
```

#### 1.4.2 并发控制配置

```python
"""
并发控制配置模块

定义SQLite并发访问控制参数
"""

@dataclass
class ConcurrencyConfig:
    """
    并发控制配置。
    
    Attributes:
        max_wal_size_mb: WAL文件最大大小(MB)
        checkpoint_interval_pages: 检查点间隔页数
        reader_spread: 读取者分散策略
        write_batch_size: 批量写入大小
    """
    
    max_wal_size_mb: int = 100
    checkpoint_interval_pages: int = 1000
    reader_spread: bool = True
    write_batch_size: int = 1000
    
    def get_wal_size_bytes(self) -> int:
        """获取WAL文件最大大小(字节)。"""
        return self.max_wal_size_mb * 1024 * 1024
```

### 1.5 WAL检查点管理

#### 1.5.1 检查点类型

| 检查点类型 | 说明 | 阻塞性 | 适用场景 |
|------------|------|--------|----------|
| `PASSIVE` | 非阻塞,尽可能同步 | 否 | 后台自动检查点 |
| `FULL` | 阻塞,完成所有同步 | 是 | 手动维护 |
| `RESTART` | 阻塞,重置WAL文件 | 是 | 数据库维护 |
| `TRUNCATE` | 阻塞,截断WAL文件 | 是 | 空间回收 |

#### 1.5.2 检查点管理实现

```python
"""
WAL检查点管理模块

文件名: checkpoint_manager.py
路径: backend/core/database/checkpoint_manager.py
功能: WAL检查点触发与管理,优化数据库性能
"""

import asyncio
import logging
from dataclasses import dataclass
from datetime import datetime, timedelta
from enum import Enum
from typing import Optional
from sqlalchemy import text
from sqlalchemy.engine import Engine

logger = logging.getLogger(__name__)


class CheckpointMode(Enum):
    """检查点模式枚举。"""
    PASSIVE = "PASSIVE"    # 非阻塞
    FULL = "FULL"          # 完全阻塞
    RESTART = "RESTART"    # 重启WAL
    TRUNCATE = "TRUNCATE"  # 截断WAL


@dataclass
class CheckpointResult:
    """
    检查点执行结果。
    
    Attributes:
        mode: 检查点模式
        busy: 等待的读取者数量
        log: WAL文件页数
        checkpointed: 已检查点页数
        duration_ms: 执行耗时(毫秒)
        timestamp: 执行时间戳
    """
    mode: CheckpointMode
    busy: int
    log: int
    checkpointed: int
    duration_ms: float
    timestamp: datetime


class CheckpointManager:
    """
    WAL检查点管理器。
    
    提供手动和自动检查点触发机制,
    监控WAL文件大小,优化数据库性能。
    """
    
    def __init__(
        self,
        engine: Engine,
        auto_checkpoint_pages: int = 1000,
        max_wal_size_mb: int = 100,
    ):
        """
        初始化检查点管理器。
        
        Args:
            engine: SQLAlchemy引擎
            auto_checkpoint_pages: 自动检查点页数阈值
            max_wal_size_mb: WAL文件最大大小(MB)
        """
        self._engine = engine
        self._auto_checkpoint_pages = auto_checkpoint_pages
        self._max_wal_size_bytes = max_wal_size_mb * 1024 * 1024
        self._last_checkpoint_time = datetime.now()
    
    def execute_checkpoint(
        self,
        mode: CheckpointMode = CheckpointMode.PASSIVE
    ) -> CheckpointResult:
        """
        执行WAL检查点。
        
        Args:
            mode: 检查点模式
        
        Returns:
            检查点执行结果
        
        Raises:
            RuntimeError: 检查点执行失败
        """
        start_time = datetime.now()
        
        try:
            with self._engine.connect() as conn:
                # 执行检查点
                result = conn.execute(
                    text(f"PRAGMA wal_checkpoint({mode.value})")
                )
                row = result.fetchone()
                
                # 解析结果
                busy, log, checkpointed = row
                
                duration_ms = (datetime.now() - start_time).total_seconds() * 1000
                self._last_checkpoint_time = datetime.now()
                
                return CheckpointResult(
                    mode=mode,
                    busy=busy,
                    log=log,
                    checkpointed=checkpointed,
                    duration_ms=duration_ms,
                    timestamp=datetime.now(),
                )
        
        except Exception as e:
            logger.error(f"检查点执行失败: {e}")
            raise RuntimeError(f"检查点执行失败: {e}")
    
    def get_wal_status(self) -> dict:
        """
        获取WAL状态信息。
        
        Returns:
            WAL状态字典
        """
        with self._engine.connect() as conn:
            # 获取WAL文件大小
            result = conn.execute(text("PRAGMA page_count"))
            page_count = result.scalar()
            
            result = conn.execute(text("PRAGMA page_size"))
            page_size = result.scalar()
            
            # 获取WAL检查点信息
            result = conn.execute(text("PRAGMA wal_checkpoint"))
            busy, log, checkpointed = result.fetchone()
            
            return {
                "page_count": page_count,
                "page_size": page_size,
                "database_size_mb": (page_count * page_size) / (1024 * 1024),
                "wal_busy_readers": busy,
                "wal_log_pages": log,
                "wal_checkpointed_pages": checkpointed,
                "last_checkpoint_time": self._last_checkpoint_time.isoformat(),
            }
    
    def should_checkpoint(self) -> bool:
        """
        判断是否需要执行检查点。
        
        Returns:
            是否需要检查点
        """
        status = self.get_wal_status()
        
        # WAL页数超过阈值
        if status["wal_log_pages"] > self._auto_checkpoint_pages:
            return True
        
        # 距离上次检查点超过1小时
        if datetime.now() - self._last_checkpoint_time > timedelta(hours=1):
            return True
        
        return False
```

---

## 2. 表结构设计规范

### 2.1 主键设计规范

#### 2.1.1 主键选择原则

| 原则 | 说明 | 示例 |
|------|------|------|
| **单一主键** | 优先使用单列主键 | `id INTEGER PRIMARY KEY` |
| **自增主键** | 使用AUTOINCREMENT确保唯一性 | `id INTEGER PRIMARY KEY AUTOINCREMENT` |
| **业务主键** | 业务唯一标识使用UNIQUE约束 | `device_id VARCHAR(50) UNIQUE` |
| **避免复合主键** | 复合主键影响性能,使用唯一索引替代 | `UNIQUE(device_id, path_number)` |

#### 2.1.2 主键定义示例

```python
"""
主键定义规范示例

展示SQLAlchemy模型主键定义的最佳实践
"""

from sqlalchemy import Column, Integer, String
from sqlalchemy.orm import declarative_base

Base = declarative_base()


class User(Base):
    """
    用户表 - 自增主键示例。
    
    使用INTEGER PRIMARY KEY AUTOINCREMENT确保主键唯一性。
    """
    __tablename__ = "users"
    
    # 推荐:自增主键
    id = Column(Integer, primary_key=True, autoincrement=True)
    username = Column(String(50), unique=True, nullable=False)


class Device(Base):
    """
    设备表 - 业务主键示例。
    
    使用业务唯一标识作为UNIQUE约束,自增主键作为关联键。
    """
    __tablename__ = "devices"
    
    # 自增主键(关联键)
    id = Column(Integer, primary_key=True, autoincrement=True)
    
    # 业务主键(唯一标识)
    device_id = Column(String(50), unique=True, nullable=False, index=True)
```

### 2.2 外键设计规范

#### 2.2.1 外键约束策略

| 策略 | 说明 | 适用场景 |
|------|------|----------|
| `CASCADE` | 级联删除/更新 | 强依赖关系(数据记录→实验) |
| `SET NULL` | 设置为NULL | 弱依赖关系(实验→用户) |
| `RESTRICT` | 限制删除 | 强制保留关系 |
| `NO ACTION` | 无操作(默认) | 需手动处理 |

#### 2.2.2 外键定义示例

```python
"""
外键定义规范示例

展示SQLAlchemy模型外键定义的最佳实践
"""

from sqlalchemy import Column, Integer, String, ForeignKey
from sqlalchemy.orm import relationship


class Experiment(Base):
    """
    实验表 - 外键定义示例。
    
    用户删除时,实验记录保留,user_id置为NULL。
    """
    __tablename__ = "experiments"
    
    id = Column(Integer, primary_key=True, autoincrement=True)
    
    # 外键:用户删除时置为NULL
    user_id = Column(
        Integer,
        ForeignKey("users.id", ondelete="SET NULL"),
        nullable=True,
        index=True
    )
    
    # 关系定义
    user = relationship("User", back_populates="experiments")


class DataRecord(Base):
    """
    数据记录表 - 级联删除示例。
    
    实验删除时,关联数据记录级联删除。
    """
    __tablename__ = "data_records"
    
    id = Column(Integer, primary_key=True, autoincrement=True)
    
    # 外键:实验删除时级联删除
    experiment_id = Column(
        Integer,
        ForeignKey("experiments.id", ondelete="CASCADE"),
        nullable=False,
        index=True
    )
    
    # 关系定义
    experiment = relationship("Experiment", back_populates="data_records")
```

### 2.3 约束设计规范

#### 2.3.1 约束类型

| 约束类型 | 说明 | 定义方式 |
|----------|------|----------|
| `NOT NULL` | 非空约束 | `nullable=False` |
| `UNIQUE` | 唯一约束 | `unique=True` |
| `CHECK` | 检查约束 | `CheckConstraint(...)` |
| `DEFAULT` | 默认值 | `default=...` |
| `FOREIGN KEY` | 外键约束 | `ForeignKey(...)` |

#### 2.3.2 检查约束示例

```python
"""
检查约束定义规范示例

展示SQLAlchemy模型检查约束定义的最佳实践
"""

from sqlalchemy import Column, Integer, String, Boolean, CheckConstraint
from typing import Tuple


# 定义有效值元组(用于检查约束)
VALID_USER_ROLES: Tuple[str, ...] = ("admin", "user", "guest")
VALID_DEVICE_STATUSES: Tuple[str, ...] = ("offline", "online", "busy", "error", "maintenance")
VALID_EXPERIMENT_STATUSES: Tuple[str, ...] = ("pending", "running", "completed", "failed", "cancelled")


class User(Base):
    """
    用户表 - 检查约束示例。
    
    约束:
    1. 角色必须是有效值
    2. 用户名长度>=3
    3. 密码哈希长度>=32
    """
    __tablename__ = "users"
    
    id = Column(Integer, primary_key=True, autoincrement=True)
    username = Column(String(50), unique=True, nullable=False)
    password_hash = Column(String(255), nullable=False)
    role = Column(String(20), default="user", nullable=False)
    is_active = Column(Boolean, default=True, nullable=False)
    
    __table_args__ = (
        # 角色有效性约束
        CheckConstraint(
            f"role IN {VALID_USER_ROLES}",
            name="ck_user_role_valid"
        ),
        # 用户名长度约束
        CheckConstraint(
            "LENGTH(username) >= 3",
            name="ck_user_username_length"
        ),
        # 密码哈希长度约束
        CheckConstraint(
            "LENGTH(password_hash) >= 32",
            name="ck_user_password_hash_length"
        ),
    )


class PRPath(Base):
    """
    PR路径配置表 - 数值范围约束示例。
    
    约束:
    1. 路径编号范围0-15
    2. 速度必须为正数
    3. 加减速时间非负
    """
    __tablename__ = "pr_paths"
    
    id = Column(Integer, primary_key=True, autoincrement=True)
    device_id = Column(String(50), ForeignKey("devices.device_id", ondelete="CASCADE"), nullable=False)
    path_number = Column(Integer, nullable=False)
    velocity = Column(Integer, default=1000, nullable=False)
    accel_time = Column(Integer, default=100, nullable=False)
    decel_time = Column(Integer, default=100, nullable=False)
    
    __table_args__ = (
        # 路径编号范围约束
        CheckConstraint(
            "path_number >= 0 AND path_number <= 15",
            name="ck_pr_path_number_range"
        ),
        # 速度正数约束
        CheckConstraint(
            "velocity > 0",
            name="ck_pr_path_velocity_positive"
        ),
        # 加速时间非负约束
        CheckConstraint(
            "accel_time >= 0",
            name="ck_pr_path_accel_time_valid"
        ),
        # 减速时间非负约束
        CheckConstraint(
            "decel_time >= 0",
            name="ck_pr_path_decel_time_valid"
        ),
    )
```

### 2.4 表结构设计最佳实践

#### 2.4.1 字段类型选择

| 数据类型 | SQLite类型 | 适用场景 | 示例 |
|----------|------------|----------|------|
| 整数 | INTEGER | 主键、计数、枚举 | `id`, `count`, `status` |
| 浮点数 | REAL | 测量值、坐标 | `temperature`, `position` |
| 文本 | TEXT | 字符串、JSON | `name`, `config` |
| 二进制 | BLOB | 二进制数据 | `image`, `file` |
| 时间 | TEXT/INTEGER | 时间戳 | `created_at` |

#### 2.4.2 命名规范

```python
"""
表与字段命名规范

遵循项目专属命名规则
"""

# 表名:全小写,下划线分隔,复数形式
# ✅ 正确
__tablename__ = "users"
__tablename__ = "data_records"
__tablename__ = "device_calibrations"

# ❌ 错误
__tablename__ = "User"
__tablename__ = "DataRecord"
__tablename__ = "deviceCalibrations"


# 字段名:全小写,下划线分隔
# ✅ 正确
user_id = Column(Integer, ...)
created_at = Column(DateTime, ...)
device_id = Column(String(50), ...)

# ❌ 错误
userId = Column(Integer, ...)
CreatedAt = Column(DateTime, ...)
DeviceID = Column(String(50), ...)


# 外键字段:关联表名单数_主键名
# ✅ 正确
user_id = Column(Integer, ForeignKey("users.id"))
experiment_id = Column(Integer, ForeignKey("experiments.id"))

# ❌ 错误
uid = Column(Integer, ForeignKey("users.id"))
exp_id = Column(Integer, ForeignKey("experiments.id"))
```

---

## 3. 索引设计规范

### 3.1 索引类型与选择

#### 3.1.1 索引类型对比

| 索引类型 | 说明 | 适用场景 | 性能影响 |
|----------|------|----------|----------|
| **单列索引** | 单字段索引 | 精确查询、排序 | 写入性能降低5-10% |
| **复合索引** | 多字段组合索引 | 多条件查询 | 写入性能降低10-15% |
| **唯一索引** | 唯一性约束 | 业务主键 | 写入性能降低5-10% |
| **部分索引** | 条件过滤索引 | 特定条件查询 | 写入性能降低3-5% |

#### 3.1.2 索引选择策略

```python
"""
索引选择策略

根据查询模式选择合适的索引类型
"""

from enum import Enum
from dataclasses import dataclass
from typing import List, Tuple


class QueryPattern(Enum):
    """查询模式枚举。"""
    EXACT_MATCH = "exact_match"        # 精确匹配
    RANGE_QUERY = "range_query"        # 范围查询
    PREFIX_QUERY = "prefix_query"      # 前缀查询
    MULTI_CONDITION = "multi_condition"  # 多条件查询
    ORDER_BY = "order_by"              # 排序查询


@dataclass
class IndexRecommendation:
    """
    索引推荐结果。
    
    Attributes:
        index_name: 索引名称
        columns: 索引列
        is_unique: 是否唯一索引
        reason: 推荐原因
    """
    index_name: str
    columns: List[str]
    is_unique: bool
    reason: str


def analyze_query_pattern(
    table_name: str,
    query_columns: List[str],
    where_conditions: List[Tuple[str, str]],
    order_by_columns: List[str],
) -> IndexRecommendation:
    """
    分析查询模式,推荐索引策略。
    
    Args:
        table_name: 表名
        query_columns: 查询列
        where_conditions: WHERE条件列表[(列名, 操作符)]
        order_by_columns: 排序列
    
    Returns:
        索引推荐结果
    
    Example:
        >>> recommendation = analyze_query_pattern(
        ...     "experiments",
        ...     ["id", "exp_name"],
        ...     [("user_id", "="), ("status", "=")],
        ...     ["created_at"]
        ... )
    """
    # 分析WHERE条件
    equality_columns = [col for col, op in where_conditions if op == "="]
    range_columns = [col for col, op in where_conditions if op in (">", "<", ">=", "<=")]
    
    # 构建索引列(等值条件在前,范围条件在后,排序列最后)
    index_columns = equality_columns + range_columns + order_by_columns
    
    # 生成索引名
    index_name = f"ix_{table_name}_{'_'.join(index_columns)}"
    
    # 判断是否唯一索引
    is_unique = len(equality_columns) == 1 and "id" in equality_columns[0]
    
    return IndexRecommendation(
        index_name=index_name,
        columns=index_columns,
        is_unique=is_unique,
        reason=f"优化{len(where_conditions)}条件查询,支持{len(order_by_columns)}排序",
    )
```

### 3.2 索引设计原则

#### 3.2.1 核心原则

| 原则 | 说明 | 示例 |
|------|------|------|
| **最左前缀** | 复合索引从左到右匹配 | `(user_id, status)` 支持 `user_id` 查询 |
| **选择性优先** | 高选择性列优先 | `email` 优于 `status` |
| **覆盖索引** | 索引包含查询列 | 避免回表查询 |
| **避免过度索引** | 索引数量控制在5个以内 | 平衡读写性能 |

#### 3.2.2 复合索引设计

```python
"""
复合索引设计规范

遵循最左前缀原则,优化多条件查询
"""

from sqlalchemy import Column, Integer, String, DateTime, Index
from sqlalchemy.orm import declarative_base

Base = declarative_base()


class Experiment(Base):
    """
    实验表 - 复合索引设计示例。
    
    查询场景:
    1. 按用户查询实验:WHERE user_id = ?
    2. 按用户和状态查询:WHERE user_id = ? AND status = ?
    3. 按用户和创建时间排序:WHERE user_id = ? ORDER BY created_at DESC
    """
    __tablename__ = "experiments"
    
    id = Column(Integer, primary_key=True, autoincrement=True)
    user_id = Column(Integer, ForeignKey("users.id", ondelete="SET NULL"), nullable=True)
    exp_name = Column(String(100), nullable=False)
    status = Column(String(20), default="pending", nullable=False)
    created_at = Column(DateTime, nullable=False)
    
    __table_args__ = (
        # 复合索引1:用户+状态(支持场景1、2)
        Index("ix_experiments_user_status", "user_id", "status"),
        
        # 复合索引2:用户+创建时间降序(支持场景3)
        Index("ix_experiments_user_created_desc", "user_id", "created_at"),
        
        # 单列索引:实验名称(精确查询)
        Index("ix_experiments_name", "exp_name"),
    )


class DataRecord(Base):
    """
    数据记录表 - 时间序列索引设计示例。
    
    查询场景:
    1. 按实验查询数据:WHERE experiment_id = ?
    2. 按实验和时间范围查询:WHERE experiment_id = ? AND timestamp BETWEEN ? AND ?
    """
    __tablename__ = "data_records"
    
    id = Column(Integer, primary_key=True, autoincrement=True)
    experiment_id = Column(Integer, ForeignKey("experiments.id", ondelete="CASCADE"), nullable=False)
    timestamp = Column(DateTime, nullable=False)
    position = Column(Integer, nullable=True)
    temperature = Column(Integer, nullable=True)
    
    __table_args__ = (
        # 复合索引:实验+时间(支持时间范围查询)
        Index("ix_data_records_exp_timestamp", "experiment_id", "timestamp"),
    )
```

### 3.3 索引性能优化

#### 3.3.1 索引使用分析

```python
"""
索引使用分析模块

监控索引使用情况,识别优化机会
"""

import logging
from dataclasses import dataclass
from typing import Dict, List, Optional
from sqlalchemy import text
from sqlalchemy.engine import Engine

logger = logging.getLogger(__name__)


@dataclass
class IndexUsageStats:
    """
    索引使用统计。
    
    Attributes:
        index_name: 索引名称
        table_name: 表名
        columns: 索引列
        usage_count: 使用次数
        last_used: 最后使用时间
    """
    index_name: str
    table_name: str
    columns: List[str]
    usage_count: int
    last_used: Optional[str]


class IndexAnalyzer:
    """
    索引分析器。
    
    分析索引使用情况,识别未使用索引和优化机会。
    """
    
    def __init__(self, engine: Engine):
        """
        初始化索引分析器。
        
        Args:
            engine: SQLAlchemy引擎
        """
        self._engine = engine
    
    def get_index_list(self) -> List[Dict]:
        """
        获取所有索引列表。
        
        Returns:
            索引信息列表
        """
        with self._engine.connect() as conn:
            result = conn.execute(text("""
                SELECT 
                    m.name AS table_name,
                    il.name AS index_name,
                    GROUP_CONCAT(ii.name, ', ') AS columns
                FROM sqlite_master m
                LEFT JOIN pragma_index_list(m.name) il
                LEFT JOIN pragma_index_info(il.name) ii
                WHERE m.type = 'table'
                GROUP BY m.name, il.name
                ORDER BY m.name, il.name
            """))
            
            indexes = []
            for row in result:
                if row.index_name:  # 排除NULL(主键索引)
                    indexes.append({
                        "table_name": row.table_name,
                        "index_name": row.index_name,
                        "columns": row.columns.split(", ") if row.columns else [],
                    })
            
            return indexes
    
    def analyze_query_plan(self, sql: str) -> Dict:
        """
        分析查询执行计划。
        
        Args:
            sql: SQL语句
        
        Returns:
            执行计划分析结果
        """
        with self._engine.connect() as conn:
            result = conn.execute(text(f"EXPLAIN QUERY PLAN {sql}"))
            
            plan_steps = []
            uses_index = False
            scan_type = "UNKNOWN"
            
            for row in result:
                step = {
                    "id": row[0],
                    "parent": row[1],
                    "detail": row[3] if len(row) > 3 else str(row),
                }
                plan_steps.append(step)
                
                # 检测是否使用索引
                detail = step["detail"].upper()
                if "USING INDEX" in detail:
                    uses_index = True
                    scan_type = "INDEX_SCAN"
                elif "SCAN TABLE" in detail:
                    scan_type = "TABLE_SCAN"
            
            return {
                "sql": sql,
                "uses_index": uses_index,
                "scan_type": scan_type,
                "plan_steps": plan_steps,
            }
```

---

## 4. 数据库迁移管理

### 4.1 Alembic配置规范

#### 4.1.1 目录结构

```
backend/
├── alembic/
│   ├── versions/           # 迁移版本文件
│   │   ├── 001_initial.py
│   │   ├── 002_add_avatar.py
│   │   └── ...
│   ├── env.py              # Alembic环境配置
│   ├── script.py.mako      # 迁移脚本模板
│   └── alembic.ini         # Alembic配置文件
├── models/
│   ├── __init__.py
│   ├── user.py
│   ├── device.py
│   └── ...
└── core/
    └── database/
        ├── engine_factory.py
        └── sqlite_config.py
```

#### 4.1.2 Alembic配置文件

```ini
# alembic.ini
# Alembic配置文件

[alembic]
# 迁移脚本目录
script_location = alembic

# 版本文件命名格式
file_template = %%(year)d%%(month).2d%%(day).2d_%%(hour).2d%%(minute).2d_%%(rev)s_%%(slug)s

# 时区设置
timezone = Asia/Shanghai

# 是否截断长标识符
truncate_slug_length = 40

# 版本目录
version_path_separator = os

# 输出编码
output_encoding = utf-8

# SQLAlchemy URL(由env.py动态设置)
# sqlalchemy.url = sqlite:///./data/experiments.db

[post_write_hooks]
# 迁移脚本生成后执行钩子
# hooks = black
# black.type = console_scripts
# black.entrypoint = black
# black.options = --line-length 100

[loggers]
keys = root,sqlalchemy,alembic

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARN
handlers = console
qualname =

[logger_sqlalchemy]
level = WARN
handlers =
qualname = sqlalchemy.engine

[logger_alembic]
level = INFO
handlers =
qualname = alembic

[handler_console]
class = StreamHandler
args = (sys.stderr,)
level = NOTSET
formatter = generic

[formatter_generic]
format = %(levelname)-5.5s [%(name)s] %(message)s
datefmt = %H:%M:%S
```

#### 4.1.3 环境配置文件

```python
"""
Alembic环境配置模块

文件名: env.py
路径: backend/alembic/env.py
功能: 配置Alembic迁移环境,支持在线/离线迁移
"""

import sys
from logging.config import fileConfig
from pathlib import Path
from typing import Optional

from alembic import context
from sqlalchemy import engine_from_config, pool
from sqlalchemy.engine import Connection
from sqlalchemy.ext.asyncio import AsyncEngine

# 添加项目根目录到Python路径
sys.path.insert(0, str(Path(__file__).parent.parent))

# 导入所有模型(确保Base.metadata包含所有表)
from models import Base  # noqa
from core.database.engine_factory import create_sqlite_engine  # noqa

# Alembic配置对象
config = context.config

# 日志配置
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

# 元数据对象
target_metadata = Base.metadata


def get_url() -> str:
    """
    获取数据库连接URL。
    
    优先从环境变量读取,其次使用配置文件。
    
    Returns:
        数据库连接URL
    """
    import os
    
    # 从环境变量获取
    db_path = os.environ.get("CAUC_SEP_DB_PATH")
    if db_path:
        return f"sqlite:///{db_path}"
    
    # 从配置文件获取
    return config.get_main_option("sqlalchemy.url", "sqlite:///./data/experiments.db")


def run_migrations_offline() -> None:
    """
    离线迁移模式。
    
    生成SQL脚本,不连接数据库。
    适用于生产环境部署前预览迁移SQL。
    """
    url = get_url()
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
        # SQLite特定配置
        render_as_batch=True,  # 支持SQLite表结构修改
    )

    with context.begin_transaction():
        context.run_migrations()


def do_run_migrations(connection: Connection) -> None:
    """
    执行迁移。
    
    Args:
        connection: 数据库连接
    """
    context.configure(
        connection=connection,
        target_metadata=target_metadata,
        # SQLite特定配置
        render_as_batch=True,  # 支持SQLite表结构修改
        # 比较类型和服务器默认值
        compare_type=True,
        compare_server_default=True,
    )

    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online() -> None:
    """
    在线迁移模式。
    
    连接数据库执行迁移。
    """
    # 创建引擎
    engine = create_sqlite_engine(
        db_path=get_url().replace("sqlite:///", ""),
        echo=False,
    )

    with engine.connect() as connection:
        do_run_migrations(connection)

    engine.dispose()


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

### 4.2 迁移脚本规范

#### 4.2.1 迁移脚本模板

```python
"""
迁移脚本模板

文件名: {revision}_{slug}.py
路径: backend/alembic/versions/
功能: 数据库结构变更迁移脚本
"""

from alembic import op
import sqlalchemy as sa
from typing import Optional

# 迁移版本信息
revision: str = "001"  # 当前版本号
down_revision: Optional[str] = None  # 前一版本号
branch_labels: Optional[str] = None
depends_on: Optional[str] = None


def upgrade() -> None:
    """
    升级数据库版本。
    
    执行数据库结构变更和数据迁移。
    所有变更必须可回滚。
    """
    # 示例:创建用户表
    op.create_table(
        "users",
        sa.Column("id", sa.Integer(), autoincrement=True, nullable=False),
        sa.Column("username", sa.String(50), nullable=False),
        sa.Column("email", sa.String(100), nullable=False),
        sa.Column("password_hash", sa.String(255), nullable=False),
        sa.Column("role", sa.String(20), server_default="user", nullable=False),
        sa.Column("created_at", sa.DateTime(), server_default=sa.text("CURRENT_TIMESTAMP"), nullable=False),
        sa.Column("updated_at", sa.DateTime(), server_default=sa.text("CURRENT_TIMESTAMP"), nullable=False),
        sa.Column("is_active", sa.Boolean(), server_default="1", nullable=False),
        sa.PrimaryKeyConstraint("id"),
        sa.UniqueConstraint("username"),
        sa.UniqueConstraint("email"),
    )
    
    # 创建索引
    op.create_index("ix_users_username", "users", ["username"])
    op.create_index("ix_users_email", "users", ["email"])
    op.create_index("ix_users_role", "users", ["role"])


def downgrade() -> None:
    """
    降级数据库版本。
    
    回滚数据库结构变更。
    必须与upgrade操作完全对应。
    """
    # 删除索引
    op.drop_index("ix_users_role", "users")
    op.drop_index("ix_users_email", "users")
    op.drop_index("ix_users_username", "users")
    
    # 删除表
    op.drop_table("users")
```

### 4.3 迁移最佳实践

#### 4.3.1 迁移前检查清单

```markdown
## 数据库迁移前检查清单

### 环境检查
- [ ] 确认数据库文件路径正确
- [ ] 确认数据库文件可读写
- [ ] 确认磁盘空间充足(至少数据库大小的3倍)
- [ ] 确认没有其他进程访问数据库

### 备份检查
- [ ] 执行完整备份
- [ ] 验证备份文件完整性
- [ ] 记录备份文件路径

### 迁移脚本检查
- [ ] 审查upgrade函数逻辑
- [ ] 审查downgrade函数逻辑
- [ ] 确认downgrade可完整回滚
- [ ] 确认数据迁移逻辑正确

### 测试验证
- [ ] 在测试环境执行迁移
- [ ] 验证迁移后功能正常
- [ ] 验证回滚流程正常
```

#### 4.3.2 迁移命令速查

```bash
# 初始化Alembic
alembic init alembic

# 生成迁移脚本
alembic revision --autogenerate -m "添加用户头像字段"

# 查看当前版本
alembic current

# 查看迁移历史
alembic history

# 升级到最新版本
alembic upgrade head

# 升级到指定版本
alembic upgrade <revision>

# 降级一个版本
alembic downgrade -1

# 降级到指定版本
alembic downgrade <revision>

# 降级到初始状态
alembic downgrade base

# 查看待执行迁移
alembic show head

# 生成SQL脚本(不执行)
alembic upgrade head --sql
```

---

## 5. 相关文档

- [缓存机制与核心数据模型](./hdf5-models.md)
- [README](./README.md)
- [存储方案](../存储方案.md)
- [后端架构](../../03-system-architecture/后端架构.md)

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本 |
| v2.0.0 | 2026-03-28 | Agent | 完善元数据规范，添加版本历史 |

---

**文档结束**

*本文档遵循CAUC-SEP项目文档规范,所有代码示例均来自项目实际实现。*
