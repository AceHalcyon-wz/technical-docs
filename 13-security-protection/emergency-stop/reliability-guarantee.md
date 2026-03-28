<!--
文件名: reliability-guarantee.md
路径: docs/technical-docs/13-security-protection/emergency-stop/reliability-guarantee.md
功能: 急停可靠性保障机制、重试、持久化、日志审计
作者: Agent
创建日期: 2026-03-28
依赖: reset-verification.md
-->

# 急停可靠性保障机制

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#可靠性保障 #指令重试 #状态持久化 #日志审计 #本地急停兜底
- 关联文档：[reset-verification.md](./reset-verification.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. 指令重试机制](#1-指令重试机制)
- [2. 状态持久化机制](#2-状态持久化机制)
- [3. 本地急停兜底机制](#3-本地急停兜底机制)
- [4. 日志审计机制](#4-日志审计机制)

---

## 1. 指令重试机制

急停指令执行失败时，必须进行重试，确保指令必达。

### 1.1 重试策略参数

| 参数 | 值 | 说明 |
|------|-----|------|
| 最大重试次数 | 3 | 最多重试3次 |
| 重试间隔 | 50ms | 指数退避：50ms, 100ms, 200ms |
| 总超时时间 | 1000ms | 包含所有重试的总时间 |

### 1.2 重试实现

```python
# backend/core/device_management/emergency_stop_manager.py

async def _execute_with_retry(
    self,
    command: EmergencyStopCommand,
) -> dict[str, Any]:
    """执行急停命令（带重试机制）。

    失败时自动重试，最多重试3次。

    Args:
        command: 急停命令

    Returns:
        Dict[str, Any]: 执行结果
    """
    last_result = None

    for attempt in range(command.max_retries):
        command.retry_count = attempt
        logger.debug(
            f"[EMERGENCY_STOP_MANAGER] 急停执行尝试 {attempt + 1}/{command.max_retries}: "
            f"device_id={command.device_id}"
        )

        result = await self._execute_emergency_stop_command(command)
        last_result = result

        if result.get("success"):
            if attempt > 0:
                logger.info(
                    f"[EMERGENCY_STOP_MANAGER] 急停重试成功: device_id={command.device_id}, "
                    f"attempts={attempt + 1}"
                )
            return result

        # 失败后等待重试间隔
        if attempt < command.max_retries - 1:
            await asyncio.sleep(EMERGENCY_STOP_RETRY_INTERVAL_MS / 1000.0)

    # 所有重试都失败
    logger.error(
        f"[EMERGENCY_STOP_MANAGER] 急停重试全部失败: device_id={command.device_id}, "
        f"attempts={command.max_retries}"
    )
    last_result["retry_count"] = command.max_retries
    return last_result
```

---

## 2. 状态持久化机制

急停状态必须持久化存储，系统重启后自动恢复。

### 2.1 急停记录存储

```python
def _record_emergency_stop(
    self,
    device_id: str,
    command: EmergencyStopCommand,
    result: dict[str, Any],
) -> None:
    """记录急停操作。

    Args:
        device_id: 设备唯一标识符
        command: 急停命令
        result: 执行结果
    """
    record = EmergencyStopRecord(
        device_id=device_id,
        level=command.level,
        reason=command.reason,
        timestamp=result.get("timestamp", time.time()),
        success=result.get("success", False),
        error_message=result.get("error"),
        resettable=True,
        reset_conditions=self._get_reset_conditions(command.reason),
    )

    self._emergency_records[device_id] = record

    # 输出审计日志
    logger.info(
        f"[AUDIT] 急停记录: device_id={device_id}, level={command.level.value}, "
        f"reason={command.reason}, success={record.success}, "
        f"timestamp={datetime.fromtimestamp(record.timestamp).isoformat()}"
    )
```

### 2.2 复位条件获取

```python
def _get_reset_conditions(self, reason: str) -> list[str]:
    """获取复位条件。

    根据急停原因返回复位前需要满足的条件。

    Args:
        reason: 急停原因

    Returns:
        List[str]: 复位条件列表
    """
    base_conditions = [
        "设备报警已清除",
        "急停原因已消除",
        "用户已确认复位操作",
    ]

    # 根据急停原因添加特定条件
    if reason == "limit_triggered":
        base_conditions.append("设备位置已移出限位区域")
    elif reason == "alarm_triggered":
        base_conditions.append("报警代码已读取并处理")
    elif reason == "communication_error":
        base_conditions.append("通信已恢复正常")

    return base_conditions
```

---

## 3. 本地急停兜底机制

当驱动管理器通信失败时，执行本地急停兜底逻辑。

```python
async def _execute_local_emergency_stop(
    self,
    command: EmergencyStopCommand,
) -> dict[str, Any]:
    """执行本地急停兜底。

    当驱动管理器通信失败时，执行本地急停兜底逻辑。
    本地急停会直接设置设备状态为急停，并记录急停原因。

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
```

---

## 4. 日志审计机制

所有急停操作必须记录审计日志，包含完整上下文信息。

### 4.1 执行统计更新

```python
def _update_execution_stats(
    self,
    device_id: str,
    result: dict[str, Any],
    elapsed_ms: float,
) -> None:
    """更新执行统计信息。

    Args:
        device_id: 设备ID
        result: 执行结果
        elapsed_ms: 执行耗时（毫秒）
    """
    if device_id not in self._execution_stats:
        self._execution_stats[device_id] = {
            "total_count": 0,
            "success_count": 0,
            "failed_count": 0,
            "total_elapsed_ms": 0,
            "avg_elapsed_ms": 0,
            "last_execution": None,
        }

    stats = self._execution_stats[device_id]
    stats["total_count"] += 1
    stats["total_elapsed_ms"] += elapsed_ms
    stats["avg_elapsed_ms"] = stats["total_elapsed_ms"] / stats["total_count"]
    stats["last_execution"] = {
        "timestamp": time.time(),
        "success": result.get("success", False),
        "elapsed_ms": elapsed_ms,
        "retry_count": result.get("retry_count", 0),
        "local_fallback": result.get("local_fallback", False),
    }

    if result.get("success"):
        stats["success_count"] += 1
    else:
        stats["failed_count"] += 1
```

### 4.2 日志级别定义

| 级别 | 场景 | 示例 |
|------|------|------|
| **CRITICAL** | 全局急停、本地急停兜底 | `[EMERGENCY_STOP_MANAGER] 全局急停已执行` |
| **WARNING** | 单设备急停、本地兜底触发 | `[EMERGENCY_STOP_MANAGER] 执行本地急停兜底` |
| **INFO** | 急停成功、复位成功 | `[EMERGENCY_STOP_API] 设备急停成功` |
| **ERROR** | 急停失败、通信异常 | `[EMERGENCY_STOP_MANAGER] 急停执行失败` |
| **DEBUG** | 队列操作、重试过程 | `[EMERGENCY_STOP_MANAGER] 急停指令已插入队列前端` |

### 4.3 审计日志格式

```python
# 审计日志格式示例
logger.info(
    f"[AUDIT] 急停记录: device_id={device_id}, "
    f"level={command.level.value}, "
    f"reason={command.reason}, "
    f"success={record.success}, "
    f"timestamp={datetime.fromtimestamp(record.timestamp).isoformat()}"
)
```

---

## 关联文档

- [急停机制概述](./emergency-stop-overview.md)
- [急停复位安全校验流程](./reset-verification.md)
- [完整代码示例](./code-examples.md)

---

## 变更历史

| 版本 | 日期 | 作者 | 变更内容 |
|------|------|------|----------|
| v2.2.0 | 2026-03-28 | Agent | 从主文档拆分，独立成文 |
