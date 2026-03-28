<!--
@file quality-gate-specs.md
@path docs/technical-docs/17-agent-development-specs/quality-gate-specs.md
@description CAUC-SEP项目质量门禁规范，定义代码检查、类型检查、测试覆盖率、CI/CD质量门禁配置
@author Agent
@date 2026-03-27
@version 1.0.0
@related_docs architecture-constraint-specs.md, code-template-library.md
-->

# 质量门禁规范

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#质量门禁 #代码检查 #类型检查 #测试覆盖率 #CI/CD #Black #mypy #ESLint #Prettier
- 关联模块：架构约束规范、代码模板库、测试规范、CI/CD配置
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 概述

本文档定义CAUC-SEP项目的质量门禁规范，确保Agent生成的代码满足项目质量要求。所有代码提交前必须通过质量门禁检查，未通过的代码禁止合并到主分支。

### 版本信息

- **版本**：1.0.0
- **更新日期**：2026-03-27
- **适用范围**：CAUC-SEP项目全栈代码

### 目录

- [概述](#概述)
- [代码检查规范](#代码检查规范)
- [类型检查规范](#类型检查规范)
- [测试覆盖率要求](#测试覆盖率要求)
- [CI/CD质量门禁配置](#cicd质量门禁配置)

---

## 代码检查规范

### Python代码检查工具链

| 工具 | 用途 | 配置要求 | 执行命令 |
|-----|------|---------|---------|
| **Black** | 代码格式化 | line-length: 100 | `black --line-length 100 ./backend` |
| **isort** | 导入排序 | profile: black | `isort --profile black ./backend` |
| **mypy** | 类型检查 | strict模式 | `mypy --strict ./backend` |
| **ruff** | 代码检查 | 规则集见下方 | `ruff check ./backend` |

### Python代码检查配置

#### pyproject.toml配置

```toml
[tool.black]
line-length = 100
target-version = ['py39', 'py310', 'py311']
include = '\.pyi?$'
exclude = '''
/(
    \.git
  | \.venv
  | __pycache__
  | migrations
)/
'''

[tool.isort]
profile = "black"
line_length = 100
known_first_party = ["backend"]
sections = ["FUTURE", "STDLIB", "THIRDPARTY", "FIRSTPARTY", "LOCALFOLDER"]
skip = [".venv", "migrations"]

[tool.mypy]
python_version = "3.10"
strict = true
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
disallow_incomplete_defs = true
check_untyped_defs = true
disallow_untyped_decorators = true
no_implicit_optional = true
warn_redundant_casts = true
warn_unused_ignores = true
warn_no_return = true
follow_imports = "silent"
ignore_missing_imports = false

[[tool.mypy.overrides]]
module = [
    "pymodbus.*",
    "serial.*",
]
ignore_missing_imports = true

[tool.ruff]
line-length = 100
target-version = "py310"

[tool.ruff.lint]
select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings
    "F",   # pyflakes
    "I",   # isort
    "B",   # flake8-bugbear
    "C4",  # flake8-comprehensions
    "UP",  # pyupgrade
    "ARG", # flake8-unused-arguments
    "SIM", # flake8-simplify
]
ignore = [
    "E501",  # line too long (handled by black)
    "B008",  # do not perform function calls in argument defaults
]

[tool.ruff.lint.per-file-ignores]
"__init__.py" = ["F401"]
"tests/*" = ["ARG", "S101"]
```

### Python代码检查规则

#### 必须通过的检查项

```markdown
## Python代码检查清单

### 格式化检查（Black）
□ 所有文件通过 **black** 格式化
□ 单行代码长度≤100字符
□ 缩进使用4空格，禁止制表符

### 导入排序检查（isort）
□ 导入按标准库→第三方库→项目内部模块顺序排列
□ 各分组之间有空行分隔
□ 无相对导入、无通配符导入

### 类型检查（mypy strict）
□ 无隐式any类型
□ 所有函数参数、返回值有类型注解
□ 无类型错误、无类型警告

### 代码检查（ruff）
□ 无未使用的导入
□ 无未使用的变量
□ 无重复代码
□ 无复杂度过高的函数（圈复杂度≤10）
```

### TypeScript/JavaScript代码检查工具链

| 工具 | 用途 | 配置要求 | 执行命令 |
|-----|------|---------|---------|
| **Prettier** | 代码格式化 | printWidth: 100, semi: true, singleQuote: true | `prettier --write ./frontend/src` |
| **ESLint** | 代码检查 | @typescript-eslint, vue3规则 | `eslint ./frontend/src` |
| **TypeScript** | 类型检查 | strict: true | `tsc --noEmit` |

### TypeScript代码检查配置

#### .prettierrc配置

```json
{
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "semi": true,
  "singleQuote": true,
  "trailingComma": "es5",
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "lf",
  "vueIndentScriptAndStyle": false
}
```

#### .eslintrc.cjs配置

```javascript
module.exports = {
  root: true,
  env: {
    browser: true,
    es2021: true,
    node: true,
  },
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
    'plugin:@typescript-eslint/recommended-requiring-type-checking',
    'plugin:vue/vue3-recommended',
    '@vue/eslint-config-typescript',
    '@vue/eslint-config-prettier',
  ],
  parser: 'vue-eslint-parser',
  parserOptions: {
    ecmaVersion: 'latest',
    parser: '@typescript-eslint/parser',
    sourceType: 'module',
    project: './tsconfig.json',
    extraFileExtensions: ['.vue'],
  },
  plugins: ['@typescript-eslint'],
  rules: {
    // TypeScript规则
    '@typescript-eslint/no-explicit-any': 'error',
    '@typescript-eslint/explicit-function-return-type': 'warn',
    '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    '@typescript-eslint/no-floating-promises': 'error',
    '@typescript-eslint/await-thenable': 'error',
    '@typescript-eslint/no-misused-promises': 'error',

    // Vue规则
    'vue/multi-word-component-names': 'error',
    'vue/no-v-html': 'error',
    'vue/require-default-prop': 'error',
    'vue/require-explicit-emits': 'error',
    'vue/component-api-style': ['error', ['script-setup']],

    // 通用规则
    'no-console': process.env.NODE_ENV === 'production' ? 'error' : 'warn',
    'no-debugger': process.env.NODE_ENV === 'production' ? 'error' : 'warn',
    'prefer-const': 'error',
    'no-var': 'error',
  },
};
```

#### tsconfig.json配置

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "module": "ESNext",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "skipLibCheck": true,

    /* Bundler mode */
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "preserve",

    /* Linting - 严格模式 */
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "useUnknownInCatchVariables": true,
    "alwaysStrict": true,

    /* 额外检查 */
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "allowUnusedLabels": false,
    "allowUnreachableCode": false,

    /* 路径映射 */
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src/**/*.ts", "src/**/*.d.ts", "src/**/*.tsx", "src/**/*.vue"],
  "exclude": ["node_modules", "dist"]
}
```

### TypeScript代码检查规则

```markdown
## TypeScript代码检查清单

### 格式化检查（Prettier）
□ 所有文件通过 **prettier** 格式化
□ 单行代码长度≤100字符
□ 缩进使用2空格

### 类型检查（TypeScript strict）
□ 无隐式any类型
□ 所有变量、参数、返回值有显式类型
□ 无null/undefined未检查访问
□ 无类型错误、无类型警告

### 代码检查（ESLint）
□ 无未使用的变量、导入
□ 无console.log/debugger（生产环境）
□ 无v-html（XSS风险）
□ 所有组件使用 **script-setup** 语法
```

---

## 类型检查规范

### Python类型检查规范

#### 强制类型注解规则

```python
# ✅ 正确示例：完整类型注解
def absolute_move(
    self,
    request: MotorMoveRequest,
    *,
    ignore_limits: bool = False
) -> bool:
    """执行电机绝对定位运动"""
    ...

# ❌ 错误示例：缺少类型注解
def absolute_move(self, request, ignore_limits=False):
    """缺少类型注解"""
    ...
```

#### 类型注解要求

| 代码元素 | 类型注解要求 | 示例 |
|---------|------------|------|
| 函数参数 | 必须添加类型注解 | `def move(position: int, speed: float) -> bool:` |
| 函数返回值 | 必须添加类型注解 | `-> bool`, `-> None`, `-> Optional[str]` |
| 类属性 | 必须添加类型注解 | `self._position: int = 0` |
| 模块级变量 | 建议添加类型注解 | `MAX_POSITION: Final[int] = 50000` |
| 常量 | 必须添加类型注解 | `MOTOR_DEFAULT_SPEED: Final[int] = 500` |

#### 复杂类型注解示例

```python
from typing import Dict, List, Optional, Union, Literal, TypedDict, Protocol

# 字典类型
MotorStatusDict = Dict[str, Union[int, float, bool]]

# 联合类型
PositionValue = Union[int, float]

# 字面量类型
MoveDirection = Literal['positive', 'negative']

# TypedDict
class MotorConfig(TypedDict):
    """电机配置字典类型"""
    position: int
    speed: int
    acceleration: int

# Protocol（接口）
class DeviceProtocol(Protocol):
    """设备协议接口"""
    def connect(self) -> bool: ...
    def disconnect(self) -> None: ...
    def get_status(self) -> Dict[str, Any]: ...
```

### TypeScript类型检查规范

#### 强制类型定义规则

```typescript
// ✅ 正确示例：完整类型定义
interface MotorMoveRequest {
  targetPosition: number;
  speed: number;
  acceleration?: number;
}

async function absoluteMove(request: MotorMoveRequest): Promise<boolean> {
  // ...
}

// ❌ 错误示例：使用any类型
async function absoluteMove(request: any): Promise<any> {  // 禁止！
  // ...
}
```

#### 类型定义要求

| 代码元素 | 类型定义要求 | 示例 |
|---------|------------|------|
| 变量 | 必须有显式类型或类型推断 | `const position: number = 100;` |
| 函数参数 | 必须有类型注解 | `function move(position: number): void` |
| 函数返回值 | 必须有类型注解 | `: Promise<boolean>` |
| 接口属性 | 必须有类型注解 | `position: number;` |
| 组件Props | 必须定义完整类型 | `defineProps<MotorControlProps>()` |

#### 类型定义示例

```typescript
// 枚举类型
enum DeviceConnectStatus {
  DISCONNECTED = 'disconnected',
  CONNECTING = 'connecting',
  CONNECTED = 'connected',
  ERROR = 'error',
}

// 接口定义
interface IMotorStatus {
  position: number;
  speed: number;
  alarmCode: number;
  isConnected: boolean;
}

// 联合类型
type MoveDirection = '+' | '-';

// 泛型接口
interface IApiResponse<T> {
  code: number;
  data: T;
  msg: string;
}

// Vue组件Props类型
interface MotorControlProps {
  deviceId: string;
  autoRefresh?: boolean;
  refreshInterval?: number;
}

const props = withDefaults(defineProps<MotorControlProps>(), {
  autoRefresh: true,
  refreshInterval: 100,
});
```

---

## 测试覆盖率要求

### 覆盖率目标

| 模块类型 | 最低覆盖率 | 推荐覆盖率 | 说明 |
|---------|-----------|-----------|------|
| 核心业务逻辑（**Service层**） | 80% | 90% | 设备控制、实验管理等核心功能 |
| 设备驱动（**Driver层**） | 70% | 85% | 硬件通信、异常处理 |
| API接口（**API层**） | 60% | 75% | 参数校验、响应格式 |
| 工具函数（**Utils**） | 90% | 95% | 数据转换、格式化等纯函数 |
| 前端组件（**Components**） | 50% | 70% | UI交互、状态管理 |

### 测试覆盖率配置

#### Python测试覆盖率配置（pytest + pytest-cov）

```toml
# pyproject.toml
[tool.pytest.ini_options]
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
    "--cov-report=html:htmlcov",
    "--cov-fail-under=80",
]

[tool.coverage.run]
source = ["backend"]
omit = [
    "*/tests/*",
    "*/migrations/*",
    "*/__init__.py",
]
branch = true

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
```

#### 前端测试覆盖率配置（Vitest）

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import vue from '@vitejs/plugin-vue';
import path from 'path';

export default defineConfig({
  plugins: [vue()],
  test: {
    globals: true,
    environment: 'jsdom',
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules/',
        'tests/',
        '**/*.d.ts',
        '**/*.config.*',
        '**/types/**',
      ],
      lines: 80,
      functions: 80,
      branches: 70,
      statements: 80,
    },
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

### 测试覆盖率报告示例

```markdown
## 测试覆盖率报告

### 后端覆盖率统计

| 模块 | 语句覆盖率 | 分支覆盖率 | 函数覆盖率 |
|-----|-----------|-----------|-----------|
| backend/services/ | 92% | 88% | 95% |
| backend/drivers/ | 85% | 80% | 90% |
| backend/api/ | 78% | 72% | 85% |
| backend/utils/ | 95% | 92% | 98% |
| **总计** | **88%** | **83%** | **92%** |

### 前端覆盖率统计

| 模块 | 语句覆盖率 | 分支覆盖率 | 函数覆盖率 |
|-----|-----------|-----------|-----------|
| src/components/ | 75% | 68% | 80% |
| src/api/ | 88% | 82% | 90% |
| src/stores/ | 85% | 78% | 88% |
| src/utils/ | 92% | 88% | 95% |
| **总计** | **82%** | **76%** | **86%** |
```

---

## CI/CD质量门禁配置

### GitHub Actions配置

#### 后端质量门禁

```yaml
# .github/workflows/backend-quality-gate.yml
name: Backend Quality Gate

on:
  push:
    branches: [main, develop]
    paths:
      - 'backend/**'
  pull_request:
    branches: [main, develop]
    paths:
      - 'backend/**'

jobs:
  quality-gate:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.10'
          cache: 'pip'
      
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install black isort mypy ruff pytest pytest-cov
          pip install -r backend/requirements.txt
      
      - name: Run Black (格式化检查)
        run: black --check --line-length 100 ./backend
      
      - name: Run isort (导入排序检查)
        run: isort --check-only --profile black ./backend
      
      - name: Run mypy (类型检查)
        run: mypy --strict ./backend
      
      - name: Run ruff (代码检查)
        run: ruff check ./backend
      
      - name: Run tests with coverage
        run: |
          cd backend
          pytest --cov=backend --cov-report=xml --cov-fail-under=80
      
      - name: Upload coverage report
        uses: codecov/codecov-action@v3
        with:
          files: ./backend/coverage.xml
          fail_ci_if_error: true
```

#### 前端质量门禁

```yaml
# .github/workflows/frontend-quality-gate.yml
name: Frontend Quality Gate

on:
  push:
    branches: [main, develop]
    paths:
      - 'frontend/**'
  pull_request:
    branches: [main, develop]
    paths:
      - 'frontend/**'

jobs:
  quality-gate:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json
      
      - name: Install dependencies
        run: |
          cd frontend
          npm ci
      
      - name: Run Prettier (格式化检查)
        run: |
          cd frontend
          npm run format:check
      
      - name: Run ESLint (代码检查)
        run: |
          cd frontend
          npm run lint
      
      - name: Run TypeScript (类型检查)
        run: |
          cd frontend
          npm run type-check
      
      - name: Run tests with coverage
        run: |
          cd frontend
          npm run test:coverage
      
      - name: Upload coverage report
        uses: codecov/codecov-action@v3
        with:
          files: ./frontend/coverage/coverage-final.json
          fail_ci_if_error: true
```

### 质量门禁检查流程

```
┌─────────────────────────────────────────────────────────────┐
│                    质量门禁检查流程                          │
├─────────────────────────────────────────────────────────────┤
│  1. 代码提交 → 触发CI/CD流水线                              │
│  2. 格式化检查 → **Black**/**Prettier**                     │
│  3. 导入排序检查 → **isort**                                │
│  4. 类型检查 → **mypy**/**TypeScript**                      │
│  5. 代码检查 → **ruff**/**ESLint**                          │
│  6. 单元测试 → **pytest**/**Vitest**                        │
│  7. 覆盖率检查 → 覆盖率≥80%                                 │
│  8. 安全扫描 → 依赖漏洞检查                                 │
│  9. 所有检查通过 → 允许合并                                 │
│  10. 任一检查失败 → 阻止合并，返回错误信息                  │
└─────────────────────────────────────────────────────────────┘
```

### 质量门禁失败处理

```markdown
## 质量门禁失败处理指南

### 格式化检查失败
- 执行 `black --line-length 100 ./backend` 自动修复
- 执行 `prettier --write ./frontend/src` 自动修复

### 类型检查失败
- 查看错误信息，添加缺失的类型注解
- 使用 `# type: ignore` 仅在必要时使用，并添加说明

### 测试覆盖率不足
- 识别未覆盖的代码路径
- 补充测试用例，确保覆盖核心逻辑
- 使用 `pytest --cov-report=term-missing` 查看未覆盖行

### 代码检查失败
- 查看ESLint/ruff错误信息
- 根据错误提示修复代码
- 禁止随意禁用规则，必须说明原因
```

---

## 相关文档链接

- [架构约束规范.md](./architecture-constraint-specs.md) - 分层架构约束
- [代码模板库.md](./code-template-library.md) - 代码模板示例
- [测试规范](../13-测试规范/) - 测试编写详细规范
- [CI/CD配置](../14-CI-CD配置/) - CI/CD详细配置

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|-----|------|-----|---------|
| 1.0.0 | 2026-03-27 | Agent | 初始版本，定义质量门禁规范 |

## 关联上下文

→ 关联：[架构约束规范-分层架构职责边界](./architecture-constraint-specs.md#分层架构职责边界)
→ 关联：[代码模板库-Python后端代码模板](./code-template-library.md#python后端代码模板)
→ 关联：[代码模板库-测试代码模板](./code-template-library.md#测试代码模板)
→ 关联：[测试规范-单元测试](../13-测试规范/)
