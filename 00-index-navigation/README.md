<!--
文件名: README.md
路径: docs/technical-docs/00-index-navigation/README.md
功能: 文档集总览与导航
版本: v4.4.0
作者: CAUC-SEP 开发团队
创建日期: 2026-03-15
更新日期: 2026-03-28
-->

# CAUC-SEP 技术文档集

## 📌 元数据
- 文档版本：v4.4.0
- 最后更新：2026-03-28
- 检索标签：#文档导航 #技术文档 #CAUC-SEP #自旋电子器件 #UI/UX设计 #文档维护
- 关联模块：CHANGELOG.md、document-reading-guide.md、20-ui-ux-design、21-document-maintenance
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

**版本**: v4.3.0  
**更新日期**: 2026-03-28  
**适用对象**: 材料物理专业实验研究  
**工程化版本**: TypeScript + Python 3.13.2  

---

## 文档集概述

**CAUC-SEP**（自旋电子器件实验平台）技术文档集是项目的完整技术资料库，涵盖系统架构、开发指南、API参考、用户手册等内容。本文档集采用模块化组织，便于开发者快速定位所需信息。

### 文档集特点

- **完整性**: 覆盖前端、后端、设备驱动、数据分析等全部技术栈
- **结构化**: 按功能模块分类，层次清晰
- **可追溯**: 完整的版本历史和更新日志
- **实用性**: 包含代码示例、配置模板、故障排除指南
- **工程化**: **TypeScript** 类型安全、统一异常处理、结构化日志

---

## 目录结构导航

### 第一层级：基础导航层

| 文档 | 说明 |
|------|------|
| [README.md](./README.md) | 文档集总览与导航（本文档） |
| [CHANGELOG.md](./CHANGELOG.md) | 文档更新日志 |
| [document-reading-guide.md](./document-reading-guide.md) | 按角色/任务导航、阅读顺序建议 |

### 第二层级：项目基础层

| 文档 | 说明 |
|------|------|
| [project-background-goals.md](../01-project-overview/project-background-goals.md) | 项目背景、目标与应用场景 |
| [tech-stack.md](../01-project-overview/tech-stack.md) | **技术栈选型**与版本说明 |
| [project-directory-structure.md](../01-project-overview/project-directory-structure.md) | 项目目录结构详解 |
| [supported-devices.md](../01-project-overview/supported-devices.md) | 支持的硬件设备清单 |

| 文档 | 说明 |
|------|------|
| [environment-requirements.md](../02-quick-start/environment-requirements.md) | **开发环境要求** |
| [installation-configuration.md](../02-quick-start/installation-configuration.md) | 安装与配置指南 |
| [verification-testing.md](../02-quick-start/verification-testing.md) | 验证与测试指南 |

### 第三层级：技术核心层

#### 系统架构

| 文档 | 说明 |
|------|------|
| [architecture-overview/](../03-system-architecture/architecture-overview/README.md) | **整体架构设计**子文档 |
| [backend-arch/](../03-system-architecture/backend-arch/README.md) | **后端架构设计**子文档 |
| [frontend-arch/](../03-system-architecture/frontend-arch/README.md) | **前端架构设计** |
| [data-flow/](../03-system-architecture/data-flow/README.md) | **数据流设计** |
| [dependency-injection/](../03-system-architecture/dependency-injection/README.md) | **依赖注入**与模块解耦 |

#### 核心模块

| 文档 | 说明 |
|------|------|
| [hardware-abstraction-layer.md](../04-core-modules/hardware-abstraction-layer.md) | **硬件抽象层设计** |
| [stepper-motor/](../04-core-modules/stepper-motor/README.md) | **步进电机控制**子文档 |
| [piezoelectric/](../04-core-modules/piezoelectric/README.md) | **压电陶瓷控制模块** |
| [temperature-control.md](../04-core-modules/temperature-control.md) | **温度控制模块** |
| [electromagnet-control.md](../04-core-modules/electromagnet-control.md) | **电磁铁控制模块** |
| [picoammeter-acquisition.md](../04-core-modules/picoammeter-acquisition.md) | **皮安表数据采集模块** |
| [data-analysis-engine.md](../04-core-modules/data-analysis-engine.md) | **数据分析引擎** |
| [device-common/](../04-core-modules/device-common/README.md) | 设备通用功能 |
| [serial-communication-manager.md](../04-core-modules/serial-communication-manager.md) | **串口通信管理器** |

