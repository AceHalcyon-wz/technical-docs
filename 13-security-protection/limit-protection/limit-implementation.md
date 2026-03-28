<!--

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#限位保护 #限位实现 #软件限位 #硬件限位 #限位校验
- 关联模块：限位配置、步进电机控制、安全防护体系
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

文件名: limit-implementation.md
路径: docs/technical-docs/13-security-protection/limit-protection/limit-implementation.md
功能: 软件限位实现，包含限位校验流程、状态管理、API接口、完整代码示例
关键词: 限位校验, 限位管理器, 限位服务, API接口
作者: Agent
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.0.0
依赖: backend.services.limit_protection, backend.api.v1.limit
-->

# 限位实现

[返回上级](./README.md) | [查看配置](./limit-configuration.md)

## 目录

- [限位校验流程](#限位校验流程)
- [限位状态管理](#限位状态管理)
- [完整代码示例](#完整代码示例)
- [API接口实现](#api接口实现)
- [测试与验证](#测试与验证)

---

## 限位校验流程

### 运动前校验流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           运动前限位校验流程                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  用户发起运动指令                                                            │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────────┐                                                       │
│  │ 获取设备限位配置 │                                                       │
│  └──────────────────┘                                                       │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────────┐     无配置   ┌──────────────────┐                    │
│  │ 配置存在？       │ ───────────▶ │ 允许执行         │                    │
│  └──────────────────┘            │ (无限制)         │                    │
│         │ 有配置                 └──────────────────┘                    │
│         ▼                                                                   │
│  ┌──────────────────┐     禁用   ┌──────────────────┐                     │
│  │ 限位保护启用？   │ ─────────▶ │ 允许执行         │                     │
│  └──────────────────┘           │ (保护禁用)       │                     │
│         │ 启用                  └──────────────────┘                     │
│         ▼                                                                   │
│  ┌──────────────────┐                                                       │
│  │ 检查目标位置     │                                                       │
│  └──────────────────┘                                                       │
│         │                                                                   │
│         ├─ 目标位置 < min_value → 拒绝指令                                  │
│         ├─ 目标位置 > max_value → 拒绝指令                                  │
│         └─ 目标位置在范围内 → 继续检查                                      │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────────┐                                                       │
│  │ 检查是否触发预警 │                                                       │
│  └──────────────────┘                                                       │
│         │                                                                   │
│         ├─ 接近限位 → 发送预警告警，允许执行                                │
│         └─ 正常范围 → 允许执行                                              │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────────┐                                                       │
│  │ 执行运动指令     │                                                       │
│  └──────────────────┘                                                       │
│         │                                                                   │
│         ▼                                                                   │
│  运动执行中                                                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 运动中监测流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           运动中限位监测流程                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  运动执行中                                                                  │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────────┐                                                       │
│  │ 后台监测线程运行 │ ◀─── 周期性检查（默认100ms）                          │
│  └──────────────────┘                                                       │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────────┐                                                       │
│  │ 获取当前设备位置 │                                                       │
│  └──────────────────┘                                                       │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────────┐                                                       │
│  │ 检查限位状态     │                                                       │
│  └──────────────────┘                                                       │
│         │                                                                   │
│         ├─ 位置正常 → 继续监测                                              │
│         │                                                                   │
│         ├─ 接近限位（≥90%）→ 发送预警告警                                   │
│         │                      │                                            │
│         │                      └─ 继续监测                                  │
│         │                                                                   │
│         └─ 超出限位 → 触发限位保护                                          │
│                           │                                                 │
│                           ▼                                                 │
│                    ┌──────────────────┐                                     │
│                    │ 立即停止设备     │                                     │
│                    └──────────────────┘                                     │
│                           │                                                 │
│                           ▼                                                 │
│                    ┌──────────────────┐                                     │
│                    │ 记录限位事件     │                                     │
│                    └──────────────────┘                                     │
│                           │                                                 │
│                           ▼                                                 │
│                    ┌──────────────────┐                                     │
│                    │ 是否自动回退？   │                                     │
│                    └──────────────────┘                                     │
│                           │                                                 │
│                           ├─ 是 → 执行回退操作                              │
│                           └─ 否 → 保持当前位置                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 限位状态管理

### 状态转换图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           限位状态转换图                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                              ┌─────────────┐                                │
│                              │   NORMAL    │                                │
│                              │  (正常状态) │                                │
│                              └──────┬──────┘                                │
│                                     │                                       │
│                    ┌────────────────┼────────────────┐                      │
│                    │                │                │                      │
│                    ▼                │                ▼                      │
│            ┌─────────────┐          │        ┌─────────────┐                │
│            │   WARNING   │          │        │  TRIGGERED  │                │
│            │  (预警状态) │          │        │  (触发状态) │                │
│            └──────┬──────┘          │        └──────┬──────┘                │
│                   │                 │               │                       │
│                   │                 │               │                       │
│                   └─────────────────┼───────────────┘                       │
│                                     │                                       │
│                                     ▼                                       │
│                              ┌─────────────┐                                │
│                              │   NORMAL    │                                │
│                              │  (恢复正常) │                                │
│                              └─────────────┘                                │
│                                                                             │
│  状态转换触发条件:                                                           │
│  ─────────────────                                                          │
│  NORMAL → WARNING:   位置接近限位（≥90%范围）                               │
│  NORMAL → TRIGGERED: 位置超出限位范围                                       │
│  WARNING → NORMAL:    位置回到安全范围                                      │
│  WARNING → TRIGGERED: 位置超出限位范围                                      │
│  TRIGGERED → NORMAL:  限位复位后，位置回到安全范围                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 状态转换规则

| 当前状态 | 目标状态 | 触发条件 | 动作 |
|----------|----------|----------|------|
| `NORMAL` | `WARNING` | 位置 ≥ 90%限位范围 | 发送预警告警 |
| `NORMAL` | `TRIGGERED` | 位置超出限位范围 | 立即停止设备 |
| `WARNING` | `NORMAL` | 位置回到安全范围 | 清除预警告警 |
| `WARNING` | `TRIGGERED` | 位置超出限位范围 | 立即停止设备 |
| `TRIGGERED` | `NORMAL` | 限位复位，位置安全 | 允许继续操作 |

---

## 完整代码示例

### 限位保护服务核心实现

```python
# backend/services/limit_protection.py

"""
文件名: limit_protection.py
路径: backend/services/
功能: 软件限位保护服务核心实现，提供限位校验、状态监测、事件记录功能
作者: Agent
创建日期: 2026-03-27
更新日期: 2026-03-28
版本: v2.0.0

安全约束:
- 所有运动指令必须经过限位校验
- 限位触发时必须立即停止设备
- 所有限位事件必须记录审计日志
"""

import asyncio
import logging
from collections import defaultdict
from datetime import datetime
from typing import Any, Callable

from backend.constants.limit_config import (
    DEVICE_LIMIT_CONFIGS,
    get_limit_config,
)
from backend.schemas.limit import (
    LimitType,
    LimitStatus,
    LimitTriggerDirection,
    LimitConfig,
    DeviceLimitState,
)

logger = logging.getLogger(__name__)

LIMIT_CHECK_INTERVAL_MS = 100


class LimitProtectionError(Exception):
    """限位保护异常基类。"""

    def __init__(
        self,
        device_id: str,
        current_value: float,
        limit_config: LimitConfig,
        message: str,
    ) -> None:
        self.device_id = device_id
        self.current_value = current_value
        self.limit_config = limit_config
        super().__init__(message)


class LimitExceededError(LimitProtectionError):
    """超出限位异常。"""

    def __init__(
        self,
        device_id: str,
        current_value: float,
        limit_config: LimitConfig,
        direction: LimitTriggerDirection,
    ) -> None:
        self.direction = direction
        if direction == LimitTriggerDirection.POSITIVE:
            message = (
                f"设备 {device_id} 超出最大限位: "
                f"当前值={current_value}, 最大限位={limit_config.max_value}"
            )
        else:
            message = (
                f"设备 {device_id} 超出最小限位: "
                f"当前值={current_value}, 最小限位={limit_config.min_value}"
            )
        super().__init__(device_id, current_value, limit_config, message)


class LimitWarningError(LimitProtectionError):
    """接近限位预警异常。"""

    def __init__(
        self,
        device_id: str,
        current_value: float,
        limit_config: LimitConfig,
        direction: LimitTriggerDirection,
    ) -> None:
        self.direction = direction
        message = (
            f"设备 {device_id} 接近限位边界: "
            f"当前值={current_value}, "
            f"限位范围=[{limit_config.min_value}, {limit_config.max_value}]"
        )
        super().__init__(device_id, current_value, limit_config, message)


class LimitProtectionService:
    """
    软件限位保护服务类。

    提供限位校验、状态监测、事件记录功能。

    Attributes:
        _limit_configs: 设备限位配置缓存
        _device_states: 设备限位状态映射
        _monitoring_enabled: 是否启用监测
        _monitoring_task: 监测任务
        _stop_device_callback: 停止设备回调函数
        _get_position_callback: 获取位置回调函数
        _warning_callback: 预警回调函数
    """

    def __init__(self) -> None:
        self._limit_configs: dict[str, LimitConfig] = dict(DEVICE_LIMIT_CONFIGS)
        self._device_states: dict[str, DeviceLimitState] = {}
        self._monitoring_enabled = False
        self._monitoring_task: asyncio.Task | None = None
        self._stop_device_callback: Callable[[str], None] | None = None
        self._get_position_callback: Callable[[str], float] | None = None
        self._warning_callback: Callable[[str, str], None] | None = None

        for device_id in self._limit_configs:
            self._device_states[device_id] = DeviceLimitState(device_id=device_id)

        logger.info(
            f"LimitProtectionService initialized with "
            f"{len(self._limit_configs)} device configs"
        )

    def register_callbacks(
        self,
        stop_device: Callable[[str], None] | None = None,
        get_position: Callable[[str], float] | None = None,
        on_warning: Callable[[str, str], None] | None = None,
    ) -> None:
        """
        注册回调函数。

        Args:
            stop_device: 停止设备回调
            get_position: 获取位置回调
            on_warning: 预警回调
        """
        self._stop_device_callback = stop_device
        self._get_position_callback = get_position
        self._warning_callback = on_warning

    def check_limit_before_move(
        self,
        device_id: str,
        target_value: float,
    ) -> tuple[bool, str, LimitStatus]:
        """
        运动前检查目标值是否在限位范围内。

        Args:
            device_id: 设备ID
            target_value: 目标值

        Returns:
            Tuple[bool, str, LimitStatus]:
                (是否允许执行, 错误消息, 限位状态)
        """
        config = self._limit_configs.get(device_id)

        if config is None:
            logger.debug(f"No limit config for device: {device_id}")
            return True, "", LimitStatus.NORMAL

        if not config.enabled:
            logger.debug(f"Limit protection disabled for device: {device_id}")
            return True, "", LimitStatus.DISABLED

        status = config.check_value(target_value)

        if status == LimitStatus.TRIGGERED:
            if target_value < config.min_value:
                direction = LimitTriggerDirection.NEGATIVE
            else:
                direction = LimitTriggerDirection.POSITIVE

            error_msg = (
                f"目标值 {target_value} 超出限位范围 "
                f"[{config.min_value}, {config.max_value}]"
            )
            logger.warning(
                f"Limit check failed: device={device_id}, "
                f"target={target_value}, direction={direction.value}"
            )
            return False, error_msg, status

        if status == LimitStatus.WARNING:
            warning_msg = (
                f"目标值 {target_value} 接近限位边界，请注意安全"
            )
            logger.info(
                f"Limit warning: device={device_id}, target={target_value}"
            )

            if self._warning_callback:
                self._warning_callback(device_id, warning_msg)

            return True, warning_msg, status

        return True, "", status

    async def start_monitoring(self) -> bool:
        """
        启动限位监测。

        Returns:
            bool: 是否启动成功
        """
        if self._monitoring_enabled:
            logger.warning("Limit monitoring already running")
            return False

        self._monitoring_enabled = True
        self._monitoring_task = asyncio.create_task(self._monitoring_loop())
        logger.info("Limit monitoring started")
        return True

    async def stop_monitoring(self) -> bool:
        """
        停止限位监测。

        Returns:
            bool: 是否停止成功
        """
        if not self._monitoring_enabled:
            return True

        self._monitoring_enabled = False
        if self._monitoring_task:
            self._monitoring_task.cancel()
            try:
                await self._monitoring_task
            except asyncio.CancelledError:
                pass
            self._monitoring_task = None

        logger.info("Limit monitoring stopped")
        return True

    async def _monitoring_loop(self) -> None:
        """监测循环。"""
        while self._monitoring_enabled:
            try:
                await self._check_all_devices()
                await asyncio.sleep(LIMIT_CHECK_INTERVAL_MS / 1000.0)
            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"Monitoring loop error: {str(e)}", exc_info=True)
                await asyncio.sleep(1.0)

    async def _check_all_devices(self) -> None:
        """检查所有设备限位状态。"""
        for device_id, config in self._limit_configs.items():
            if not config.enabled:
                continue

            if self._get_position_callback is None:
                continue

            try:
                current_value = self._get_position_callback(device_id)
                await self._check_device_limit(device_id, current_value, config)
            except Exception as e:
                logger.error(
                    f"Failed to check device limit: device={device_id}, error={str(e)}"
                )

    async def _check_device_limit(
        self,
        device_id: str,
        current_value: float,
        config: LimitConfig,
    ) -> None:
        """
        检查单个设备限位状态。

        Args:
            device_id: 设备ID
            current_value: 当前值
            config: 限位配置
        """
        state = self._device_states.get(device_id)
        if state is None:
            state = DeviceLimitState(device_id=device_id)
            self._device_states[device_id] = state

        state.current_value = current_value
        state.last_check_time = datetime.now()

        new_status = config.check_value(current_value)
        old_status = state.limit_status

        if new_status == old_status:
            return

        state.limit_status = new_status

        if new_status == LimitStatus.TRIGGERED:
            if current_value < config.min_value:
                state.trigger_direction = LimitTriggerDirection.NEGATIVE
            else:
                state.trigger_direction = LimitTriggerDirection.POSITIVE

            state.trigger_time = datetime.now()
            state.trigger_value = current_value

            logger.warning(
                f"Limit triggered: device={device_id}, "
                f"value={current_value}, "
                f"direction={state.trigger_direction.value}"
            )

            if config.auto_stop and self._stop_device_callback:
                self._stop_device_callback(device_id)
                logger.info(f"Device stopped due to limit: {device_id}")

        elif new_status == LimitStatus.WARNING:
            logger.info(
                f"Limit warning: device={device_id}, value={current_value}"
            )

            if self._warning_callback:
                warning_msg = (
                    f"设备 {device_id} 接近限位边界，"
                    f"当前值={current_value}"
                )
                self._warning_callback(device_id, warning_msg)

        elif new_status == LimitStatus.NORMAL:
            state.trigger_direction = None
            state.trigger_time = None
            state.trigger_value = None

            logger.info(f"Limit cleared: device={device_id}")

    def get_device_limit_state(
        self,
        device_id: str,
    ) -> DeviceLimitState | None:
        """
        获取设备限位状态。

        Args:
            device_id: 设备ID

        Returns:
            DeviceLimitState | None: 限位状态
        """
        return self._device_states.get(device_id)

    def get_all_limit_states(self) -> dict[str, DeviceLimitState]:
        """获取所有设备限位状态。"""
        return dict(self._device_states)

    def update_limit_config(
        self,
        device_id: str,
        config: LimitConfig,
    ) -> bool:
        """
        更新设备限位配置。

        Args:
            device_id: 设备ID
            config: 新的限位配置

        Returns:
            bool: 是否更新成功
        """
        if device_id not in self._limit_configs:
            logger.warning(f"Device not found in limit configs: {device_id}")
            return False

        self._limit_configs[device_id] = config
        logger.info(f"Limit config updated: device={device_id}")
        return True


_limit_protection_service: LimitProtectionService | None = None


def get_limit_protection_service() -> LimitProtectionService:
    """获取限位保护服务单例。"""
    global _limit_protection_service
    if _limit_protection_service is None:
        _limit_protection_service = LimitProtectionService()
    return _limit_protection_service
```

---

## API接口实现

```python
# backend/api/v1/limit.py

"""
文件名: limit.py
路径: backend/api/v1/
功能: 软件限位保护API接口
作者: Agent
创建日期: 2026-03-27
版本: v1.0.0
"""

from typing import Any, Optional

from fastapi import APIRouter, HTTPException, Query

from backend.constants.limit_config import get_all_limit_configs
from backend.schemas.limit import (
    LimitType,
    LimitStatus,
    LimitConfig,
    DeviceLimitState,
)
from backend.schemas.common import ErrorCode
from backend.services.limit_protection import (
    get_limit_protection_service,
    LimitExceededError,
)


router = APIRouter(prefix="/api/v1/limit", tags=["limit"])


@router.get(
    "/config",
    summary="查询限位配置",
    description="查询单个或所有设备的限位配置",
)
async def get_limit_config_api(
    device_id: Optional[str] = Query(
        default=None,
        description="设备ID（不指定则查询所有设备）"
    ),
) -> dict[str, Any]:
    service = get_limit_protection_service()

    if device_id:
        configs = get_all_limit_configs()
        config = configs.get(device_id)

        if config is None:
            return {
                "code": int(ErrorCode.DEVICE_NOT_FOUND),
                "data": None,
                "msg": f"设备不存在: {device_id}"
            }

        return {
            "code": 200,
            "data": config.model_dump(),
            "msg": "查询成功"
        }
    else:
        configs = get_all_limit_configs()

        return {
            "code": 200,
            "data": {
                device_id: config.model_dump()
                for device_id, config in configs.items()
            },
            "msg": f"查询到 {len(configs)} 个设备的限位配置"
        }


@router.get(
    "/status",
    summary="查询限位状态",
    description="查询单个或所有设备的限位状态",
)
async def get_limit_status_api(
    device_id: Optional[str] = Query(
        default=None,
        description="设备ID（不指定则查询所有设备）"
    ),
) -> dict[str, Any]:
    service = get_limit_protection_service()

    if device_id:
        state = service.get_device_limit_state(device_id)

        if state is None:
            return {
                "code": int(ErrorCode.DEVICE_NOT_FOUND),
                "data": None,
                "msg": f"设备不存在: {device_id}"
            }

        return {
            "code": 200,
            "data": state.model_dump(),
            "msg": "查询成功"
        }
    else:
        states = service.get_all_limit_states()

        return {
            "code": 200,
            "data": {
                device_id: state.model_dump()
                for device_id, state in states.items()
            },
            "msg": f"查询到 {len(states)} 个设备的限位状态"
        }


@router.post(
    "/check",
    summary="检查目标值是否在限位范围内",
    description="运动前检查目标值是否在限位范围内",
)
async def check_limit_api(
    device_id: str = Query(..., description="设备ID"),
    target_value: float = Query(..., description="目标值"),
) -> dict[str, Any]:
    service = get_limit_protection_service()

    allowed, message, status = service.check_limit_before_move(
        device_id=device_id,
        target_value=target_value,
    )

    return {
        "code": 200,
        "data": {
            "allowed": allowed,
            "message": message,
            "status": status.value,
        },
        "msg": "检查完成"
    }


@router.put(
    "/config/{device_id}",
    summary="更新限位配置",
    description="更新指定设备的限位配置（高危操作）",
)
async def update_limit_config_api(
    device_id: str,
    config: LimitConfig,
) -> dict[str, Any]:
    service = get_limit_protection_service()

    if config.min_value >= config.max_value:
        return {
            "code": int(ErrorCode.PARAM_ERROR),
            "data": None,
            "msg": "最小限位值必须小于最大限位值"
        }

    success = service.update_limit_config(device_id, config)

    if success:
        return {
            "code": 200,
            "data": config.model_dump(),
            "msg": "限位配置更新成功"
        }
    else:
        return {
            "code": int(ErrorCode.OPERATION_FAILED),
            "data": None,
            "msg": f"设备不存在: {device_id}"
        }
```

---

## 测试与验证

### 单元测试用例

```python
# tests/test_limit_protection.py

"""
文件名: test_limit_protection.py
路径: tests/
功能: 限位保护服务单元测试
作者: Agent
创建日期: 2026-03-28
版本: v1.0.0
"""

import pytest
from datetime import datetime

from backend.services.limit_protection import (
    LimitProtectionService,
    LimitExceededError,
)
from backend.schemas.limit import (
    LimitType,
    LimitStatus,
    LimitTriggerDirection,
    LimitConfig,
)


class TestLimitProtectionService:

    @pytest.fixture
    def service(self):
        return LimitProtectionService()

    @pytest.fixture
    def motor_config(self):
        return LimitConfig(
            device_id="motor_1",
            limit_type=LimitType.POSITION,
            min_value=0,
            max_value=50000,
            warning_threshold=0.9,
            enabled=True,
        )

    def test_check_limit_normal(self, service, motor_config):
        allowed, message, status = service.check_limit_before_move(
            device_id="motor_1",
            target_value=25000,
        )

        assert allowed is True
        assert status == LimitStatus.NORMAL

    def test_check_limit_warning(self, service, motor_config):
        service.update_limit_config("motor_1", motor_config)

        allowed, message, status = service.check_limit_before_move(
            device_id="motor_1",
            target_value=46000,
        )

        assert allowed is True
        assert status == LimitStatus.WARNING
        assert "接近限位" in message

    def test_check_limit_exceeded_positive(self, service, motor_config):
        service.update_limit_config("motor_1", motor_config)

        allowed, message, status = service.check_limit_before_move(
            device_id="motor_1",
            target_value=60000,
        )

        assert allowed is False
        assert status == LimitStatus.TRIGGERED
        assert "超出限位范围" in message

    def test_check_limit_exceeded_negative(self, service, motor_config):
        service.update_limit_config("motor_1", motor_config)

        allowed, message, status = service.check_limit_before_move(
            device_id="motor_1",
            target_value=-1000,
        )

        assert allowed is False
        assert status == LimitStatus.TRIGGERED

    def test_check_limit_disabled(self, service, motor_config):
        motor_config.enabled = False
        service.update_limit_config("motor_1", motor_config)

        allowed, message, status = service.check_limit_before_move(
            device_id="motor_1",
            target_value=100000,
        )

        assert allowed is True
        assert status == LimitStatus.DISABLED

    def test_check_limit_no_config(self, service):
        allowed, message, status = service.check_limit_before_move(
            device_id="unknown_device",
            target_value=1000,
        )

        assert allowed is True
        assert status == LimitStatus.NORMAL


class TestLimitConfig:

    def test_get_warning_range(self):
        config = LimitConfig(
            device_id="motor_1",
            limit_type=LimitType.POSITION,
            min_value=0,
            max_value=10000,
            warning_threshold=0.9,
        )

        assert config.get_range() == 10000
        assert config.get_warning_min() == 1000
        assert config.get_warning_max() == 9000

    def test_check_value_normal(self):
        config = LimitConfig(
            device_id="motor_1",
            limit_type=LimitType.POSITION,
            min_value=0,
            max_value=10000,
            warning_threshold=0.9,
        )

        assert config.check_value(5000) == LimitStatus.NORMAL

    def test_check_value_warning(self):
        config = LimitConfig(
            device_id="motor_1",
            limit_type=LimitType.POSITION,
            min_value=0,
            max_value=10000,
            warning_threshold=0.9,
        )

        assert config.check_value(9500) == LimitStatus.WARNING
        assert config.check_value(500) == LimitStatus.WARNING

    def test_check_value_triggered(self):
        config = LimitConfig(
            device_id="motor_1",
            limit_type=LimitType.POSITION,
            min_value=0,
            max_value=10000,
            warning_threshold=0.9,
        )

        assert config.check_value(11000) == LimitStatus.TRIGGERED
        assert config.check_value(-100) == LimitStatus.TRIGGERED
```

### 集成测试场景

| 测试场景 | 测试步骤 | 预期结果 |
|----------|----------|----------|
| **正常运动** | 1. 设置目标位置在限位范围内<br>2. 执行运动指令 | 运动正常执行 |
| **超出限位** | 1. 设置目标位置超出限位范围<br>2. 执行运动指令 | 指令被拒绝，返回错误 |
| **接近限位预警** | 1. 设置目标位置接近限位边界<br>2. 执行运动指令 | 运动执行，发送预警告警 |
| **限位触发停机** | 1. 运动中位置超出限位<br>2. 监测线程检测到 | 设备立即停止 |
| **限位配置更新** | 1. 修改限位配置<br>2. 执行运动指令 | 新配置生效 |

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本，定义限位保护服务与API接口 |

---

[返回上级](./README.md) | [查看配置](./limit-configuration.md)
