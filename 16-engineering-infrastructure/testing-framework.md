# 测试体系

<!--
文件名: testing-framework.md
路径: docs/technical-docs/16-engineering-infrastructure/testing-framework.md
功能: CAUC-SEP项目测试体系规范，涵盖单元测试、集成测试、E2E测试、覆盖率要求、质量门禁
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
最后更新: 2026-03-28
-->

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#工程化基础设施 #测试框架 #pytest #Playwright #单元测试 #集成测试 #E2E测试 #测试覆盖率
- 关联模块：[统一配置管理](./unified-configuration-management.md)、[全局异常处理](./global-exception-handling.md)、[后端开发规范](../03-后端开发规范/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [单元测试规范](#单元测试规范)
  - [测试框架与工具](#测试框架与工具)
  - [测试命名规范](#测试命名规范)
  - [测试结构规范](#测试结构规范)
  - [单元测试代码示例](#单元测试代码示例)
- [集成测试规范](#集成测试规范)
  - [集成测试范围](#集成测试范围)
  - [集成测试策略](#集成测试策略)
  - [集成测试代码示例](#集成测试代码示例)
- [E2E测试规范](#e2e测试规范)
  - [E2E测试框架](#e2e测试框架)
  - [E2E测试场景](#e2e测试场景)
  - [E2E测试代码示例](#e2e测试代码示例)
- [测试覆盖率要求](#测试覆盖率要求)
  - [覆盖率目标](#覆盖率目标)
  - [覆盖率配置](#覆盖率配置)
  - [覆盖率报告](#覆盖率报告)
- [质量门禁配置](#质量门禁配置)
  - [pre-commit配置](#pre-commit配置)
  - [CI检查配置](#ci检查配置)
  - [质量门禁规则](#质量门禁规则)
- [相关文档链接](#相关文档链接)
- [文档维护](#文档维护)

---

## 概述

### 设计目标

CAUC-SEP项目构建完整的测试体系，实现以下目标：

| 目标 | 说明 | 实现方式 |
|------|------|----------|
| **测试分层** | 单元测试、集成测试、E2E测试分层覆盖，确保各层次质量 | **pytest** + **Playwright** |
| **覆盖率保障** | 核心模块测试覆盖率≥80%，关键业务逻辑100%覆盖 | **pytest-cov** + 覆盖率门禁 |
| **自动化执行** | 所有测试自动执行，集成到CI/CD流水线 | **GitHub Actions** |
| **快速反馈** | 单元测试秒级完成，集成测试分钟级完成，E2E测试按需执行 | 测试分层 + 并行执行 |
| **质量门禁** | 代码提交前自动检查，测试失败禁止合并 | **pre-commit** + CI检查 |

### 测试金字塔

```
                    /\
                   /  \
                  / E2E \          数量少、执行慢、成本高
                 /------\
                / 集成测试 \        数量中等、执行较快
               /----------\
              /   单元测试   \      数量多、执行快、成本低
             /--------------\
```

| 测试类型 | 数量占比 | 执行时间 | 覆盖范围 | 运行频率 |
|---------|---------|---------|---------|---------|
| **单元测试** | 70% | 秒级 | 单个函数/类 | 每次提交 |
| **集成测试** | 20% | 分钟级 | 多模块协同 | 每次合并 |
| **E2E测试** | 10% | 分钟级 | 完整业务流程 | 发布前 |

---

## 单元测试规范

### 测试框架与工具

| 工具 | 版本要求 | 用途 |
|------|----------|------|
| **pytest** | ≥8.0.0 | 测试框架 |
| **pytest-cov** | ≥5.0.0 | 覆盖率统计 |
| **pytest-asyncio** | ≥0.23.0 | 异步测试支持 |
| **pytest-mock** | ≥3.12.0 | Mock支持 |
| **faker** | ≥24.0.0 | 测试数据生成 |
| **freezegun** | ≥1.4.0 | 时间Mock |

### 测试命名规范

#### 文件命名

```
测试文件命名规则：test_<模块名>.py

示例：
backend/services/motor_service.py      → tests/unit/services/test_motor_service.py
backend/drivers/motor_driver.py        → tests/unit/drivers/test_motor_driver.py
backend/utils/calculator.py            → tests/unit/utils/test_calculator.py
```

#### 测试类命名

```python
# 测试类命名规则：Test<类名>

# ✅ 正确
class TestMotorService:
    pass

class TestMotorDriver:
    pass

class TestCalculator:
    pass

# ❌ 错误
class MotorServiceTest:  # 应以Test开头
    pass

class Test_motor_service:  # 应使用大驼峰
    pass
```

#### 测试方法命名

```python
# 测试方法命名规则：test_<方法名>_<场景>_<预期结果>

# ✅ 正确
def test_absolute_move_with_valid_position_returns_success():
    pass

def test_absolute_move_with_invalid_position_raises_exception():
    pass

def test_connect_device_when_port_busy_raises_exception():
    pass

# ❌ 错误
def test_absolute_move():  # 缺少场景和预期结果
    pass

def test_1():  # 无意义命名
    pass
```

### 测试结构规范

#### AAA模式（Arrange-Act-Assert）

```python
def test_absolute_move_with_valid_position_returns_success():
    """
    测试绝对定位运动：有效位置返回成功。
    
    Given: 电机已连接，目标位置在限位范围内
    When: 执行绝对定位运动
    Then: 返回True，运动指令下发成功
    """
    # Arrange（准备）：准备测试数据和环境
    service = MotorControlService(device_name="motor_x", driver=mock_driver)
    target_position = 10000
    speed = 500
    
    # Act（执行）：执行被测试的方法
    result = service.absolute_move(target_position, speed)
    
    # Assert（断言）：验证结果是否符合预期
    assert result is True
    mock_driver.move_absolute.assert_called_once_with(target_position, speed)
```

#### 测试夹具（Fixtures）

```python
# tests/conftest.py
"""
文件名: conftest.py
路径: tests/conftest.py
功能: 全局测试夹具，提供测试环境、Mock对象、测试数据
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

import pytest
from unittest.mock import MagicMock, AsyncMock
from datetime import datetime


@pytest.fixture
def mock_motor_driver():
    """
    Mock电机驱动器。
    
    提供电机驱动的Mock对象，所有方法默认返回成功。
    """
    driver = MagicMock()
    driver.is_connected.return_value = True
    driver.get_alarm_status.return_value = 0
    driver.move_absolute.return_value = True
    driver.emergency_stop.return_value = True
    return driver


@pytest.fixture
def mock_modbus_client():
    """
    Mock Modbus客户端。
    
    提供Modbus通信的Mock对象，模拟读写操作。
    """
    client = MagicMock()
    client.connect.return_value = True
    client.read_holding_registers.return_value = MagicMock(registers=[0, 0, 0])
    client.write_registers.return_value = True
    return client


@pytest.fixture
def motor_service(mock_motor_driver):
    """
    电机控制服务实例。
    
    使用Mock驱动器创建服务实例，用于单元测试。
    """
    from backend.services.motor_control_service import MotorControlService
    return MotorControlService(device_name="motor_x", driver=mock_motor_driver)


@pytest.fixture
def sample_motor_status():
    """
    示例电机状态数据。
    
    提供标准的电机状态数据，用于测试。
    """
    return {
        "device_name": "motor_x",
        "is_connected": True,
        "position": 10000,
        "speed": 500,
        "is_moving": False,
        "alarm_code": 0,
        "alarm_message": None,
        "timestamp": datetime.now().isoformat(),
    }


@pytest.fixture
def sample_experiment_config():
    """
    示例实验配置数据。
    """
    return {
        "experiment_id": "exp_001",
        "name": "测试实验",
        "devices": ["motor_x", "motor_y"],
        "duration": 3600,
        "sample_rate": 100,
    }


@pytest.fixture
def temp_db(tmp_path):
    """
    临时数据库。
    
    创建临时SQLite数据库，用于数据库相关测试。
    测试结束后自动清理。
    """
    from backend.database.connection import DatabaseConnection
    
    db_path = tmp_path / "test.db"
    db = DatabaseConnection(str(db_path))
    db.initialize()
    
    yield db
    
    db.close()
```

### 单元测试代码示例

```python
# tests/unit/services/test_motor_control_service.py
"""
文件名: test_motor_control_service.py
路径: tests/unit/services/test_motor_control_service.py
功能: 电机控制服务单元测试
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

import pytest
from unittest.mock import MagicMock, patch
from datetime import datetime

from backend.services.motor_control_service import MotorControlService
from backend.core.exception.errors import (
    DeviceNotConnectedException,
    DeviceAlarmException,
    DeviceLimitExceededException,
    DeviceBusyException,
    DeviceCommunicationException,
)


class TestMotorControlService:
    """电机控制服务测试类"""
    
    # =========================================================================
    # absolute_move 方法测试
    # =========================================================================
    
    def test_absolute_move_with_valid_position_returns_success(
        self,
        motor_service,
        mock_motor_driver
    ):
        """
        测试绝对定位运动：有效位置返回成功。
        
        Given: 电机已连接，无报警，目标位置在限位范围内
        When: 执行绝对定位运动
        Then: 返回True，运动指令下发成功
        """
        # Arrange
        target_position = 10000
        speed = 500
        
        # Act
        result = motor_service.absolute_move(target_position, speed)
        
        # Assert
        assert result is True
        mock_motor_driver.move_absolute.assert_called_once_with(target_position, speed)
    
    def test_absolute_move_with_position_below_limit_raises_exception(
        self,
        motor_service,
        mock_motor_driver
    ):
        """
        测试绝对定位运动：位置低于下限抛出异常。
        
        Given: 电机已连接，无报警
        When: 目标位置低于下限（0）
        Then: 抛出DeviceLimitExceededException
        """
        # Arrange
        target_position = -100  # 低于下限
        speed = 500
        
        # Act & Assert
        with pytest.raises(DeviceLimitExceededException) as exc_info:
            motor_service.absolute_move(target_position, speed)
        
        assert exc_info.value.code == 3004
        assert "位置" in exc_info.value.message
    
    def test_absolute_move_with_position_above_limit_raises_exception(
        self,
        motor_service,
        mock_motor_driver
    ):
        """
        测试绝对定位运动：位置高于上限抛出异常。
        
        Given: 电机已连接，无报警
        When: 目标位置高于上限（50000）
        Then: 抛出DeviceLimitExceededException
        """
        # Arrange
        target_position = 60000  # 高于上限
        speed = 500
        
        # Act & Assert
        with pytest.raises(DeviceLimitExceededException) as exc_info:
            motor_service.absolute_move(target_position, speed)
        
        assert exc_info.value.code == 3004
    
    def test_absolute_move_with_speed_below_limit_raises_exception(
        self,
        motor_service,
        mock_motor_driver
    ):
        """
        测试绝对定位运动：速度低于下限抛出异常。
        
        Given: 电机已连接，无报警，位置有效
        When: 速度低于下限（100）
        Then: 抛出DeviceLimitExceededException
        """
        # Arrange
        target_position = 10000
        speed = 50  # 低于下限
        
        # Act & Assert
        with pytest.raises(DeviceLimitExceededException) as exc_info:
            motor_service.absolute_move(target_position, speed)
        
        assert exc_info.value.code == 3004
        assert "速度" in exc_info.value.message
    
    def test_absolute_move_when_device_not_connected_raises_exception(
        self,
        motor_service,
        mock_motor_driver
    ):
        """
        测试绝对定位运动：设备未连接抛出异常。
        
        Given: 设备未连接
        When: 执行绝对定位运动
        Then: 抛出DeviceNotConnectedException
        """
        # Arrange
        mock_motor_driver.is_connected.return_value = False
        target_position = 10000
        speed = 500
        
        # Act & Assert
        with pytest.raises(DeviceNotConnectedException) as exc_info:
            motor_service.absolute_move(target_position, speed)
        
        assert exc_info.value.code == 3000
    
    def test_absolute_move_when_device_has_alarm_raises_exception(
        self,
        motor_service,
        mock_motor_driver
    ):
        """
        测试绝对定位运动：设备报警抛出异常。
        
        Given: 设备已连接，但存在报警
        When: 执行绝对定位运动
        Then: 抛出DeviceAlarmException
        """
        # Arrange
        mock_motor_driver.get_alarm_status.return_value = 15  # 过流保护
        target_position = 10000
        speed = 500
        
        # Act & Assert
        with pytest.raises(DeviceAlarmException) as exc_info:
            motor_service.absolute_move(target_position, speed)
        
        assert exc_info.value.code == 3002
        assert exc_info.value.context["alarm_code"] == 15
    
    def test_absolute_move_when_device_busy_raises_exception(
        self,
        motor_service,
        mock_motor_driver
    ):
        """
        测试绝对定位运动：设备忙抛出异常。
        
        Given: 设备正在执行其他操作
        When: 执行绝对定位运动
        Then: 抛出DeviceBusyException
        """
        # Arrange
        motor_service._is_busy = True
        target_position = 10000
        speed = 500
        
        # Act & Assert
        with pytest.raises(DeviceBusyException) as exc_info:
            motor_service.absolute_move(target_position, speed)
        
        assert exc_info.value.code == 3006
    
    def test_absolute_move_with_ignore_limits_bypasses_validation(
        self,
        motor_service,
        mock_motor_driver
    ):
        """
        测试绝对定位运动：忽略限位跳过校验。
        
        Given: 目标位置超出限位范围
        When: 设置ignore_limits=True
        Then: 跳过限位校验，执行运动
        """
        # Arrange
        target_position = 60000  # 超出上限
        speed = 500
        
        # Act
        result = motor_service.absolute_move(target_position, speed, ignore_limits=True)
        
        # Assert
        assert result is True
    
    # =========================================================================
    # emergency_stop 方法测试
    # =========================================================================
    
    def test_emergency_stop_returns_success(
        self,
        motor_service,
        mock_motor_driver
    ):
        """
        测试紧急停止：返回成功。
        
        Given: 设备已连接
        When: 执行紧急停止
        Then: 返回True，急停指令执行成功
        """
        # Act
        result = motor_service.emergency_stop()
        
        # Assert
        assert result is True
        mock_motor_driver.emergency_stop.assert_called_once()
    
    def test_emergency_stop_resets_busy_state(
        self,
        motor_service,
        mock_motor_driver
    ):
        """
        测试紧急停止：重置忙状态。
        
        Given: 设备处于忙状态
        When: 执行紧急停止
        Then: 忙状态被重置为False
        """
        # Arrange
        motor_service._is_busy = True
        
        # Act
        motor_service.emergency_stop()
        
        # Assert
        assert motor_service._is_busy is False
    
    def test_emergency_stop_when_fails_raises_exception(
        self,
        motor_service,
        mock_motor_driver
    ):
        """
        测试紧急停止：失败抛出异常。
        
        Given: 急停指令执行失败
        When: 执行紧急停止
        Then: 抛出DeviceCommunicationException
        """
        # Arrange
        mock_motor_driver.emergency_stop.side_effect = Exception("通信失败")
        
        # Act & Assert
        with pytest.raises(DeviceCommunicationException) as exc_info:
            motor_service.emergency_stop()
        
        assert exc_info.value.code == 3001
```

---

## 集成测试规范

### 集成测试范围

| 测试类型 | 测试范围 | 示例 |
|---------|---------|------|
| **API集成测试** | API层 + 服务层 + 数据库 | 完整的HTTP请求响应测试 |
| **设备集成测试** | 服务层 + 驱动层 + Mock设备 | 设备控制流程测试 |
| **数据库集成测试** | 数据访问层 + 数据库 | CRUD操作测试 |
| **多模块协同测试** | 多个服务协同 | 实验执行流程测试 |

### 集成测试策略

#### 测试环境隔离

```python
# tests/integration/conftest.py
"""
文件名: conftest.py
路径: tests/integration/conftest.py
功能: 集成测试夹具，提供测试数据库、测试客户端、Mock设备
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

import pytest
import asyncio
from pathlib import Path
from fastapi.testclient import TestClient
from httpx import AsyncClient

from backend.main import app
from backend.database.connection import DatabaseConnection
from backend.core.config import ConfigLoader


@pytest.fixture(scope="session")
def event_loop():
    """创建事件循环"""
    loop = asyncio.get_event_loop_policy().new_event_loop()
    yield loop
    loop.close()


@pytest.fixture(scope="session")
def test_config():
    """测试配置"""
    config_loader = ConfigLoader()
    return config_loader.load(environment="testing")


@pytest.fixture(scope="session")
def test_db(test_config, tmp_path_factory):
    """
    测试数据库。
    
    使用临时目录创建测试数据库，会话结束后自动清理。
    """
    temp_dir = tmp_path_factory.mktemp("db")
    db_path = temp_dir / "test.db"
    
    db = DatabaseConnection(str(db_path))
    db.initialize()
    
    yield db
    
    db.close()


@pytest.fixture
def test_client(test_db):
    """
    测试客户端。
    
    提供FastAPI测试客户端，用于API集成测试。
    """
    with TestClient(app) as client:
        yield client


@pytest.fixture
async def async_client(test_db):
    """
    异步测试客户端。
    
    提供异步HTTP客户端，用于异步API测试。
    """
    async with AsyncClient(app=app, base_url="http://test") as client:
        yield client
```

### 集成测试代码示例

```python
# tests/integration/api/test_motor_api.py
"""
文件名: test_motor_api.py
路径: tests/integration/api/test_motor_api.py
功能: 电机控制API集成测试
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

import pytest
from fastapi.testclient import TestClient


class TestMotorAPI:
    """电机控制API集成测试类"""
    
    def test_absolute_move_with_valid_request_returns_success(
        self,
        test_client
    ):
        """
        测试绝对定位API：有效请求返回成功。
        
        Given: 电机已连接，无报警
        When: 发送POST /api/v1/motor/move请求
        Then: 返回200，运动指令下发成功
        """
        # Arrange
        request_data = {
            "target_position": 10000,
            "speed": 500
        }
        
        # Act
        response = test_client.post(
            "/api/v1/motor/move",
            json=request_data
        )
        
        # Assert
        assert response.status_code == 200
        data = response.json()
        assert data["code"] == 0
        assert data["data"]["success"] is True
    
    def test_absolute_move_with_invalid_position_returns_error(
        self,
        test_client
    ):
        """
        测试绝对定位API：无效位置返回错误。
        
        Given: 电机已连接
        When: 发送超出限位范围的请求
        Then: 返回400，包含错误信息
        """
        # Arrange
        request_data = {
            "target_position": 60000,  # 超出上限
            "speed": 500
        }
        
        # Act
        response = test_client.post(
            "/api/v1/motor/move",
            json=request_data
        )
        
        # Assert
        assert response.status_code == 400
        data = response.json()
        assert data["code"] == 3004  # DeviceLimitExceededException
    
    def test_absolute_move_with_missing_field_returns_validation_error(
        self,
        test_client
    ):
        """
        测试绝对定位API：缺少字段返回校验错误。
        
        Given: 请求缺少必填字段
        When: 发送不完整的请求
        Then: 返回422，包含校验错误信息
        """
        # Arrange
        request_data = {
            "target_position": 10000
            # 缺少speed字段
        }
        
        # Act
        response = test_client.post(
            "/api/v1/motor/move",
            json=request_data
        )
        
        # Assert
        assert response.status_code == 422
        data = response.json()
        assert data["code"] == 1001  # ValidationError
    
    def test_emergency_stop_returns_success(
        self,
        test_client
    ):
        """
        测试紧急停止API：返回成功。
        
        Given: 电机已连接
        When: 发送POST /api/v1/motor/emergency_stop请求
        Then: 返回200，急停指令执行成功
        """
        # Act
        response = test_client.post("/api/v1/motor/emergency_stop")
        
        # Assert
        assert response.status_code == 200
        data = response.json()
        assert data["code"] == 0
        assert data["data"]["success"] is True
    
    def test_get_motor_status_returns_current_status(
        self,
        test_client
    ):
        """
        测试获取电机状态API：返回当前状态。
        
        Given: 电机已连接
        When: 发送GET /api/v1/motor/status请求
        Then: 返回200，包含电机状态信息
        """
        # Act
        response = test_client.get("/api/v1/motor/status")
        
        # Assert
        assert response.status_code == 200
        data = response.json()
        assert data["code"] == 0
        assert "position" in data["data"]
        assert "speed" in data["data"]
        assert "is_connected" in data["data"]
```

---

## E2E测试规范

### E2E测试框架

| 工具 | 版本要求 | 用途 |
|------|----------|------|
| **Playwright** | ≥1.40.0 | E2E测试框架 |
| **pytest-playwright** | ≥0.4.0 | Playwright pytest插件 |

### E2E测试场景

| 场景 | 测试内容 | 优先级 |
|------|---------|--------|
| 用户登录流程 | 登录、登出、Token刷新 | P0 |
| 电机控制流程 | 连接、运动、急停、状态查询 | P0 |
| 实验执行流程 | 创建、启动、监控、停止、导出 | P1 |
| 报警处理流程 | 报警触发、显示、确认、复位 | P1 |
| 数据导出流程 | 选择、导出、下载 | P2 |

### E2E测试代码示例

```python
# tests/e2e/test_motor_control_flow.py
"""
文件名: test_motor_control_flow.py
路径: tests/e2e/test_motor_control_flow.py
功能: 电机控制E2E测试，测试完整的用户操作流程
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

import pytest
from playwright.sync_api import Page, expect


class TestMotorControlFlow:
    """电机控制E2E测试类"""
    
    @pytest.fixture(autouse=True)
    def setup(self, page: Page):
        """测试前准备：登录并导航到电机控制页面"""
        # 登录
        page.goto("http://localhost:5173/login")
        page.fill('input[name="username"]', "admin")
        page.fill('input[name="password"]', "admin123")
        page.click('button[type="submit"]')
        
        # 等待登录成功
        page.wait_for_url("http://localhost:5173/")
        
        # 导航到电机控制页面
        page.goto("http://localhost:5173/motor-control")
        page.wait_for_selector(".motor-control-panel")
    
    def test_motor_connection_flow(self, page: Page):
        """
        测试电机连接流程。
        
        Given: 用户已登录，在电机控制页面
        When: 点击连接按钮
        Then: 设备连接成功，状态显示已连接
        """
        # 点击连接按钮
        page.click('.connect-button')
        
        # 验证连接状态
        status_badge = page.locator('.connection-status')
        expect(status_badge).to_have_text("已连接")
        
        # 验证状态卡片显示
        expect(page.locator('.motor-status-card')).to_be_visible()
    
    def test_motor_absolute_move_flow(self, page: Page):
        """
        测试电机绝对定位流程。
        
        Given: 电机已连接，无报警
        When: 输入目标位置和速度，点击绝对定位按钮
        Then: 运动指令执行成功，位置更新
        """
        # 确保设备已连接
        page.click('.connect-button')
        page.wait_for_selector('.connection-status:has-text("已连接")')
        
        # 输入目标位置
        page.fill('input[name="target-position"]', "10000")
        
        # 输入速度
        page.fill('input[name="speed"]', "500")
        
        # 点击绝对定位按钮
        page.click('button:has-text("绝对定位")')
        
        # 验证成功提示
        expect(page.locator('.el-message--success')).to_be_visible()
        
        # 验证位置更新（等待运动完成）
        page.wait_for_timeout(1000)
        position_display = page.locator('.current-position')
        expect(position_display).to_contain_text("10000")
    
    def test_motor_emergency_stop_flow(self, page: Page):
        """
        测试电机紧急停止流程。
        
        Given: 电机正在运动
        When: 点击急停按钮
        Then: 电机立即停止，状态更新
        """
        # 确保设备已连接
        page.click('.connect-button')
        page.wait_for_selector('.connection-status:has-text("已连接")')
        
        # 启动运动
        page.fill('input[name="target-position"]', "50000")
        page.fill('input[name="speed"]', "1000")
        page.click('button:has-text("绝对定位")')
        
        # 等待运动开始
        page.wait_for_selector('.motor-status:has-text("运动中")')
        
        # 点击急停按钮
        page.click('.emergency-stop-button')
        
        # 验证急停成功
        expect(page.locator('.el-message--success')).to_be_visible()
        expect(page.locator('.motor-status')).not_to_contain_text("运动中")
    
    def test_motor_alarm_handling_flow(self, page: Page):
        """
        测试电机报警处理流程。
        
        Given: 电机触发报警
        When: 显示报警信息，用户确认报警
        Then: 报警信息显示，复位按钮可用
        """
        # 模拟触发报警（通过API或Mock）
        # 这里假设有触发报警的测试接口
        page.request.post("http://localhost:8000/api/v1/test/trigger-alarm")
        
        # 验证报警弹窗显示
        alarm_dialog = page.locator('.alarm-dialog')
        expect(alarm_dialog).to_be_visible()
        
        # 验证报警信息
        expect(alarm_dialog.locator('.alarm-code')).to_contain_text("15")
        expect(alarm_dialog.locator('.alarm-message')).to_contain_text("过流保护")
        
        # 点击确认报警
        page.click('.alarm-dialog button:has-text("确认")')
        
        # 验证报警弹窗关闭
        expect(alarm_dialog).not_to_be_visible()
        
        # 验证复位按钮可用
        expect(page.locator('button:has-text("复位报警")')).to_be_enabled()
```

---

## 测试覆盖率要求

### 覆盖率目标

| 模块类型 | 覆盖率要求 | 说明 |
|---------|-----------|------|
| **核心业务模块** | ≥80% | 设备控制、实验管理、数据处理 |
| **工具模块** | ≥70% | 计算工具、格式转换、验证器 |
| **API模块** | ≥60% | 路由定义、请求处理 |
| **配置模块** | ≥50% | 配置加载、验证 |
| **驱动模块** | ≥40% | 硬件驱动（依赖硬件环境） |

**测试执行标准**：
| 测试类型 | 执行命令 | 输出标准 |
|---------|---------|---------|
| **单元测试** | `pytest tests/unit -v` | 通过率100%、覆盖率≥80% |
| **集成测试** | `pytest tests/integration -v` | 通过率100% |
| **E2E测试** | `pytest tests/e2e -v` | 通过率100% |
| **覆盖率报告** | `pytest --cov=backend --cov-report=html` | HTML报告生成 |

### 覆盖率配置

```toml
# pyproject.toml

[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
addopts = [
    "-v",
    "--tb=short",
    "--strict-markers",
    "--cov=backend",
    "--cov-report=term-missing",
    "--cov-report=html:htmlcov",
    "--cov-report=xml:coverage.xml",
    "--cov-fail-under=80",
]
markers = [
    "unit: 单元测试",
    "integration: 集成测试",
    "e2e: E2E测试",
    "slow: 慢速测试",
    "device: 设备相关测试",
]

[tool.coverage.run]
source = ["backend"]
branch = true
omit = [
    "backend/tests/*",
    "backend/**/__init__.py",
    "backend/**/migrations/*",
]

[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",
    "def __repr__",
    "raise AssertionError",
    "raise NotImplementedError",
    "if __name__ == .__main__.:",
    "if TYPE_CHECKING:",
    "@abstractmethod",
]
fail_under = 80
show_missing = true
skip_covered = true
```

### 覆盖率报告

```bash
# 运行测试并生成覆盖率报告
pytest --cov=backend --cov-report=html --cov-report=term

# 查看HTML覆盖率报告
# 打开 htmlcov/index.html

# 查看覆盖率摘要
# Name                           Stmts   Miss  Cover   Missing
# ------------------------------------------------------------
# backend/services/__init__.py       5      0   100%
# backend/services/motor.py        120     15    88%   45-50, 78-82
# backend/drivers/__init__.py        3      0   100%
# backend/drivers/motor.py         150     45    70%   23-30, 55-60
# ------------------------------------------------------------
# TOTAL                            278     60    78%
```

---

## 质量门禁配置

### pre-commit配置

```yaml
# .pre-commit-config.yaml
repos:
  # 代码格式化
  - repo: https://github.com/psf/black
    rev: 24.1.1
    hooks:
      - id: black
        language_version: python3.11
        args: [--line-length=100]

  # 导入排序
  - repo: https://github.com/pycqa/isort
    rev: 5.13.2
    hooks:
      - id: isort
        args: [--profile=black]

  # 代码检查
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.2.1
    hooks:
      - id: ruff
        args: [--fix]

  # 类型检查
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.8.0
    hooks:
      - id: mypy
        additional_dependencies:
          - pydantic>=2.0.0
          - types-requests
        args: [--strict]

  # 单元测试
  - repo: local
    hooks:
      - id: pytest-unit
        name: pytest-unit
        entry: pytest tests/unit -v --tb=short -x
        language: system
        pass_filenames: false
        stages: [pre-commit]

  # 覆盖率检查
  - repo: local
    hooks:
      - id: pytest-cov
        name: pytest-cov
        entry: pytest tests/unit --cov=backend --cov-fail-under=80 --cov-report=term-missing
        language: system
        pass_filenames: false
        stages: [pre-push]
```

### CI检查配置

```yaml
# .github/workflows/test.yml
name: Test

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  unit-test:
    name: Unit Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install -r requirements-dev.txt
      
      - name: Run unit tests
        run: pytest tests/unit -v --cov=backend --cov-report=xml --cov-fail-under=80
      
      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: ./coverage.xml
          fail_ci_if_error: true

  integration-test:
    name: Integration Tests
    runs-on: ubuntu-latest
    needs: unit-test
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install -r requirements-dev.txt
      
      - name: Run integration tests
        run: pytest tests/integration -v

  e2e-test:
    name: E2E Tests
    runs-on: ubuntu-latest
    needs: integration-test
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install -r requirements-dev.txt
          pip install playwright
          playwright install chromium
      
      - name: Run E2E tests
        run: pytest tests/e2e -v

  quality-gate:
    name: Quality Gate
    runs-on: ubuntu-latest
    needs: [unit-test, integration-test]
    steps:
      - name: Check quality gate
        run: echo "All tests passed, quality gate passed!"
```

### 质量门禁规则

| 检查项 | 阈值 | 阻断级别 |
|-------|------|---------|
| 单元测试通过率 | 100% | 阻断 |
| 单元测试覆盖率 | ≥80% | 阻断 |
| 集成测试通过率 | 100% | 阻断 |
| E2E测试通过率 | 100% | 阻断 |
| 代码格式检查 | 0错误 | 阻断 |
| 类型检查 | 0错误 | 阻断 |
| 安全漏洞扫描 | 0高危 | 阻断 |

**质量门禁执行标准**：
| 触发条件 | 执行步骤 | 输出标准 |
|---------|---------|---------|
| 代码提交 | pre-commit检查 | 格式化、lint通过 |
| PR创建 | CI流水线执行 | 全部测试通过 |
| 合并main | 完整测试套件 | 覆盖率报告生成 |
| 发布前 | E2E测试执行 | 关键流程验证通过 |

---

## 相关文档链接

- [统一配置管理](./unified-configuration-management.md)
- [全局异常处理](./global-exception-handling.md)
- [结构化日志体系](./structured-logging-system.md)
- [后端开发规范](../03-后端开发规范/README.md)

---

## 文档维护

- **文档负责人**：Agent
- **创建日期**：2026-03-27
- **最后更新时间**：2026-03-28
- **更新日志**：
  - v2.0.0 (2026-03-28)：重构文档结构，增加科研级精度标准，补充完整代码示例
  - v1.0.0 (2026-03-27)：初始版本，创建测试体系文档框架

---

## 关联上下文
→ 关联：[统一配置管理](./unified-configuration-management.md) - 测试环境配置
→ 关联：[全局异常处理](./global-exception-handling.md) - 异常测试用例
→ 关联：[后端开发规范](../03-后端开发规范/README.md) - 代码质量标准