#### 数据库设计

| 文档 | 说明 |
|------|------|
| [data-model/](../05-database-design/data-model/README.md) | **数据模型设计**与ER图 |
| [storage/](../05-database-design/storage/README.md) | **数据存储策略**与方案 |

#### 通信协议

| 文档 | 说明 |
|------|------|
| [modbus-protocol.md](../06-communication-protocol/modbus-protocol.md) | **Modbus通信协议规范** |
| [rest-api-design.md](../06-communication-protocol/rest-api-design.md) | **REST API设计规范** |
| [websocket/](../06-communication-protocol/websocket/README.md) | **WebSocket通信协议** |

#### API参考

| 文档 | 说明 |
|------|------|
| [00-api-overview.md](../07-api-reference/00-api-overview.md) | API参考模块索引与概述 |
| [01-device-control-api.md](../07-api-reference/01-device-control-api.md) | **设备控制API**文档 |
| [02-data-analysis-api.md](../07-api-reference/02-data-analysis-api.md) | **数据分析API**文档 |
| [03-experiment-management-api.md](../07-api-reference/03-experiment-management-api.md) | **实验管理API**文档 |
| [04-system-monitoring-api.md](../07-api-reference/04-system-monitoring-api.md) | **系统监控API**文档 |

#### 前端组件

| 文档 | 说明 |
|------|------|
| [component-library-overview.md](../08-frontend-components/component-library-overview.md) | **Vue组件库概览** |
| [layout-components.md](../08-frontend-components/layout-components.md) | 布局组件文档 |
| [device-control-components.md](../08-frontend-components/device-control-components.md) | 设备控制组件文档 |
| [data-visualization-components.md](../08-frontend-components/data-visualization-components.md) | **数据可视化组件**文档 |
| [composable-functions.md](../08-frontend-components/composable-functions.md) | **组合式函数**文档 |

#### 【新增】UI/UX设计规范

| 文档 | 说明 |
|------|------|
| [README.md](../20-ui-ux-design/README.md) | **UI/UX设计规范概述** |
| [design-principles.md](../20-ui-ux-design/design-principles.md) | **界面设计原则**：一致性、可用性、可访问性、反馈性 |
| [interaction-design.md](../20-ui-ux-design/interaction-design.md) | **交互设计规范**：操作流程、状态反馈、错误处理、确认机制 |
| [visual-design.md](../20-ui-ux-design/visual-design.md) | **视觉设计规范**：色彩体系、字体规范、间距规范、图标规范 |
| [component-design.md](../20-ui-ux-design/component-design.md) | **组件设计规范**：组件命名、组件结构、组件状态、组件文档 |
| [responsive-design.md](../20-ui-ux-design/responsive-design.md) | **响应式设计规范**：断点定义、布局适配、字体适配 |
| [accessibility-design.md](../20-ui-ux-design/accessibility-design.md) | **无障碍设计规范**：WCAG 2.2标准、键盘导航、屏幕阅读器支持 |

### 第四层级：工程实践层

#### 开发指南

