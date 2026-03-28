<!--
文件名: priority-queue.md
路径: docs/technical-docs/13-security-protection/emergency-stop/priority-queue.md
功能: 急停指令优先级保障机制、队列调度、跳过队列
作者: Agent
创建日期: 2026-03-28
依赖: emergency-stop-overview.md, single-device-emergency-stop.md
-->

# 急停指令优先级保障机制

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#优先级队列 #急停优先级 #跳过队列 #指令调度
- 关联文档：[single-device-emergency-stop.md](./single-device-emergency-stop.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. 优先级设计](#1-优先级设计)
- [2. 优先级队列调度](#2-优先级队列调度)
- [3. 急停指令跳过队列机制](#3-急停指令跳过队列机制)

---

## 1. 优先级设计

急停指令必须具备最高执行优先级，优先级设计如下：

| 优先级 | 数值 | 指令类型 | 说明 | 队列行为 |
|--------|------|----------|------|----------|
| **P0（最高）** | 0 | 急停指令 | 跳过所有队列，立即执行 | 插入队列前端 |
| **P1** | 1 | 报警清除指令 | 高优先级，优先执行 | 队列前端 |
| **P2** | 2 | 状态查询指令 | 中等优先级，正常执行 | 正常队列 |
| **P3** | 3 | 运动控制指令 | 低优先级，队列执行 | 正常队列 |
| **P4（最低）** | 4 | 配置修改指令 | 最低优先级，队列执行 | 队列末尾 |

### 1.1 优先级常量定义

```python
# backend/core/device_management/emergency_stop_manager.py

# 急停优先级定义（数值越小优先级越高）
EMERGENCY_STOP_PRIORITY = 0  # 最高优先级
HIGH_PRIORITY = 1
NORMAL_PRIORITY = 5
LOW_PRIORITY = 10

# 急停超时时间（毫秒）
EMERGENCY_STOP_TIMEOUT_MS = 100  # v2.0: 缩短至100ms保障快速下发
EMERGENCY_STOP_TOTAL_TIMEOUT_MS = 1000  # 总超时时间

# 急停重试次数
EMERGENCY_STOP_MAX_RETRIES = 3

# 急停重试间隔（毫秒）
EMERGENCY_STOP_RETRY_INTERVAL_MS = 50
```

---

## 2. 优先级队列调度

### 2.1 队列调度流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Frontend as 前端
    participant API as API路由
    participant Manager as 急停管理器
    participant Queue as 优先级队列
    participant Driver as 驱动进程

    User->>Frontend: 点击急停按钮
    Frontend->>API: POST /emergency/device/{id}
    API->>Manager: execute_device_emergency_stop()
    Manager->>Queue: 插入队列前端(priority=0)
    Queue->>Manager: 立即取出执行
    Manager->>Driver: 发送急停指令
    Driver-->>Manager: 执行结果
    Manager-->>API: 返回结果
    API-->>Frontend: 响应
    Frontend-->>User: 显示结果
```

### 2.2 队列调度实现

```python
class EmergencyStopManager:
    """急停管理器队列调度实现。"""
    
    def __init__(self) -> None:
        """初始化队列。"""
        self._emergency_queue: list[EmergencyStopCommand] = []
        self._queue_lock = threading.Lock()
    
    def _enqueue_command(self, command: EmergencyStopCommand) -> None:
        """将命令插入优先级队列。
        
        急停指令插入队列前端，跳过普通指令等待。
        
        Args:
            command: 急停命令
        """
        with self._queue_lock:
            # 急停指令插入队列最前端
            self._emergency_queue.insert(0, command)
            logger.debug(
                f"[EMERGENCY_STOP_MANAGER] 急停指令已插入队列前端: "
                f"queue_size={len(self._emergency_queue)}"
            )
    
    def _dequeue_command(self) -> EmergencyStopCommand | None:
        """从队列取出命令。
        
        Returns:
            EmergencyStopCommand | None: 队列中的命令
        """
        with self._queue_lock:
            if self._emergency_queue:
                return self._emergency_queue.pop(0)
            return None
```

---

## 3. 急停指令跳过队列机制

### 3.1 单设备急停执行

```python
async def execute_device_emergency_stop(
    self,
    device_id: str,
    reason: str = "user_triggered",
    priority: int = EMERGENCY_STOP_PRIORITY,
    level: EmergencyStopLevel = EmergencyStopLevel.DEVICE,
) -> dict[str, Any]:
    """执行单设备急停。

    将急停指令插入优先级队列前端，跳过普通指令等待。
    支持超时重试和本地急停兜底。

    Args:
        device_id: 设备唯一标识符
        reason: 急停原因
        priority: 优先级，默认为最高优先级0
        level: 急停级别，默认为单设备急停

    Returns:
        Dict[str, Any]: 执行结果

    安全约束:
        1. 急停指令必须保障最高执行优先级，100ms内下发
        2. 通信失败时触发本地急停兜底
        3. 失败时自动重试（最多3次）
        4. 所有急停操作必须记录审计日志
    """
    start_time = time.time()
    logger.warning(
        f"[EMERGENCY_STOP_MANAGER] 执行设备急停: device_id={device_id}, "
        f"reason={reason}, priority={priority}"
    )

    # 创建急停命令
    command = EmergencyStopCommand(
        device_id=device_id,
        level=level,
        reason=reason,
        priority=priority,
    )

    # 插入队列前端（最高优先级）
    with self._queue_lock:
        # 急停指令插入队列最前端
        self._emergency_queue.insert(0, command)
        logger.debug(
            f"[EMERGENCY_STOP_MANAGER] 急停指令已插入队列前端: "
            f"queue_size={len(self._emergency_queue)}"
        )

    # 执行急停（带重试机制）
    result = await self._execute_with_retry(command)

    # 记录急停操作
    self._record_emergency_stop(device_id, command, result)

    # 记录执行统计
    elapsed_ms = (time.time() - start_time) * 1000
    self._update_execution_stats(device_id, result, elapsed_ms)

    return result
```

### 3.2 全局急停执行

```python
async def execute_global_emergency_stop(
    self,
    reason: str = "user_triggered",
) -> dict[str, Any]:
    """执行全局急停。

    向所有已注册设备广播急停指令，保障100ms内全部下发。
    单设备失败不影响其他设备急停。

    Args:
        reason: 急停原因

    Returns:
        Dict[str, Any]: 执行结果

    安全约束:
        1. 全局急停必须保障100ms内下发到所有设备
        2. 单设备失败不影响其他设备急停
        3. 所有急停操作必须记录审计日志
    """
    start_time = time.time()
    logger.critical(
        f"[EMERGENCY_STOP_MANAGER] 执行全局急停: reason={reason}"
    )

    # 设置全局急停状态
    self._global_emergency_state = True

    # 获取所有已注册设备
    from .driver_manager import DriverProcessManager
    manager = DriverProcessManager()
    devices = manager.get_all_device_ids()

    # 并行执行急停
    tasks = [
        self.execute_device_emergency_stop(
            device_id=device_id,
            reason=reason,
            priority=EMERGENCY_STOP_PRIORITY,
            level=EmergencyStopLevel.GLOBAL,
        )
        for device_id in devices
    ]
    
    results = await asyncio.gather(*tasks, return_exceptions=True)

    # 统计结果
    success_count = sum(1 for r in results if isinstance(r, dict) and r.get("success"))
    failed_count = len(results) - success_count
    failed_devices = [
        devices[i] for i, r in enumerate(results)
        if not (isinstance(r, dict) and r.get("success"))
    ]

    elapsed_ms = (time.time() - start_time) * 1000

    logger.critical(
        f"[EMERGENCY_STOP_MANAGER] 全局急停完成: "
        f"total={len(devices)}, success={success_count}, "
        f"failed={failed_count}, elapsed={elapsed_ms:.2f}ms"
    )

    return {
        "success": failed_count == 0,
        "timestamp": time.time(),
        "elapsed_ms": elapsed_ms,
        "total_devices": len(devices),
        "success_count": success_count,
        "failed_count": failed_count,
        "failed_devices": failed_devices,
    }
```

---

## 关联文档

- [急停机制概述](./emergency-stop-overview.md)
- [单设备独立急停能力规范](./single-device-emergency-stop.md)
- [三层兜底逻辑](./three-layer-fallback.md)

---

## 变更历史

| 版本 | 日期 | 作者 | 变更内容 |
|------|------|------|----------|
| v2.2.0 | 2026-03-28 | Agent | 从主文档拆分，独立成文 |
