# 测试指南

<!--
文件名: 测试指南.md
路径: docs/technical-docs/09-开发指南/
功能: CAUC-SEP测试策略、测试工具、测试实践指南
版本: v1.0
项目版本: v0.3.0

作者: CAUC-SEP 开发团队
创建日期: 2026-03-15
最后更新: 2026-03-15
-->

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#测试指南 #测试策略 #pytest #Vitest #Playwright #测试覆盖率 #TDD
- 关联模块：后端测试(pytest)、前端测试(Vitest)、E2E测试(Playwright)、CI/CD
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

**版本**: v1.0  
**更新日期**: 2026-03-15  
**适用对象**: 开发人员、测试人员

---

## 目录

1. [测试策略概述](#1-测试策略概述)
2. [后端测试](#2-后端测试)
3. [前端测试](#3-前端测试)
4. [E2E测试](#4-e2e测试)
5. [测试覆盖率](#5-测试覆盖率)
6. [测试最佳实践](#6-测试最佳实践)

---

## 1. 测试策略概述

### 1.1 测试金字塔

```mermaid
graph TB
    A[E2E测试 - 10%] --> B[集成测试 - 30%]
    B --> C[单元测试 - 60%]
    
    style A fill:#ff6b6b
    style B fill:#ffd93d
    style C fill:#6bcb77
```

| 测试类型 | 占比 | 执行速度 | 维护成本 |
|---------|------|---------|---------|
| **单元测试** | 60% | 快 | 低 |
| **集成测试** | 30% | 中 | 中 |
| **E2E测试** | 10% | 慢 | 高 |

### 1.2 测试工具栈

| 层级 | 后端工具 | 前端工具 |
|------|---------|---------|
| 单元测试 | **pytest** | **Vitest** |
| 集成测试 | **pytest** + **httpx** | **Vitest** + **MSW** |
| E2E测试 | - | **Playwright** |
| 覆盖率 | **pytest-cov** | **c8** |
| Mock | **unittest.mock** | **vi.fn()** |

### 1.3 测试原则

1. **快速反馈**: 测试应该快速执行
2. **独立性**: 每个测试独立运行
3. **可重复**: 测试结果可重复
4. **自验证**: 测试自动判断通过/失败
5. **及时性**: 测试与代码同步编写

---

## 2. 后端测试

### 2.1 pytest配置

**pyproject.toml**：

```toml
[tool.pytest.ini_options]
minversion = "8.0"
testpaths = ["tests"]
python_files = ["test_*.py", "*_test.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
addopts = [
    "-v",
    "--tb=short",
    "--strict-markers",
    "--cov=backend",
    "--cov-report=term-missing",
    "--cov-report=html",
]
markers = [
    "slow: marks tests as slow (deselect with '-m \"not slow\"')",
    "integration: marks tests as integration tests",
    "unit: marks tests as unit tests",
]
```

### 2.2 测试目录结构

```
backend/tests/
├── conftest.py              # 共享fixtures
├── factories.py             # 测试数据工厂
├── helpers/                 # 测试辅助工具
│   ├── __init__.py
│   ├── assertions.py        # 语义化断言
│   └── mock_factories.py    # Mock工厂
├── unit/                    # 单元测试
│   ├── test_api/
│   ├── test_core/
│   └── test_schemas/
├── integration/             # 集成测试
│   └── test_*.py
└── test_*.py               # 根级测试文件
```

### 2.3 Fixtures使用

**conftest.py**：

```python
"""
测试配置和共享fixtures
"""
import pytest
import tempfile
import os
from fastapi.testclient import TestClient
from unittest.mock import MagicMock, AsyncMock

from main import app
from core.database import get_db


@pytest.fixture
def test_client():
    """创建测试客户端"""
    return TestClient(app)


@pytest.fixture
def temp_db():
    """创建临时数据库"""
    fd, db_path = tempfile.mkstemp(suffix=".db")
    os.close(fd)
    yield db_path
    if os.path.exists(db_path):
        os.remove(db_path)


@pytest.fixture
def mock_motor():
    """创建Mock电机控制器"""
    controller = MagicMock()
    controller.device_id = "test_motor"
    controller.status = "ready"
    controller.position_mm = 0.0
    controller.connect = AsyncMock(return_value=True)
    controller.move_abs = AsyncMock(return_value=True)
    return controller


@pytest.fixture
def sample_hysteresis_data():
    """生成模拟磁滞回线数据"""
    import numpy as np
    h_field = np.linspace(-1000, 1000, 200)
    moment = np.tanh(h_field / 200)
    return h_field, moment
```

### 2.4 单元测试示例

```python
"""
test_motor_service.py - 电机服务单元测试
"""
import pytest
from unittest.mock import MagicMock, AsyncMock, patch
from services.motor_service import MotorService
from schemas.motor import MotorMoveRequest


class TestMotorService:
    """电机服务测试类"""
    
    @pytest.fixture
    def motor_service(self, mock_motor):
        """创建电机服务实例"""
        return MotorService(mock_motor)
    
    @pytest.mark.asyncio
    async def test_move_motor_success(self, motor_service, mock_motor):
        """测试成功执行绝对定位"""
        # Arrange
        request = MotorMoveRequest(
            target_position=10.0,
            velocity=5.0
        )
        mock_motor.move_abs.return_value = True
        
        # Act
        result = await motor_service.move_motor(request)
        
        # Assert
        assert result is True
        mock_motor.move_abs.assert_called_once_with(10.0, 5.0)
    
    @pytest.mark.asyncio
    async def test_move_motor_out_of_range(self, motor_service):
        """测试目标位置超出范围"""
        # Arrange
        request = MotorMoveRequest(
            target_position=150.0,  # 超出范围
            velocity=5.0
        )
        
        # Act & Assert
        with pytest.raises(ValueError, match="超出范围"):
            await motor_service.move_motor(request)
    
    @pytest.mark.parametrize("position,expected_valid", [
        (0.0, True),
        (50.0, True),
        (100.0, True),
        (-50.0, True),
        (150.0, False),
        (-150.0, False),
    ])
    def test_position_validation(self, motor_service, position, expected_valid):
        """测试位置验证"""
        result = motor_service.validate_position(position)
        assert result == expected_valid
```

### 2.5 集成测试示例

```python
"""
test_api_motor.py - 电机API集成测试
"""
import pytest
from fastapi.testclient import TestClient


class TestMotorAPI:
    """电机API测试类"""
    
    def test_get_motor_status(self, test_client):
        """测试获取电机状态"""
        response = test_client.get("/api/v1/motor/status")
        
        assert response.status_code == 200
        data = response.json()
        assert "device_id" in data
        assert "status" in data
    
    def test_move_motor_success(self, test_client):
        """测试成功执行运动指令"""
        request_data = {
            "target_position": 10.0,
            "velocity": 5.0
        }
        
        response = test_client.post(
            "/api/v1/motor/move",
            json=request_data
        )
        
        assert response.status_code == 200
        data = response.json()
        assert data["success"] is True
    
    def test_move_motor_validation_error(self, test_client):
        """测试参数校验失败"""
        request_data = {
            "target_position": 150.0,  # 超出范围
            "velocity": 5.0
        }
        
        response = test_client.post(
            "/api/v1/motor/move",
            json=request_data
        )
        
        assert response.status_code == 400
```

### 2.6 测试命令

```powershell
# 运行所有测试
pytest

# 运行指定测试文件
pytest tests/test_motor_service.py

# 运行指定测试类
pytest tests/test_motor_service.py::TestMotorService

# 运行指定测试方法
pytest tests/test_motor_service.py::TestMotorService::test_move_motor_success

# 运行带标记的测试
pytest -m "not slow"
pytest -m integration

# 显示详细输出
pytest -v

# 显示打印输出
pytest -s

# 生成覆盖率报告
pytest --cov=backend --cov-report=html
```

---

## 3. 前端测试

### 3.1 Vitest配置

**vitest.config.ts**：

```typescript
import { defineConfig } from 'vitest/config';
import vue from '@vitejs/plugin-vue';
import { fileURLToPath } from 'node:url';

export default defineConfig({
  plugins: [vue()],
  test: {
    globals: true,
    environment: 'jsdom',
    include: ['tests/unit/**/*.{test,spec}.{js,ts}'],
    coverage: {
      provider: 'c8',
      reporter: ['text', 'html'],
      exclude: [
        'node_modules/',
        'tests/',
      ],
    },
  },
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
});
```

### 3.2 测试目录结构

```
frontend/tests/
├── unit/                    # 单元测试
│   ├── components/          # 组件测试
│   ├── composables/         # 组合式函数测试
│   ├── utils/               # 工具函数测试
│   └── setup.ts             # 测试环境设置
├── e2e/                     # E2E测试
│   ├── helpers/             # 测试辅助函数
│   └── *.spec.ts            # E2E测试文件
└── __mocks__/               # Mock文件
```

### 3.3 组件测试示例

```typescript
/**
 * MotorControl.test.ts - 电机控制组件测试
 */
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { mount } from '@vue/test-utils';
import { createPinia, setActivePinia } from 'pinia';
import MotorControl from '@/components/motor/MotorControl.vue';

// Mock API
vi.mock('@/api/motor', () => ({
  motorApi: {
    getStatus: vi.fn().mockResolvedValue({ status: 'ready' }),
    moveMotor: vi.fn().mockResolvedValue({ success: true }),
  },
}));

describe('MotorControl', () => {
  beforeEach(() => {
    setActivePinia(createPinia());
  });

  it('应该正确渲染初始状态', () => {
    const wrapper = mount(MotorControl);

    expect(wrapper.find('.motor-control').exists()).toBe(true);
    expect(wrapper.find('.status-badge').text()).toBe('未连接');
  });

  it('连接成功后应该显示设备状态', async () => {
    const wrapper = mount(MotorControl);

    await wrapper.find('.connect-btn').trigger('click');

    expect(wrapper.find('.status-badge').text()).toBe('就绪');
  });

  it('运动按钮在未连接时应该禁用', () => {
    const wrapper = mount(MotorControl);
    const moveButton = wrapper.find('.move-btn');

    expect(moveButton.attributes('disabled')).toBeDefined();
  });

  it('点击运动按钮应该调用API', async () => {
    const wrapper = mount(MotorControl);

    // 先连接
    await wrapper.find('.connect-btn').trigger('click');

    // 设置目标位置
    await wrapper.find('input[name="position"]').setValue('10');

    // 点击运动按钮
    await wrapper.find('.move-btn').trigger('click');

    // 验证API调用
    expect(vi.mocked(motorApi.moveMotor)).toHaveBeenCalled();
  });
});
```

### 3.4 组合式函数测试

```typescript
/**
 * useMotorStatus.test.ts - 电机状态Hook测试
 */
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { renderHook, waitFor } from '@testing-library/vue';
import { createPinia, setActivePinia } from 'pinia';
import { useMotorStatus } from '@/composables/useMotorStatus';

describe('useMotorStatus', () => {
  beforeEach(() => {
    setActivePinia(createPinia());
  });

  it('初始状态应该是未连接', () => {
    const { result } = renderHook(() => useMotorStatus());

    expect(result.isConnected.value).toBe(false);
    expect(result.status.value).toBe('disconnected');
  });

  it('连接成功后应该更新状态', async () => {
    const { result } = renderHook(() => useMotorStatus());

    await result.connect();

    await waitFor(() => {
      expect(result.isConnected.value).toBe(true);
      expect(result.status.value).toBe('ready');
    });
  });

  it('连接失败应该设置错误状态', async () => {
    // Mock失败的API
    vi.mocked(motorApi.connect).mockRejectedValueOnce(new Error('连接失败'));

    const { result } = renderHook(() => useMotorStatus());

    await result.connect();

    await waitFor(() => {
      expect(result.error.value).toBe('连接失败');
      expect(result.status.value).toBe('error');
    });
  });
});
```

### 3.5 测试命令

```powershell
# 运行所有测试
npm run test

# 运行测试并监听变化
npm run test:watch

# 运行测试并生成覆盖率
npm run test:coverage

# 运行指定测试文件
npm run test -- MotorControl.test.ts

# 运行UI界面
npm run test:ui
```

---

## 4. E2E测试

### 4.1 Playwright配置

**playwright.config.ts**：

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:5173',
    reuseExistingServer: !process.env.CI,
  },
});
```

### 4.2 E2E测试示例

```typescript
/**
 * motor-flow.spec.ts - 电机控制流程E2E测试
 */
import { test, expect } from '@playwright/test';

test.describe('电机控制流程', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/');
    // 等待页面加载完成
    await page.waitForLoadState('networkidle');
  });

  test('应该能成功连接电机', async ({ page }) => {
    // 点击连接按钮
    await page.click('[data-testid="connect-btn"]');

    // 等待状态更新
    await expect(page.locator('[data-testid="status-badge"]')).toHaveText('就绪');
  });

  test('应该能执行电机运动', async ({ page }) => {
    // 连接设备
    await page.click('[data-testid="connect-btn"]');
    await expect(page.locator('[data-testid="status-badge"]')).toHaveText('就绪');

    // 设置目标位置
    await page.fill('[data-testid="position-input"]', '10');

    // 点击运动按钮
    await page.click('[data-testid="move-btn"]');

    // 验证成功提示
    await expect(page.locator('.el-message--success')).toBeVisible();
  });

  test('急停按钮应该立即使设备停止', async ({ page }) => {
    // 连接设备
    await page.click('[data-testid="connect-btn"]');

    // 点击急停按钮
    await page.click('[data-testid="emergency-stop-btn"]');

    // 验证状态
    await expect(page.locator('[data-testid="status-badge"]')).toHaveText('已停止');
  });
});
```

### 4.3 E2E测试命令

```powershell
# 运行所有E2E测试
npx playwright test