| 文档 | 说明 |
|------|------|
| [development-environment-setup.md](../09-development-guide/development-environment-setup.md) | 开发环境搭建指南 |
| [code-standards.md](../09-development-guide/code-standards.md) | **代码编写规范** |
| [testing-guide.md](../09-development-guide/testing-guide.md) | 测试编写指南 |
| [debugging-tips.md](../09-development-guide/debugging-tips.md) | 调试技巧与工具 |
| [api-usage-guide.md](../09-development-guide/api-usage-guide.md) | API使用指南 |
| [api-fix-summary.md](../09-development-guide/api-fix-summary.md) | **API修复总结** |
| [version-control-standards.md](../09-development-guide/version-control-standards.md) | **版本管理规范** |
| [dependency-version-locking.md](../09-development-guide/dependency-version-locking.md) | **依赖版本锁定策略** |
| [TESTING_STANDARDS.md](../09-development-guide/TESTING_STANDARDS.md) | **测试标准规范** |

#### 部署运维

| 文档 | 说明 |
|------|------|
| [deployment-configuration.md](../10-deployment-operations/deployment-configuration.md) | 部署配置说明 |
| [packaging-release.md](../10-deployment-operations/packaging-release.md) | 打包与发布流程 |
| [monitoring-alerting.md](../10-deployment-operations/monitoring-alerting.md) | **系统监控与告警** |

#### 用户手册

| 文档 | 说明 |
|------|------|
| [quick-start.md](../11-user-manual/quick-start.md) | 系统启动、登录流程、界面布局介绍 |
| [functional-operations.md](../11-user-manual/functional-operations.md) | 设备控制、实验流程、数据分析、报告导出 |
| [faq.md](../11-user-manual/faq.md) | 常见问题解答 |

#### 开发者指南

| 文档 | 说明 |
|------|------|
| [module-development.md](../12-developer-guide/module-development.md) | 模块开发指南 |
| [api-extension.md](../12-developer-guide/api-extension.md) | API扩展指南 |
| [driver-development/](../12-developer-guide/driver-development/README.md) | **设备驱动开发详细指南** |
| [perf-optimization/](../12-developer-guide/perf-optimization/README.md) | **性能优化指南** |

#### 安全防护体系

| 文档 | 说明 |
|------|------|
| [README.md](../13-security-protection/README.md) | **安全防护体系概述** |
| [emergency-stop/](../13-security-protection/emergency-stop/README.md) | **急停机制设计**子文档 |
| [device-interlock/](../13-security-protection/device-interlock/README.md) | **设备互锁保护** |
| [exception-handling/](../13-security-protection/exception-handling/README.md) | **异常分级处理** |
| [hazardous-ops/](../13-security-protection/hazardous-ops/README.md) | **高危操作防护** |
| [limit-protection/](../13-security-protection/limit-protection/README.md) | **软件限位保护** |
| [security-protection-testing.md](../13-security-protection/security-protection-testing.md) | **安全防护测试** |

#### 多设备协同

| 文档 | 说明 |
|------|------|
| [README.md](../14-multi-device-coordination/README.md) | **多设备协同概述** |
| [coordination-testing/](../14-multi-device-coordination/coordination-testing/README.md) | 多设备协同测试 |
| [experiment-orchestration/](../14-multi-device-coordination/experiment-orchestration/README.md) | **自动化实验流程编排** |
| [interlock-protection/](../14-multi-device-coordination/interlock-protection/README.md) | 设备互锁保护 |
| [timing-sync/](../14-multi-device-coordination/timing-sync/README.md) | **时序同步机制** |

#### 科研实验能力

| 文档 | 说明 |
|------|------|
| [README.md](../15-research-capabilities/README.md) | **科研实验能力概述** |
| [data-security/](../15-research-capabilities/data-security/README.md) | **科研数据安全** |
| [experiment-lifecycle/](../15-research-capabilities/experiment-lifecycle/README.md) | **实验全生命周期管理** |
| [physics-analysis/](../15-research-capabilities/physics-analysis/README.md) | **物理分析算法** |
| [unattended-experiment/](../15-research-capabilities/unattended-experiment/README.md) | **长时程无人值守实验** |

#### 工程化基础设施

