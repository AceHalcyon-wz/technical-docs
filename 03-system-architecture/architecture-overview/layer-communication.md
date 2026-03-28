<!--
文件名: layer-communication.md
路径: docs/technical-docs/03-system-architecture/architecture-overview/layer-communication.md
功能: CAUC-SEP分层通信规范
作者: Agent
创建日期: 2026-03-28
依赖: README.md, six-layer-architecture.md
-->

# 分层通信规范

## 📌 元数据
- **文档版本**：v2.1.0
- **最后更新**：2026-03-28
- **检索标签**：#分层通信 #API规范 #数据流向 #统一响应格式 #WebSocket
- **关联文档**：[整体架构](./README.md)、[后端架构](../backend-arch/README.md)、[前端架构](../frontend-arch/README.md)、[数据流设计](../data-flow/README.md)
- **适用范围**：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

1. [通信协议矩阵](#1-通信协议矩阵)
2. [数据流向规范](#2-数据流向规范)
3. [禁止的跨层调用](#3-禁止的跨层调用)
4. [统一响应格式](#4-统一响应格式)
5. [正确分层实践示例](#5-正确分层实践示例)

---

## 1. 通信协议矩阵

| 源层 | 目标层 | 通信协议 | 数据格式 | 约束 |
|------|--------|----------|----------|------|
| 前端UI层 | API路由层 | HTTP/REST, WebSocket | JSON | 统一响应格式 |
| API路由层 | Service业务层 | Python方法调用 | Python对象 | 依赖注入 |
| Service业务层 | Driver驱动层 | Python方法调用 | Python对象 | 接口抽象 |
| Driver驱动层 | Model数据层 | Python方法调用 | Python对象 | ORM映射 |
| Driver驱动层 | 硬件设备层 | Modbus RTU | 二进制帧 | 超时重试 |

---

## 2. 数据流向规范

```mermaid
sequenceDiagram
    participant UI as 前端UI层
    participant API as API路由层
    participant SVC as Service业务层
    participant DRV as Driver驱动层
    participant DB as Model数据层
    participant HW as 硬件设备层

    Note over UI,HW: 正向调用链（控制指令）
    UI->>API: POST /api/v1/motor/move
    API->>API: 参数校验(Pydantic)
    API->>SVC: motor_service.absolute_move()
    SVC->>SVC: 业务规则校验
    SVC->>SVC: 软件限位双重校验
    SVC->>DRV: driver.move_abs()
    DRV->>HW: Modbus写寄存器
    HW-->>DRV: 执行结果
    DRV-->>SVC: 操作结果
    SVC->>DB: 记录操作日志
    SVC-->>API: ServiceResult
    API-->>UI: 统一响应格式

    Note over UI,HW: 反向数据流（状态推送）
    HW->>DRV: 状态变化
    DRV->>DB: 存储状态数据
    DRV->>SVC: 状态回调
    SVC->>API: WebSocket推送
    API->>UI: 实时数据更新
```

---

## 3. 禁止的跨层调用

```mermaid
graph TB
    subgraph 禁止模式
        X1[前端直接调用Driver]
        X2[API直接操作硬件]
        X3[Service直接访问数据库]
        X4[Driver包含业务逻辑]
    end

    subgraph 正确模式
        OK1[前端→API→Service→Driver]
        OK2[API→Service→Driver→硬件]
        OK3[Service→Driver→Model]
        OK4[Driver专注硬件通信]
    end

    X1 -.->|禁止| OK1
    X2 -.->|禁止| OK2
    X3 -.->|禁止| OK3
    X4 -.->|禁止| OK4

    style X1 fill:#ffcdd2
    style X2 fill:#ffcdd2
    style X3 fill:#ffcdd2
    style X4 fill:#ffcdd2
    style OK1 fill:#c8e6c9
    style OK2 fill:#c8e6c9
    style OK3 fill:#c8e6c9
    style OK4 fill:#c8e6c9
```

---

## 4. 统一响应格式

所有API响应必须遵循统一格式：

### 4.1 成功响应

```python
{
    "success": true,
    "code": 200,
    "data": { ... },
    "message": "操作成功",
    "timestamp": "2026-03-28T10:30:00Z"
}
```

### 4.2 错误响应

```python
{
    "success": false,
    "code": 40001,
    "data": null,
    "message": "参数校验失败",
    "detail": "目标位置超出软件限位范围",
    "timestamp": "2026-03-28T10:30:00Z"
}
```

### 4.3 响应包装器实现

```python
# backend/api/response_wrapper.py

from datetime import datetime
from typing import Any, Optional
from pydantic import BaseModel


class ApiResponse(BaseModel):
    """统一API响应模型。"""

    success: bool
    code: int
    data: Optional[Any] = None
    message: str
    detail: Optional[str] = None
    timestamp: str = datetime.now().isoformat()


def success_response(
    data: Any = None,
    message: str = "操作成功",
    code: int = 200,
) -> dict:
    """
    构造成功响应。

    Args:
        data: 响应数据
        message: 成功消息
        code: 状态码

    Returns:
        dict: 统一格式响应
    """
    return ApiResponse(
        success=True,
        code=code,
        data=data,
        message=message,
    ).model_dump()


def error_response(
    code: int,
    message: str,
    detail: Optional[str] = None,
) -> dict:
    """
    构造错误响应。

    Args:
        code: 错误码
        message: 错误消息
        detail: 错误详情

    Returns:
        dict: 统一格式响应
    """
    return ApiResponse(
        success=False,
        code=code,
        message=message,
        detail=detail,
    ).model_dump()
```

---

## 5. 正确分层实践示例

### 5.1 完整调用链示例：电机绝对定位

#### 前端UI层

```vue
<!-- frontend/src/views/MotorControl.vue -->
<script setup lang="ts">
/**
 * @file MotorControl.vue
 * @description 电机控制页面
 * @safety 所有运动操作必须二次确认，急停按钮全局置顶
 */

import { ref, computed, onMounted, onUnmounted } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import { MotorApiService } from '@/api/services/motor-api-service'
import { useMotorStatus } from '@/composables/use-motor-status'
import type { MotorMoveRequest } from '@/api/services/motor-api-service'

// API服务实例
const motorApi = new MotorApiService('stepper_01')

// 状态管理
const { motorStatus, isConnected, isAlarm, refreshMotorStatus } = useMotorStatus()
const isMoveLoading = ref(false)
const targetPosition = ref(0)
const moveSpeed = ref(500)

// 计算属性
const moveButtonDisabled = computed(() => {
  return !isConnected.value || isAlarm.value || isMoveLoading.value
})

/**
 * 执行绝对定位运动
 */
async function handleAbsoluteMove(): Promise<void> {
  // 前置校验
  if (moveButtonDisabled.value) {
    return
  }

  // 二次确认
  try {
    await ElMessageBox.confirm(
      `确认移动到位置 ${targetPosition.value}mm？`,
      '运动确认',
      { type: 'info' }
    )
  } catch {
    return
  }

  isMoveLoading.value = true
  try {
    const request: MotorMoveRequest = {
      targetPosition: targetPosition.value,
      speed: moveSpeed.value,
    }

    const success = await motorApi.absoluteMove(request)

    if (success) {
      ElMessage.success('运动指令下发成功')
    } else {
      ElMessage.error('运动指令下发失败')
    }
  } catch (error) {
    ElMessage.error(`运动指令下发失败: ${error.message}`)
  } finally {
    isMoveLoading.value = false
  }
}

onMounted(() => {
  refreshMotorStatus()
})
</script>

<template>
  <div class="motor-control">
    <el-button
      type="primary"
      :loading="isMoveLoading"
      :disabled="moveButtonDisabled"
      @click="handleAbsoluteMove"
    >
      绝对定位
    </el-button>
  </div>
</template>
```

#### API路由层

```python
# backend/api/motor.py

from fastapi import APIRouter, Depends
from api.schemas import MoveRequest, MoveResponse, ErrorCode, ErrorResponse
from api.response_wrapper import success_response, error_response
from core.device_management.device_registry import DeviceRegistry
from core.dm2c_driver import LeadshineDM2C
from services.device_services.motor_service import get_motor_control_service

router = APIRouter(
    prefix="/api/v1/motor",
    tags=["motor"],
    responses={
        400: {"model": ErrorResponse, "description": "请求参数错误"},
        500: {"model": ErrorResponse, "description": "设备内部错误"},
    },
)

DM2C_DEVICE_ID = "stepper_01"


def get_dm2c() -> LeadshineDM2C:
    """获取电机驱动器实例（依赖注入）。"""
    if not DeviceRegistry.has_device(DM2C_DEVICE_ID):
        raise MotorAPIException(
            status_code=503,
            error_code=ErrorCode.DEVICE_NOT_INITIALIZED,
            message="电机驱动器未初始化",
        )
    return DeviceRegistry.get_device(DM2C_DEVICE_ID)


@router.post("/move", response_model=MoveResponse)
async def motor_move(
    request: MoveRequest,
    driver: LeadshineDM2C = Depends(get_dm2c),
):
    """
    电机绝对定位。

    API层职责：
    1. 参数格式校验（Pydantic自动完成）
    2. 调用Service层执行业务逻辑
    3. 包装统一响应格式
    4. 记录操作日志
    """
    # 记录操作日志
    log_motor_operation("move", params={"position_mm": request.position_mm})

    # 调用Service层
    service = get_motor_control_service()
    result = await service.absolute_move(
        device_id=DM2C_DEVICE_ID,
        position_mm=request.position_mm,
        speed_mm_s=request.velocity_mm_s,
    )

    # 包装响应
    if result.success:
        return success_response(
            data={"position_mm": request.position_mm},
            message="运动指令已下发",
        )
    else:
        return error_response(
            code=result.error_code or 500,
            message=result.message,
        )
```

---

## 关联上下文

→ 返回：[架构概述](./README.md)
→ 关联：[六层架构设计](./six-layer-architecture.md) - 各层职责定义
→ 关联：[依赖注入规范](./dependency-injection.md) - 依赖注入实现
→ 关联：[架构反模式警示](./anti-patterns.md) - 错误示例与修正

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 初始版本 |

---

**文档结束**

*本文档遵循CAUC-SEP项目文档规范，所有代码示例均来自项目实际实现。*
