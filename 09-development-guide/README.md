# 开发指南

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#开发指南 #代码规范 #测试规范 #调试技巧 #版本控制
- 关联模块：项目概述、核心模块、API参考
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 模块概述

开发指南模块提供CAUC-SEP项目的开发规范、测试标准、调试技巧和版本控制规范，确保团队协作效率和代码质量。

---

## 文档索引

| 文档 | 说明 | 主要内容 |
|------|------|----------|
| [development-environment-setup.md](./development-environment-setup.md) | **开发环境搭建** | IDE配置、插件推荐、调试配置 |
| [code-standards.md](./code-standards.md) | **代码规范** | Python规范、TypeScript/Vue规范、注释规范、提交规范 |
| [TESTING_STANDARDS.md](./TESTING_STANDARDS.md) | **测试标准** | 单元测试、集成测试、端到端测试规范 |
| [testing-guide.md](./testing-guide.md) | **测试指南** | 测试框架、测试用例编写、覆盖率要求 |
| [debugging-tips.md](./debugging-tips.md) | **调试技巧** | 常见问题排查、日志分析、性能调优 |
| [api-usage-guide.md](./api-usage-guide.md) | **API使用指南** | API调用规范、错误处理、最佳实践 |
| [api-fix-summary.md](./api-fix-summary.md) | **API修复总结** | 历史问题修复记录、解决方案汇总 |
| [dependency-version-locking.md](./dependency-version-locking.md) | **依赖版本锁定** | 版本管理策略、依赖更新流程 |
| [version-control-standards.md](./version-control-standards.md) | **版本控制规范** | Git分支策略、提交规范、合并流程 |

---

## 开发规范概览

### 代码规范工具链

| 语言 | 格式化工具 | 检查工具 | 类型检查 |
|------|------------|----------|----------|
| Python | Black | Ruff | mypy --strict |
| TypeScript | Prettier | ESLint | tsc --strict |
| Vue | Prettier | ESLint | vue-tsc |

### 测试覆盖率要求

| 模块类型 | 最低覆盖率 | 目标覆盖率 |
|----------|------------|------------|
| 核心业务逻辑 | 80% | 90% |
| 设备驱动 | 70% | 85% |
| API接口 | 75% | 90% |
| 前端组件 | 60% | 80% |

### Git提交规范

```
<type>(<scope>): <subject>

type: feat|fix|docs|style|refactor|test|chore
scope: motor|piezo|api|frontend|backend|docs
```

---

## 开发流程

### 功能开发流程

```
1. 创建分支 → 2. 编码实现 → 3. 单元测试 → 4. 代码审查 → 5. 合并主分支
```

### 代码审查清单

| 检查项 | 说明 |
|--------|------|
| 代码风格 | 符合项目规范 |
| 类型注解 | 完整的类型定义 |
| 单元测试 | 覆盖率达标 |
| 文档更新 | 同步更新文档 |
| 安全检查 | 无安全漏洞 |

---

## 常见问题速查

### 环境问题

| 问题 | 解决方案 |
|------|----------|
| Python版本不匹配 | 使用pyenv管理多版本 |
| 依赖冲突 | 使用虚拟环境隔离 |
| 编译错误 | 检查C++编译器配置 |

### 调试技巧

| 场景 | 工具/方法 |
|------|-----------|
| 后端调试 | VS Code调试器 + 日志 |
| 前端调试 | Chrome DevTools + Vue DevTools |
| 设备通信 | Modbus调试工具 + 串口监控 |

---

## 相关文档

- [项目概述](../01-project-overview/README.md) - 技术栈说明
- [核心模块](../04-core-modules/README.md) - 模块开发指南
- [开发者指南-驱动开发](../12-developer-guide/driver-development/README.md) - 驱动开发详细指南

---

## 关联上下文

→ 关联：[01-project-overview-技术栈说明]
→ 关联：[04-core-modules-步进电机控制]
→ 关联：[12-developer-guide-驱动开发]

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Tech Writer | 初始版本，创建模块索引文档 |
