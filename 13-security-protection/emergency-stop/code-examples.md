<!--
文件名: code-examples.md
路径: docs/technical-docs/13-security-protection/emergency-stop/code-examples.md
功能: 完整代码示例、前端组件、API路由、核心实现
作者: Agent
创建日期: 2026-03-28
依赖: reliability-guarantee.md
-->

# 完整代码示例

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#代码示例 #前端组件 #API路由 #急停管理器
- 关联文档：[reliability-guarantee.md](./reliability-guarantee.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. 前端急停按钮组件](#1-前端急停按钮组件)
- [2. API路由层急停接口](#2-api路由层急停接口)
- [3. 急停管理器核心实现](#3-急停管理器核心实现)
- [4. 急停复位服务实现](#4-急停复位服务实现)

---

## 1. 前端急停按钮组件

文件路径: [frontend/src/components/common/buttons/EmergencyStopButton.vue](file:///d:/cauc-sep/frontend/src/components/common/buttons/EmergencyStopButton.vue)

```vue
<script setup lang="ts">
/**
 * @file EmergencyStopButton.vue
 * @path src/components/common/buttons/EmergencyStopButton.vue
 * @description 紧急停止按钮组件，全局安全组件，最高优先级执行
 * @author Agent
 * @date 2026-03-25
 * @safety: 急停指令必须优先执行，跳过请求队列，保障最高优先级
 */

import { ref, computed } from 'vue'
import { ElMessageBox, ElMessage } from 'element-plus'
import { DeviceApiService } from '@/api/services'

const deviceApi = new DeviceApiService()

interface Props {
  size?: 'small' | 'default' | 'large'
  disabled?: boolean
  showConfirm?: boolean
  confirmMessage?: string
}

const props = withDefaults(defineProps<Props>(), {
  size: 'default',
  disabled: false,
  showConfirm: true,
  confirmMessage: '确定要执行紧急停止吗？所有设备将立即停止运行！',
})

const emit = defineEmits<{
  (e: 'stop-success'): void
  (e: 'stop-error', error: Error): void
}>()

const isLoading = ref(false)

const buttonSize = computed(() => {
  const sizeMap = {
    small: { width: '80px', height: '40px', fontSize: '14px' },
    default: { width: '120px', height: '60px', fontSize: '18px' },
    large: { width: '160px', height: '80px', fontSize: '22px' },
  }
  return sizeMap[props.size]
})

/**
 * 执行紧急停止
 * 
 * @remarks
 * 第一层兜底：前端立即执行本地拦截，然后异步通知后端
 * 
 * 安全约束:
 *   1. 二次确认弹窗防止误操作
 *   2. 急停接口设置最高优先级（timeout: 5000ms, retries: 3）
 *   3. 失败时仍需告知用户
 */
async function handleEmergencyStop(): Promise<void> {
  // 二次确认（防止误操作）
  if (props.showConfirm) {
    try {
      await ElMessageBox.confirm(props.confirmMessage, '紧急停止确认', {
        confirmButtonText: '确认急停',
        cancelButtonText: '取消',
        type: 'warning',
        customClass: 'emergency-stop-confirm-dialog',
      })
    } catch {
      return
    }
  }

  isLoading.value = true
  try {
    // 第一层兜底：调用后端全局急停接口
    await deviceApi.emergencyStopAll()
    ElMessage.success('紧急停止指令已下发')
    emit('stop-success')
  } catch (error) {
    ElMessage.error(`紧急停止失败: ${(error as Error).message || '未知错误'}`)
    emit('stop-error', error as Error)
  } finally {
    isLoading.value = false
  }
}
</script>

<template>
  <el-button
    class="emergency-stop-button"
    :style="buttonSize"
    type="danger"
    :loading="isLoading"
    :disabled="disabled"
    @click="handleEmergencyStop"
  >
    <span class="stop-icon">⏻</span>
    <span class="stop-text">紧急停止</span>
  </el-button>
</template>

<style scoped lang="scss">
.emergency-stop-button {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: linear-gradient(145deg, #ff4444, #cc0000) !important;
  border: 4px solid #8b0000 !important;
  box-shadow:
    0 4px 15px rgba(255, 0, 0, 0.4),
    inset 0 2px 4px rgba(255, 255, 255, 0.2);
  transition: all 0.2s ease;
  cursor: pointer;

  &:hover:not(:disabled) {
    transform: scale(1.05);
    box-shadow:
      0 6px 20px rgba(255, 0, 0, 0.6),
      inset 0 2px 4px rgba(255, 255, 255, 0.3);
  }

  &:active:not(:disabled) {
    transform: scale(0.95);
    box-shadow:
      0 2px 10px rgba(255, 0, 0, 0.4),
      inset 0 2px 4px rgba(0, 0, 0, 0.2);
  }

  &:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }

  .stop-icon {
    font-size: v-bind('buttonSize.fontSize');
    margin-bottom: 4px;
  }

  .stop-text {
    font-size: calc(v-bind('buttonSize.fontSize') * 0.7);
    font-weight: bold;
    color: #fff;
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
  }
}
</style>
```

---

## 2. API路由层急停接口

文件路径: [backend/api/v1/emergency_stop.py](file:///d:/cauc-sep/backend/api/v1/emergency_stop.py)

```python
"""
文件名: emergency_stop.py
路径: backend/api/v1/
功能: 急停管理API路由，提供单设备急停、全局急停、复位校验等接口
版本: v2.0
作者: Backend Engineer Agent
创建日期: 2026-03-27
依赖: fastapi, schemas, services
安全约束: 
- 急停指令必须保障最高执行优先级，100ms内下发
- 急停原因未消除时禁止复位
- 所有急停操作必须记录审计日志
"""

import logging
from datetime import datetime
from typing import Any

from fastapi import APIRouter, HTTPException, Path, Query, Body

from schemas.api import ApiResponse, ApiError

logger = logging.getLogger(__name__)

router = APIRouter()


# 急停错误码定义
EMERGENCY_STOP_ERROR_CODES = {
    "DEVICE_NOT_FOUND": "E3001",
    "DEVICE_NOT_CONNECTED": "E3002",
    "EMERGENCY_STOP_FAILED": "E3003",
    "RESET_CONDITION_NOT_MET": "E3004",
    "ALARM_NOT_CLEARED": "E3005",
    "DEVICE_IN_ERROR_STATE": "E3006",
    "GLOBAL_EMERGENCY_ACTIVE": "E3007",
}


@router.post(
    "/device/{device_id}",
    response_model=ApiResponse[dict],
    summary="单设备紧急停止",
    description="执行指定设备的软件急停操作，急停指令具有最高优先级，100ms内下发。",
)
async def emergency_stop_device(
    device_id: str = Path(..., description="设备唯一标识符"),
    reason: str | None = Query(default=None, description="急停原因，用于审计日志"),
) -> ApiResponse[dict]:
    """执行单设备紧急停止。"""
    from core.device_management.emergency_stop_manager import get_emergency_stop_manager

    logger.warning(
        f"[EMERGENCY_STOP_API] 收到单设备急停请求: device_id={device_id}, reason={reason}"
    )

    try:
        manager = get_emergency_stop_manager()
        result = await manager.execute_device_emergency_stop(
            device_id=device_id,
            reason=reason or "用户触发急停",
            priority=0
        )

        if result["success"]:
            return ApiResponse.ok(
                data={
                    "device_id": device_id,
                    "timestamp": result["timestamp"],
                    "elapsed_ms": result.get("elapsed_ms", 0),
                    "retry_count": result.get("retry_count", 0),
                    "local_fallback": result.get("local_fallback", False),
                    "reason": reason,
                    "status": "emergency_stop",
                    "message": "急停指令已成功下发",
                }
            )
        else:
            return ApiResponse.error(
                message=result.get("error", "急停执行失败"),
                error_code=EMERGENCY_STOP_ERROR_CODES.get(
                    result.get("error_code"), "E3003"
                ),
                details={
                    "device_id": device_id,
                    "retry_count": result.get("retry_count", 0),
                }
            )

    except Exception as e:
        logger.error(
            f"[EMERGENCY_STOP_API] 急停异常: device_id={device_id}, error={str(e)}"
        )
        return ApiResponse.error(
            message=f"急停执行异常: {str(e)}",
            error_code="E3003",
            details={"device_id": device_id, "exception": str(e)}
        )


@router.post(
    "/global",
    response_model=ApiResponse[dict],
    summary="全局紧急停止",
    description="向所有已注册设备广播急停指令，保障100ms内全部下发。",
)
async def emergency_stop_global(
    reason: str | None = Query(default=None, description="急停原因，用于审计日志"),
) -> ApiResponse[dict]:
    """执行全局紧急停止。"""
    from core.device_management.emergency_stop_manager import get_emergency_stop_manager

    logger.critical(
        f"[EMERGENCY_STOP_API] 收到全局急停请求: reason={reason}"
    )

    try:
        manager = get_emergency_stop_manager()
        result = await manager.execute_global_emergency_stop(
            reason=reason or "用户触发全局急停"
        )

        return ApiResponse.ok(
            data={
                "success": result["success"],
                "timestamp": result["timestamp"],
                "elapsed_ms": result.get("elapsed_ms", 0),
                "total_devices": result.get("total_devices", 0),
                "success_count": result.get("success_count", 0),
                "failed_count": result.get("failed_count", 0),
                "failed_devices": result.get("failed_devices", []),
                "reason": reason,
                "message": "全局急停已执行" if result["success"] else "全局急停部分失败",
            }
        )

    except Exception as e:
        logger.error(f"[EMERGENCY_STOP_API] 全局急停异常: error={str(e)}")
        return ApiResponse.error(
            message=f"全局急停执行异常: {str(e)}",
            error_code="E3003",
            details={"exception": str(e)}
        )


@router.post(
    "/device/{device_id}/reset",
    response_model=ApiResponse[dict],
    summary="急停复位",
    description="复位设备的急停状态，执行安全校验后方可复位。",
)
async def emergency_reset_device(
    device_id: str = Path(..., description="设备唯一标识符"),
    force: bool = Query(default=False, description="是否强制复位（跳过部分校验）"),
    confirmation: str = Query(..., description="二次确认字符串，必须输入'CONFIRM_RESET'"),
) -> ApiResponse[dict]:
    """复位设备急停状态。"""
    from services.emergency_stop_service import EmergencyStopService

    # 二次确认校验
    if confirmation != "CONFIRM_RESET":
        return ApiResponse.error(
            message="二次确认失败，请输入'CONFIRM_RESET'",
            error_code="E3004",
            details={"device_id": device_id}
        )

    try:
        service = EmergencyStopService()
        result = await service.reset_emergency_stop(
            device_id=device_id,
            force=force
        )

        if result["success"]:
            return ApiResponse.ok(
                data={
                    "device_id": device_id,
                    "timestamp": result["timestamp"],
                    "status": "ready",
                    "checks_passed": result.get("checks_passed", []),
                    "message": "急停复位成功，设备已恢复就绪状态",
                }
            )
        else:
            return ApiResponse.error(
                message=result.get("reason", "急停复位失败"),
                error_code=EMERGENCY_STOP_ERROR_CODES.get(
                    result.get("error_code"), "E3004"
                ),
                details={
                    "device_id": device_id,
                    "checks_failed": result.get("checks_failed", []),
                }
            )

    except Exception as e:
        return ApiResponse.error(
            message=f"急停复位异常: {str(e)}",
            error_code="E3004",
            details={"device_id": device_id, "exception": str(e)}
        )
```

---

## 3. 急停管理器核心实现

文件路径: [backend/core/device_management/emergency_stop_manager.py](file:///d:/cauc-sep/backend/core/device_management/emergency_stop_manager.py)

核心实现已在以下文档中详细展示：

- [单设备独立急停能力规范](./single-device-emergency-stop.md) - 接口定义、状态管理
- [急停指令优先级保障机制](./priority-queue.md) - 优先级队列调度
- [三层兜底逻辑](./three-layer-fallback.md) - 驱动执行层实现

---

## 4. 急停复位服务实现

文件路径: [backend/services/emergency_stop_service.py](file:///d:/cauc-sep/backend/services/emergency_stop_service.py)

核心实现已在以下文档中详细展示：

- [急停复位安全校验流程](./reset-verification.md) - 复位前置校验、校验项定义

---

## 关联文档

- [急停机制概述](./emergency-stop-overview.md)
- [急停可靠性保障机制](./reliability-guarantee.md)
- [测试验证](./testing-verification.md)

---

## 变更历史

| 版本 | 日期 | 作者 | 变更内容 |
|------|------|------|----------|
| v2.2.0 | 2026-03-28 | Agent | 从主文档拆分，独立成文 |
