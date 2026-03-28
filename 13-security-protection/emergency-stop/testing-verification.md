<!--
文件名: testing-verification.md
路径: docs/technical-docs/13-security-protection/emergency-stop/testing-verification.md
功能: 测试验证、单元测试、集成测试
作者: Agent
创建日期: 2026-03-28
依赖: code-examples.md
-->

# 测试验证

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#测试验证 #单元测试 #集成测试 #急停测试
- 关联文档：[code-examples.md](./code-examples.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. 单元测试](#1-单元测试)
- [2. 集成测试](#2-集成测试)
- [3. 性能测试](#3-性能测试)

---

## 1. 单元测试

### 1.1 急停管理器单元测试

```python
# backend/tests/unit/test_emergency_stop_manager.py

import pytest
import asyncio
from core.device_management.emergency_stop_manager import (
    EmergencyStopManager,
    EmergencyStopLevel,
    EmergencyStopReason,
    EmergencyStopCommand,
)


@pytest.fixture
def manager():
    """获取急停管理器实例。"""
    return EmergencyStopManager()


class TestEmergencyStopManager:
    """急停管理器单元测试。"""

    @pytest.mark.asyncio
    async def test_single_device_emergency_stop(self, manager):
        """测试单设备急停。"""
        result = await manager.execute_device_emergency_stop(
            device_id="test_motor",
            reason="test_trigger",
            priority=0
        )

        assert "success" in result
        assert "timestamp" in result
        assert "elapsed_ms" in result

    @pytest.mark.asyncio
    async def test_global_emergency_stop(self, manager):
        """测试全局急停。"""
        result = await manager.execute_global_emergency_stop(
            reason="test_global_trigger"
        )

        assert "success" in result
        assert "total_devices" in result
        assert "success_count" in result
        assert "failed_count" in result

    def test_emergency_state_check(self, manager):
        """测试急停状态检查。"""
        # 设置急停状态
        manager._update_device_state("test_motor", "emergency_stop", "test")

        # 检查状态
        assert manager.is_emergency_stop("test_motor") is True
        assert manager.is_emergency_stop("unknown_device") is False

    def test_clear_emergency_state(self, manager):
        """测试清除急停状态。"""
        # 设置急停状态
        manager._update_device_state("test_motor", "emergency_stop", "test")

        # 清除状态
        result = manager.clear_emergency_state("test_motor")

        assert result is True
        assert manager.is_emergency_stop("test_motor") is False

    def test_global_emergency_state(self, manager):
        """测试全局急停状态。"""
        # 设置全局急停状态
        manager._global_emergency_state = True

        # 检查状态
        assert manager.is_global_emergency_stop() is True

        # 清除全局急停状态
        manager._global_emergency_state = False
        assert manager.is_global_emergency_stop() is False
```

### 1.2 急停复位服务单元测试

```python
# backend/tests/unit/test_emergency_stop_service.py

import pytest
from services.emergency_stop_service import EmergencyStopService


@pytest.fixture
def service():
    """获取急停复位服务实例。"""
    return EmergencyStopService()


class TestEmergencyStopService:
    """急停复位服务单元测试。"""

    @pytest.mark.asyncio
    async def test_reset_validation(self, service):
        """测试复位校验。"""
        result = await service._validate_reset_conditions("test_motor", force=False)

        assert hasattr(result, "can_reset")
        assert hasattr(result, "checks")
        assert hasattr(result, "failed_checks")

    @pytest.mark.asyncio
    async def test_reset_with_force(self, service):
        """测试强制复位。"""
        # 设置急停状态
        from core.device_management.emergency_stop_manager import get_emergency_stop_manager
        manager = get_emergency_stop_manager()
        manager._update_device_state("test_motor", "emergency_stop", "test")

        result = await service.reset_emergency_stop(
            device_id="test_motor",
            force=True
        )

        assert "success" in result
```

---

## 2. 集成测试

### 2.1 急停API集成测试

```python
# backend/tests/integration/test_emergency_stop_integration.py

import pytest
from fastapi.testclient import TestClient
from main import app


@pytest.fixture
def client():
    """创建测试客户端。"""
    return TestClient(app)


class TestEmergencyStopAPI:
    """急停API集成测试。"""

    def test_single_device_emergency_stop_api(self, client):
        """测试单设备急停API。"""
        response = client.post(
            "/api/v1/emergency/device/test_motor",
            params={"reason": "test_trigger"}
        )

        assert response.status_code == 200
        data = response.json()
        assert data["success"] is True
        assert "data" in data
        assert data["data"]["device_id"] == "test_motor"

    def test_global_emergency_stop_api(self, client):
        """测试全局急停API。"""
        response = client.post(
            "/api/v1/emergency/global",
            params={"reason": "test_global_trigger"}
        )

        assert response.status_code == 200
        data = response.json()
        assert "data" in data
        assert "total_devices" in data["data"]

    def test_emergency_reset_api(self, client):
        """测试急停复位API。"""
        response = client.post(
            "/api/v1/emergency/device/test_motor/reset",
            params={
                "force": False,
                "confirmation": "CONFIRM_RESET"
            }
        )

        assert response.status_code == 200

    def test_emergency_reset_without_confirmation(self, client):
        """测试急停复位API（无确认）。"""
        response = client.post(
            "/api/v1/emergency/device/test_motor/reset",
            params={
                "force": False,
                "confirmation": "WRONG_CONFIRMATION"
            }
        )

        assert response.status_code == 200
        data = response.json()
        assert data["success"] is False
```

---

## 3. 性能测试

### 3.1 急停响应时间测试

```python
# backend/tests/performance/test_emergency_stop_performance.py

import pytest
import time
import asyncio
from core.device_management.emergency_stop_manager import get_emergency_stop_manager


class TestEmergencyStopPerformance:
    """急停性能测试。"""

    @pytest.mark.asyncio
    async def test_single_device_response_time(self):
        """测试单设备急停响应时间（< 100ms）。"""
        manager = get_emergency_stop_manager()

        start_time = time.time()
        result = await manager.execute_device_emergency_stop(
            device_id="test_motor",
            reason="performance_test"
        )
        elapsed_ms = (time.time() - start_time) * 1000

        assert elapsed_ms < 100, f"急停响应时间 {elapsed_ms:.2f}ms 超过 100ms 阈值"
        print(f"单设备急停响应时间: {elapsed_ms:.2f}ms")

    @pytest.mark.asyncio
    async def test_global_emergency_response_time(self):
        """测试全局急停响应时间。"""
        manager = get_emergency_stop_manager()

        start_time = time.time()
        result = await manager.execute_global_emergency_stop(
            reason="performance_test"
        )
        elapsed_ms = (time.time() - start_time) * 1000

        # 全局急停允许更长的响应时间
        assert elapsed_ms < 500, f"全局急停响应时间 {elapsed_ms:.2f}ms 超过 500ms 阈值"
        print(f"全局急停响应时间: {elapsed_ms:.2f}ms")

    @pytest.mark.asyncio
    async def test_concurrent_emergency_stops(self):
        """测试并发急停请求。"""
        manager = get_emergency_stop_manager()

        # 模拟10个并发急停请求
        tasks = [
            manager.execute_device_emergency_stop(
                device_id=f"test_motor_{i}",
                reason="concurrent_test"
            )
            for i in range(10)
        ]

        start_time = time.time()
        results = await asyncio.gather(*tasks, return_exceptions=True)
        elapsed_ms = (time.time() - start_time) * 1000

        # 所有请求应在1秒内完成
        assert elapsed_ms < 1000, f"并发急停响应时间 {elapsed_ms:.2f}ms 超过 1000ms 阈值"
        print(f"10个并发急停响应时间: {elapsed_ms:.2f}ms")
```

### 3.2 性能测试报告模板

```markdown
## 急停机制性能测试报告

### 测试环境
- 操作系统: Windows 11
- CPU: AMD Ryzen 7 H255
- 内存: 24GB DDR5
- Python版本: 3.11+

### 测试结果

| 测试项 | 预期值 | 实际值 | 结果 |
|--------|--------|--------|------|
| 单设备急停响应时间 | < 100ms | XX.XXms | PASS/FAIL |
| 全局急停响应时间 | < 500ms | XX.XXms | PASS/FAIL |
| 10个并发急停响应时间 | < 1000ms | XX.XXms | PASS/FAIL |

### 结论
[测试结论]
```

---

## 关联文档

- [急停机制概述](./emergency-stop-overview.md)
- [完整代码示例](./code-examples.md)
- [安全防护测试](../security-protection-testing.md)

---

## 变更历史

| 版本 | 日期 | 作者 | 变更内容 |
|------|------|------|----------|
| v2.2.0 | 2026-03-28 | Agent | 从主文档拆分，独立成文 |