| 文档 | 说明 |
|------|------|
| [README.md](../16-engineering-infrastructure/README.md) | **工程化基础设施概述** |
| [unified-configuration-management.md](../16-engineering-infrastructure/unified-configuration-management.md) | **统一配置管理** |
| [global-exception-handling.md](../16-engineering-infrastructure/global-exception-handling.md) | **全局异常处理** |
| [structured-logging-system.md](../16-engineering-infrastructure/structured-logging-system.md) | **结构化日志体系** |
| [testing-framework.md](../16-engineering-infrastructure/testing-framework.md) | **测试体系** |

#### Agent开发规范

| 文档 | 说明 |
|------|------|
| [README.md](../17-agent-development-specs/README.md) | **Agent开发规范概述** |
| [architecture-constraint-specs.md](../17-agent-development-specs/architecture-constraint-specs.md) | **架构约束规范** |
| [code-template-library.md](../17-agent-development-specs/code-template-library.md) | **代码模板库** |
| [quality-gate-specs.md](../17-agent-development-specs/quality-gate-specs.md) | **质量门禁规范** |

#### 【新增】文档集维护规范

| 文档 | 说明 |
|------|------|
| [README.md](../21-document-maintenance/README.md) | **文档集维护规范概述** |
| [document-update-process.md](../21-document-maintenance/document-update-process.md) | **文档更新流程**：变更申请、内容编写、质量检查、发布流程 |
| [rag-optimization-specs.md](../21-document-maintenance/rag-optimization-specs.md) | **RAG检索优化规范**：元数据标注、检索标签、关联标注、内容拆分 |
| [agent-prompt-adaptation.md](../21-document-maintenance/agent-prompt-adaptation.md) | **Agent提示词适配规范**：指令格式、触发条件、执行步骤、输出标准 |
| [document-quality-gates.md](../21-document-maintenance/document-quality-gates.md) | **文档质量门禁**：完整性检查、准确性检查、可读性检查、一致性检查 |

### 第五层级：模板与附录层

#### 文档模板

| 文档 | 说明 |
|------|------|
| [api-template.md](../18-templates/api-template.md) | API文档模板 |
| [python-template.md](../18-templates/python-template.md) | Python代码模板 |
| [typescript-vue-template.md](../18-templates/typescript-vue-template.md) | TypeScript/Vue代码模板 |
| [security-constraint-template.md](../18-templates/security-constraint-template.md) | **安全约束模板** |
| [document-quality-checklist.md](../18-templates/document-quality-checklist.md) | **文档质量检查清单** |
| [document-version-management.md](../18-templates/document-version-management.md) | **文档版本管理规范** |

#### 附录

| 文档 | 说明 |
|------|------|
| [troubleshooting.md](../19-appendix/troubleshooting.md) | 常见问题故障排除指南 |
| [troubleshooting-picoammeter-page-fix.md](../19-appendix/troubleshooting-picoammeter-page-fix.md) | **微电流计页面修复**故障排除 |
| [glossary.md](../19-appendix/glossary.md) | **专业术语表** |
| [changelog.md](../19-appendix/changelog.md) | 项目更新日志 |

---

## 快速导航指南

### 按角色导航

#### 新手开发者
1. [项目背景与目标](../01-project-overview/project-background-goals.md) - 了解项目整体背景
2. [环境要求](../02-quick-start/environment-requirements.md) - 了解开发环境要求
3. [安装配置](../02-quick-start/installation-configuration.md) - 搭建开发环境
4. [快速入门](../11-user-manual/quick-start.md) - 运行第一个实验

#### 前端开发者
1. [前端架构](../03-system-architecture/frontend-arch/README.md) - 前端架构概览
2. [组件库概览](../08-frontend-components/component-library-overview.md) - **Vue组件库**文档
3. [布局组件](../08-frontend-components/layout-components.md) - 布局组件使用说明
4. [组合式函数](../08-frontend-components/composable-functions.md) - **组合式函数**封装
5. [UI/UX设计规范](../20-ui-ux-design/README.md) - **界面设计规范**

