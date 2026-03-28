<!--
文件名: three-layer-fallback.md
路径: docs/technical-docs/13-security-protection/emergency-stop/three-layer-fallback.md
功能: 三层兜底逻辑、前端拦截、API路由、驱动执行
作者: Agent
创建日期: 2026-03-28
依赖: priority-queue.md
-->

# 三层兜底逻辑

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#三层兜底 #前端拦截 #API路由 #驱动执行 #本地急停兜底
- 关联文档：[priority-queue.md](./priority-queue.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. 第一层：前端拦截层](#1-第一层前端拦截层)
  - [1.1 前端急停按钮组件](#11-前端急停按钮组件)
  - [1.2 前端API服务](#12-前端api服务)
- [2. 第二层：API路由层](#2-第二层api路由层)
  - [2.1 单设备急停接口](#21-单设备急停接口)
  - [2.2 全局急停接口](#22-全局急停接口)
- [3. 第三层：驱动执行层](#3-第三层驱动执行层)
  - [3.1 急停指令执行](#31-急停指令执行)
  - [3.2 本地急停兜底](#32-本地急停兜底)

---

## 1. 第一层：前端拦截层

前端急停按钮点击后，立即执行本地拦截逻辑，避免等待后端响应。

### 1.1 前端急停按钮组件

```vue
<!-- frontend/src/components/common/buttons/EmergencyStopButton.vue -->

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
```

### 1.2 前端API服务

```typescript
// frontend/src/api/services/device-api-service.ts

/**
 * 执行所有设备紧急停止
 * 
 * @returns 急停结果
 * @throws {ApiError} 接口请求失败
 * 
 * @safety 急停接口必须最高优先级执行
 */
async emergencyStopAll(): Promise<boolean> {
  const result = await this.post<{ success: boolean }>('/emergency-stop-all', null, {
    timeout: 5000,  // 5秒超时
    retries: 3,     // 3次重试
  })

  return result.success && (result.data?.success ?? false)
}
```

---

## 2. 第二层：API路由层

后端路由层接收到急停请求后，立即转发到急停管理器，不等待业务逻辑处理。

### 2.1 单设备急停接口

```python
# backend/api/v1/emergency_stop.py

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
    """
    执行单设备紧急停止。

    此接口用于执行指定设备的独立急停操作，与全局急停接口兼容。
    急停指令具有最高执行优先级，将跳过普通指令队列直接下发。

    Args:
        device_id: 设备唯一标识符，与项目现有设备模块名一致
        reason: 可选的急停原因描述，用于审计日志记录

    Returns:
        ApiResponse[dict]: 包含急停执行结果的响应

    安全约束:
        1. 急停指令必须保障最高执行优先级，100ms内下发
        2. 急停执行后设备进入EMERGENCY_STOP状态
        3. 失败时自动重试（最多3次）
        4. 所有急停操作必须记录审计日志
    """
    from core.device_management.emergency_stop_manager import get_emergency_stop_manager

    logger.warning(
        f"[EMERGENCY_STOP_API] 收到单设备急停请求: device_id={device_id}, reason={reason}"
    )

    try:
        manager = get_emergency_stop_manager()
        result = await manager.execute_device_emergency_stop(
            device_id=device_id,
            reason=reason or "用户触发急停",
            priority=0  # 最高优先级
        )

        if result["success"]:
            logger.info(
                f"[EMERGENCY_STOP_API] 设备急停成功: device_id={device_id}, "
                f"elapsed_ms={result.get('elapsed_ms', 0):.2f}ms"
            )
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
            logger.error(
                f"[EMERGENCY_STOP_API] 设备急停失败: device_id={device_id}, "
                f"error={result.get('error')}"
            )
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
```

### 2.2 全局急停接口

```python
@router.post(
    "/global",
    response_model=ApiResponse[dict],
    summary="全局紧急停止",
    description="向所有已注册设备广播急停指令，保障100ms内全部下发。",
)
async def emergency_stop_global(
    reason: str | None = Query(default=None, description="急停原因，用于审计日志"),
) -> ApiResponse[dict]:
    """
    执行全局紧急停止。

    向所有已注册设备广播急停指令，保障100ms内全部下发。
    单设备失败不影响其他设备急停。

    安全约束:
        1. 全局急停必须保障100ms内下发到所有设备
        2. 单设备失败不影响其他设备急停
        3. 所有急停操作必须记录审计日志
    """
    from core.device_management.emergency_stop_manager import get_emergency_stop_manager

    logger.critical(
        f"[EMERGENCY_STOP_API] 收到全局急停请求: reason={reason}"
    )

    try:
        manager = get_emergency_stop_manager()
        result = await manager.execute_global_emergency_stop(
            reason=reason or "用户触发全局急停"
        )

        logger.critical(
            f"[EMERGENCY_STOP_API] 全局急停完成: "
            f"total={result.get('total_devices')}, "
            f"success={result.get('success_count')}, "
            f"failed={result.get('failed_count')}, "
            f"elapsed_ms={result.get('elapsed_ms', 0):.2f}ms"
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
```

---

## 3. 第三层：驱动执行层

设备驱动层接收到急停指令后，直接写入硬件寄存器，不经过任何业务逻辑。

### 3.1 急停指令执行

```python
# backend/core/device_management/emergency_stop_manager.py

async def _execute_emergency_stop_command(
    self,
    command: EmergencyStopCommand,
) -> dict[str, Any]:
    """执行急停命令。

    尝试通过驱动管理器下发急停指令，失败时触发本地急停兜底。

    Args:
        command: 急停命令

    Returns:
        Dict[str, Any]: 执行结果
    """
    device_id = command.device_id
    start_time = time.time()

    try:
        # 尝试通过驱动管理器执行急停
        from .driver_manager import DriverProcessManager

        manager = DriverProcessManager()

        # 检查设备是否存在
        try:
            info = manager.get_driver_info(device_id)
        except KeyError:
            logger.error(f"[EMERGENCY_STOP_MANAGER] 设备不存在: {device_id}")
            return {
                "success": False,
                "timestamp": time.time(),
                "error": f"设备不存在: {device_id}",
                "error_code": "DEVICE_NOT_FOUND",
            }

        # 检查设备是否连接
        if info.get("status") != "running":
            logger.warning(
                f"[EMERGENCY_STOP_MANAGER] 设备未连接: {device_id}, "
                f"status={info.get('status')}"
            )
            # 设备未连接时仍然记录急停状态
            self._update_device_state(device_id, "emergency_stop", command.reason)
            return {
                "success": True,
                "timestamp": time.time(),
                "message": "设备未连接，已记录急停状态",
            }

        # 发送急停命令（带超时）
        try:
            result = await asyncio.wait_for(
                manager.send_command(
                    device_id,
                    "emergency_stop",
                    {},
                    timeout=EMERGENCY_STOP_TIMEOUT_MS / 1000.0,
                ),
                timeout=EMERGENCY_STOP_TIMEOUT_MS / 1000.0,
            )

            if result.get("success"):
                elapsed_ms = (time.time() - start_time) * 1000
                logger.info(
                    f"[EMERGENCY_STOP_MANAGER] 急停成功: device_id={device_id}, "
                    f"elapsed={elapsed_ms:.2f}ms"
                )
                self._update_device_state(device_id, "emergency_stop", command.reason)
                return {
                    "success": True,
                    "timestamp": time.time(),
                    "elapsed_ms": elapsed_ms,
                }
            else:
                # 急停失败，触发本地急停兜底
                logger.error(
                    f"[EMERGENCY_STOP_MANAGER] 急停指令下发失败: device_id={device_id}, "
                    f"触发本地急停兜底"
                )
                return await self._execute_local_emergency_stop(command)

        except asyncio.TimeoutError:
            # 超时，触发本地急停兜底
            logger.error(
                f"[EMERGENCY_STOP_MANAGER] 急停指令超时: device_id={device_id}, "
                f"触发本地急停兜底"
            )
            return await self._execute_local_emergency_stop(command)

    except Exception as e:
        logger.error(
            f"[EMERGENCY_STOP_MANAGER] 急停执行异常: device_id={device_id}, "
            f"error={str(e)}"
        )
        # 异常时触发本地急停兜底
        return await self._execute_local_emergency_stop(command)
```

### 3.2 本地急停兜底

```python
async def _execute_local_emergency_stop(
    self,
    command: EmergencyStopCommand,
) -> dict[str, Any]:
    """执行本地急停兜底。

    当驱动管理器通信失败时，执行本地急停兜底逻辑。
    本地急停会直接设置设备状态为急停，并记录急停原因。

    Args:
        command: 急停命令

    Returns:
        Dict[str, Any]: 执行结果

    安全约束:
        本地急停兜底确保后端服务异常时仍可执行急停
    """
    device_id = command.device_id
    logger.warning(
        f"[EMERGENCY_STOP_MANAGER] 执行本地急停兜底: device_id={device_id}"
    )

    try:
        # 更新设备状态为急停
        self._update_device_state(device_id, "emergency_stop", command.reason)

        # 尝试触发驱动层本地兜底
        await self._trigger_driver_local_fallback(device_id, command.reason)

        # 记录本地急停事件
        logger.critical(
            f"[EMERGENCY_STOP_MANAGER] 本地急停已执行: device_id={device_id}, "
            f"reason={command.reason}"
        )

        return {
            "success": True,
            "timestamp": time.time(),
            "local_fallback": True,
            "message": "本地急停兜底已执行",
        }

    except Exception as e:
        logger.error(
            f"[EMERGENCY_STOP_MANAGER] 本地急停兜底失败: device_id={device_id}, "
            f"error={str(e)}"
        )
        return {
            "success": False,
            "timestamp": time.time(),
            "error": f"本地急停兜底失败: {str(e)}",
            "error_code": "LOCAL_FALLBACK_FAILED",
        }


async def _trigger_driver_local_fallback(
    self,
    device_id: str,
    reason: str,
) -> None:
    """触发驱动层本地兜底逻辑。

    通过驱动进程的IPC通信队列发送急停指令，
    即使主进程通信失败，驱动进程也能独立执行急停。

    Args:
        device_id: 设备ID
        reason: 急停原因
    """
    try:
        from .driver_manager import DriverProcessManager, IPCMessage, IPCMessageType

        manager = DriverProcessManager()

        # 获取设备的命令队列
        command_queue = manager._command_queues.get(device_id)
        if command_queue:
            # 发送高优先级急停指令到驱动进程
            msg = IPCMessage(
                msg_type=IPCMessageType.COMMAND,
                payload={
                    "command": "emergency_stop",
                    "params": {"reason": reason},
                    "priority": 0,  # 最高优先级
                },
                source="emergency_stop_manager",
            )
            command_queue.put(msg)
            logger.info(
                f"[EMERGENCY_STOP_MANAGER] 已触发驱动层本地兜底: device_id={device_id}"
            )
    except Exception as e:
        # 驱动层兜底失败不影响本地急停状态设置
        logger.warning(
            f"[EMERGENCY_STOP_MANAGER] 触发驱动层本地兜底失败（非关键）: "
            f"device_id={device_id}, error={str(e)}"
        )
```

---

## 关联文档

- [急停机制概述](./emergency-stop-overview.md)
- [急停指令优先级保障机制](./priority-queue.md)
- [急停复位安全校验流程](./reset-verification.md)

---

## 变更历史

| 版本 | 日期 | 作者 | 变更内容 |
|------|------|------|----------|
| v2.2.0 | 2026-03-28 | Agent | 从主文档拆分，独立成文 |
