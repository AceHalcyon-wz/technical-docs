# 模块开发指南

<!--
文件名: module-development.md
路径: docs/technical-docs/12-developer-guide/module-development.md
功能: 模块开发指南，介绍模块架构、开发流程、测试规范、发布流程
作者: Tech Writer Agent
创建日期: 2026-03-15
版本: 1.0
-->

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#后端开发 #前端开发 #模块开发 #开发流程 #测试规范
- 关联模块：后端模块、前端模块、设备驱动、数据服务
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

**版本**: v1.0.0
**更新日期**: 2026-03-28
**适用对象**: 全栈开发人员、模块开发者

---

## 目录

1. [概述](#1-概述)
2. [模块架构](#2-模块架构)
3. [开发流程](#3-开发流程)
4. [后端模块开发](#4-后端模块开发)
5. [前端模块开发](#5-前端模块开发)
6. [测试规范](#6-测试规范)
7. [发布流程](#7-发布流程)

---

## 1. 概述

本文档介绍CAUC-SEP自旋电子器件实验平台的模块开发规范和流程，包括模块架构设计、开发流程、测试规范和发布流程。

### 1.1 模块化设计原则

CAUC-SEP采用模块化架构设计，遵循以下原则：

| 原则 | 说明 |
|------|------|
| **单一职责** | 每个模块只负责一个特定功能 |
| **高内聚低耦合** | 模块内部紧密关联，模块间松散耦合 |
| **接口隔离** | 通过明确定义的接口进行模块间通信 |
| **依赖倒置** | 高层模块不依赖低层模块，都依赖抽象 |
| **开闭原则** | 对扩展开放，对修改关闭 |

### 1.2 模块分类

```
CAUC-SEP 模块分类
├── 核心模块 (Core)
│   ├── 数据库模块 (database)
│   ├── 配置模块 (config)
│   ├── 日志模块 (logging)
│   └── 缓存模块 (cache)
├── 设备模块 (Devices)
│   ├── 电机驱动 (motor)
│   ├── 电磁铁驱动 (magnet)
│   ├── 采集卡驱动 (daq)
│   └── 仪器驱动 (instruments)
├── 业务模块 (Services)
│   ├── 实验管理 (experiment)
│   ├── 数据分析 (analysis)
│   ├── 用户管理 (user)
│   └── 系统监控 (monitor)
└── 接口模块 (API)
    ├── REST API (rest)
    ├── WebSocket (websocket)
    └── gRPC (grpc)
```

---

## 2. 模块架构

### 2.1 后端模块架构

```
backend/
├── core/                    # 核心模块
│   ├── __init__.py
│   ├── config.py           # 配置管理
│   ├── database.py         # 数据库连接
│   ├── logging.py          # 日志配置
│   ├── cache.py            # 缓存管理
│   └── dependencies.py     # 依赖注入
├── models/                  # 数据模型
│   ├── __init__.py
│   ├── base.py             # 基础模型
│   ├── user.py             # 用户模型
│   ├── experiment.py       # 实验模型
│   └── device.py           # 设备模型
├── schemas/                 # Pydantic模式
│   ├── __init__.py
│   ├── user.py
│   ├── experiment.py
│   └── device.py
├── services/                # 业务服务
│   ├── __init__.py
│   ├── experiment_service.py
│   ├── analysis_service.py
│   └── user_service.py
├── drivers/                 # 设备驱动
│   ├── __init__.py
│   ├── base_driver.py      # 驱动基类
│   ├── motor_driver.py     # 电机驱动
│   └── magnet_driver.py    # 电磁铁驱动
├── api/                     # API路由
│   ├── __init__.py
│   ├── v1/
│   │   ├── __init__.py
│   │   ├── experiment.py
│   │   ├── device.py
│   │   └── user.py
│   └── websocket.py
├── middleware/              # 中间件
│   ├── __init__.py
│   ├── auth.py
│   ├── rate_limit.py
│   └── audit.py
└── utils/                   # 工具函数
    ├── __init__.py
    ├── validators.py
    └── helpers.py
```

### 2.2 前端模块架构

```
frontend/
├── src/
│   ├── main.ts             # 入口文件
│   ├── App.vue             # 根组件
│   ├── api/                # API封装
│   │   ├── index.ts
│   │   ├── experiment.ts
│   │   ├── device.ts
│   │   └── user.ts
│   ├── components/         # 组件
│   │   ├── common/         # 通用组件
│   │   ├── experiment/     # 实验组件
│   │   ├── device/         # 设备组件
│   │   └── charts/         # 图表组件
│   ├── composables/        # 组合式函数
│   │   ├── use-experiment.ts
│   │   ├── use-device.ts
│   │   └── use-websocket.ts
│   ├── stores/             # 状态管理
│   │   ├── index.ts
│   │   ├── experiment.ts
│   │   ├── device.ts
│   │   └── user.ts
│   ├── types/              # 类型定义
│   │   ├── index.ts
│   │   ├── experiment.ts
│   │   ├── device.ts
│   │   └── user.ts
│   ├── utils/              # 工具函数
│   │   ├── request.ts
│   │   ├── format.ts
│   │   └── validators.ts
│   └── views/              # 页面视图
│       ├── experiment/
│       ├── device/
│       └── settings/
├── public/                 # 静态资源
└── tests/                  # 测试文件
```

### 2.3 模块依赖关系

```mermaid
graph TB
    subgraph "前端层"
        Views[视图层]
        Components[组件层]
        Stores[状态层]
        API[API层]
    end

    subgraph "后端层"
        Router[路由层]
        Service[服务层]
        Driver[驱动层]
        Model[模型层]
    end

    subgraph "核心层"
        Core[核心模块]
        DB[数据库]
        Cache[缓存]
    end

    Views --> Components
    Components --> Stores
    Stores --> API
    API --> Router
    Router --> Service
    Service --> Driver
    Service --> Model
    Model --> DB
    Service --> Cache
    Driver --> Core
```

---

## 3. 开发流程

### 3.1 模块开发流程图

```mermaid
flowchart TD
    A[需求分析] --> B[技术设计]
    B --> C[接口定义]
    C --> D[编码实现]
    D --> E[单元测试]
    E --> F{测试通过?}
    F -->|否| D
    F -->|是| G[代码审查]
    G --> H{审查通过?}
    H -->|否| D
    H -->|是| I[集成测试]
    I --> J[文档编写]
    J --> K[发布部署]
```

### 3.2 开发流程详解

#### 3.2.1 需求分析阶段

**触发条件**：收到新功能需求或缺陷修复请求

**执行步骤**：
1. 分析需求的功能范围和技术复杂度
2. 评估对现有模块的影响
3. 确定模块边界和接口设计
4. 编写需求文档

**输出标准**：
- 需求分析文档
- 技术可行性评估报告
- 模块依赖关系图

#### 3.2.2 技术设计阶段

**触发条件**：需求分析完成并通过评审

**执行步骤**：
1. 设计模块架构和类图
2. 定义数据模型和接口
3. 设计数据库表结构
4. 编写技术设计文档

**输出标准**：
- 技术设计文档
- 接口定义文档
- 数据库设计文档

#### 3.2.3 编码实现阶段

**触发条件**：技术设计完成并通过评审

**执行步骤**：
1. 创建模块目录结构
2. 实现核心功能代码
3. 编写单元测试
4. 代码格式化和静态检查

**输出标准**：
- 可运行的代码
- 单元测试用例
- 代码检查报告

---

## 4. 后端模块开发

### 4.1 创建新模块

#### 4.1.1 模块目录结构

创建新模块时，需要遵循以下目录结构：

```python
# backend/services/new_module/
"""
文件名: new_module/__init__.py
功能: 新模块初始化
"""

from .service import NewModuleService
from .schemas import NewModuleCreate, NewModuleUpdate, NewModuleResponse

__all__ = [
    "NewModuleService",
    "NewModuleCreate",
    "NewModuleUpdate",
    "NewModuleResponse",
]
```

#### 4.1.2 数据模型定义

```python
"""
文件名: models/new_module.py
功能: 新模块数据模型
"""

from datetime import datetime
from typing import Optional
from sqlalchemy import Column, Integer, String, DateTime, Text, Boolean
from sqlalchemy.orm import relationship

from models.base import Base


class NewModule(Base):
    """
    **新模块数据模型**。

    存储新模块相关数据。
    """

    __tablename__ = "new_modules"

    id = Column(Integer, primary_key=True, index=True, comment="主键ID")
    name = Column(String(100), nullable=False, index=True, comment="名称")
    description = Column(Text, nullable=True, comment="描述")
    status = Column(String(20), default="active", comment="状态")
    is_active = Column(Boolean, default=True, comment="是否激活")

    # 时间戳
    created_at = Column(DateTime, default=datetime.utcnow, comment="创建时间")
    updated_at = Column(
        DateTime,
        default=datetime.utcnow,
        onupdate=datetime.utcnow,
        comment="更新时间",
    )

    # 关联关系
    # items = relationship("NewModuleItem", back_populates="module")

    def __repr__(self) -> str:
        return f"<NewModule(id={self.id}, name='{self.name}')>"
```

#### 4.1.3 Pydantic模式定义

```python
"""
文件名: schemas/new_module.py
功能: 新模块Pydantic模式
"""

from datetime import datetime
from typing import Optional, List
from pydantic import BaseModel, Field, validator


class NewModuleBase(BaseModel):
    """新模块基础模式。"""

    name: str = Field(..., min_length=1, max_length=100, description="名称")
    description: Optional[str] = Field(None, max_length=500, description="描述")


class NewModuleCreate(NewModuleBase):
    """新模块创建模式。"""

    pass


class NewModuleUpdate(BaseModel):
    """新模块更新模式。"""

    name: Optional[str] = Field(None, min_length=1, max_length=100)
    description: Optional[str] = Field(None, max_length=500)
    status: Optional[str] = Field(None, max_length=20)

    @validator("status")
    def validate_status(cls, v):
        """验证状态值。"""
        allowed = ["active", "inactive", "pending"]
        if v and v not in allowed:
            raise ValueError(f"状态必须是: {allowed}")
        return v


class NewModuleResponse(NewModuleBase):
    """新模块响应模式。"""

    id: int
    status: str
    is_active: bool
    created_at: datetime
    updated_at: datetime

    class Config:
        from_attributes = True


class NewModuleListResponse(BaseModel):
    """新模块列表响应模式。"""

    items: List[NewModuleResponse]
    total: int
    page: int
    page_size: int
```

#### 4.1.4 服务层实现

```python
"""
文件名: services/new_module_service.py
功能: 新模块服务层实现
"""

from typing import List, Optional
from sqlalchemy.orm import Session
from sqlalchemy import and_

from models.new_module import NewModule
from schemas.new_module import (
    NewModuleCreate,
    NewModuleUpdate,
    NewModuleResponse,
)
import logging

logger = logging.getLogger(__name__)


class NewModuleService:
    """
    **新模块服务类**。

    提供新模块的CRUD操作和业务逻辑。
    """

    def __init__(self, db: Session):
        """
        初始化服务。

        Args:
            db: 数据库会话
        """
        self.db = db

    def create(self, data: NewModuleCreate) -> NewModule:
        """
        创建新模块记录。

        Args:
            data: 创建数据

        Returns:
            创建的模块对象
        """
        module = NewModule(**data.model_dump())
        self.db.add(module)
        self.db.commit()
        self.db.refresh(module)

        logger.info(f"创建新模块: {module.name}")
        return module

    def get_by_id(self, module_id: int) -> Optional[NewModule]:
        """
        根据ID获取模块。

        Args:
            module_id: 模块ID

        Returns:
            模块对象，不存在返回None
        """
        return self.db.query(NewModule).filter(
            NewModule.id == module_id
        ).first()

    def get_list(
        self,
        page: int = 1,
        page_size: int = 20,
        status: Optional[str] = None,
    ) -> tuple[List[NewModule], int]:
        """
        获取模块列表。

        Args:
            page: 页码
            page_size: 每页数量
            status: 状态过滤

        Returns:
            (模块列表, 总数)
        """
        query = self.db.query(NewModule).filter(NewModule.is_active == True)

        if status:
            query = query.filter(NewModule.status == status)

        total = query.count()
        items = query.offset((page - 1) * page_size).limit(page_size).all()

        return items, total

    def update(
        self,
        module_id: int,
        data: NewModuleUpdate,
    ) -> Optional[NewModule]:
        """
        更新模块。

        Args:
            module_id: 模块ID
            data: 更新数据

        Returns:
            更新后的模块对象，不存在返回None
        """
        module = self.get_by_id(module_id)
        if not module:
            return None

        update_data = data.model_dump(exclude_unset=True)
        for key, value in update_data.items():
            setattr(module, key, value)

        self.db.commit()
        self.db.refresh(module)

        logger.info(f"更新模块: {module.name}")
        return module

    def delete(self, module_id: int) -> bool:
        """
        删除模块（软删除）。

        Args:
            module_id: 模块ID

        Returns:
            删除是否成功
        """
        module = self.get_by_id(module_id)
        if not module:
            return False

        module.is_active = False
        self.db.commit()

        logger.info(f"删除模块: {module.name}")
        return True
```

#### 4.1.5 API路由实现

```python
"""
文件名: api/v1/new_module.py
功能: 新模块API路由
"""

from typing import Optional
from fastapi import APIRouter, Depends, HTTPException, Query, status

from sqlalchemy.orm import Session

from core.dependencies import get_db, get_current_user
from models.user import User
from services.new_module_service import NewModuleService
from schemas.new_module import (
    NewModuleCreate,
    NewModuleUpdate,
    NewModuleResponse,
    NewModuleListResponse,
)

router = APIRouter(
    prefix="/api/v1/new-modules",
    tags=["new-modules"],
)


@router.post(
    "",
    response_model=NewModuleResponse,
    status_code=status.HTTP_201_CREATED,
    summary="创建新模块",
)
async def create_module(
    data: NewModuleCreate,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    """
    创建新模块。

    需要认证用户权限。
    """
    service = NewModuleService(db)
    module = service.create(data)
    return module


@router.get(
    "",
    response_model=NewModuleListResponse,
    summary="获取模块列表",
)
async def list_modules(
    page: int = Query(1, ge=1, description="页码"),
    page_size: int = Query(20, ge=1, le=100, description="每页数量"),
    status: Optional[str] = Query(None, description="状态过滤"),
    db: Session = Depends(get_db),
):
    """获取模块列表，支持分页和状态过滤。"""
    service = NewModuleService(db)
    items, total = service.get_list(page, page_size, status)

    return NewModuleListResponse(
        items=[NewModuleResponse.model_validate(item) for item in items],
        total=total,
        page=page,
        page_size=page_size,
    )


@router.get(
    "/{module_id}",
    response_model=NewModuleResponse,
    summary="获取模块详情",
)
async def get_module(
    module_id: int,
    db: Session = Depends(get_db),
):
    """获取指定模块的详细信息。"""
    service = NewModuleService(db)
    module = service.get_by_id(module_id)

    if not module:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"模块 {module_id} 不存在",
        )

    return module


@router.put(
    "/{module_id}",
    response_model=NewModuleResponse,
    summary="更新模块",
)
async def update_module(
    module_id: int,
    data: NewModuleUpdate,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    """更新模块信息。"""
    service = NewModuleService(db)
    module = service.update(module_id, data)

    if not module:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"模块 {module_id} 不存在",
        )

    return module


@router.delete(
    "/{module_id}",
    status_code=status.HTTP_204_NO_CONTENT,
    summary="删除模块",
)
async def delete_module(
    module_id: int,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    """删除指定模块（软删除）。"""
    service = NewModuleService(db)
    success = service.delete(module_id)

    if not success:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"模块 {module_id} 不存在",
        )

    return None
```

---

## 5. 前端模块开发

### 5.1 创建新组件

#### 5.1.1 组件文件结构

```typescript
/**
 * @file components/new-module/ModuleCard.vue
 * @description 新模块卡片组件
 * @author Tech Writer Agent
 * @date 2026-03-15
 */

<template>
  <div class="module-card">
    <div class="module-card__header">
      <h3 class="module-card__title">{{ module.name }}</h3>
      <el-tag :type="statusTagType">{{ statusLabel }}</el-tag>
    </div>

    <div class="module-card__content">
      <p class="module-card__description">
        {{ module.description || '暂无描述' }}
      </p>

      <div class="module-card__meta">
        <span class="module-card__time">
          创建于: {{ formatTime(module.created_at) }}
        </span>
      </div>
    </div>

    <div class="module-card__actions">
      <el-button type="primary" size="small" @click="handleEdit">
        编辑
      </el-button>
      <el-button type="danger" size="small" @click="handleDelete">
        删除
      </el-button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import { formatTime } from '@/utils/format';
import type { NewModule } from '@/types/new-module';

interface Props {
  module: NewModule;
}

const props = defineProps<Props>();

const emit = defineEmits<{
  (e: 'edit', id: number): void;
  (e: 'delete', id: number): void;
}>();

const statusTagType = computed(() => {
  const types: Record<string, string> = {
    active: 'success',
    inactive: 'info',
    pending: 'warning',
  };
  return types[props.module.status] || 'info';
});

const statusLabel = computed(() => {
  const labels: Record<string, string> = {
    active: '活跃',
    inactive: '未激活',
    pending: '待处理',
  };
  return labels[props.module.status] || props.module.status;
});

function handleEdit(): void {
  emit('edit', props.module.id);
}

function handleDelete(): void {
  emit('delete', props.module.id);
}
</script>

<style scoped lang="scss">
.module-card {
  border: 1px solid var(--color-border);
  border-radius: 8px;
  padding: 16px;
  background: var(--color-bg-container);

  &__header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
  }

  &__title {
    margin: 0;
    font-size: 16px;
    font-weight: 600;
  }

  &__content {
    margin-bottom: 12px;
  }

  &__description {
    color: var(--color-text-secondary);
    margin: 0 0 8px 0;
  }

  &__meta {
    font-size: 12px;
    color: var(--color-text-tertiary);
  }

  &__actions {
    display: flex;
    gap: 8px;
  }
}
</style>
```

#### 5.1.2 API封装

```typescript
/**
 * @file api/new-module.ts
 * @description 新模块API封装
 */

import { request } from '@/utils/request';
import type {
  NewModule,
  NewModuleCreate,
  NewModuleUpdate,
  NewModuleListResponse,
} from '@/types/new-module';

const BASE_URL = '/api/v1/new-modules';

/**
 * 新模块API服务
 */
export const newModuleApi = {
  /**
   * 获取模块列表
   */
  async getList(params?: {
    page?: number;
    page_size?: number;
    status?: string;
  }): Promise<NewModuleListResponse> {
    return request.get(BASE_URL, { params });
  },

  /**
   * 获取模块详情
   */
  async getById(id: number): Promise<NewModule> {
    return request.get(`${BASE_URL}/${id}`);
  },

  /**
   * 创建模块
   */
  async create(data: NewModuleCreate): Promise<NewModule> {
    return request.post(BASE_URL, data);
  },

  /**
   * 更新模块
   */
  async update(id: number, data: NewModuleUpdate): Promise<NewModule> {
    return request.put(`${BASE_URL}/${id}`, data);
  },

  /**
   * 删除模块
   */
  async delete(id: number): Promise<void> {
    return request.delete(`${BASE_URL}/${id}`);
  },
};
```

#### 5.1.3 类型定义

```typescript
/**
 * @file types/new-module.ts
 * @description 新模块类型定义
 */

/** 模块状态类型 */
export type ModuleStatus = 'active' | 'inactive' | 'pending';

/** 新模块基础接口 */
export interface NewModule {
  id: number;
  name: string;
  description: string | null;
  status: ModuleStatus;
  is_active: boolean;
  created_at: string;
  updated_at: string;
}

/** 创建模块请求参数 */
export interface NewModuleCreate {
  name: string;
  description?: string;
}

/** 更新模块请求参数 */
export interface NewModuleUpdate {
  name?: string;
  description?: string;
  status?: ModuleStatus;
}

/** 模块列表响应 */
export interface NewModuleListResponse {
  items: NewModule[];
  total: number;
  page: number;
  page_size: number;
}
```

### 5.2 组合式函数

```typescript
/**
 * @file composables/use-new-module.ts
 * @description 新模块组合式函数
 */

import { ref, computed } from 'vue';
import { newModuleApi } from '@/api/new-module';
import type { NewModule, NewModuleCreate, NewModuleUpdate } from '@/types/new-module';

/**
 * 新模块管理组合式函数
 */
export function useNewModule() {
  const modules = ref<NewModule[]>([]);
  const currentModule = ref<NewModule | null>(null);
  const loading = ref(false);
  const error = ref<Error | null>(null);
  const total = ref(0);

  /**
   * 加载模块列表
   */
  async function fetchList(params?: {
    page?: number;
    page_size?: number;
    status?: string;
  }): Promise<void> {
    loading.value = true;
    error.value = null;

    try {
      const response = await newModuleApi.getList(params);
      modules.value = response.items;
      total.value = response.total;
    } catch (e) {
      error.value = e as Error;
    } finally {
      loading.value = false;
    }
  }

  /**
   * 加载单个模块
   */
  async function fetchById(id: number): Promise<void> {
    loading.value = true;
    error.value = null;

    try {
      currentModule.value = await newModuleApi.getById(id);
    } catch (e) {
      error.value = e as Error;
    } finally {
      loading.value = false;
    }
  }

  /**
   * 创建模块
   */
  async function create(data: NewModuleCreate): Promise<NewModule | null> {
    loading.value = true;
    error.value = null;

    try {
      const module = await newModuleApi.create(data);
      modules.value.push(module);
      total.value += 1;
      return module;
    } catch (e) {
      error.value = e as Error;
      return null;
    } finally {
      loading.value = false;
    }
  }

  /**
   * 更新模块
   */
  async function update(id: number, data: NewModuleUpdate): Promise<NewModule | null> {
    loading.value = true;
    error.value = null;

    try {
      const module = await newModuleApi.update(id, data);
      const index = modules.value.findIndex(m => m.id === id);
      if (index !== -1) {
        modules.value[index] = module;
      }
      return module;
    } catch (e) {
      error.value = e as Error;
      return null;
    } finally {
      loading.value = false;
    }
  }

  /**
   * 删除模块
   */
  async function remove(id: number): Promise<boolean> {
    loading.value = true;
    error.value = null;

    try {
      await newModuleApi.delete(id);
      modules.value = modules.value.filter(m => m.id !== id);
      total.value -= 1;
      return true;
    } catch (e) {
      error.value = e as Error;
      return false;
    } finally {
      loading.value = false;
    }
  }

  return {
    modules,
    currentModule,
    loading,
    error,
    total,
    fetchList,
    fetchById,
    create,
    update,
    remove,
  };
}
```

---

## 6. 测试规范

### 6.1 单元测试规范

#### 6.1.1 Python单元测试

```python
"""
文件名: tests/test_new_module_service.py
功能: 新模块服务单元测试
"""

import pytest
from sqlalchemy.orm import Session

from services.new_module_service import NewModuleService
from schemas.new_module import NewModuleCreate, NewModuleUpdate
from models.new_module import NewModule


class TestNewModuleService:
    """新模块服务测试类。"""

    @pytest.fixture
    def service(self, db_session: Session) -> NewModuleService:
        """创建服务实例。"""
        return NewModuleService(db_session)

    def test_create_module(self, service: NewModuleService):
        """测试创建模块。"""
        data = NewModuleCreate(
            name="测试模块",
            description="这是一个测试模块",
        )

        module = service.create(data)

        assert module.id is not None
        assert module.name == "测试模块"
        assert module.status == "active"
        assert module.is_active is True

    def test_get_by_id(self, service: NewModuleService):
        """测试根据ID获取模块。"""
        # 先创建
        data = NewModuleCreate(name="测试模块")
        created = service.create(data)

        # 再查询
        module = service.get_by_id(created.id)

        assert module is not None
        assert module.id == created.id
        assert module.name == "测试模块"

    def test_get_by_id_not_found(self, service: NewModuleService):
        """测试获取不存在的模块。"""
        module = service.get_by_id(99999)
        assert module is None

    def test_update_module(self, service: NewModuleService):
        """测试更新模块。"""
        # 创建
        data = NewModuleCreate(name="原始名称")
        created = service.create(data)

        # 更新
        update_data = NewModuleUpdate(name="新名称", status="inactive")
        updated = service.update(created.id, update_data)

        assert updated is not None
        assert updated.name == "新名称"
        assert updated.status == "inactive"

    def test_delete_module(self, service: NewModuleService):
        """测试删除模块。"""
        # 创建
        data = NewModuleCreate(name="待删除模块")
        created = service.create(data)

        # 删除
        success = service.delete(created.id)
        assert success is True

        # 验证已删除
        module = service.get_by_id(created.id)
        assert module is None
```

#### 6.1.2 TypeScript单元测试

```typescript
/**
 * @file tests/api/new-module.test.ts
 * @description 新模块API测试
 */

import { describe, it, expect, vi, beforeEach } from 'vitest';
import { newModuleApi } from '@/api/new-module';
import { request } from '@/utils/request';

// Mock请求模块
vi.mock('@/utils/request');

describe('newModuleApi', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  describe('getList', () => {
    it('应该正确调用列表接口', async () => {
      const mockResponse = {
        items: [{ id: 1, name: '测试模块' }],
        total: 1,
        page: 1,
        page_size: 20,
      };

      vi.mocked(request.get).mockResolvedValue(mockResponse);

      const result = await newModuleApi.getList({ page: 1 });

      expect(request.get).toHaveBeenCalledWith('/api/v1/new-modules', {
        params: { page: 1 },
      });
      expect(result).toEqual(mockResponse);
    });
  });

  describe('getById', () => {
    it('应该正确调用详情接口', async () => {
      const mockModule = { id: 1, name: '测试模块' };

      vi.mocked(request.get).mockResolvedValue(mockModule);

      const result = await newModuleApi.getById(1);

      expect(request.get).toHaveBeenCalledWith('/api/v1/new-modules/1');
      expect(result).toEqual(mockModule);
    });
  });

  describe('create', () => {
    it('应该正确调用创建接口', async () => {
      const mockModule = { id: 1, name: '新模块' };
      const createData = { name: '新模块' };

      vi.mocked(request.post).mockResolvedValue(mockModule);

      const result = await newModuleApi.create(createData);

      expect(request.post).toHaveBeenCalledWith('/api/v1/new-modules', createData);
      expect(result).toEqual(mockModule);
    });
  });
});
```

### 6.2 测试覆盖率要求

| 模块类型 | 最低覆盖率 | 推荐覆盖率 |
|----------|------------|------------|
| 核心模块 | 90% | 95% |
| 服务层 | 80% | 90% |
| API层 | 70% | 85% |
| 前端组件 | 60% | 80% |

---

## 7. 发布流程

### 7.1 发布前检查清单

```markdown
## 发布前检查清单

### 代码质量
- [ ] 通过所有单元测试
- [ ] 代码覆盖率达标
- [ ] 无静态检查警告
- [ ] 代码格式化完成

### 功能验证
- [ ] 功能测试通过
- [ ] 集成测试通过
- [ ] 性能测试通过
- [ ] 安全测试通过

### 文档完善
- [ ] API文档更新
- [ ] 用户手册更新
- [ ] 变更日志更新
- [ ] README更新

### 部署准备
- [ ] 数据库迁移脚本准备
- [ ] 配置文件更新
- [ ] 环境变量检查
- [ ] 回滚方案准备
```

### 7.2 版本号规范

CAUC-SEP采用语义化版本号：`MAJOR.MINOR.PATCH`

- **MAJOR**: 不兼容的API变更
- **MINOR**: 向后兼容的功能新增
- **PATCH**: 向后兼容的问题修复

---

## 附录

### A. 相关文档

- [API扩展指南](./api-extension.md)
- [驱动开发指南](./driver-development/README.md)
- [性能优化指南](./perf-optimization/README.md)
- [代码规范](../10-开发规范/代码规范.md)

### B. 参考资料

- [FastAPI官方文档](https://fastapi.tiangolo.com/)
- [Vue 3官方文档](https://vuejs.org/)
- [Pydantic文档](https://docs.pydantic.dev/)
- [pytest文档](https://docs.pytest.org/)

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，更新元数据格式 | Tech Writer Agent |

---

## 关联上下文
→ 关联：[API扩展指南-路由模块模式](./api-extension.md#21-路由模块模式)
→ 关联：[驱动开发指南-驱动架构设计](./driver-development/driver-architecture.md)
→ 关联：[性能优化指南-后端优化](./perf-optimization/backend-optimization.md)
→ 关联：[性能优化指南-前端优化](./perf-optimization/frontend-optimization.md)

---

*CAUC-SEP 自旋电子器件实验平台 | 开发者指南*
*版本 0.3.0 | (c) 2025-2026 版权所有*
