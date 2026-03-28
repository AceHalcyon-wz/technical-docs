# 版本管理规范

<!--
文件名: 版本管理规范.md
路径: docs/technical-docs/09-开发指南/
功能: CAUC-SEP版本控制策略、分支管理、提交规范指南
版本: v1.0
项目版本: v0.3.0

作者: CAUC-SEP 开发团队
创建日期: 2026-03-15
最后更新: 2026-03-15
-->

## 📌 元数据
- 文档版本：v1.0
- 最后更新：2026-03-15
- 检索标签：#版本管理 #Git规范 #分支策略 #提交规范 #语义化版本 #发布流程
- 关联模块：Git版本控制、GitHub工作流、CI/CD流水线
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

**版本**: v1.0  
**更新日期**: 2026-03-15  
**适用对象**: 开发人员、运维人员

---

## 目录

1. [版本号规范](#1-版本号规范)
2. [分支管理策略](#2-分支管理策略)
3. [提交规范](#3-提交规范)
4. [合并规范](#4-合并规范)
5. [发布流程](#5-发布流程)
6. [Git操作规范](#6-git操作规范)

---

## 1. 版本号规范

### 1.1 语义化版本

项目采用 **语义化版本 2.0.0** 规范：

```
主版本号.次版本号.修订号[-预发布标识]

示例：
4.0.0        # 正式版本
4.1.0        # 新增功能
4.1.1        # Bug修复
4.2.0-beta.1 # 预发布版本
```

### 1.2 版本号递增规则

| 版本类型 | 递增条件 | 示例 |
|---------|---------|------|
| **主版本号** | 不兼容的API变更 | 3.x.x → 4.0.0 |
| **次版本号** | 向后兼容的功能新增 | 4.0.x → 4.1.0 |
| **修订号** | 向后兼容的问题修复 | 4.1.0 → 4.1.1 |

### 1.3 预发布版本

| 标识 | 说明 | 示例 |
|-----|------|------|
| **alpha** | 内部测试版本 | 4.0.0-alpha.1 |
| **beta** | 公开测试版本 | 4.0.0-beta.1 |
| **rc** | 候选发布版本 | 4.0.0-rc.1 |

### 1.4 版本号管理

**pyproject.toml (后端)**：

```toml
[project]
name = "cauc-sep-backend"
version = "4.0.0"
```

**package.json (前端)**：

```json
{
  "name": "cauc-sep-frontend",
  "version": "4.0.0"
}
```

---

## 2. 分支管理策略

### 2.1 分支模型

项目采用简化的 **Git Flow** 模型：

```mermaid
graph TB
    main[main - 生产分支]
    develop[develop - 开发分支]
    feature[feature/* - 功能分支]
    release[release/* - 发布分支]
    hotfix[hotfix/* - 热修复分支]
    
    feature --> develop
    develop --> release
    release --> main
    hotfix --> main
    hotfix --> develop
    
    style main fill:#ff6b6b
    style develop fill:#6bcb77
    style feature fill:#4d96ff
    style release fill:#ffd93d
    style hotfix fill:#ff922b
```

### 2.2 分支类型

| 分支类型 | 命名规范 | 说明 | 生命周期 |
|---------|---------|------|---------|
| **main** | `main` | 生产环境代码 | 永久 |
| **develop** | `develop` | 开发环境代码 | 永久 |
| **feature** | `feature/<功能名>` | 新功能开发 | 临时 |
| **release** | `release/<版本号>` | 版本发布准备 | 临时 |
| **hotfix** | `hotfix/<问题描述>` | 紧急修复 | 临时 |
| **bugfix** | `bugfix/<问题描述>` | Bug修复 | 临时 |

### 2.3 分支命名规范

```bash
# 功能分支
feature/motor-control
feature/user-authentication
feature/data-export

# Bug修复分支
bugfix/motor-position-error
bugfix/login-timeout

# 热修复分支
hotfix/security-vulnerability
hotfix/critical-crash

# 发布分支
release/4.1.0
release/4.2.0
```

### 2.4 分支操作流程

**创建功能分支**：

```bash
# 从develop创建功能分支
git checkout develop
git pull origin develop
git checkout -b feature/motor-control

# 开发完成后合并回develop
git checkout develop
git merge --no-ff feature/motor-control
git push origin develop

# 删除已合并的功能分支
git branch -d feature/motor-control
```

**创建发布分支**：

```bash
# 从develop创建发布分支
git checkout develop
git checkout -b release/4.1.0

# 发布准备（版本号更新、文档更新等）
# ...

# 合并到main和develop
git checkout main
git merge --no-ff release/4.1.0
git tag -a v4.1.0 -m "Release version 4.1.0"

git checkout develop
git merge --no-ff release/4.1.0

# 推送
git push origin main --tags
git push origin develop

# 删除发布分支
git branch -d release/4.1.0
```

**创建热修复分支**：

```bash
# 从main创建热修复分支
git checkout main
git checkout -b hotfix/critical-crash

# 修复完成后合并到main和develop
git checkout main
git merge --no-ff hotfix/critical-crash
git tag -a v4.0.1 -m "Hotfix: critical crash"

git checkout develop
git merge --no-ff hotfix/critical-crash

# 推送
git push origin main --tags
git push origin develop

# 删除热修复分支
git branch -d hotfix/critical-crash
```

---

## 3. 提交规范

### 3.1 Conventional Commits

项目采用 **Conventional Commits** 规范：

```
<type>(<scope>): <subject>

<body>

<footer>
```

### 3.2 提交类型

| 类型 | 说明 | 示例 |
|-----|------|------|
| **feat** | 新功能 | feat(motor): 添加PR路径触发功能 |
| **fix** | Bug修复 | fix(api): 修复连接超时问题 |
| **docs** | 文档更新 | docs: 更新API文档 |
| **style** | 代码格式（不影响逻辑） | style: 格式化代码 |
| **refactor** | 重构 | refactor(core): 重构设备管理 |
| **perf** | 性能优化 | perf(data): 优化数据处理性能 |
| **test** | 测试相关 | test: 添加单元测试 |
| **build** | 构建系统或依赖更新 | build: 更新依赖版本 |
| **ci** | CI配置修改 | ci: 添加自动化测试 |
| **chore** | 其他修改 | chore: 更新.gitignore |
| **revert** | 回滚提交 | revert: 回滚xxx提交 |

### 3.3 Scope说明

| Scope | 说明 |
|-------|------|
| **api** | API相关修改 |
| **core** | 核心模块修改 |
| **ui** | 前端UI修改 |
| **device** | 设备驱动修改 |
| **data** | 数据处理相关 |
| **docs** | 文档修改 |
| **test** | 测试相关 |

### 3.4 提交示例

**简单提交**：

```bash
git commit -m "feat(motor): 添加回零功能"
git commit -m "fix(api): 修复设备连接超时问题"
git commit -m "docs: 更新开发环境搭建指南"
```

**详细提交**：

```bash
git commit -m "feat(stepper): 添加PR路径触发功能

- 支持触发PR路径0-15
- 添加路径执行状态检测
- 增加急停和回零功能

Closes #123"
```

**破坏性变更**：

```bash
git commit -m "feat(api)!: 重构API响应格式

BREAKING CHANGE: API响应格式从 {code, data, msg} 
变更为 {success, data, message}

Closes #456"
```

### 3.5 提交检查

项目使用 **commitlint** 进行提交信息检查：

**commitlint.config.js**：

```javascript
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [
      2,
      'always',
      [
        'feat',
        'fix',
        'docs',
        'style',
        'refactor',
        'perf',
        'test',
        'build',
        'ci',
        'chore',
        'revert',
      ],
    ],
    'subject-case': [0],
  },
};
```

---

## 4. 合并规范

### 4.1 合并方式

| 方式 | 说明 | 使用场景 |
|-----|------|---------|
| **--no-ff** | 创建合并提交 | 功能分支合并到develop/main |
| **--squash** | 压缩为单个提交 | 清理历史记录 |
| **rebase** | 变基合并 | 保持线性历史 |

### 4.2 Pull Request规范

**PR标题格式**：

```
<type>(<scope>): <subject>

示例：
feat(motor): 添加PR路径触发功能
fix(api): 修复设备连接超时问题
```

**PR描述模板**：

```markdown
## 变更说明
<!-- 简要描述本次变更的内容 -->

## 变更类型
- [ ] 新功能 (feat)
- [ ] Bug修复 (fix)
- [ ] 文档更新 (docs)
- [ ] 代码重构 (refactor)
- [ ] 性能优化 (perf)
- [ ] 测试相关 (test)

## 关联Issue
Closes #

## 测试说明
<!-- 描述如何测试这些变更 -->

## 检查清单
- [ ] 代码符合项目规范
- [ ] 已添加必要的测试
- [ ] 文档已更新
- [ ] 无破坏性变更（或已说明）
```

### 4.3 代码审查

**审查要点**：

1. 代码质量和可读性
2. 是否符合项目规范
3. 测试覆盖率
4. 文档完整性
5. 性能影响
6. 安全性考虑

**审查流程**：

```mermaid
graph LR
    A[提交PR] --> B[自动检查]
    B --> C{检查通过?}
    C -->|是| D[代码审查]
    C -->|否| E[修复问题]
    E --> A
    D --> F{审查通过?}
    F -->|是| G[合并]
    F -->|否| H[修改代码]
    H --> A
```

---

## 5. 发布流程

### 5.1 发布检查清单

```markdown
## 发布检查清单

### 代码检查
- [ ] 所有测试通过
- [ ] 代码覆盖率达标
- [ ] 无安全漏洞
- [ ] 依赖版本正确

### 文档检查
- [ ] CHANGELOG已更新
- [ ] API文档已更新
- [ ] 用户手册已更新

### 版本检查
- [ ] 版本号已更新
- [ ] Git标签已创建
- [ ] 发布说明已准备

### 部署检查
- [ ] 构建成功
- [ ] 部署脚本正确
- [ ] 回滚方案已准备
```

### 5.2 CHANGELOG规范

**CHANGELOG.md** 格式：

```markdown
# Changelog

All notable changes to this project will be documented in this file.

## [4.1.0] - 2026-03-20

### Added
- 添加PR路径触发功能
- 添加设备状态实时监控

### Changed
- 优化API响应格式
- 改进错误处理逻辑

### Fixed
- 修复电机连接超时问题
- 修复数据导出格式错误

### Security
- 修复XSS安全漏洞

## [4.0.0] - 2026-03-01

### Added
- 初始版本发布
- 基础设备控制功能
```

### 5.3 发布标签

```bash
# 创建带注释的标签
git tag -a v4.1.0 -m "Release version 4.1.0

Features:
- PR路径触发功能
- 设备状态实时监控

Fixes:
- 电机连接超时问题
- 数据导出格式错误"

# 推送标签
git push origin v4.1.0

# 推送所有标签
git push origin --tags
```

### 5.4 GitHub Release

发布时创建 GitHub Release：

1. 进入项目仓库
2. 点击 "Releases"
3. 点击 "Draft a new release"
4. 选择标签版本
5. 填写发布标题和说明
6. 上传构建产物（可选）
7. 发布

---

## 6. Git操作规范

### 6.1 常用命令

**分支操作**：

```bash
# 查看所有分支
git branch -a

# 创建并切换分支
git checkout -b feature/new-feature

# 切换分支
git checkout develop

# 删除本地分支
git branch -d feature/old-feature

# 删除远程分支
git push origin --delete feature/old-feature
```

**提交操作**：

```bash
# 查看状态
git status

# 添加文件
git add .
git add <file>

# 提交
git commit -m "feat: 添加新功能"

# 修改最后一次提交
git commit --amend

# 撤销最后一次提交（保留修改）
git reset --soft HEAD~1
```

**合并操作**：

```bash
# 合并分支（创建合并提交）
git merge --no-ff feature/new-feature

# 变基
git rebase develop

# 中止变基
git rebase --abort

# 继续变基
git rebase --continue
```

**远程操作**：

```bash
# 拉取最新代码
git pull origin develop

# 推送代码
git push origin develop

# 推送新分支
git push -u origin feature/new-feature

# 强制推送（谨慎使用）
git push --force-with-lease origin feature/new-feature
```

### 6.2 .gitignore配置

```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg
.venv/
venv/
ENV/

# Node.js
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
dist/
.cache/

# IDE
.idea/
.vscode/
*.swp
*.swo
*~

# 系统文件
.DS_Store
Thumbs.db

# 环境配置
.env
.env.local
.env.*.local

# 日志
logs/
*.log

# 数据库
*.db
*.sqlite
*.sqlite3

# 构建产物
*.exe
*.msi
*.dmg
*.app
```

### 6.3 Git别名配置

```bash
# 常用别名
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.last "log -1 HEAD"
git config --global alias.unstage "reset HEAD --"
git config --global alias.visual "log --graph --oneline --all --decorate"
```

### 6.4 禁止操作

| 操作 | 原因 |
|-----|------|
| **`git push --force`** | 会覆盖远程历史 |
| **`git reset --hard`** | 会丢失未提交的修改 |
| **直接提交到main** | 绕过代码审查 |
| **提交敏感信息** | 安全风险 |
| **大文件提交** | 仓库膨胀 |

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-15 | 初始版本 | Tech Writer Agent |
| v1.0.0 | 2026-03-28 | 更新元数据格式，完善关联文档 | CAUC-SEP Team |

---

## 关联上下文

→ 关联：[代码规范](./code-standards.md) - 提交信息规范
→ 关联：[依赖版本锁定](./dependency-version-locking.md) - 版本号管理
→ 关联：[CI/CD配置](../../.github/workflows/ci.yml) - 自动化发布

---

*CAUC-SEP 自旋电子器件实验平台 | 版本管理规范*  
*版本 0.3.0 | (c) 2025-2026 版权所有*