# 运行指定浏览器
npx playwright test --project=chromium

# 运行指定测试文件
npx playwright test motor-flow.spec.ts

# 以UI模式运行
npx playwright test --ui

# 生成测试报告
npx playwright show-report
```

---

## 5. 测试覆盖率

### 5.1 覆盖率目标

| 模块类型 | 最低覆盖率 | 推荐覆盖率 |
|---------|-----------|-----------|
| 核心业务逻辑 | **90%** | 95% |
| API端点 | **85%** | 90% |
| 工具函数 | **80%** | 85% |
| UI组件 | **70%** | 80% |

### 5.2 后端覆盖率报告

```powershell
# 生成覆盖率报告
pytest --cov=backend --cov-report=html --cov-report=term

# 查看报告
start htmlcov/index.html
```

### 5.3 前端覆盖率报告

```powershell
# 生成覆盖率报告
npm run test:coverage

# 查看报告
start coverage/index.html
```

### 5.4 CI/CD集成

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.13'
      - run: pip install -r backend/requirements.txt
      - run: pytest --cov=backend --cov-fail-under=80

  frontend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
        working-directory: frontend
      - run: npm run test:coverage
        working-directory: frontend
```

---

## 6. 测试最佳实践

### 6.1 AAA模式

```python
def test_motor_move_success():
    """测试成功执行绝对定位"""
    # Arrange - 准备测试数据
    motor = MockMotor()
    service = MotorService(motor)
    request = MotorMoveRequest(target_position=10.0, velocity=5.0)

    # Act - 执行测试操作
    result = service.move_motor(request)

    # Assert - 验证结果
    assert result is True
```