#### 后端开发者
1. [后端架构](../03-system-architecture/backend-architecture.md) - 后端架构概览
2. [设备控制API](../07-api-reference/01-device-control-api.md) - **REST API**文档
3. [硬件抽象层](../04-core-modules/hardware-abstraction-layer.md) - 设备驱动架构
4. [设备驱动开发指南](../12-developer-guide/device-driver-development-guide.md) - 驱动开发指南

#### 安全工程师
1. [安全防护体系概述](../13-security-protection/README.md) - 安全防护体系概览
2. [急停机制设计](../13-security-protection/emergency-stop-design.md) - **急停机制设计规范**
3. [软件限位保护](../13-security-protection/software-limit-protection.md) - **软件限位保护机制**
4. [安全防护测试](../13-security-protection/security-protection-testing.md) - 安全功能测试验证

#### 实验管理员
1. [实验全生命周期管理](../15-research-capabilities/experiment-lifecycle/README.md) - **实验元数据管理**
2. [长时程无人值守实验](../15-research-capabilities/long-term-unattended-experiment.md) - 无人值守实验配置
3. [科研数据安全](../15-research-capabilities/research-data-security.md) - 数据备份与恢复
4. [自动化实验流程编排](../14-multi-device-coordination/automated-experiment-orchestration.md) - **实验流程模板**

#### Agent开发者
1. [Agent开发规范概述](../17-agent-development-specs/README.md) - Agent开发规范概览
2. [架构约束规范](../17-agent-development-specs/architecture-constraint-specs.md) - **分层架构约束**
3. [代码模板库](../17-agent-development-specs/code-template-library.md) - 代码模板参考
4. [质量门禁规范](../17-agent-development-specs/quality-gate-specs.md) - 代码质量要求

#### UI/UX设计师
1. [UI/UX设计规范概述](../20-ui-ux-design/README.md) - 设计规范概览
2. [界面设计原则](../20-ui-ux-design/design-principles.md) - **设计原则**
3. [交互设计规范](../20-ui-ux-design/interaction-design.md) - **交互设计**
4. [视觉设计规范](../20-ui-ux-design/visual-design.md) - **视觉设计**
5. [无障碍设计规范](../20-ui-ux-design/accessibility-design.md) - **无障碍设计**

#### 文档维护者
1. [文档集维护规范概述](../21-document-maintenance/README.md) - 维护规范概览
2. [文档更新流程](../21-document-maintenance/document-update-process.md) - **更新流程**
3. [RAG检索优化规范](../21-document-maintenance/rag-optimization-specs.md) - **RAG优化**
4. [文档质量门禁](../21-document-maintenance/document-quality-gates.md) - **质量门禁**

#### 运维人员
1. [部署配置](../10-deployment-operations/deployment-configuration.md) - 部署流程
2. [打包发布](../10-deployment-operations/packaging-release.md) - 打包与发布流程
3. [监控告警](../10-deployment-operations/monitoring-alerting.md) - 监控系统配置

#### 最终用户
1. [快速入门](../11-user-manual/quick-start.md) - 快速上手
2. [功能操作](../11-user-manual/functional-operations.md) - 详细操作手册
3. [常见问题](../11-user-manual/faq.md) - 问题解答

### 按任务导航

| 任务 | 推荐文档 |
|------|----------|
| 搭建开发环境 | [安装配置](../02-quick-start/installation-configuration.md) |
| 理解系统架构 | [整体架构设计](../03-system-architecture/overall-architecture.md) |
| 开发新API | [设备控制API](../07-api-reference/01-device-control-api.md) |
| 开发新组件 | [组件库概览](../08-frontend-components/component-library-overview.md) |
| 集成新设备 | [设备驱动开发指南](../12-developer-guide/device-driver-development-guide.md) |
| 解决问题 | [故障排除](../19-appendix/troubleshooting.md) |
| 打包发布 | [打包发布](../10-deployment-operations/packaging-release.md) |
| 配置安全机制 | [安全防护体系](../13-security-protection/README.md) |
| 编排实验流程 | [自动化实验流程编排](../14-multi-device-coordination/automated-experiment-orchestration.md) |
| 数据分析处理 | [物理分析算法](../15-research-capabilities/physics-analysis-algorithms.md) |
| Agent代码生成 | [代码模板库](../17-agent-development-specs/code-template-library.md) |

