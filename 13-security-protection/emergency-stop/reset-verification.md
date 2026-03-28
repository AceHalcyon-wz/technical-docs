<!--
文件名: reset-verification.md
路径: docs/technical-docs/13-security-protection/emergency-stop/reset-verification.md
功能: 急停复位安全校验流程、复位前置校验、流程图
作者: Agent
创建日期: 2026-03-28
依赖: three-layer-fallback.md
-->

# 急停复位安全校验流程

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#急停复位 #安全校验 #复位流程 #二次确认
- 关联文档：[three-layer-fallback.md](./three-layer-fallback.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. 复位前置校验](#1-复位前置校验)
- [2. 复位校验项定义](#2-复位校验项定义)
- [3. 复位流程图](#3-复位流程图)

---

## 1. 复位前置校验

急停复位前必须执行完整的安全校验流程，避免误操作导致设备损坏。

```python
# backend/services/emergency_stop_service.py

class EmergencyStopService:
    """急停复位安全校验服务。

    实现急停复位的完整安全校验流程：
    1. 设备状态自检
    2. 报警状态清零
    3. 限位状态检查
    4. 通信状态检查
    5. 二次确认校验

    安全约束:
        - 急停原因未消除时禁止复位
        - 设备存在报警时禁止复位
        - 所有校验必须通过方可复位
    """

    async def reset_emergency_stop(
        self,
        device_id: str,
        force: bool = False,
    ) -> dict[str, Any]:
        """执行急停复位。

        执行完整的安全校验流程后复位设备急停状态。

        Args:
            device_id: 设备唯一标识符
            force: 是否强制复位（跳过部分非关键校验）

        Returns:
            Dict[str, Any]: 复位结果

        安全约束:
            1. 急停原因未消除时禁止复位
            2. 设备存在报警时禁止复位
            3. 全局急停状态下禁止单设备复位
            4. 必须通过所有校验项
        """
        logger.info(
            f"[EMERGENCY_RESET_SERVICE] 开始急停复位校验: "
            f"device_id={device_id}, force={force}"
        )

        # 检查全局急停状态
        from core.device_management.emergency_stop_manager import get_emergency_stop_manager
        manager = get_emergency_stop_manager()
        
        if manager.is_global_emergency_stop() and not force:
            logger.warning(
                f"[EMERGENCY_RESET_SERVICE] 全局急停状态激活，禁止单设备复位: device_id={device_id}"
            )
            return {
                "success": False,
                "timestamp": time.time(),
                "reason": "全局急停状态激活，请先清除全局急停状态",
                "error_code": "GLOBAL_EMERGENCY_ACTIVE",
                "checks_passed": [],
                "checks_failed": ["global_emergency_state"],
            }

        # 执行校验
        validation_result = await self._validate_reset_conditions(device_id, force)

        if not validation_result.can_reset:
            logger.warning(
                f"[EMERGENCY_RESET_SERVICE] 复位校验失败: device_id={device_id}, "
                f"failed_checks={validation_result.failed_checks}"
            )
            return {
                "success": False,
                "timestamp": time.time(),
                "checks_passed": [
                    c.check_name for c in validation_result.checks
                    if c.status == ResetCheckStatus.PASSED
                ],
                "checks_failed": validation_result.failed_checks,
                "reason": "复位条件未满足",
                "error_code": "RESET_CONDITION_NOT_MET",
            }

        # 执行复位
        try:
            reset_result = await self._execute_reset(device_id)

            if reset_result["success"]:
                logger.info(
                    f"[EMERGENCY_RESET_SERVICE] 急停复位成功: device_id={device_id}"
                )
                # 记录审计日志
                logger.info(
                    f"[AUDIT] 急停复位成功: device_id={device_id}, "
                    f"timestamp={datetime.fromtimestamp(time.time()).isoformat()}, "
                    f"force={force}"
                )
                return {
                    "success": True,
                    "timestamp": time.time(),
                    "checks_passed": [
                        c.check_name for c in validation_result.checks
                        if c.status == ResetCheckStatus.PASSED
                    ],
                }
            else:
                return reset_result

        except Exception as e:
            logger.error(
                f"[EMERGENCY_RESET_SERVICE] 急停复位异常: device_id={device_id}, "
                f"error={str(e)}"
            )
            return {
                "success": False,
                "timestamp": time.time(),
                "reason": f"复位执行异常: {str(e)}",
                "error_code": "RESET_EXECUTION_ERROR",
            }
```

---

## 2. 复位校验项定义

| 校验项 | 校验内容 | 失败处理 | 强制模式 |
|--------|----------|----------|----------|
| **emergency_stop_state** | 设备是否处于急停状态 | 返回错误，无需复位 | 不可跳过 |
| **alarm_status** | 设备是否存在报警 | 返回错误，需清除报警 | 可跳过（自动清除） |
| **limit_status** | 限位触发是否已消除 | 返回错误，需移出限位区域 | 可跳过 |
| **communication_status** | 设备通信是否正常 | 返回错误，需恢复通信 | 不可跳过 |
| **device_error_state** | 设备是否存在错误 | 返回错误，需处理错误 | 可跳过 |

### 2.1 校验项实现

```python
async def _validate_reset_conditions(
    self,
    device_id: str,
    force: bool = False,
) -> ResetValidationResult:
    """验证复位条件。

    执行所有校验项，判断是否可以复位。

    Args:
        device_id: 设备唯一标识符
        force: 是否强制复位

    Returns:
        ResetValidationResult: 验证结果
    """
    checks: list[ResetCheckResult] = []
    failed_checks: list[str] = []

    # 1. 检查设备是否处于急停状态
    check1 = await self._check_emergency_stop_state(device_id)
    checks.append(check1)
    if check1.status == ResetCheckStatus.FAILED:
        failed_checks.append(check1.check_name)

    # 2. 检查设备报警状态
    check2 = await self._check_alarm_status(device_id, force)
    checks.append(check2)
    if check2.status == ResetCheckStatus.FAILED:
        failed_checks.append(check2.check_name)

    # 3. 检查限位状态
    check3 = await self._check_limit_status(device_id, force)
    checks.append(check3)
    if check3.status == ResetCheckStatus.FAILED:
        failed_checks.append(check3.check_name)

    # 4. 检查通信状态
    check4 = await self._check_communication_status(device_id)
    checks.append(check4)
    if check4.status == ResetCheckStatus.FAILED:
        failed_checks.append(check4.check_name)

    # 5. 检查设备错误状态
    check5 = await self._check_device_error_state(device_id, force)
    checks.append(check5)
    if check5.status == ResetCheckStatus.FAILED:
        failed_checks.append(check5.check_name)

    # 判断是否可以复位
    can_reset = len(failed_checks) == 0

    return ResetValidationResult(
        can_reset=can_reset,
        checks=checks,
        failed_checks=failed_checks,
    )
```

### 2.2 校验结果数据结构

```python
from enum import Enum
from dataclasses import dataclass

class ResetCheckStatus(Enum):
    """复位校验状态枚举。"""
    PASSED = "passed"
    FAILED = "failed"
    SKIPPED = "skipped"

@dataclass
class ResetCheckResult:
    """复位校验结果数据类。"""
    check_name: str
    status: ResetCheckStatus
    message: str | None = None
    details: dict[str, Any] | None = None

@dataclass
class ResetValidationResult:
    """复位验证结果数据类。"""
    can_reset: bool
    checks: list[ResetCheckResult]
    failed_checks: list[str]
```

---

## 3. 复位流程图

```
┌─────────────────────────────────────────────────────────────────┐
│                      用户触发急停复位                              │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     前端二次确认弹窗                               │
│              （必须输入 'CONFIRM_RESET'）                         │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     后端接收复位请求                               │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                  检查全局急停状态                                  │
│         ┌─────────────────────────────────────────┐             │
│         │ 全局急停激活 ──→ 返回错误                │             │
│         │ （需先清除全局急停状态）                  │             │
│         └─────────────────────────────────────────┘             │
└─────────────────────────────┬───────────────────────────────────┘
                              │ 非全局急停
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                  检查设备急停状态                                  │
│         ┌─────────────────────────────────────────┐             │
│         │ 未急停 ──→ 返回错误                      │             │
│         └─────────────────────────────────────────┘             │
└─────────────────────────────┬───────────────────────────────────┘
                              │ 急停中
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                  检查设备报警状态                                  │
│         ┌─────────────────────────────────────────┐             │
│         │ 有报警 ──→ 返回错误（需清除报警）         │             │
│         │ 强制模式：自动清除报警                    │             │
│         └─────────────────────────────────────────┘             │
└─────────────────────────────┬───────────────────────────────────┘
                              │ 无报警
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                  检查限位状态                                      │
│         ┌─────────────────────────────────────────┐             │
│         │ 限位触发 ──→ 返回错误                    │             │
│         │ （需移出限位区域）                        │             │
│         └─────────────────────────────────────────┘             │
└─────────────────────────────┬───────────────────────────────────┘
                              │ 限位正常
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                  检查通信状态                                      │
│         ┌─────────────────────────────────────────┐             │
│         │ 通信异常 ──→ 返回错误                    │             │
│         └─────────────────────────────────────────┘             │
└─────────────────────────────┬───────────────────────────────────┘
                              │ 通信正常
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                  检查设备错误状态                                  │
│         ┌─────────────────────────────────────────┐             │
│         │ 有错误 ──→ 返回错误                      │             │
│         └─────────────────────────────────────────┘             │
└─────────────────────────────┬───────────────────────────────────┘
                              │ 无错误
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     执行复位操作                                   │
│         1. 清除急停状态                                           │
│         2. 尝试复位驱动器                                         │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     记录审计日志                                   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     返回成功结果                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 关联文档

- [急停机制概述](./emergency-stop-overview.md)
- [三层兜底逻辑](./three-layer-fallback.md)
- [急停可靠性保障机制](./reliability-guarantee.md)

---

## 变更历史

| 版本 | 日期 | 作者 | 变更内容 |
|------|------|------|----------|
| v2.2.0 | 2026-03-28 | Agent | 从主文档拆分，独立成文 |
