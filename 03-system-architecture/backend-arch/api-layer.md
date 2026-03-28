<!--
文件名: api-layer.md
路径: docs/technical-docs/03-system-architecture/backend-arch/api-layer.md
功能: API路由层详细设计文档
作者: CAUC-SEP技术团队
创建日期: 2026-03-28
-->

# API路由层

## 📌 元数据
- **文档版本**：v2.1.0
- **最后更新**：2026-03-28
- **检索标签**：#API层 #路由设计 #参数校验 #响应包装 #RESTful #FastAPI
- **关联模块**：[后端架构](./README.md)、[Service层](./service-layer.md)、[API参考](../../07-api-reference/00-api-overview.md)
- **适用范围**：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. 职责定义](#1-职责定义)
- [2. 目录结构](#2-目录结构)
- [3. API模块路由映射](#3-api模块路由映射)
- [4. 正确实践示例](#4-正确实践示例)
- [5. 响应格式规范](#5-响应格式规范)

---

## 1. 职责定义

API路由层是前后端通信的入口，**仅负责以下职责**：

| 职责 | 说明 | 示例 |
|------|------|------|
| 接口定义 | 定义HTTP路由、请求方法、路径参数 | `@router.post("/move")` |
| 参数校验 | 使用Pydantic模型进行请求参数验证 | `request: MoveRequest` |
| 响应包装 | 统一响应格式，包装返回数据 | `success_response(data)` |
| 路由分组 | 按设备模块组织路由，添加版本前缀 | `APIRouter(prefix="/api/v1/motor")` |

**禁止事项**：
- 禁止包含业务逻辑（如限位计算、状态判断）
- 禁止直接调用Driver层（急停接口除外）
- 禁止直接操作数据库
- 禁止包含硬件通信代码

---

## 2. 目录结构

```
backend/api/
├── __init__.py
├── ammeter.py           # 皮安表API
├── analysis.py          # 数据分析API
├── cache_api.py         # 缓存管理API
├── crash_report.py      # 崩溃报告API
├── device.py            # 设备管理API
├── electromagnet.py     # 电磁铁API
├── experiment.py        # 实验管理API
├── health.py            # 健康检查API
├── logs.py              # 日志查询API
├── motor.py             # 电机控制API
├── performance.py       # 性能监控API
├── piezo.py             # 压电陶瓷API
├── schemas.py           # 通用响应模型
├── temperature.py       # 温度控制API
├── user.py              # 用户管理API
├── websocket.py         # WebSocket处理
├── response_wrapper.py  # 响应包装工具
├── param_validator.py   # 参数验证工具
└── exception_handlers.py # 异常处理器
```

---

## 3. API模块路由映射

| 模块 | 路由前缀 | 功能说明 |
|------|----------|----------|
| `motor.py` | `/api/v1/motor` | 电机控制：绝对定位、相对定位、JOG、回零 |
| `electromagnet.py` | `/api/v1/electromagnet` | 电磁铁控制：磁场设置、扫描、校准 |
| `temperature.py` | `/api/v1/temperature` | 温度控制：温度设置、程序升温、PID调节 |
| `piezo.py` | `/api/v1/piezo` | 压电陶瓷控制：电压设置、校准、扫描 |
| `ammeter.py` | `/api/v1/ammeter` | 皮安表控制：电流测量、通道配置 |
| `device.py` | `/api/v1/device` | 设备管理：连接、断开、状态查询 |
| `experiment.py` | `/api/v1/experiment` | 实验管理：创建、保存、导出 |

---

## 4. 正确实践示例

```python
"""
电机控制 API 路由模块

文件名: motor.py
路径: backend/api/motor.py
功能: 电机控制API路由定义，仅负责接口定义、参数校验、响应包装
作者: CAUC-SEP Team
创建日期: 2024-01-01
依赖: FastAPI, services.motor_advanced_service, api.schemas, api.response_wrapper

职责边界:
    - 允许: 路由定义、参数校验、响应包装、调用Service层
    - 禁止: 业务逻辑、硬件通信、数据库操作
"""

import logging
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException

from api.schemas import (
    MoveRequest,
    MoveResponse,
    MotorStatusResponse,
    SuccessResponse,
    ErrorResponse,
    ErrorCode,
)
from api.response_wrapper import success_response, error_response
from services.motor_advanced_service import MotorAdvancedService, get_motor_service

logger = logging.getLogger(__name__)

router = APIRouter(prefix="/api/v1/motor", tags=["Motor Control"])


@router.post(
    "/move",
    response_model=MoveResponse,
    summary="执行电机绝对定位运动",
    description="将电机移动到指定位置，自动进行限位校验和状态检查",
)
async def move_motor(
    request: MoveRequest,
    service: Annotated[MotorAdvancedService, Depends(get_motor_service)],
) -> MoveResponse:
    """
    执行电机绝对定位运动。

    职责说明:
        1. 参数校验: 通过Pydantic模型自动验证请求参数
        2. 调用Service: 将业务逻辑委托给Service层处理
        3. 响应包装: 统一包装返回结果

    Args:
        request: 电机运动请求参数，包含目标位置、速度等
        service: 注入的电机控制服务实例

    Returns:
        MoveResponse: 统一格式的运动结果响应

    Raises:
        HTTPException: 参数校验失败或业务异常时抛出
    """
    # API层仅负责调用Service，不包含任何业务逻辑
    try:
        result = await service.execute_absolute_move(request)
        return success_response(data=result, message="运动指令执行成功")
    except ValueError as e:
        logger.warning(f"参数校验失败: {e}")
        return error_response(
            code=ErrorCode.INVALID_PARAMETER,
            message=str(e)
        )
    except RuntimeError as e:
        logger.error(f"运动执行失败: {e}")
        return error_response(
            code=ErrorCode.DEVICE_ERROR,
            message=str(e)
        )


@router.get(
    "/status",
    response_model=MotorStatusResponse,
    summary="获取电机实时状态",
)
async def get_motor_status(
    service: Annotated[MotorAdvancedService, Depends(get_motor_service)],
) -> MotorStatusResponse:
    """
    获取电机实时状态。

    职责说明:
        仅调用Service层获取状态，不进行任何数据处理
    """
    status = await service.get_real_time_status()
    return success_response(data=status)
```

---

## 5. 响应格式规范

### 成功响应

```json
{
    "success": true,
    "data": {
        "position": 10000,
        "speed": 500,
        "is_moving": false
    },
    "message": "操作成功"
}
```

### 错误响应

```json
{
    "success": false,
    "error": {
        "code": "DEVICE_NOT_CONNECTED",
        "message": "设备未连接",
        "details": {
            "device_id": "motor_1",
            "status": "disconnected"
        }
    }
}
```

---

## 相关文档

- [Service业务层](./service-layer.md) - API层调用的业务逻辑层
- [Model数据层](./model-layer.md) - Schema定义与数据校验
- [分层反模式警示](./anti-pattern-warning.md) - API层常见错误示例
- [API接口文档](../../07-api-reference/00-api-overview.md) - RESTful API详细规范

---

## 关联上下文

→ 上级文档：[后端架构索引](./README.md)
→ 下级调用：[Service业务层](./service-layer.md)
→ 关联：[数据流设计-后端数据流](../data-flow/backend-data-flow.md)

---

**文档修订历史**

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 从backend-architecture.md拆分 |
| v2.1.0 | 2026-03-28 | CAUC-SEP技术团队 | 独立文档，补充关联上下文 |
