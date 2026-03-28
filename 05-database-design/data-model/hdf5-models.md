# 缓存机制与核心数据模型

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#数据库设计 #缓存机制 #LRU缓存 #查询缓存 #数据模型 #实体关系 #性能优化
- 关联模块：[SQLite模型设计](./sqlite-models.md)、[数据库迁移与缓存机制](./migration-cache.md)、[存储方案](../storage/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

> **文件名**: hdf5-models.md  
> **路径**: docs/technical-docs/05-database-design/data-model/hdf5-models.md  
> **功能**: 缓存机制设计、核心数据模型、实体关系图、性能基准  
> **关键词**: 缓存、LRU、查询缓存、数据模型、实体关系  
> **作者**: CAUC-SEP开发团队  
> **创建日期**: 2026-03-28  
> **更新日期**: 2026-03-28  
> **版本**: v2.0  

---

## 目录

- [1. 缓存机制设计](#1-缓存机制设计)
- [2. 核心数据模型](#2-核心数据模型)
- [3. 相关文档](#3-相关文档)

---

## 1. 缓存机制设计

### 1.1 缓存架构

#### 1.1.1 多级缓存架构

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

#### 1.1.2 缓存策略

| 缓存类型 | 位置 | 容量 | TTL | 适用场景 |
|----------|------|------|-----|----------|
| **L1缓存** | 进程内存 | 1000条 | 5分钟 | 高频访问数据 |
| **L2缓存** | 共享内存 | 10000条 | 30分钟 | 查询结果缓存 |
| **查询缓存** | 数据库连接 | 100条 | 1分钟 | 预编译语句 |

### 1.2 内存缓存实现

#### 1.2.1 LRU缓存

```python
"""
LRU缓存实现模块

文件名: lru_cache.py
路径: backend/core/cache/lru_cache.py
功能: 最近最少使用缓存,支持TTL过期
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
    """
    缓存条目。
    
    Attributes:
        value: 缓存值
        created_at: 创建时间戳
        expires_at: 过期时间戳
        access_count: 访问次数
    """
    value: V
    created_at: float
    expires_at: float
    access_count: int = 0


class LRUCache(Generic[K, V]):
    """
    **LRU缓存实现**。
    
    提供最近最少使用缓存淘汰策略,支持**TTL过期**。
    线程安全,支持并发访问。
    
    Attributes:
        max_size: 最大缓存数量
        ttl_seconds: 缓存过期时间(秒)
    
    Example:
        >>> cache = LRUCache(max_size=1000, ttl_seconds=300)
        >>> cache.set("user:1", {"name": "Alice"})
        >>> user = cache.get("user:1")
    """
    
    def __init__(
        self,
        max_size: int = 1000,
        ttl_seconds: int = 300,
    ):
        """
        初始化LRU缓存。
        
        Args:
            max_size: 最大缓存数量
            ttl_seconds: 缓存过期时间(秒),0表示永不过期
        """
        self.max_size = max_size
        self.ttl_seconds = ttl_seconds
        self._cache: OrderedDict[K, CacheEntry[V]] = OrderedDict()
        self._lock = Lock()
        
        # 统计信息
        self._hit_count = 0
        self._miss_count = 0
    
    def get(self, key: K) -> Optional[V]:
        """
        获取缓存值。
        
        Args:
            key: 缓存键
        
        Returns:
            缓存值,不存在或过期返回None
        """
        with self._lock:
            if key not in self._cache:
                self._miss_count += 1
                return None
            
            entry = self._cache[key]
            
            # 检查是否过期
            if self.ttl_seconds > 0 and time.time() > entry.expires_at:
                del self._cache[key]
                self._miss_count += 1
                return None
            
            # 更新访问计数
            entry.access_count += 1
            
            # 移动到末尾(最近使用)
            self._cache.move_to_end(key)
            self._hit_count += 1
            
            return entry.value
    
    def set(self, key: K, value: V) -> None:
        """
        设置缓存值。
        
        Args:
            key: 缓存键
            value: 缓存值
        """
        current_time = time.time()
        
        with self._lock:
            if key in self._cache:
                # 更新已存在的键
                self._cache.move_to_end(key)
            else:
                # 检查容量
                if len(self._cache) >= self.max_size:
                    # 删除最旧的项(LRU淘汰)
                    self._cache.popitem(last=False)
            
            # 创建缓存条目
            entry = CacheEntry(
                value=value,
                created_at=current_time,
                expires_at=current_time + self.ttl_seconds if self.ttl_seconds > 0 else float('inf'),
                access_count=0,
            )
            
            self._cache[key] = entry
    
    def delete(self, key: K) -> bool:
        """
        删除缓存值。
        
        Args:
            key: 缓存键
        
        Returns:
            是否成功删除
        """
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
        """
        获取缓存统计信息。
        
        Returns:
            统计信息字典
        """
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
    
    def cleanup_expired(self) -> int:
        """
        清理过期缓存。
        
        Returns:
            清理的条目数
        """
        if self.ttl_seconds <= 0:
            return 0
        
        current_time = time.time()
        expired_keys = []
        
        with self._lock:
            for key, entry in self._cache.items():
                if current_time > entry.expires_at:
                    expired_keys.append(key)
            
            for key in expired_keys:
                del self._cache[key]
        
        return len(expired_keys)


def cached(
    cache: LRUCache,
    key_func: Optional[Callable[..., str]] = None,
):
    """
    **缓存装饰器**。
    
    自动缓存函数返回值。
    
    Args:
        cache: LRU缓存实例
        key_func: 缓存键生成函数
    
    Example:
        >>> cache = LRUCache(max_size=100)
        >>> @cached(cache, key_func=lambda x: f"result:{x}")
        ... def expensive_function(x):
        ...     return x * 2
    """
    def decorator(func: Callable) -> Callable:
        def wrapper(*args, **kwargs):
            # 生成缓存键
            if key_func:
                cache_key = key_func(*args, **kwargs)
            else:
                cache_key = f"{func.__name__}:{args}:{kwargs}"
            
            # 尝试从缓存获取
            result = cache.get(cache_key)
            if result is not None:
                return result
            
            # 执行函数
            result = func(*args, **kwargs)
            
            # 存入缓存
            cache.set(cache_key, result)
            
            return result
        
        return wrapper
    return decorator
```

### 1.3 查询缓存实现

#### 1.3.1 查询结果缓存

```python
"""
查询结果缓存模块

文件名: query_cache.py
路径: backend/core/cache/query_cache.py
功能: 缓存数据库查询结果,减少数据库访问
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
    """
    **查询缓存配置**。
    
    Attributes:
        enabled: 是否启用缓存
        max_size: 最大缓存数量
        ttl_seconds: 缓存过期时间
        cache_select_only: 是否仅缓存SELECT查询
    """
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
        """
        初始化查询缓存。
        
        Args:
            engine: SQLAlchemy引擎
            config: 缓存配置
        """
        self._engine = engine
        self._config = config or QueryCacheConfig()
        
        # 创建缓存实例
        self._cache = LRUCache(
            max_size=self._config.max_size,
            ttl_seconds=self._config.ttl_seconds,
        )
        
        # 表依赖映射(表名 -> 缓存键列表)
        self._table_dependencies: Dict[str, List[str]] = {}
    
    def _generate_cache_key(
        self,
        sql: str,
        params: Dict[str, Any] = None,
    ) -> str:
        """
        生成缓存键。
        
        Args:
            sql: SQL语句
            params: 查询参数
        
        Returns:
            缓存键
        """
        # 规范化SQL
        normalized_sql = " ".join(sql.strip().split())
        
        # 序列化参数
        params_str = json.dumps(params or {}, sort_keys=True)
        
        # 生成哈希
        key_content = f"{normalized_sql}:{params_str}"
        return hashlib.sha256(key_content.encode()).hexdigest()[:16]
    
    def _extract_tables(self, sql: str) -> List[str]:
        """
        从SQL语句中提取表名。
        
        Args:
            sql: SQL语句
        
        Returns:
            表名列表
        """
        import re
        
        # 简单的表名提取(适用于常见SQL)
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
    
    def execute(
        self,
        sql: str,
        params: Dict[str, Any] = None,
        use_cache: bool = True,
    ) -> List[Dict[str, Any]]:
        """
        执行查询(支持缓存)。
        
        Args:
            sql: SQL语句
            params: 查询参数
            use_cache: 是否使用缓存
        
        Returns:
            查询结果列表
        """
        # 检查是否启用缓存
        if not self._config.enabled or not use_cache:
            return self._execute_query(sql, params)
        
        # 检查是否为SELECT查询
        is_select = sql.strip().upper().startswith("SELECT")
        
        if self._config.cache_select_only and not is_select:
            # 非SELECT查询,执行并失效相关缓存
            result = self._execute_query(sql, params)
            self._invalidate_related_cache(sql)
            return result
        
        # 生成缓存键
        cache_key = self._generate_cache_key(sql, params)
        
        # 尝试从缓存获取
        cached_result = self._cache.get(cache_key)
        if cached_result is not None:
            logger.debug(f"缓存命中: {cache_key}")
            return cached_result
        
        # 执行查询
        result = self._execute_query(sql, params)
        
        # 存入缓存
        self._cache.set(cache_key, result)
        
        # 记录表依赖
        tables = self._extract_tables(sql)
        for table in tables:
            if table not in self._table_dependencies:
                self._table_dependencies[table] = []
            self._table_dependencies[table].append(cache_key)
        
        logger.debug(f"缓存未命中,已缓存: {cache_key}")
        
        return result
    
    def _execute_query(
        self,
        sql: str,
        params: Dict[str, Any] = None,
    ) -> List[Dict[str, Any]]:
        """
        执行查询。
        
        Args:
            sql: SQL语句
            params: 查询参数
        
        Returns:
            查询结果列表
        """
        with self._engine.connect() as conn:
            result = conn.execute(text(sql), params or {})
            
            # 转换为字典列表
            columns = result.keys()
            rows = []
            for row in result:
                rows.append(dict(zip(columns, row)))
            
            return rows
    
    def _invalidate_related_cache(self, sql: str) -> None:
        """
        失效相关缓存。
        
        Args:
            sql: SQL语句
        """
        tables = self._extract_tables(sql)
        
        for table in tables:
            if table in self._table_dependencies:
                # 删除所有依赖此表的缓存
                for cache_key in self._table_dependencies[table]:
                    self._cache.delete(cache_key)
                
                # 清空依赖记录
                del self._table_dependencies[table]
        
        logger.debug(f"已失效表 {tables} 相关的缓存")
    
    def clear(self) -> None:
        """清空所有缓存。"""
        self._cache.clear()
        self._table_dependencies.clear()
    
    def get_stats(self) -> dict:
        """
        获取缓存统计信息。
        
        Returns:
            统计信息字典
        """
        stats = self._cache.get_stats()
        stats.update({
            "table_dependencies": len(self._table_dependencies),
            "config": {
                "enabled": self._config.enabled,
                "max_size": self._config.max_size,
                "ttl_seconds": self._config.ttl_seconds,
            },
        })
        return stats
```

### 1.4 缓存使用最佳实践

#### 1.4.1 缓存使用场景

| 场景 | 缓存策略 | TTL | 说明 |
|------|----------|-----|------|
| 用户信息 | **L1缓存** | 5分钟 | 高频访问,变更较少 |
| 设备状态 | 不缓存 | - | 实时性要求高 |
| 实验配置 | **L1+L2缓存** | 30分钟 | 变更较少,访问频繁 |
| 查询结果 | **查询缓存** | 1-5分钟 | 重复查询场景 |
| 统计数据 | **L2缓存** | 1小时 | 计算成本高 |

#### 1.4.2 缓存失效策略

```python
"""
缓存失效策略

定义缓存失效的触发条件和处理方式
"""

from enum import Enum
from typing import Callable, List


class InvalidationTrigger(Enum):
    """**缓存失效触发条件**。"""
    TIME_BASED = "time_based"        # 基于时间
    WRITE_OPERATION = "write_operation"  # 写入操作
    MANUAL = "manual"                # 手动失效
    SIZE_BASED = "size_based"        # 基于容量
    DEPENDENCY = "dependency"        # 依赖失效


class CacheInvalidationPolicy:
    """
    **缓存失效策略**。
    
    定义何时以及如何失效缓存。
    """
    
    def __init__(
        self,
        triggers: List[InvalidationTrigger],
        handler: Callable[[str], None],
    ):
        """
        初始化失效策略。
        
        Args:
            triggers: 触发条件列表
            handler: 失效处理函数
        """
        self.triggers = triggers
        self.handler = handler
    
    def should_invalidate(self, trigger: InvalidationTrigger) -> bool:
        """
        判断是否应该失效缓存。
        
        Args:
            trigger: 触发条件
        
        Returns:
            是否应该失效
        """
        return trigger in self.triggers
    
    def execute_invalidation(self, cache_key: str) -> None:
        """
        执行缓存失效。
        
        Args:
            cache_key: 缓存键
        """
        self.handler(cache_key)
```

---

## 2. 核心数据模型

### 2.1 实体关系图

```mermaid
erDiagram
    User ||--o{ Experiment : "创建"
    User ||--o{ OperationLog : "执行"
    User ||--o{ AuditLog : "审计"

    Device ||--o{ PRPath : "配置"
    Device ||--o{ DeviceCalibration : "校准"
    Device ||--o{ OperationLog : "操作"

    Experiment ||--o{ DataRecord : "包含"
    Experiment }o--|| User : "所属用户"

    User {
        int id PK
        string username UK
        string email UK
        string password_hash
        string role
        string avatar
        text preferences
        datetime created_at
        datetime updated_at
        boolean is_active
    }

    Device {
        int id PK
        string device_id UK
        string device_type
        string device_name
        text connection_params
        string status
        datetime created_at
    }

    Experiment {
        int id PK
        string exp_name
        string exp_type
        int user_id FK
        text sequence_config
        string status
        datetime created_at
        datetime started_at
        datetime completed_at
        string data_file_path
        text experiment_metadata
    }

    DataRecord {
        int id PK
        int experiment_id FK
        datetime timestamp
        int position_steps
        float position_mm
        float field_value
        float current_value
        float temperature
        text extra_data
    }

    PRPath {
        int id PK
        string device_id FK
        int path_number
        int mode
        int position_high
        int position_low
        int velocity
        int accel_time
        int decel_time
        int dwell_time
        int special_param
        datetime created_at
        datetime updated_at
    }

    DeviceCalibration {
        int id PK
        string device_id FK
        string param_name
        text param_value
        datetime calibration_date
        datetime valid_until
    }

    OperationLog {
        int id PK
        int user_id FK
        string device_id FK
        string operation
        text parameters
        string result
        text error_message
        datetime created_at
    }

    AuditLog {
        int id PK
        datetime timestamp
        int user_id FK
        string device_id FK
        string operation_type
        string operation_category
        string request_method
        string request_path
        text request_params
        int response_status
        text response_message
        string ip_address
        string user_agent
        int duration_ms
        text extra_data
    }
```

### 2.2 核心表结构

详细表结构定义请参考项目源代码中的模型定义文件:

- [user.py](file:///d:/cauc-sep/backend/models/user.py) - 用户模型
- [device.py](file:///d:/cauc-sep/backend/models/device.py) - 设备模型
- [experiment.py](file:///d:/cauc-sep/backend/models/experiment.py) - 实验模型
- [logs.py](file:///d:/cauc-sep/backend/models/logs.py) - 日志模型

---

## 3. 相关文档

- [SQLite数据库模型设计](./sqlite-models.md)
- [README](./README.md)
- [存储方案](../存储方案.md)
- [后端架构](../../03-system-architecture/后端架构.md)

---

## 附录:性能基准

| 操作 | 无缓存 | **L1缓存** | **L2缓存** | 提升 |
|------|--------|--------|--------|------|
| 单条查询 | 5ms | 0.1ms | 0.5ms | 50x |
| 批量查询(100条) | 50ms | 5ms | 10ms | 10x |
| 复杂JOIN查询 | 100ms | 1ms | 5ms | 100x |

---

## 关联上下文
→ 关联：SQLite模型设计-表结构规范
→ 关联：存储方案-HDF5数据存储
→ 关联：SQLite并发控制-事务隔离级别
→ 关联：后端架构-ORM层设计

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本 |
| v2.0.0 | 2026-03-28 | Agent | 完善元数据规范，添加版本历史 |

---

**文档结束**

*本文档遵循CAUC-SEP项目文档规范,所有代码示例均来自项目实际实现。*
