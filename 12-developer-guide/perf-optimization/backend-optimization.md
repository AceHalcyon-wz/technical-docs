# 后端优化指南

<!--
文件名: backend-optimization.md
路径: docs/technical-docs/12-developer-guide/perf-optimization/backend-optimization.md
功能: 后端性能优化，包含数据库优化、缓存策略、异步处理
作者: Tech Writer Agent
创建日期: 2026-03-28
版本: v1.0.0
-->

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#后端优化 #数据库优化 #缓存策略 #异步处理 #FastAPI
- 关联模块：数据库服务、缓存服务、API服务
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

**版本**: v1.0.0
**更新日期**: 2026-03-28
**所属模块**: [性能优化指南](./README.md)

---

## 目录

- [数据库优化](#数据库优化)
- [缓存策略](#缓存策略)
- [异步处理](#异步处理)
- [API性能优化](#api性能优化)

---

## 数据库优化

### SQLite优化配置

CAUC-SEP使用SQLite作为主数据库，需要针对性优化：

```python
"""
文件名: backend/core/database.py
功能: 数据库配置与优化
"""

from sqlalchemy import create_engine, event
from sqlalchemy.orm import sessionmaker
from backend.core.config import settings


def get_optimized_engine():
    """
    创建优化后的数据库引擎。

    配置WAL模式、连接池、缓存大小等参数。
    """
    engine = create_engine(
        settings.DATABASE_URL,
        connect_args={
            "check_same_thread": False,
            "timeout": 30,
        },
        pool_size=20,
        max_overflow=10,
        pool_recycle=3600,
        pool_pre_ping=True,
        echo=False,
    )

    # 应用SQLite优化配置
    @event.listens_for(engine, "connect")
    def set_sqlite_pragma(dbapi_connection, connection_record):
        """设置SQLite PRAGMA参数。"""
        cursor = dbapi_connection.cursor()

        # **WAL模式**：提升并发性能
        cursor.execute("PRAGMA journal_mode=WAL;")

        # 同步模式：NORMAL平衡性能和安全
        cursor.execute("PRAGMA synchronous=NORMAL;")

        # 缓存大小：单位KB，负数表示KB
        cursor.execute("PRAGMA cache_size=-64000;")  # 64MB

        # 临时存储：内存模式
        cursor.execute("PRAGMA temp_store=MEMORY;")

        # 锁定模式：NORMAL
        cursor.execute("PRAGMA locking_mode=NORMAL;")

        # 自动VACUUM：增量模式
        cursor.execute("PRAGMA auto_vacuum=INCREMENTAL;")

        cursor.close()

    return engine
```

### 查询优化

#### 索引优化

```python
"""
文件名: models/experiment.py
功能: 实验数据模型，包含索引定义
"""

from sqlalchemy import Column, Integer, String, DateTime, Float, Index
from sqlalchemy.orm import Index
from models.base import Base


class Experiment(Base):
    """实验数据模型。"""

    __tablename__ = "experiments"

    id = Column(Integer, primary_key=True)
    name = Column(String(200), nullable=False)
    status = Column(String(50), nullable=False, index=True)
    user_id = Column(Integer, nullable=False, index=True)
    created_at = Column(DateTime, nullable=False, index=True)
    updated_at = Column(DateTime, nullable=False)

    # 复合索引
    __table_args__ = (
        Index("idx_user_status", "user_id", "status"),
        Index("idx_created_status", "created_at", "status"),
    )
```

#### 查询优化示例

```python
"""
文件名: services/experiment_service.py
功能: 实验服务，包含优化查询
"""

from typing import List, Optional
from sqlalchemy.orm import Session, selectinload, joinedload
from sqlalchemy import and_, or_

from models.experiment import Experiment
from models.experiment_data import ExperimentData


class ExperimentService:
    """实验服务类。"""

    def __init__(self, db: Session):
        self.db = db

    def get_experiments_optimized(
        self,
        user_id: Optional[int] = None,
        status: Optional[str] = None,
        page: int = 1,
        page_size: int = 20,
    ) -> tuple[List[Experiment], int]:
        """
        优化的实验列表查询。

        使用索引覆盖、延迟加载、分页优化。
        """
        # 基础查询
        query = self.db.query(Experiment)

        # 条件过滤（使用索引）
        if user_id:
            query = query.filter(Experiment.user_id == user_id)

        if status:
            query = query.filter(Experiment.status == status)

        # 只查询需要的列（索引覆盖）
        count_query = query.with_entities(Experiment.id)
        total = count_query.count()

        # 分页查询
        offset = (page - 1) * page_size
        items = query.order_by(Experiment.created_at.desc()).offset(offset).limit(page_size).all()

        return items, total

    def get_experiment_with_data(self, experiment_id: int) -> Optional[Experiment]:
        """
        获取实验及其数据（预加载优化）。

        使用joinedload避免N+1查询问题。
        """
        return (
            self.db.query(Experiment)
            .options(
                joinedload(Experiment.data_points),
                selectinload(Experiment.user),
            )
            .filter(Experiment.id == experiment_id)
            .first()
        )

    def batch_insert_data(self, data_list: List[dict]) -> int:
        """
        批量插入数据优化。

        使用批量插入代替循环插入。
        """
        # 批量插入
        objects = [ExperimentData(**data) for data in data_list]
        self.db.bulk_save_objects(objects)
        self.db.commit()

        return len(objects)
```

---

## 缓存策略

### Redis缓存配置

```python
"""
文件名: backend/core/cache.py
功能: Redis缓存管理
"""

from typing import Optional, Any
import json
import redis.asyncio as redis
from datetime import timedelta
import logging

from backend.core.config import settings

logger = logging.getLogger(__name__)


class CacheManager:
    """
    **缓存管理器**。

    提供Redis缓存操作封装，支持序列化、过期时间、命名空间。
    """

    def __init__(self):
        """初始化缓存管理器。"""
        self._client: Optional[redis.Redis] = None
        self._prefix = "cauc_sep:"

    async def initialize(self) -> None:
        """初始化Redis连接。"""
        self._client = redis.from_url(
            settings.REDIS_URL,
            encoding="utf-8",
            decode_responses=True,
        )
        logger.info("Redis缓存连接成功")

    async def close(self) -> None:
        """关闭Redis连接。"""
        if self._client:
            await self._client.close()

    def _make_key(self, key: str) -> str:
        """生成带命名空间的键。"""
        return f"{self._prefix}{key}"

    async def get(self, key: str) -> Optional[Any]:
        """
        获取缓存值。

        Args:
            key: 缓存键

        Returns:
            缓存值，不存在返回None
        """
        full_key = self._make_key(key)
        value = await self._client.get(full_key)

        if value:
            try:
                return json.loads(value)
            except json.JSONDecodeError:
                return value

        return None

    async def set(
        self,
        key: str,
        value: Any,
        expire: Optional[int] = None,
    ) -> bool:
        """
        设置缓存值。

        Args:
            key: 缓存键
            value: 缓存值
            expire: 过期时间（秒）

        Returns:
            设置是否成功
        """
        full_key = self._make_key(key)

        if isinstance(value, (dict, list)):
            value = json.dumps(value, ensure_ascii=False)

        return await self._client.set(full_key, value, ex=expire)

    async def delete(self, key: str) -> bool:
        """删除缓存。"""
        full_key = self._make_key(key)
        return await self._client.delete(full_key) > 0

    async def get_or_set(
        self,
        key: str,
        factory: callable,
        expire: int = 300,
    ) -> Any:
        """
        获取或设置缓存。

        Args:
            key: 缓存键
            factory: 缓存未命中时的数据获取函数
            expire: 过期时间（秒）

        Returns:
            缓存值
        """
        value = await self.get(key)

        if value is not None:
            return value

        # 获取数据
        value = await factory()

        # 设置缓存
        await self.set(key, value, expire)

        return value


# 全局缓存管理器实例
cache_manager = CacheManager()
```

### 缓存装饰器

```python
"""
文件名: backend/core/cache_decorator.py
功能: 缓存装饰器
"""

from functools import wraps
from typing import Callable, Optional
import hashlib
import json
import logging

from backend.core.cache import cache_manager

logger = logging.getLogger(__name__)


def cache_result(
    expire: int = 300,
    key_prefix: str = "",
):
    """
    **结果缓存装饰器**。

    自动缓存函数返回值。

    Args:
        expire: 过期时间（秒）
        key_prefix: 缓存键前缀
    """
    def decorator(func: Callable) -> Callable:
        @wraps(func)
        async def async_wrapper(*args, **kwargs):
            # 生成缓存键
            cache_key = _generate_cache_key(
                key_prefix or func.__name__,
                args,
                kwargs,
            )

            # 尝试获取缓存
            cached = await cache_manager.get(cache_key)
            if cached is not None:
                logger.debug(f"缓存命中: {cache_key}")
                return cached

            # 执行函数
            result = await func(*args, **kwargs)

            # 设置缓存
            await cache_manager.set(cache_key, result, expire)

            return result

        return async_wrapper

    return decorator


def _generate_cache_key(prefix: str, args: tuple, kwargs: dict) -> str:
    """生成缓存键。"""
    key_data = {
        "args": args,
        "kwargs": kwargs,
    }
    key_hash = hashlib.md5(
        json.dumps(key_data, sort_keys=True).encode()
    ).hexdigest()

    return f"{prefix}:{key_hash}"
```

---

## 异步处理

### 后台任务

```python
"""
文件名: backend/services/background_tasks.py
功能: 后台任务处理
"""

from typing import Callable, Any
import asyncio
from concurrent.futures import ThreadPoolExecutor
import logging

logger = logging.getLogger(__name__)


class BackgroundTaskManager:
    """
    **后台任务管理器**。

    管理异步后台任务执行。
    """

    def __init__(self, max_workers: int = 4):
        """
        初始化任务管理器。

        Args:
            max_workers: 最大工作线程数
        """
        self._executor = ThreadPoolExecutor(max_workers=max_workers)
        self._tasks: dict[str, asyncio.Task] = {}

    async def submit(
        self,
        task_id: str,
        func: Callable,
        *args,
        **kwargs,
    ) -> None:
        """
        提交后台任务。

        Args:
            task_id: 任务ID
            func: 任务函数
            args: 位置参数
            kwargs: 关键字参数
        """
        if asyncio.iscoroutinefunction(func):
            task = asyncio.create_task(func(*args, **kwargs))
        else:
            loop = asyncio.get_event_loop()
            task = loop.run_in_executor(
                self._executor,
                func,
                *args,
                **kwargs,
            )

        self._tasks[task_id] = task
        logger.info(f"后台任务已提交: {task_id}")

    async def get_result(self, task_id: str) -> Any:
        """
        获取任务结果。

        Args:
            task_id: 任务ID

        Returns:
            任务结果
        """
        task = self._tasks.get(task_id)
        if not task:
            raise ValueError(f"任务不存在: {task_id}")

        result = await task
        del self._tasks[task_id]

        return result

    def shutdown(self) -> None:
        """关闭任务管理器。"""
        self._executor.shutdown(wait=True)
```

### Celery任务队列

```python
"""
文件名: backend/workers/tasks.py
功能: Celery异步任务定义
"""

from celery import shared_task
import logging

logger = logging.getLogger(__name__)


@shared_task(bind=True, max_retries=3)
def process_experiment_data(self, experiment_id: int):
    """
    处理实验数据任务。

    Args:
        experiment_id: 实验ID
    """
    try:
        logger.info(f"开始处理实验数据: {experiment_id}")

        # 数据处理逻辑
        # ...

        logger.info(f"实验数据处理完成: {experiment_id}")

    except Exception as e:
        logger.error(f"实验数据处理失败: {e}")
        self.retry(exc=e, countdown=60)


@shared_task
def export_experiment_report(experiment_id: int, format: str = "pdf"):
    """
    导出实验报告任务。

    Args:
        experiment_id: 实验ID
        format: 导出格式
    """
    logger.info(f"开始导出实验报告: {experiment_id}, 格式: {format}")

    # 报告生成逻辑
    # ...

    logger.info(f"实验报告导出完成: {experiment_id}")
```

---

## API性能优化

### 响应压缩

```python
"""
文件名: backend/main.py
功能: FastAPI应用入口，包含性能优化配置
"""

from fastapi import FastAPI
from fastapi.middleware.gzip import GZipMiddleware

app = FastAPI(title="CAUC-SEP API")

# 启用Gzip压缩
app.add_middleware(
    GZipMiddleware,
    minimum_size=1000,  # 大于1KB才压缩
    compresslevel=6,    # 压缩级别
)
```

### 响应缓存

```python
"""
文件名: backend/api/v1/experiment.py
功能: 实验API，包含响应缓存
"""

from fastapi import APIRouter, Depends
from fastapi_cache.decorator import cache

from services.experiment_service import ExperimentService

router = APIRouter(prefix="/api/v1/experiments", tags=["experiments"])


@router.get("")
@cache(expire=60)  # 缓存60秒
async def list_experiments(
    page: int = 1,
    page_size: int = 20,
    service: ExperimentService = Depends(),
):
    """获取实验列表（带缓存）。"""
    return await service.get_experiments_optimized(page=page, page_size=page_size)
```

---

## 相关文档

- [返回性能优化指南](./README.md)
- [前端优化指南](./frontend-optimization.md)
- [API扩展指南](../api-extension.md)
- [模块开发指南](../module-development.md)

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，从原大文件拆分创建 | Agent |

---

## 关联上下文
→ 关联：[性能优化指南-性能指标](./README.md#性能指标)
→ 关联：[前端优化指南-资源优化](./frontend-optimization.md#资源优化)
→ 关联：[API扩展指南-中间件开发](../api-extension.md#中间件开发)

---

*CAUC-SEP 自旋电子器件实验平台 | 开发者指南*
*版本 0.3.0 | (c) 2025-2026 版权所有*
