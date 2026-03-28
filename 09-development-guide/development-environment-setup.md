# 开发环境搭建指南

<!--
文件名: 开发环境搭建指南.md
路径: docs/technical-docs/09-开发指南/
功能: CAUC-SEP开发环境搭建与配置指南
版本: v1.0
项目版本: v0.3.0

作者: CAUC-SEP 开发团队
创建日期: 2026-03-15
最后更新: 2026-03-15
-->

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#开发环境 #环境搭建 #VSCode #Python #Node.js #Git配置 #项目初始化
- 关联模块：后端环境(Python)、前端环境(Node.js)、VS Code配置、Git配置
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

**版本**: v1.0  
**更新日期**: 2026-03-15  
**适用对象**: 新入职开发人员、项目维护人员

---

## 目录

1. [环境要求](#1-环境要求)
2. [快速开始](#2-快速开始)
3. [后端环境配置](#3-后端环境配置)
4. [前端环境配置](#4-前端环境配置)
5. [VS Code配置](#5-vs-code配置)
6. [Git配置](#6-git配置)
7. [常见问题](#7-常见问题)

---

## 1. 环境要求

### 1.1 硬件要求

| 项目 | 最低配置 | 推荐配置 |
|------|---------|---------|
| CPU | 4核 | 8核以上 |
| 内存 | 8GB | 16GB以上 |
| 硬盘 | 20GB可用空间 | SSD 50GB以上 |
| 显示器 | 1920x1080 | 2560x1440以上 |

### 1.2 软件要求

| 软件 | 版本要求 | 说明 |
|------|---------|------|
| **Python** | 3.13.x | 后端运行环境 |
| **Node.js** | 20.x LTS | 前端运行环境 |
| **Git** | 2.40+ | 版本控制 |
| **VS Code** | 最新版 | 推荐IDE |

### 1.3 操作系统支持

| 系统 | 支持状态 | 说明 |
|------|---------|------|
| **Windows 11** | 完全支持 | 推荐开发环境 |
| Windows 10 | 支持 | 需要WSL2 |
| macOS | 支持 | Intel/Apple Silicon |
| Linux | 支持 | Ubuntu 22.04+ |

---

## 2. 快速开始

### 2.1 一键安装脚本

**Windows PowerShell**：

```powershell
# 下载并运行安装脚本
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/cauc-sep/setup/main/install.ps1" -OutFile "install.ps1"
.\install.ps1
```

**Linux/macOS**：

```bash
# 下载并运行安装脚本
curl -fsSL https://raw.githubusercontent.com/cauc-sep/setup/main/install.sh | bash
```

### 2.2 手动安装步骤

```powershell
# 1. 克隆项目
git clone https://github.com/cauc-sep/cauc-sep.git
cd cauc-sep

# 2. 安装后端依赖
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

# 3. 安装前端依赖
cd ..\frontend
npm install

# 4. 启动开发服务器
# 终端1: 启动后端
cd backend
.\.venv\Scripts\Activate.ps1
python main.py

# 终端2: 启动前端
cd frontend
npm run dev
```

---

## 3. 后端环境配置

### 3.1 Python安装

**Windows**：

1. 访问 https://www.python.org/downloads/
2. 下载 **Python 3.13.x** 安装包
3. 安装时勾选 "Add Python to PATH"
4. 验证安装：

```powershell
python --version
# 输出: Python 3.13.x
```

**使用pyenv管理多版本**：

```powershell
# 安装pyenv-win
pip install pyenv-win --target %USERPROFILE%\.pyenv

# 安装Python 3.13
pyenv install 3.13.0

# 设置全局版本
pyenv global 3.13.0
```

### 3.2 虚拟环境

**创建虚拟环境**：

```powershell
# 进入后端目录
cd backend

# 创建虚拟环境
python -m venv .venv

# 激活虚拟环境
# Windows PowerShell
.\.venv\Scripts\Activate.ps1

# Windows CMD
.\.venv\Scripts\activate.bat

# Linux/macOS
source .venv/bin/activate
```

### 3.3 依赖安装

```powershell
# 升级pip
python -m pip install --upgrade pip

# 安装生产依赖
pip install -r requirements.txt

# 安装开发依赖
pip install -r requirements-dev.txt

# 安装项目（开发模式）
pip install -e ".[dev]"
```

### 3.4 环境变量配置

创建 **`.env`** 文件：

```env
# 应用配置
APP_NAME=CAUC-SEP
APP_ENV=development
DEBUG=true

# 数据库配置
DATABASE_URL=sqlite:///data/cauc_sep.db

# 日志配置
LOG_LEVEL=DEBUG
LOG_FILE=logs/app.log

# 设备配置
DEVICE_SIMULATION=true
```

---

## 4. 前端环境配置

### 4.1 Node.js安装

**Windows**：

1. 访问 https://nodejs.org/
2. 下载 **Node.js 20.x LTS** 安装包
3. 安装完成后验证：

```powershell
node --version
# 输出: v20.x.x

npm --version
# 输出: 10.x.x
```

**使用nvm管理多版本**：

```powershell
# 安装nvm-windows
# 从 https://github.com/coreybutler/nvm-windows/releases 下载

# 安装Node.js 20
nvm install 20

# 使用Node.js 20
nvm use 20
```

### 4.2 依赖安装

```powershell
# 进入前端目录
cd frontend

# 安装依赖（推荐）
npm ci

# 或使用npm install
npm install
```

### 4.3 环境变量配置

创建 **`.env.development`** 文件：

```env
# API配置
VITE_API_BASE_URL=http://localhost:8000/api/v1
VITE_WS_URL=ws://localhost:8000/ws

# 功能开关
VITE_ENABLE_MOCK=true
VITE_ENABLE_DEBUG=true
```

创建 **`.env.production`** 文件：

```env
# API配置
VITE_API_BASE_URL=/api/v1
VITE_WS_URL=ws://localhost:8000/ws

# 功能开关
VITE_ENABLE_MOCK=false
VITE_ENABLE_DEBUG=false
```

---

## 5. VS Code配置

### 5.1 推荐扩展

创建 **`.vscode/extensions.json`**：

```json
{
  "recommendations": [
    // Python开发
    "ms-python.python",
    "ms-python.vscode-pylance",
    "ms-python.black-formatter",
    
    // Vue/TypeScript开发
    "Vue.volar",
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    
    // 通用工具
    "editorconfig.editorconfig",
    "eamodio.gitlens",
    "usernamehw.errorlens",
    "streetsidesoftware.code-spell-checker",
    
    // 数据库
    "alexcvzz.vscode-sqlite",
    
    // 文档
    "yzhang.markdown-all-in-one",
    "bierner.markdown-mermaid"
  ]
}
```

### 5.2 工作区配置

创建 **`.vscode/settings.json`**：

```json
{
  // Python配置
  "python.defaultInterpreterPath": "${workspaceFolder}/backend/.venv/Scripts/python.exe",
  "python.formatting.provider": "none",
  "[python]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "ms-python.black-formatter",
    "editor.codeActionsOnSave": {
      "source.organizeImports": "explicit"
    }
  },
  
  // TypeScript/Vue配置
  "[typescript]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[vue]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  
  // ESLint配置
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact",
    "vue"
  ],
  
  // 文件相关
  "files.exclude": {
    "**/__pycache__": true,
    "**/.pytest_cache": true,
    "**/node_modules": true,
    "**/.venv": true
  },
  
  // 搜索排除
  "search.exclude": {
    "**/node_modules": true,
    "**/.venv": true,
    "**/dist": true
  }
}
```

### 5.3 调试配置

创建 **`.vscode/launch.json`**：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: FastAPI",
      "type": "debugpy",
      "request": "launch",
      "module": "uvicorn",
      "args": [
        "main:app",
        "--reload",
        "--host", "127.0.0.1",
        "--port", "8000"
      ],
      "jinja": true,
      "justMyCode": false,
      "cwd": "${workspaceFolder}/backend"
    },
    {
      "name": "Vue: Chrome",
      "type": "chrome",
      "request": "launch",
      "url": "http://localhost:5173",
      "webRoot": "${workspaceFolder}/frontend/src"
    }
  ]
}
```

### 5.4 任务配置

创建 **`.vscode/tasks.json`**：

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "启动后端",
      "type": "shell",
      "command": "python",
      "args": ["main.py"],
      "options": {
        "cwd": "${workspaceFolder}/backend"
      },
      "problemMatcher": []
    },
    {
      "label": "启动前端",
      "type": "shell",
      "command": "npm",
      "args": ["run", "dev"],
      "options": {
        "cwd": "${workspaceFolder}/frontend"
      },
      "problemMatcher": []
    },
    {
      "label": "运行测试",
      "type": "shell",
      "command": "pytest",
      "args": ["-v"],
      "options": {
        "cwd": "${workspaceFolder}/backend"
      },
      "problemMatcher": []
    }
  ]
}
```

---

## 6. Git配置

### 6.1 基础配置

```powershell
# 设置用户名和邮箱
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# 设置默认分支名
git config --global init.defaultBranch main

# 设置凭据缓存
git config --global credential.helper cache

# 设置编辑器
git config --global core.editor "code --wait"

# 设置换行符处理（Windows）
git config --global core.autocrlf true
```

### 6.2 Git别名配置

```powershell
# 常用别名
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.unstage "reset HEAD --"
```

### 6.3 Git Hooks

项目使用 **pre-commit** 进行代码检查：

```powershell
# 安装pre-commit
pip install pre-commit

# 安装hooks
pre-commit install

# 手动运行检查
pre-commit run --all-files
```

**`.pre-commit-config.yaml`** 配置：

```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 25.1.0
    hooks:
      - id: black
        language_version: python3.13

  - repo: https://github.com/pycqa/isort
    rev: 6.0.1
    hooks:
      - id: isort

  - repo: https://github.com/charliermarsh/ruff-pre-commit
    rev: v0.11.2
    hooks:
      - id: ruff

  - repo: https://github.com/pre-commit/mirrors-prettier
    rev: v3.0.0
    hooks:
      - id: prettier
        types_or: [javascript, jsx, ts, tsx, vue, json, yaml, markdown]
```

---

## 7. 常见问题

### 7.1 Python相关问题

**Q: pip安装速度慢？**

```powershell
# 使用国内镜像
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

**Q: 虚拟环境激活失败？**

```powershell
# 允许执行脚本
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Q: 找不到模块？**

```powershell
# 确保在虚拟环境中
.\.venv\Scripts\Activate.ps1

# 重新安装依赖
pip install -r requirements.txt
```

### 7.2 Node.js相关问题

**Q: npm安装速度慢？**

```powershell
# 使用国内镜像
npm config set registry https://registry.npmmirror.com
```

**Q: node_modules冲突？**

```powershell
# 清理并重新安装
rm -rf node_modules
rm package-lock.json
npm install
```

**Q: 端口被占用？**

```powershell
# 查找占用端口的进程
netstat -ano | findstr :5173

# 结束进程
taskkill /PID <进程ID> /F
```

### 7.3 VS Code相关问题

**Q: Python解释器找不到？**

1. 按 `Ctrl+Shift+P`
2. 输入 "Python: Select Interpreter"
3. 选择项目的虚拟环境

**Q: ESLint不生效？**

1. 检查ESLint扩展是否安装
2. 检查项目根目录是否有 `.eslintrc.cjs`
3. 重启VS Code

**Q: 格式化不生效？**

1. 检查格式化工具是否安装
2. 检查VS Code设置中的默认格式化器
3. 确保开启了 "Format On Save"

---

## 附录

### A. 项目目录结构

```
cauc-sep/
├── .github/              # GitHub配置
│   └── workflows/        # CI/CD配置
├── .vscode/              # VS Code配置
├── backend/              # 后端代码
│   ├── .venv/           # Python虚拟环境
│   ├── api/             # API路由
│   ├── core/            # 核心模块
│   ├── models/          # 数据模型
│   ├── schemas/         # Pydantic模型
│   ├── services/        # 业务逻辑
│   ├── tests/           # 测试代码
│   ├── main.py          # 入口文件
│   └── requirements.txt # 依赖列表
├── docs/                 # 文档
├── frontend/             # 前端代码
│   ├── src/             # 源代码
│   ├── public/          # 静态资源
│   ├── package.json     # 依赖配置
│   └── vite.config.ts   # Vite配置
└── README.md             # 项目说明
```

### B. 常用命令速查

| 操作 | 后端命令 | 前端命令 |
|------|---------|---------|
| 安装依赖 | `pip install -r requirements.txt` | `npm ci` |
| 启动开发服务器 | `python main.py` | `npm run dev` |
| 运行测试 | `pytest` | `npm run test` |
| 代码格式化 | `black .` | `npm run format` |
| 代码检查 | `ruff check .` | `npm run lint` |
| 构建生产版本 | - | `npm run build` |

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-15 | 初始版本 | Tech Writer Agent |
| v1.0.0 | 2026-03-28 | 更新元数据格式，完善关联文档 | CAUC-SEP Team |

---

## 关联上下文

→ 关联：[代码规范](./code-standards.md) - 代码风格与命名规范
→ 关联：[调试技巧](./debugging-tips.md) - VS Code调试配置
→ 关联：[依赖版本锁定](./dependency-version-locking.md) - 依赖管理策略

---

*CAUC-SEP 自旋电子器件实验平台 | 开发环境搭建指南*  
*版本 0.3.0 | (c) 2025-2026 版权所有*
