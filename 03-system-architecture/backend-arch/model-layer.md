<!--
文件名: model-layer.md
路径: docs/technical-docs/03-system-architecture/backend-arch/model-layer.md
功能: Model数据层详细设计文档
作者: CAUC-SEP技术团队
创建日期: 2026-03-28
-->

# Model数据层

## 📌 元数据
- **文档版本**：v2.0.0
- **最后更新**：2026-03-28
- **检索标签**：#Model层 #数据持久化 #SQLite #HDF5 #缓存管理 #Schema设计
- **关联模块**：[后端架构](./README.md)、[Service层](./service-layer.md)、[数据存储](../../04-核心模块/data-storage.md)
- **适用范围**：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. 职责定义](#1-职责定义)
- [2. 目录结构](#2-目录结构)
- [3. ORM模型示例](#3-orm模型示例)
- [4. Pydantic Schema示例](#4-pydantic-schema示例)
- [5. 数据存储服务示例](#5-数据存储服务示例)

---

## 1. 职责定义

Model数据层负责数据持久化和数据校验，**负责以下职责**：

| 职责 | 说明 | 示例 |
|------|------|------|
| 数据持久化 | 数据库CRUD操作、事务管理 | 保存实验数据、查询操作日志 |
| 缓存管理 | 内存缓存、缓存策略、缓存失效 | 设备状态缓存、配置缓存 |
| 数据校验 | 数据完整性校验、约束检查 | 外键约束、唯一性约束 |
| Schema定义 | 定义请求/响应数据模型 | Pydantic模型、ORM模型 |

**禁止事项**：
- 禁止包含业务逻辑
- 禁止调用Service层或Driver层
- 禁止包含硬件通信代码

---

## 2. 目录结构

```
backend/models/               # ORM模型（数据库表映射）
├── __init__.py
├── device.py                 # 设备模型
├── experiment.py             # 实验模型
├── logs.py                   # 日志模型
├── operation_history.py      # 操作历史模型
└── user.py                   # 用户模型

backend/schemas/              # Pydantic模型（API数据校验）
├── __init__.py
├── ammeter.py                # 皮安表Schema
├── analysis.py               # 分析Schema
├── common.py                 # 通用Schema
├── device.py                 # 设备Schema
├── electromagnet.py          # 电磁铁Schema
├── experiment.py             # 实验Schema
├── motor.py                  # 电机Schema
├── piezo.py                  # 压电Schema
└── temperature.py            # 温度Schema

backend/core/storage/         # 存储服务
├── data_storage.py           # 数据存储管理器
├── database.py               # 数据库连接管理
├── timeseries_storage.py     # 时序数据存储（HDF5）
└── index_optimizer.py        # 索引优化器
```

---

## 3. ORM模型示例

```python
"""
实验数据模型

文件名: experiment.py
路径: backend/models/experiment.py
功能: 实验相关的ORM模型定义
"""

from datetime import datetime
from typing import Optional

from sqlalchemy import Column, Integer, String, Float, DateTime, ForeignKey, Text
from sqlalchemy.orm import relationship

from models import Base


class Experiment(Base):
    """
    实验记录表。

    Attributes:
        id: 主键
        name: 实验名称
        description: 实验描述
        status: 实验状态
        created_at: 创建时间
        updated_at: 更新时间
    """
    __tablename__ = "experiments"

    id = Column(Integer, primary_key=True, autoincrement=True)
    name = Column(String(255), nullable=False, comment="实验名称")
    description = Column(Text, nullable=True, comment="实验描述")
    status = Column(String(50), default="created", comment="实验状态")
    created_at = Column(DateTime, default=datetime.now, comment="创建时间")
    updated_at = Column(DateTime, default=datetime.now, onupdate=datetime.now, comment="更新时间")

    # 关联数据记录
    data_records = relationship("DataRecord", back_populates="experiment", cascade="all, delete-orphan")


class DataRecord(Base):
    """
    数据记录表。

    Attributes:
        id: 主键
        experiment_id: 关联实验ID
        timestamp: 时间戳
        channel: 通道号
        value: 测量值
    """
    __tablename__ = "data_records"

    id = Column(Integer, primary_key=True, autoincrement=True)
    experiment_id = Column(Integer, ForeignKey("experiments.id"), nullable=False, comment="实验ID")
    timestamp = Column(DateTime, nullable=False, comment="时间戳")
    channel = Column(Integer, nullable=False, comment="通道号")
    value = Column(Float, nullable=False, comment="测量值")

    # 关联实验
    experiment = relationship("Experiment", back_populates="data_records")
```

---

## 4. Pydantic Schema示例

```python
"""
电机控制数据模型

文件名: motor.py
路径: backend/schemas/motor.py
功能: 电机控制相关的请求/响应数据模型定义
"""

from datetime import datetime
from typing import Optional

from pydantic import BaseModel, Field, field_validator


class MoveRequest(BaseModel):
    """
    电机运动请求模型。

    用于绝对定位和相对定位运动的参数校验。
    """

    target_position: int = Field(
        ...,
        ge=0,
        le=50000,
        description="目标位置（脉冲），范围0-50000"
    )
    speed: int = Field(
        default=500,
        ge=100,
        le=5000,
        description="运动速度（脉冲/秒），范围100-5000"
    )
    acceleration: int = Field(
        default=100,
        ge=10,
        le=1000,
        description="加速度（脉冲/秒²），范围10-1000"
    )
    deceleration: int = Field(
        default=100,
        ge=10,
        le=1000,
        description="减速度（脉冲/秒²），范围10-1000"
    )

    @field_validator("target_position")
    @classmethod
    def validate_position(cls, v: int) -> int:
        """验证目标位置是否为整数。"""
        if not isinstance(v, int):
            raise ValueError("目标位置必须为整数")
        return v


class MotorStatus(BaseModel):
    """
    电机状态响应模型。
    """

    device_id: str = Field(..., description="设备ID")
    status: str = Field(..., description="设备状态")
    current_position: int = Field(..., description="当前位置（脉冲）")
    is_moving: bool = Field(default=False, description="是否正在运动")
    alarm_code: int = Field(default=0, description="报警代码，0表示无报警")
    timestamp: datetime = Field(default_factory=datetime.now, description="时间戳")


class MoveResponse(BaseModel):
    """
    电机运动响应模型。
    """

    success: bool = Field(..., description="操作是否成功")
    data: Optional[dict] = Field(default=None, description="响应数据")
    message: str = Field(default="操作成功", description="响应消息")
```

---

## 5. 数据存储服务示例

```python
"""
数据存储管理器

文件名: data_storage.py
路径: backend/core/storage/data_storage.py
功能: SQLite数据库管理，提供完整的CRUD操作
"""

import logging
from datetime import datetime
from typing import Any, Optional

from sqlalchemy import create_engine, desc
from sqlalchemy.orm import sessionmaker, Session

from models import Base, Experiment, DataRecord, OperationLog
from schemas.experiment import ExperimentCreate, ExperimentUpdate

logger = logging.getLogger(__name__)


class DataStorage:
    """
    数据存储管理器。

    使用SQLite单文件数据库，提供用户、设备、实验、数据记录的完整CRUD操作。

    Attributes:
        db_path: 数据库文件路径
        engine: SQLAlchemy引擎
        Session: 会话工厂
    """

    def __init__(self, db_path: str = "experiments.db") -> None:
        """
        初始化数据存储。

        Args:
            db_path: 数据库文件路径
        """
        self._db_path = db_path
        self.engine = create_engine(
            f"sqlite:///{db_path}",
            connect_args={"check_same_thread": False}
        )

        # 创建表
        Base.metadata.create_all(self.engine)
        self.Session = sessionmaker(bind=self.engine)

        # 开启WAL模式，提升并发性能
        with self.engine.connect() as conn:
            conn.execute("PRAGMA journal_mode=WAL;")
            conn.execute("PRAGMA synchronous=NORMAL;")

        logger.info(f"数据库初始化完成: {db_path}")

    def create_experiment(self, experiment: ExperimentCreate) -> int:
        """
        创建实验记录。

        Args:
            experiment: 实验创建模型

        Returns:
            int: 新创建的实验ID
        """
        with self.Session() as session:
            exp = Experiment(
                name=experiment.name,
                description=experiment.description,
                status="created",
            )
            session.add(exp)
            session.commit()
            logger.info(f"创建实验: id={exp.id}, name={experiment.name}")
            return exp.id

    def get_experiment(self, exp_id: int) -> Optional[Experiment]:
        """
        获取实验记录。

        Args:
            exp_id: 实验ID

        Returns:
            Experiment: 实验记录，不存在则返回None
        """
        with self.Session() as session:
            return session.query(Experiment).filter(Experiment.id == exp_id).first()

    def save_data_record(
        self,
        experiment_id: int,
        timestamp: datetime,
        channel: int,
        value: float,
    ) -> None:
        """
        保存数据记录。

        Args:
            experiment_id: 实验ID
            timestamp: 时间戳
            channel: 通道号
            value: 测量值
        """
        with self.Session() as session:
            record = DataRecord(
                experiment_id=experiment_id,
                timestamp=timestamp,
                channel=channel,
                value=value,
            )
            session.add(record)
            session.commit()

    def log_operation(
        self,
        operation: str,
        device_id: str,
        details: dict[str, Any],
    ) -> None:
        """
        记录操作日志。

        Args:
            operation: 操作类型
            device_id: 设备ID
            details: 操作详情
        """
        with self.Session() as session:
            log = OperationLog(
                operation=operation,
                device_id=device_id,
                details=str(details),
                timestamp=datetime.now(),
            )
            session.add(log)
            session.commit()
```

---

## 相关文档

- [API路由层](./api-layer.md) - 使用Schema进行参数校验
- [Service业务层](./service-layer.md) - 调用Model层进行数据持久化
- [分层反模式警示](./anti-pattern-warning.md) - Model层常见错误示例
- [数据流设计](../data-flow/README.md) - 数据存储流程详解

---

## 关联上下文

→ 上级文档：[后端架构索引](./README.md)
→ 上级调用：[Service业务层](./service-layer.md)
→ 关联：[数据流设计-后端数据流](../data-flow/backend-data-flow.md)

---

**文档修订历史**

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 从backend-architecture.md拆分 |
| v2.1.0 | 2026-03-28 | CAUC-SEP技术团队 | 独立文档，补充关联上下文 |