### 6.2 测试命名规范

```python
# 好的命名
def test_move_motor_success():
    """测试成功执行绝对定位"""

def test_move_motor_out_of_range_raises_error():
    """测试超出范围时抛出异常"""

# 不好的命名
def test_motor():
    """测试电机"""

def test_1():
    """测试1"""
```

### 6.3 参数化测试

```python
@pytest.mark.parametrize("input,expected", [
    (0, 0),
    (1, 1),
    (10, 100),
    (-5, 25),
])
def test_square(input, expected):
    """测试平方函数"""
    assert square(input) == expected
```

### 6.4 测试隔离

```python
# 使用fixture确保测试隔离
@pytest.fixture
def isolated_db():
    """每个测试使用独立的数据库"""
    db = create_test_database()
    yield db
    db.cleanup()
```

### 6.5 Mock外部依赖

```python
# Mock外部API
@patch('services.external_api.fetch_data')
def test_with_mock(mock_fetch):
    """测试使用Mock的外部API"""
    mock_fetch.return_value = {"status": "ok"}

    result = service.fetch_and_process()

    assert result.success is True
```

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-15 | 初始版本 | Tech Writer Agent |
| v1.0.0 | 2026-03-28 | 更新元数据格式，完善关联文档 | CAUC-SEP Team |

---

## 关联上下文

→ 关联：[测试规范](./TESTING_STANDARDS.md) - 测试命名与组织规范
→ 关联：[代码规范](./code-standards.md) - 代码风格规范
→ 关联：[CI/CD配置](../../.github/workflows/ci.yml) - 自动化测试

---

*CAUC-SEP 自旋电子器件实验平台 | 测试指南*  
*版本 0.3.0 | (c) 2025-2026 版权所有*
