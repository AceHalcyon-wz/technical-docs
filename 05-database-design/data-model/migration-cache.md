<!--
文件名: migration-cache.md
路径: docs/technical-docs/05-database-design/data-model/migration-cache.md
功能: 数据库迁移管理与缓存机制设计
关键词: Alembic, 迁移, 版本控制, LRU缓存, 查询缓存
作者: CAUC-SEP开发团队
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.0
依赖: Alembic 1.13+, SQLAlchemy 2.0+
-->

# 数据库迁移与缓存机制

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#数据库设计 #数据库迁移 #Alembic #版本控制 #LRU缓存 #查询缓存 #迁移管理
- 关联模块：[SQLite模型设计](./sqlite-models.md)、[缓存机制与核心数据模型](./hdf5-models.md)、[存储方案](../storage/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

> **文档版本**: v2.0
> **最后更新**: 2026-03-28
> **返回**: [README.md](./README.md)

## 目录

- [1. 数据库迁移管理](#1-数据库迁移管理)
- [2. 缓存机制设计](#2-缓存机制设计)

---

## 1. 数据库迁移管理

### 1.1 Alembic配置规范

#### 1.1.1 目录结构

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

#### 1.1.2 Alembic配置文件

```ini
# alembic.ini
# Alembic配置文件

[alembic]
script_location = alembic
file_template = %%(year)d%%(month).2d%%(day).2d_%%(hour).2d%%(minute).2d_%%(rev)s_%%(slug)s
timezone = Asia/Shanghai
truncate_slug_length = 40
version_path_separator = os
output_encoding = utf-8

[post_write_hooks]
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

#### 1.1.3 环境配置文件

```python
"""
Alembic环境配置模块

文件名: env.py
路径: backend/alembic/env.py
功能: 配置Alembic迁移环境，支持在线/离线迁移
"""

import sys
from logging.config import fileConfig
from pathlib import Path
from typing import Optional

from alembic import context
from sqlalchemy import engine_from_config, pool
from sqlalchemy.engine import Connection

sys.path.insert(0, str(Path(__file__).parent.parent))

from models import Base
from core.database.engine_factory import create_sqlite_engine

config = context.config

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata


def get_url() -> str:
    """获取数据库连接URL。"""
    import os
    
    db_path = os.environ.get("CAUC_SEP_DB_PATH")
    if db_path:
        return f"sqlite:///{db_path}"
    
    return config.get_main_option("sqlalchemy.url", "sqlite:///./data/experiments.db")


def run_migrations_offline() -> None:
    """离线迁移模式。"""
    url = get_url()
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
        render_as_batch=True,
    )

    with context.begin_transaction():
        context.run_migrations()


def do_run_migrations(connection: Connection) -> None:
    """执行迁移。"""
    context.configure(
        connection=connection,
        target_metadata=target_metadata,
        render_as_batch=True,
        compare_type=True,
        compare_server_default=True,
    )

    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online() -> None:
    """在线迁移模式。"""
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

### 1.2 迁移脚本规范

#### 1.2.1 迁移脚本模板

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

revision: str = "001"
down_revision: Optional[str] = None
branch_labels: Optional[str] = None
depends_on: Optional[str] = None


def upgrade() -> None:
    """
    **升级数据库版本**。
    
    触发条件：执行 `alembic upgrade head` 时自动调用
    执行步骤：
    1. 创建users表
    2. 添加主键约束
    3. 创建索引
    输出标准：表创建成功，索引生效
    异常处理：失败时自动回滚
    """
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
    
    op.create_index("ix_users_username", "users", ["username"])
    op.create_index("ix_users_email", "users", ["email"])
    op.create_index("ix_users_role", "users", ["role"])


def downgrade() -> None:
    """
    **降级数据库版本**。
    
    触发条件：执行 `alembic downgrade` 时自动调用
    执行步骤：
    1. 删除索引
    2. 删除表
    输出标准：表和索引完全删除
    异常处理：失败时抛出异常
    """
    op.drop_index("ix_users_role", "users")
    op.drop_index("ix_users_email", "users")
    op.drop_index("ix_users_username", "users")
    op.drop_table("users")
```

#### 1.2.2 迁移脚本示例

```python
"""
迁移脚本：添加用户头像字段

文件名: 20260328_001_add_user_avatar.py
路径: backend/alembic/versions/
"""

from alembic import op
import sqlalchemy as sa
from typing import Optional

revision: str = "002"
down_revision: Optional[str] = "001"
branch_labels: Optional[str] = None
depends_on: Optional[str] = None


def upgrade() -> None:
    """
    **升级：添加avatar字段**。
    
    触发条件：执行迁移升级时调用
    执行步骤：使用batch_alter_table添加字段
    输出标准：字段添加成功，索引创建完成
    """
    with op.batch_alter_table("users", schema=None) as batch_op:
        batch_op.add_column(
            sa.Column("avatar", sa.String(500), nullable=True)
        )
    
    op.create_index("ix_users_avatar", "users", ["avatar"], unique=False)


def downgrade() -> None:
    """
    **降级：删除avatar字段**。
    
    触发条件：执行迁移降级时调用
    执行步骤：删除索引后删除字段
    输出标准：字段和索引完全删除
    """
    op.drop_index("ix_users_avatar", "users")
    
    with op.batch_alter_table("users", schema=None) as batch_op:
        batch_op.drop_column("avatar")
```

### 1.3 迁移流程管理

#### 1.3.1 迁移流程图

```mermaid
flowchart TD
    A[开始迁移] --> B[备份数据库]
    B --> C[检查当前版本]
    C --> D{需要迁移?}
    D -->|是| E[生成迁移脚本]
    D -->|否| F[完成]
    E --> G[审查迁移脚本]
    G --> H{脚本正确?}
    H -->|是| I[执行迁移]
    H -->|否| J[修改脚本]
    J --> G
    I --> K{迁移成功?}
    K -->|是| L[验证数据完整性]
    K -->|否| M[回滚迁移]
    M --> N[分析错误]
    N --> J
    L --> O{验证通过?}
    O -->|是| P[更新版本号]
    O -->|否| Q[回滚迁移]
    Q --> R[修复数据问题]
    R --> J
    P --> F
```

#### 1.3.2 迁移管理器

```python
"""
数据库迁移管理器

文件名: migration_manager.py
路径: backend/core/database/migration_manager.py
功能: 管理数据库迁移流程，提供备份、回滚、验证能力
"""

import logging
import shutil
from datetime import datetime
from pathlib import Path
from typing import Optional

from alembic import command
from alembic.config import Config
from sqlalchemy import create_engine, text

logger = logging.getLogger(__name__)


class MigrationManager:
    """
    **数据库迁移管理器**。
    
    提供迁移流程管理能力，包含备份、回滚、验证功能。
    """
    
    def __init__(
        self,
        db_path: str,
        alembic_config_path: str,
        backup_dir: str = "./backups/migrations",
    ):
        """
        初始化迁移管理器。
        
        Args:
            db_path: 数据库文件路径
            alembic_config_path: Alembic配置文件路径
            backup_dir: 备份目录
        """
        self.db_path = Path(db_path)
        self.alembic_config_path = Path(alembic_config_path)
        self.backup_dir = Path(backup_dir)
        self.backup_dir.mkdir(parents=True, exist_ok=True)
        self.alembic_config = Config(str(self.alembic_config_path))
    
    def backup_database(self) -> str:
        """
        **备份数据库**。
        
        触发条件：迁移执行前自动调用
        执行步骤：复制数据库文件到备份目录
        输出标准：返回备份文件路径
        异常处理：失败时抛出IOError
        """
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        backup_filename = f"experiments_migration_{timestamp}.db"
        backup_path = self.backup_dir / backup_filename
        
        shutil.copy2(self.db_path, backup_path)
        logger.info(f"数据库备份完成: {backup_path}")
        
        return str(backup_path)
    
    def get_current_version(self) -> Optional[str]:
        """获取当前数据库版本。"""
        try:
            result = command.current(self.alembic_config)
            return result
        except Exception as e:
            logger.warning(f"获取当前版本失败: {e}")
            return None
    
    def execute_migration(
        self,
        target_revision: str = "head",
        backup: bool = True,
    ) -> dict:
        """
        **执行数据库迁移**。
        
        触发条件：调用迁移命令时执行
        执行步骤：
        1. 备份数据库
        2. 获取当前版本
        3. 执行迁移
        4. 验证结果
        输出标准：返回迁移结果字典
        异常处理：失败时记录错误信息
        """
        result = {
            "success": False,
            "backup_path": None,
            "from_version": None,
            "to_version": None,
            "error": None,
        }
        
        try:
            if backup:
                result["backup_path"] = self.backup_database()
            
            result["from_version"] = self.get_current_version()
            command.upgrade(self.alembic_config, target_revision)
            result["to_version"] = self.get_current_version()
            result["success"] = True
            
            logger.info(
                f"迁移成功: {result['from_version']} -> {result['to_version']}"
            )
        
        except Exception as e:
            result["error"] = str(e)
            logger.error(f"迁移失败: {e}")
        
        return result
    
    def rollback_migration(self, backup_path: str) -> bool:
        """
        **回滚迁移（恢复备份）**。
        
        触发条件：迁移失败或手动回滚时调用
        执行步骤：从备份文件恢复数据库
        输出标准：返回是否成功
        异常处理：失败时记录错误日志
        """
        try:
            backup_file = Path(backup_path)
            if not backup_file.exists():
                raise FileNotFoundError(f"备份文件不存在: {backup_path}")
            
            shutil.copy2(backup_file, self.db_path)
            logger.info(f"回滚成功: {backup_path}")
            return True
        
        except Exception as e:
            logger.error(f"回滚失败: {e}")
            return False
    
    def verify_migration(self) -> dict:
        """
        **验证迁移结果**。
        
        触发条件：迁移完成后自动调用
        执行步骤：
        1. 执行完整性检查
        2. 统计表数量
        3. 统计索引数量
        输出标准：返回验证结果字典
        异常处理：失败时记录错误列表
        """
        result = {
            "database_integrity": False,
            "tables_count": 0,
            "indexes_count": 0,
            "errors": [],
        }
        
        try:
            engine = create_engine(f"sqlite:///{self.db_path}")
            
            with engine.connect() as conn:
                integrity_result = conn.execute(text("PRAGMA integrity_check"))
                integrity = integrity_result.scalar()
                result["database_integrity"] = (integrity == "ok")
                
                tables_result = conn.execute(text(
                    "SELECT COUNT(*) FROM sqlite_master WHERE type='table'"
                ))
                result["tables_count"] = tables_result.scalar()
                
                indexes_result = conn.execute(text(
                    "SELECT COUNT(*) FROM sqlite_master WHERE type='index'"
                ))
                result["indexes_count"] = indexes_result.scalar()
            
            engine.dispose()
        
        except Exception as e:
            result["errors"].append(str(e))
        
        return result
```

### 1.4 迁移最佳实践

#### 1.4.1 迁移前检查清单

```markdown
## 数据库迁移前检查清单

### 环境检查
- [ ] 确认数据库文件路径正确
- [ ] 确认数据库文件可读写
- [ ] 确认磁盘空间充足（至少数据库大小的3倍）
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

#### 1.4.2 迁移命令速查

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

# 生成SQL脚本（不执行）
alembic upgrade head --sql
```

---

## 2. 缓存机制设计

### 2.1 缓存架构

#### 2.1.1 多级缓存架构

```mermaid
flowchart TB
    subgraph 应用层
        A[查询请求]
    end
    
    subgraph L1缓存
        B[进程内缓存<br/>LRU Cache]
    end
    
    subgraph L2缓存
        C[查询结果缓存<br/>Redis/Memory]
    end
    
    subgraph 数据层
        D[(SQLite数据库)]
    end
    
    A --> B
    B -->|命中| E[返回结果]
    B -->|未命中| C
    C -->|命中| F[更新L1缓存]
    F --> E
    C -->|未命中| D
    D --> G[更新L2缓存]
    G --> F
```

#### 2.1.2 缓存策略

| 缓存类型 | 位置 | 容量 | TTL | 适用场景 |
|----------|------|------|-----|----------|
| **L1缓存** | 进程内存 | 1000条 | 5分钟 | 高频访问数据 |
| **L2缓存** | 共享内存 | 10000条 | 30分钟 | 查询结果缓存 |
| **查询缓存** | 数据库连接 | 100条 | 1分钟 | 预编译语句 |

### 2.2 内存缓存实现

#### 2.2.1 LRU缓存

```python
"""
LRU缓存实现模块

文件名: lru_cache.py
路径: backend/core/cache/lru_cache.py
功能: 最近最少使用缓存，支持TTL过期
"""

import time
from collections import OrderedDict
from dataclasses import dataclass
from threading import Lock
from typing import Any, Callable, Generic, Optional, TypeVar

K = TypeVar("K")
V = TypeVar("V")


@dataclass
class CacheEntry(Generic[V]):
    """缓存条目。"""
    value: V
    created_at: float
    expires_at: float
    access_count: int = 0


class LRUCache(Generic[K, V]):
    """
    **LRU缓存实现**。
    
    提供最近最少使用缓存淘汰策略,支持**TTL过期**。
    """
    
    def __init__(
        self,
        max_size: int = 1000,
        ttl_seconds: int = 300,
    ):
        self.max_size = max_size
        self.ttl_seconds = ttl_seconds
        self._cache: OrderedDict[K, CacheEntry[V]] = OrderedDict()
        self._lock = Lock()
        self._hit_count = 0
        self._miss_count = 0
    
    def get(self, key: K) -> Optional[V]:
        """获取缓存值。"""
        with self._lock:
            if key not in self._cache:
                self._miss_count += 1
                return None
            
            entry = self._cache[key]
            
            if self.ttl_seconds > 0 and time.time() > entry.expires_at:
                del self._cache[key]
                self._miss_count += 1
                return None
            
            entry.access_count += 1
            self._cache.move_to_end(key)
            self._hit_count += 1
            
            return entry.value
    
    def set(self, key: K, value: V) -> None:
        """设置缓存值。"""
        current_time = time.time()
        
        with self._lock:
            if key in self._cache:
                self._cache.move_to_end(key)
            else:
                if len(self._cache) >= self.max_size:
                    self._cache.popitem(last=False)
            
            entry = CacheEntry(
                value=value,
                created_at=current_time,
                expires_at=current_time + self.ttl_seconds if self.ttl_seconds > 0 else float('inf'),
                access_count=0,
            )
            
            self._cache[key] = entry
    
    def delete(self, key: K) -> bool:
        """删除缓存值。"""
        with self._lock:
            if key in self._cache:
                del self._cache[key]
                return True
            return False
    
    def clear(self) -> None:
        """清空缓存。"""
        with self._lock:
            self._cache.clear()
            self._hit_count = 0
            self._miss_count = 0
    
    def get_stats(self) -> dict:
        """获取缓存统计信息。"""
        with self._lock:
            total_requests = self._hit_count + self._miss_count
            hit_rate = self._hit_count / total_requests if total_requests > 0 else 0.0
            
            return {
                "size": len(self._cache),
                "max_size": self.max_size,
                "hit_count": self._hit_count,
                "miss_count": self._miss_count,
                "hit_rate": hit_rate,
                "ttl_seconds": self.ttl_seconds,
            }


def cached(
    cache: LRUCache,
    key_func: Optional[Callable[..., str]] = None,
):
    """**缓存装饰器**。"""
    def decorator(func: Callable) -> Callable:
        def wrapper(*args, **kwargs):
            if key_func:
                cache_key = key_func(*args, **kwargs)
            else:
                cache_key = f"{func.__name__}:{args}:{kwargs}"
            
            result = cache.get(cache_key)
            if result is not None:
                return result
            
            result = func(*args, **kwargs)
            cache.set(cache_key, result)
            
            return result
        
        return wrapper
    return decorator
```

### 2.3 查询缓存实现

#### 2.3.1 查询结果缓存

```python
"""
查询结果缓存模块

文件名: query_cache.py
路径: backend/core/cache/query_cache.py
功能: 缓存数据库查询结果，减少数据库访问
"""

import hashlib
import json
import logging
from dataclasses import dataclass
from typing import Any, Dict, List, Optional

from sqlalchemy import text
from sqlalchemy.engine import Engine

from .lru_cache import LRUCache

logger = logging.getLogger(__name__)


@dataclass
class QueryCacheConfig:
    """**查询缓存配置**。"""
    enabled: bool = True
    max_size: int = 1000
    ttl_seconds: int = 300
    cache_select_only: bool = True


class QueryCache:
    """
    **查询结果缓存**。
    
    缓存SELECT查询结果,自动失效写入操作相关的缓存。
    """
    
    def __init__(
        self,
        engine: Engine,
        config: QueryCacheConfig = None,
    ):
        self._engine = engine
        self._config = config or QueryCacheConfig()
        self._cache = LRUCache(
            max_size=self._config.max_size,
            ttl_seconds=self._config.ttl_seconds,
        )
        self._table_dependencies: Dict[str, List[str]] = {}
    
    def _generate_cache_key(
        self,
        sql: str,
        params: Dict[str, Any] = None,
    ) -> str:
        """生成缓存键。"""
        normalized_sql = " ".join(sql.strip().split())
        params_str = json.dumps(params or {}, sort_keys=True)
        key_content = f"{normalized_sql}:{params_str}"
        return hashlib.sha256(key_content.encode()).hexdigest()[:16]
    
    def _extract_tables(self, sql: str) -> List[str]:
        """从SQL语句中提取表名。"""
        import re
        
        patterns = [
            r"FROM\s+(\w+)",
            r"JOIN\s+(\w+)",
            r"INTO\s+(\w+)",
            r"UPDATE\s+(\w+)",
        ]
        
        tables = []
        for pattern in patterns:
            matches = re.findall(pattern, sql, re.IGNORECASE)
            tables.extend(matches)
        
        return list(set(tables))
    
    def get(
        self,
        sql: str,
        params: Dict[str, Any] = None,
    ) -> Optional[List[Dict]]:
        """获取缓存的查询结果。"""
        if not self._config.enabled:
            return None
        
        cache_key = self._generate_cache_key(sql, params)
        return self._cache.get(cache_key)
    
    def set(
        self,
        sql: str,
        params: Dict[str, Any],
        result: List[Dict],
    ) -> None:
        """缓存查询结果。"""
        if not self._config.enabled:
            return
        
        if self._config.cache_select_only:
            if not sql.strip().upper().startswith("SELECT"):
                return
        
        cache_key = self._generate_cache_key(sql, params)
        self._cache.set(cache_key, result)
        
        tables = self._extract_tables(sql)
        for table in tables:
            if table not in self._table_dependencies:
                self._table_dependencies[table] = []
            if cache_key not in self._table_dependencies[table]:
                self._table_dependencies[table].append(cache_key)
    
    def invalidate_table(self, table_name: str) -> int:
        """
        **失效指定表相关的所有缓存**。
        
        触发条件：表数据变更时调用
        执行步骤：删除所有依赖该表的缓存键
        输出标准：返回失效的缓存数量
        """
        if table_name not in self._table_dependencies:
            return 0
        
        count = 0
        for cache_key in self._table_dependencies[table_name]:
            self._cache.delete(cache_key)
            count += 1
        
        del self._table_dependencies[table_name]
        return count
    
    def clear(self) -> None:
        """清空所有缓存。"""
        self._cache.clear()
        self._table_dependencies.clear()
```

---

## 相关文档

- [SQLite模型设计](./sqlite-models.md)
- [返回概述](./README.md)

---

## 关联上下文
→ 关联：SQLite模型设计-表结构规范
→ 关联：SQLite并发控制-事务隔离级别
→ 关联：存储方案-数据备份策略
→ 关联：后端架构-数据库层设计

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本 |
| v2.0.0 | 2026-03-28 | Agent | 完善元数据规范，添加版本历史 |

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v2.0.0 | 2026-03-28 | 从data-model.md拆分 | CAUC-SEP开发团队 |

---

*CAUC-SEP 自旋电子器件实验平台 | 数据库设计*
*版本 0.3.0 | (c) 2025-2026 版权所有*
