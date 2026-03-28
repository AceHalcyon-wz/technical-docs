# 依赖注入与模块解耦

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#依赖注入 #DI容器 #模块解耦 #FastAPI-Depends #单例模式 #DeviceRegistry
- 关联模块：[整体架构](../architecture-overview/README.md)、[后端架构](../backend-arch/README.md)、[API参考](../../07-api-reference/00-api-overview.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

> **文件名**: README.md  
> **路径**: docs/technical-docs/03-system-architecture/dependency-injection/README.md  
> **功能**: 依赖注入与模块解耦文档导航与概述  
> **关键词**: 依赖注入、DI容器、模块解耦、FastAPI Depends、单例模式  
> **作者**: CAUC-SEP技术团队  
> **创建日期**: 2026-03-28  
> **更新日期**: 2026-03-28  
> **版本**: v1.0.0  

---

## 文档导航

本目录包含CAUC-SEP项目依赖注入与模块解耦的完整技术文档,分为以下部分:

### 📦 [di-container.md](./di-container.md) - 依赖注入容器设计
详细说明FastAPI Depends机制、设备注册表、服务注册表的设计与实现。

**主要内容**:
- FastAPI Depends依赖注入机制
- 设备注册表(DeviceRegistry)设计
- 服务注册表(ServiceRegistry)设计
- 依赖注入函数规范
- 单例管理模式

**适用场景**:
- 理解项目依赖注入架构
- 开发新的设备驱动
- 开发新的业务服务
- 进行单元测试与集成测试

### 🔗 [module-decoupling.md](./module-decoupling.md) - 模块解耦最佳实践
详细说明模块接口规范、解耦原则、反模式警示与测试策略。

**主要内容**:
- Driver层接口规范
- Service层接口规范
- 前端API服务接口规范
- 模块解耦最佳实践
- 反模式警示
- 测试策略

**适用场景**:
- 模块间解耦设计
- 代码重构与优化
- 代码审查与质量检查
- 测试用例编写

---

## 核心概念

### 依赖注入(Dependency Injection)

依赖注入是一种设计模式,通过外部容器管理对象的创建和依赖关系,实现模块间解耦。

**核心优势**:
- **解耦**: 模块间通过接口依赖,而非具体实现
- **可测试性**: 便于注入Mock对象进行单元测试
- **灵活性**: 运行时可替换依赖实现
- **可维护性**: 修改依赖实现无需修改调用方

### CAUC-SEP项目依赖注入架构

```
┌─────────────────────────────────────────────────────────┐
│                    依赖注入容器层                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ FastAPI      │  │ Device       │  │ Service      │  │
│  │ Depends      │  │ Registry     │  │ Registry     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
            ↓ 注入                  ↓ 注册
┌─────────────────────────────────────────────────────────┐
│                      注入点                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ API路由层    │  │ Service层    │  │ 前端组件     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
            ↓ 获取                  ↓ 获取
┌─────────────────────────────────────────────────────────┐
│                    被注入对象                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Driver实例   │  │ Service实例  │  │ ApiService   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### 依赖注入类型

| 注入类型 | 实现方式 | 适用场景 | 优缺点 |
|----------|----------|----------|--------|
| **构造函数注入** | 通过`__init__`参数注入 | Service层注入Driver | 优点:依赖明确;缺点:构造参数多 |
| **属性注入** | 通过`register_driver`方法注入 | 运行时动态注册设备 | 优点:灵活;缺点:依赖不透明 |
| **方法注入** | 通过FastAPI `Depends`注入 | API层注入Service | 优点:自动管理;缺点:仅限FastAPI |
| **接口注入** | 通过抽象基类约束接口 | Driver层抽象 | 优点:强制规范;缺点:增加抽象层 |

---

## 设计目标

| 目标 | 说明 | 优先级 |
|------|------|--------|
| **解耦** | 模块间通过接口依赖,而非具体实现 | P0 |
| **可测试性** | 便于注入Mock对象进行单元测试 | P0 |
| **灵活性** | 运行时可替换依赖实现 | P1 |
| **可维护性** | 修改依赖实现无需修改调用方 | P1 |
| **生命周期管理** | 统一管理单例、瞬态等生命周期 | P2 |

---

## 快速开始

### 后端依赖注入示例

```python
from fastapi import APIRouter, Depends
from typing import Annotated

router = APIRouter()

def get_motor_service() -> MotorAdvancedService:
    """获取电机控制服务实例(依赖注入工厂函数)。"""
    return _motor_service_instance

MotorServiceDep = Annotated[MotorAdvancedService, Depends(get_motor_service)]

@router.post("/move")
async def move_motor(
    request: MoveRequest,
    service: MotorServiceDep,  # 依赖注入Service实例
):
    result = await service.execute_absolute_move(request)
    return success_response(data=result)
```

### 前端API服务示例

```typescript
import { BaseApiService } from './base-api-service'

export class MotorApiService extends BaseApiService {
  constructor(deviceId = 'default') {
    super({
      basePath: '/api/v1/motor',
      timeout: 30000,
      retries: 3,
    })
    this.deviceId = deviceId
  }

  async absoluteMove(request: MotorMoveRequest): Promise<boolean> {
    return this.post(`/${this.deviceId}/move`, request)
  }
}
```

---

## 相关文档

- [后端架构设计](../后端架构.md)
- [整体架构设计](../整体架构设计.md)
- [前端架构设计](../前端架构.md)
- [API接口文档](../../07-api-reference/)
- [开发指南](../../12-developer-guide/)
- [测试指南](../../12-developer-guide/testing-guide.md)

---

## 关联上下文

→ 关联：[依赖注入容器设计-FastAPI-Depends机制](./di-container.md#fastapi-depends机制)
→ 关联：[模块解耦最佳实践-解耦原则](./module-decoupling.md#解耦原则)
→ 关联：[后端架构-分层职责定义](../backend-architecture.md#分层职责定义)

---

## 文档维护

- **文档负责人**: CAUC-SEP技术团队
- **审核状态**: 已审核
- **文档分类**: 技术架构文档
- **最后审核日期**: 2026-03-28

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 初始版本 |

---

**文档结束**

*本文档遵循CAUC-SEP项目文档规范,所有代码示例均来自项目实际实现。*
