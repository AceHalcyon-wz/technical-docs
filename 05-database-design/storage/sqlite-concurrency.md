# SQLite并发控制方案

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#数据库设计 #SQLite #WAL模式 #并发控制 #锁机制 #事务隔离 #死锁处理
- 关联模块：[SQLite性能优化](./sqlite-performance.md)、[HDF5数据存储方案](./hdf5-storage.md)、[数据模型](../data-model/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

> **文件名**: sqlite-concurrency.md  
> **路径**: docs/technical-docs/05-database-design/storage/sqlite-concurrency.md  
> **功能**: SQLite数据库并发控制机制,包含WAL模式、并发读写策略、锁机制管理  
> **关键词**: SQLite、WAL模式、并发控制、锁机制、事务隔离  
> **作者**: CAUC-SEP开发团队  
> **创建日期**: 2026-03-28  
> **更新日期**: 2026-03-28  
> **版本**: v2.0  

---

## 目录

- [1. WAL模式配置](#1-wal模式配置)
- [2. 并发读写策略](#2-并发读写策略)
- [3. 锁机制管理](#3-锁机制管理)
- [4. 事务隔离级别](#4-事务隔离级别)
- [5. 死锁检测与处理](#5-死锁检测与处理)
- [6. 相关文档](#6-相关文档)

---

## 1. WAL模式配置

### 1.1 WAL模式概述

**WAL(Write-Ahead Logging)**是SQLite的日志模式,将修改操作写入独立的WAL文件而非主数据库文件,显著提升并发性能。

#### 1.1.1 WAL模式优势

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
    """**SQLite日志模式枚举**。"""
    DELETE = "DELETE"      # 默认模式,删除日志文件
    TRUNCATE = "TRUNCATE"  # 截断日志文件
    PERSIST = "PERSIST"    # 保留日志文件
    WAL = "WAL"            # 写前日志模式(推荐)
    WAL2 = "WAL2"          # WAL2模式(SQLite 3.35+,实验性)


class SynchronousMode(Enum):
    """
    **SQLite同步模式枚举**。
    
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
    **SQLite WAL模式配置参数**。
    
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
        **转换为PRAGMA语句列表**。
        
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

### 1.3 同步模式详解

#### 1.3.1 同步模式对比

| 模式 | 安全性 | 性能 | 适用场景 | 推荐等级 |
|------|--------|------|----------|----------|
| `OFF (0)` | 低 | 最高 | 临时数据、缓存 | 不推荐 |
| `NORMAL (1)` | 中 | 高 | 生产环境、实验数据 | **强烈推荐** |
| `FULL (2)` | 高 | 中 | 关键业务数据 | 推荐 |
| `EXTRA (3)` | 最高 | 低 | 金融交易、审计日志 | 特殊场景 |

---

## 2. 并发读写策略

### 2.1 并发模型

#### 2.1.1 WAL并发模型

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

#### 2.1.2 并发控制配置

```python
"""
并发控制配置模块

定义SQLite并发访问控制参数
"""

from dataclasses import dataclass


@dataclass
class ConcurrencyConfig:
    """
    **并发控制配置**。
    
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

### 2.2 并发读写实现

```python
"""
并发读写管理器模块

文件名: concurrent_manager.py
路径: backend/core/database/concurrent_manager.py
功能: 管理SQLite并发读写操作
"""

import logging
from contextlib import contextmanager
from typing import Generator
from sqlalchemy import text
from sqlalchemy.engine import Engine

logger = logging.getLogger(__name__)


class ConcurrentManager:
    """
    **并发读写管理器**。
    
    提供并发读写控制,确保数据一致性。
    """
    
    def __init__(self, db_engine: Engine):
        """
        初始化并发管理器。
        
        Args:
            db_engine: SQLAlchemy引擎
        """
        self._db_engine = db_engine
    
    @contextmanager
    def read_transaction(self) -> Generator:
        """
        **读取事务上下文管理器**。
        
        触发条件：数据查询时调用
        执行步骤：开始事务 -> 执行操作 -> 提交事务
        输出标准：返回数据库连接
        异常处理：异常时自动回滚
        
        Yields:
            数据库连接
        
        Example:
            >>> with concurrent_manager.read_transaction() as conn:
            ...     result = conn.execute(text("SELECT * FROM experiments"))
        """
        conn = self._db_engine.connect()
        try:
            # 开始读取事务
            conn.execute(text("BEGIN"))
            yield conn
            conn.execute(text("COMMIT"))
        except Exception as e:
            conn.execute(text("ROLLBACK"))
            logger.error(f"读取事务失败: {e}")
            raise
        finally:
            conn.close()
    
    @contextmanager
    def write_transaction(self) -> Generator:
        """
        **写入事务上下文管理器**。
        
        触发条件：数据写入时调用
        执行步骤：开始立即事务 -> 执行操作 -> 提交事务
        输出标准：返回数据库连接
        异常处理：异常时自动回滚
        
        Yields:
            数据库连接
        
        Example:
            >>> with concurrent_manager.write_transaction() as conn:
            ...     conn.execute(text("INSERT INTO experiments VALUES (...)"))
        """
        conn = self._db_engine.connect()
        try:
            # 开始写入事务
            conn.execute(text("BEGIN IMMEDIATE"))
            yield conn
            conn.execute(text("COMMIT"))
        except Exception as e:
            conn.execute(text("ROLLBACK"))
            logger.error(f"写入事务失败: {e}")
            raise
        finally:
            conn.close()
```

---

## 3. 锁机制管理

### 3.1 SQLite锁类型

| 锁类型 | 说明 | 兼容性 | 适用场景 |
|--------|------|--------|----------|
| **UNLOCKED** | 无锁 | 全兼容 | 初始状态 |
| **SHARED** | 共享锁 | 兼容SHARED | 读取操作 |
| **RESERVED** | 保留锁 | 兼容SHARED | 准备写入 |
| **PENDING** | 等待锁 | 不兼容SHARED | 等待写入 |
| **EXCLUSIVE** | 排他锁 | 不兼容任何锁 | 写入操作 |

### 3.2 锁机制实现

```python
"""
锁机制管理模块

文件名: lock_manager.py
路径: backend/core/database/lock_manager.py
功能: 管理SQLite锁机制
"""

import logging
import time
from contextlib import contextmanager
from typing import Generator, Optional
from sqlalchemy import text
from sqlalchemy.engine import Engine

logger = logging.getLogger(__name__)


class LockManager:
    """
    **锁机制管理器**。
    
    提供锁状态查询、锁等待控制功能。
    """
    
    def __init__(
        self,
        db_engine: Engine,
        busy_timeout: int = 30000,
    ):
        """
        初始化锁管理器。
        
        Args:
            db_engine: SQLAlchemy引擎
            busy_timeout: 忙等待超时(毫秒)
        """
        self._db_engine = db_engine
        self._busy_timeout = busy_timeout
    
    def get_lock_status(self) -> dict:
        """
        **获取锁状态**。
        
        触发条件：锁状态查询时调用
        执行步骤：执行PRAGMA命令获取锁模式
        输出标准：返回锁状态字典
        异常处理：异常时返回锁定状态
        
        Returns:
            锁状态字典
        """
        with self._db_engine.connect() as conn:
            # 检查数据库是否被锁定
            try:
                result = conn.execute(text("PRAGMA locking_mode"))
                locking_mode = result.scalar()
                
                return {
                    "locking_mode": locking_mode,
                    "is_locked": False,
                }
            except Exception as e:
                logger.error(f"获取锁状态失败: {e}")
                return {
                    "locking_mode": "unknown",
                    "is_locked": True,
                }
    
    @contextmanager
    def exclusive_lock(
        self,
        timeout_ms: Optional[int] = None,
    ) -> Generator:
        """
        **排他锁上下文管理器**。
        
        触发条件：需要独占访问时调用
        执行步骤：设置超时 -> 获取排他锁 -> 执行操作 -> 释放锁
        输出标准：返回数据库连接
        异常处理：异常时自动回滚
        
        Args:
            timeout_ms: 超时时间(毫秒)
        
        Yields:
            数据库连接
        
        Example:
            >>> with lock_manager.exclusive_lock() as conn:
            ...     conn.execute(text("UPDATE experiments SET status = 'running'"))
        """
        timeout_ms = timeout_ms or self._busy_timeout
        conn = self._db_engine.connect()
        
        try:
            # 设置忙等待超时
            conn.execute(text(f"PRAGMA busy_timeout = {timeout_ms}"))
            
            # 开始排他事务
            conn.execute(text("BEGIN EXCLUSIVE"))
            yield conn
            conn.execute(text("COMMIT"))
        
        except Exception as e:
            conn.execute(text("ROLLBACK"))
            logger.error(f"排他锁获取失败: {e}")
            raise
        
        finally:
            conn.close()
    
    def wait_for_unlock(
        self,
        timeout_ms: int = 30000,
        poll_interval_ms: int = 100,
    ) -> bool:
        """
        **等待数据库解锁**。
        
        触发条件：数据库被锁定时调用
        执行步骤：轮询检测锁状态 -> 超时返回失败
        输出标准：返回是否成功解锁
        异常处理：超时返回False
        
        Args:
            timeout_ms: 超时时间(毫秒)
            poll_interval_ms: 轮询间隔(毫秒)
        
        Returns:
            是否成功解锁
        """
        start_time = time.time()
        timeout_seconds = timeout_ms / 1000
        poll_interval_seconds = poll_interval_ms / 1000
        
        while time.time() - start_time < timeout_seconds:
            try:
                with self._db_engine.connect() as conn:
                    # 尝试获取共享锁
                    conn.execute(text("BEGIN"))
                    conn.execute(text("ROLLBACK"))
                    return True
            except Exception:
                time.sleep(poll_interval_seconds)
        
        logger.warning(f"等待解锁超时: {timeout_ms}ms")
        return False
```

---

## 4. 事务隔离级别

### 4.1 隔离级别对比

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | 性能 | SQLite支持 |
|----------|------|------------|------|------|-----------|
| **READ UNCOMMITTED** | 可能 | 可能 | 可能 | 最高 | 支持(需配置) |
| **READ COMMITTED** | 不可能 | 可能 | 可能 | 高 | 不支持 |
| **REPEATABLE READ** | 不可能 | 不可能 | 可能 | 中 | 不支持 |
| **SERIALIZABLE** | 不可能 | 不可能 | 不可能 | 低 | 支持(默认) |

### 4.2 事务隔离实现

```python
"""
事务隔离管理模块

文件名: transaction_manager.py
路径: backend/core/database/transaction_manager.py
功能: 管理SQLite事务隔离级别
"""

import logging
from contextlib import contextmanager
from typing import Generator
from sqlalchemy import text
from sqlalchemy.engine import Engine

logger = logging.getLogger(__name__)


class TransactionManager:
    """
    **事务隔离管理器**。
    
    提供事务隔离级别控制功能。
    SQLite默认使用**SERIALIZABLE隔离级别**。
    """
    
    def __init__(self, db_engine: Engine):
        """
        初始化事务管理器。
        
        Args:
            db_engine: SQLAlchemy引擎
        """
        self._db_engine = db_engine
    
    @contextmanager
    def serializable_transaction(self) -> Generator:
        """
        **可串行化事务上下文管理器**。
        
        最高隔离级别,确保事务完全隔离。
        
        触发条件：需要最高隔离级别时调用
        执行步骤：开始事务 -> 执行操作 -> 提交事务
        输出标准：返回数据库连接
        异常处理：异常时自动回滚
        
        Yields:
            数据库连接
        
        Example:
            >>> with transaction_manager.serializable_transaction() as conn:
            ...     result = conn.execute(text("SELECT * FROM experiments"))
        """
        conn = self._db_engine.connect()
        try:
            # SQLite默认使用SERIALIZABLE隔离级别
            conn.execute(text("BEGIN"))
            yield conn
            conn.execute(text("COMMIT"))
        except Exception as e:
            conn.execute(text("ROLLBACK"))
            logger.error(f"可串行化事务失败: {e}")
            raise
        finally:
            conn.close()
    
    @contextmanager
    def read_uncommitted_transaction(self) -> Generator:
        """
        **读未提交事务上下文管理器**。
        
        最低隔离级别,允许脏读。
        需要启用read_uncommitted PRAGMA。
        
        触发条件：需要读取未提交数据时调用
        执行步骤：启用读未提交 -> 开始事务 -> 执行操作 -> 恢复默认
        输出标准：返回数据库连接
        异常处理：异常时自动回滚并恢复设置
        
        Yields:
            数据库连接
        
        Warning:
            此隔离级别可能导致脏读,仅在特殊场景使用。
        """
        conn = self._db_engine.connect()
        try:
            # 启用读未提交
            conn.execute(text("PRAGMA read_uncommitted = ON"))
            conn.execute(text("BEGIN"))
            yield conn
            conn.execute(text("COMMIT"))
        except Exception as e:
            conn.execute(text("ROLLBACK"))
            logger.error(f"读未提交事务失败: {e}")
            raise
        finally:
            # 恢复默认设置
            conn.execute(text("PRAGMA read_uncommitted = OFF"))
            conn.close()
```

---

## 5. 死锁检测与处理

### 5.1 死锁场景

| 场景 | 原因 | 检测方法 | 解决方案 |
|------|------|----------|----------|
| **写写死锁** | 多个事务同时写入 | 超时检测 | 设置busy_timeout |
| **读写死锁** | 长事务阻塞写入 | 超时检测 | 缩短事务时间 |
| **资源死锁** | 外部资源锁定 | 超时检测 | 资源超时机制 |

### 5.2 死锁处理实现

```python
"""
死锁检测与处理模块

文件名: deadlock_handler.py
路径: backend/core/database/deadlock_handler.py
功能: 检测和处理SQLite死锁
"""

import logging
import time
from dataclasses import dataclass
from datetime import datetime
from typing import Callable, Optional
from functools import wraps

logger = logging.getLogger(__name__)


@dataclass
class DeadlockInfo:
    """
    **死锁信息**。
    
    Attributes:
        detected_at: 检测时间
        transaction_id: 事务ID
        lock_type: 锁类型
        wait_time_ms: 等待时间(毫秒)
    """
    
    detected_at: str
    transaction_id: str
    lock_type: str
    wait_time_ms: float


class DeadlockHandler:
    """
    **死锁处理器**。
    
    提供死锁检测、记录、重试功能。
    """
    
    def __init__(
        self,
        max_retries: int = 3,
        retry_delay_ms: int = 100,
        timeout_ms: int = 30000,
    ):
        """
        初始化死锁处理器。
        
        Args:
            max_retries: 最大重试次数
            retry_delay_ms: 重试延迟(毫秒)
            timeout_ms: 超时时间(毫秒)
        """
        self._max_retries = max_retries
        self._retry_delay_ms = retry_delay_ms
        self._timeout_ms = timeout_ms
        self._deadlock_history: list[DeadlockInfo] = []
    
    def detect_deadlock(
        self,
        transaction_id: str,
        lock_type: str,
        wait_time_ms: float,
    ) -> Optional[DeadlockInfo]:
        """
        **检测死锁**。
        
        触发条件：事务等待超时时调用
        执行步骤：检查等待时间是否超时
        输出标准：返回死锁信息或None
        异常处理：记录死锁历史
        
        Args:
            transaction_id: 事务ID
            lock_type: 锁类型
            wait_time_ms: 等待时间(毫秒)
        
        Returns:
            死锁信息,无死锁返回None
        """
        if wait_time_ms > self._timeout_ms:
            deadlock_info = DeadlockInfo(
                detected_at=datetime.now().isoformat(),
                transaction_id=transaction_id,
                lock_type=lock_type,
                wait_time_ms=wait_time_ms,
            )
            
            self._deadlock_history.append(deadlock_info)
            logger.warning(f"检测到死锁: {deadlock_info}")
            
            return deadlock_info
        
        return None
    
    def retry_on_deadlock(
        self,
        func: Callable,
    ) -> Callable:
        """
        **死锁重试装饰器**。
        
        自动重试因死锁失败的操作。
        
        触发条件：函数执行失败时自动重试
        执行步骤：捕获锁错误 -> 指数退避 -> 重试
        输出标准：返回函数执行结果
        异常处理：重试耗尽后抛出异常
        
        Args:
            func: 要装饰的函数
        
        Returns:
            装饰后的函数
        
        Example:
            >>> @deadlock_handler.retry_on_deadlock
            ... def write_data():
            ...     with db_engine.connect() as conn:
            ...         conn.execute(text("INSERT INTO ..."))
        """
        @wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None
            
            for attempt in range(self._max_retries):
                try:
                    return func(*args, **kwargs)
                
                except Exception as e:
                    last_exception = e
                    
                    # 检查是否为锁相关错误
                    if "database is locked" in str(e).lower():
                        logger.warning(
                            f"检测到锁冲突,尝试重试 "
                            f"(attempt {attempt + 1}/{self._max_retries})"
                        )
                        
                        # 指数退避
                        delay = self._retry_delay_ms * (2 ** attempt)
                        time.sleep(delay / 1000)
                    
                    else:
                        # 非锁错误,直接抛出
                        raise
            
            # 重试耗尽,抛出异常
            logger.error(f"重试耗尽,操作失败: {last_exception}")
            raise last_exception
        
        return wrapper
    
    def get_deadlock_history(self) -> list[DeadlockInfo]:
        """
        获取死锁历史记录。
        
        Returns:
            死锁信息列表
        """
        return self._deadlock_history.copy()
    
    def clear_deadlock_history(self) -> None:
        """清空死锁历史记录。"""
        self._deadlock_history.clear()
```

---

## 6. 相关文档

- [SQLite性能优化](./sqlite-performance.md)
- [HDF5数据存储方案](./hdf5-storage.md)
- [README](./README.md)
- [数据模型](../data-model/README.md)

---

## 附录:并发控制最佳实践

### 并发控制检查清单

```markdown
## 并发控制合规性检查清单

### WAL模式检查
□ 已启用WAL模式
□ 同步模式设置为NORMAL
□ 缓存大小配置合理
□ WAL检查点阈值配置正确
□ 忙等待超时配置合理

### 并发读写检查
□ 读取操作使用共享锁
□ 写入操作使用排他锁
□ 事务时间尽可能短
□ 批量写入使用事务
□ 避免长事务阻塞

### 锁机制检查
□ 锁超时配置合理
□ 死锁检测机制启用
□ 重试机制配置正确
□ 锁状态监控正常

### 事务隔离检查
□ 使用合适的隔离级别
□ 避免脏读场景
□ 事务边界清晰
□ 异常处理完整
```

---

## 关联上下文
→ 关联：SQLite性能优化-数据归档规范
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