---

## 文档阅读建议

### 阅读顺序

**首次阅读建议顺序**:

1. **项目概览** - 阅读 [技术文档](../../CAUC-SEP_技术文档.md) 的项目简介和系统架构章节
2. **环境搭建** - 按照 [开发者指南](../../DEVELOPER_GUIDE.md) 搭建开发环境
3. **功能熟悉** - 运行项目，熟悉各功能模块
4. **深入理解** - 根据开发方向，深入阅读对应专题文档

### 文档约定

本文档集遵循以下约定：

- **代码块**: 使用语法高亮，标注语言类型
- **文件路径**: 使用相对路径，便于定位
- **版本标记**: 重要变更标注版本号
- **状态标记**: 使用 `[已实现]`、`[进行中]`、`[计划中]` 标注功能状态

### 贡献指南

如需完善文档，请参考：

1. 遵循现有文档结构和格式
2. 更新 [CHANGELOG.md](./CHANGELOG.md) 记录变更
3. 确保代码示例可运行
4. 保持中英文术语一致性

---

## 版本信息

| 项目 | 版本 |
|------|------|
| 文档集版本 | v4.4.0 |
| 应用版本 | v4.2.0 |
| **Python 版本** | 3.13.2 |
| **Node.js 版本** | 22.14.0 LTS |
| **TypeScript 版本** | 5.8.x |
| 最后更新 | 2026-03-28 |
| 维护团队 | CAUC-SEP 开发团队 |

### 文档集版本历史

| 版本 | 日期 | 说明 |
|------|------|------|
| v4.4.0 | 2026-03-28 | 新增UI/UX设计规范模块、文档集维护规范模块，优化文档分类层级结构 |
| v4.3.0 | 2026-03-28 | 文档结构优化：文件夹和文件命名标准化为英文，拆分大文件 |
| v4.2.0 | 2026-03-27 | 新增安全防护体系、多设备协同、科研实验能力、工程化基础设施、Agent开发规范五大模块文档 |
| v4.1.0 | 2026-03-17 | 前端兼容性修复与API调用优化：**Vue 3.5 + Element Plus**兼容性修复、API响应处理修复 |
| v4.0.0 | 2026-03-15 | 文档集重构，建立模块化结构 |

---

## 联系与反馈

- **问题反馈**: 请通过项目 Issue 提交
- **文档建议**: 欢迎提交 Pull Request
- **技术支持**: 参考 [故障排除](../../troubleshooting.md) 或联系开发团队

---

## 关联上下文
→ 关联：文档更新日志-CHANGELOG.md
→ 关联：文档阅读指南-document-reading-guide.md
→ 关联：项目更新日志-../19-appendix/changelog.md

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v4.4.0 | 2026-03-28 | Agent | 新增UI/UX设计规范模块、文档集维护规范模块，优化文档分类层级结构 |
| v4.3.0 | 2026-03-28 | Agent | 文档结构优化：文件夹和文件命名标准化为英文，拆分大文件 |
| v4.2.0 | 2026-03-27 | Agent | 新增安全防护体系、多设备协同、科研实验能力、工程化基础设施、Agent开发规范五大模块文档 |
| v4.1.0 | 2026-03-17 | Agent | 前端兼容性修复与API调用优化：Vue 3.5 + Element Plus兼容性修复、API响应处理修复 |
| v4.0.0 | 2026-03-15 | Agent | 文档集重构，建立模块化结构 |
