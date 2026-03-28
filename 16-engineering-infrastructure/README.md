# 工程化基础设施

<!--
文件名: README.md
路径: docs/technical-docs/16-engineering-infrastructure/README.md
功能: CAUC-SEP项目工程化基础设施模块索引，涵盖统一配置管理、结构化日志、全局异常处理、测试体系
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
最后更新: 2026-03-28
-->

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#工程化基础设施 #模块索引 #配置管理 #日志体系 #异常处理 #测试体系
- 关联模块：[统一配置管理](./unified-configuration-management.md)、[结构化日志体系](./structured-logging-system.md)、[全局异常处理](./global-exception-handling.md)、[测试体系](./testing-framework.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 模块概述

工程化基础设施模块为CAUC-SEP项目提供底层支撑能力，涵盖**统一配置管理**、**结构化日志体系**、**全局异常处理**、**测试体系**四大核心模块，确保项目的可维护性、可观测性、稳定性、质量保障。

### 核心能力

| 模块 | 核心能力 | 技术选型 |
|------|---------|---------|
| **统一配置管理** | 类型安全、环境隔离、敏感信息保护、配置验证 | **Pydantic Settings** |
| **结构化日志体系** | 分级管理、JSON格式、敏感信息脱敏、审计日志 | **Loguru** |
| **全局异常处理** | 统一错误码、分级处理、上下文记录、安全兜底 | **FastAPI中间件** |
| **测试体系** | 分层测试、覆盖率保障、自动化执行、质量门禁 | **pytest** + **Playwright** |

**核心接口索引**：
| 模块 | 核心接口/类 | 用途 |
|------|------------|------|
| **统一配置管理** | `AppConfig`、`DatabaseConfig`、`LogConfig` | 配置模型定义 |
| **结构化日志体系** | `get_logger()`、`setup_logger()` | 日志记录器获取与初始化 |
| **全局异常处理** | `BaseAppException`、`ErrorCode` | 异常基类与错误码定义 |
| **测试体系** | `pytest`、`TestClient`、`Playwright` | 测试框架与工具 |

---

## 模块索引

### 1. [统一配置管理](./unified-configuration-management.md)

**核心内容**：
- **Pydantic Settings配置模型**：类型安全、自动验证、环境变量集成
- **环境变量管理规范**：命名规范、优先级、配置示例
- **配置文件结构**：YAML/JSON格式、多环境配置、加载流程
- **配置热更新**：非敏感配置动态更新、API接口

**关键配置项**：
| 配置类型 | 配置模型 | 核心配置项 |
|---------|---------|-----------|
| **数据库配置** | `DatabaseConfig` | `db_path`、`pool_size`、`journal_mode`、`synchronous_mode` |
| **日志配置** | `LogConfig` | `level`、`log_dir`、`rotation`、`retention`、`enable_desensitization` |
| **设备配置** | `DeviceConfig` | `modbus_port`、`modbus_baudrate`、`connection_timeout`、`max_retries` |
| **安全配置** | `SecurityConfig` | `secret_key`、`api_key`、`token_expire`、`max_login_attempts` |

**环境变量前缀**：`CAUC_SEP_`

**示例**：
```bash
# 数据库配置
CAUC_SEP_DATABASE__DB_PATH=data/cauc_sep.db
CAUC_SEP_DATABASE__JOURNAL_MODE=WAL

# 日志配置
CAUC_SEP_LOG__LEVEL=INFO
CAUC_SEP_LOG__ENABLE_DESENSITIZATION=true

# 设备配置
CAUC_SEP_DEVICE__MODBUS_PORT=COM3
CAUC_SEP_DEVICE__CONNECTION_TIMEOUT=5000
```

---

### 2. [结构化日志体系](./structured-logging-system.md)

**核心内容**：
- **日志分级规范**：**DEBUG**/**INFO**/**WARNING**/**ERROR**/**CRITICAL**五级分类
- **JSON格式规范**：标准字段定义、格式化器实现
- **敏感信息脱敏**：脱敏字段定义、脱敏器实现、过滤器集成
- **日志存储归档**：存储目录结构、轮转配置、归档策略

**日志级别使用场景**：
| 级别 | 使用场景 | 示例 |
|------|---------|------|
| **DEBUG** | 调试信息，详细的程序运行状态 | 变量值、函数调用、性能分析 |
| **INFO** | 正常业务流程日志 | 请求处理、设备连接、实验开始/结束 |
| **WARNING** | 潜在问题，不影响业务运行 | 配置缺失、重试成功、资源接近上限 |
| **ERROR** | 业务错误，影响单个请求/操作 | 参数校验失败、设备通信失败、数据库操作失败 |
| **CRITICAL** | 严重错误，影响系统稳定性 | 未捕获异常、数据库连接失败、急停执行失败 |

**脱敏规则**：
| 字段类型 | 脱敏规则 | 示例 |
|---------|---------|------|
| **密码** | 完全隐藏 | `password: "***"` |
| **API密钥** | 保留前4位 | `api_key: "sk-a****"` |
| **手机号** | 保留前3后4位 | `phone: "138****1234"` |
| **Token** | 保留前8位 | `token: "eyJhbGci****"` |

---

### 3. [全局异常处理](./global-exception-handling.md)

**核心内容**：
- **异常分类体系**：业务异常、系统异常、设备异常、验证异常
- **统一错误码体系**：错误码范围定义、错误码分配规范
- **异常处理器实现**：全局异常处理器、设备异常处理器、验证异常处理器
- **异常上下文记录**：请求上下文、设备上下文、操作上下文

**错误码范围**：
| 错误码范围 | 异常类型 | 说明 |
|-----------|---------|------|
| **0** | 成功 | 操作成功 |
| **1000-1999** | **验证异常** | 参数校验失败、格式错误 |
| **2000-2999** | **业务异常** | 业务逻辑错误、状态异常 |
| **3000-3999** | **设备异常** | 设备通信失败、设备报警、设备忙 |
| **4000-4999** | **系统异常** | 数据库错误、文件错误、网络错误 |
| **5000-5999** | **安全异常** | 认证失败、授权失败、权限不足 |

**异常处理流程**：
```
异常抛出 → 全局异常处理器捕获 → 错误码映射 → 上下文记录 → 统一响应返回
```

---

### 4. [测试体系](./testing-framework.md)

**核心内容**：
- **单元测试规范**：测试框架、命名规范、AAA模式、测试夹具
- **集成测试规范**：测试范围、测试策略、环境隔离
- **E2E测试规范**：测试框架、测试场景、测试流程
- **测试覆盖率要求**：覆盖率目标、覆盖率配置、覆盖率报告
- **质量门禁配置**：pre-commit配置、CI检查配置、质量门禁规则

**测试金字塔**：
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

**覆盖率要求**：
| 模块类型 | 覆盖率要求 | 说明 |
|---------|-----------|------|
| **核心业务模块** | ≥80% | 设备控制、实验管理、数据处理 |
| **工具模块** | ≥70% | 计算工具、格式转换、验证器 |
| **API模块** | ≥60% | 路由定义、请求处理 |
| **配置模块** | ≥50% | 配置加载、验证 |
| **驱动模块** | ≥40% | 硬件驱动（依赖硬件环境） |

**快速启动命令索引**：
| 功能 | 命令 | 说明 |
|------|------|------|
| 获取配置 | `get_config()` | 获取全局配置对象 |
| 获取日志器 | `get_logger(__name__)` | 获取模块日志记录器 |
| 运行单元测试 | `pytest tests/unit -v` | 执行单元测试 |
| 运行覆盖率测试 | `pytest --cov=backend --cov-report=html` | 生成覆盖率报告 |

---

## 技术架构图

```mermaid
graph TB
    subgraph 工程化基础设施
        A[统一配置管理<br/>Pydantic Settings]
        B[结构化日志体系<br/>Loguru]
        C[全局异常处理<br/>FastAPI中间件]
        D[测试体系<br/>pytest + Playwright]
    end
    
    subgraph 应用层
        E[API层]
        F[服务层]
        G[驱动层]
    end
    
    A --> E
    A --> F
    A --> G
    
    B --> E
    B --> F
    B --> G
    
    C --> E
    C --> F
    C --> G
    
    D --> E
    D --> F
    D --> G
    
    subgraph 外部依赖
        H[SQLite数据库]
        I[Modbus设备]
        J[日志系统]
    end
    
    F --> H
    G --> I
    B --> J
```

---

## 快速开始

### 1. 配置管理

```python
from backend.core.config import get_config

# 获取配置
config = get_config()

# 访问配置项
print(config.app_name)
print(config.database.db_path)
print(config.log.level)
print(config.device.modbus_port)
```

### 2. 日志记录

```python
from backend.core.logger import get_logger

logger = get_logger(__name__)

# 记录日志
logger.info("设备连接成功", extra={"device_name": "motor_x", "port": "COM3"})
logger.error("设备通信失败", extra={"device_name": "motor_x", "error": str(e)}, exc_info=True)
```

### 3. 异常处理

```python
from backend.core.exception.errors import DeviceNotConnectedException

# 抛出异常
if not device.is_connected():
    raise DeviceNotConnectedException(
        device_name="motor_x",
        message="设备未连接，请先执行连接操作"
    )
```

### 4. 运行测试

```bash
# 运行单元测试
pytest tests/unit -v

# 运行集成测试
pytest tests/integration -v

# 运行覆盖率测试
pytest tests/unit --cov=backend --cov-report=html
```

---

## 相关文档链接

- [后端开发规范](../03-后端开发规范/README.md)
- [安全开发规范](../15-安全开发规范/README.md)
- [API接口规范](../05-API接口规范/README.md)

---

## 文档维护

- **文档负责人**：Agent
- **创建日期**：2026-03-27
- **最后更新时间**：2026-03-28
- **更新日志**：
  - v2.0.0 (2026-03-28)：重构文档结构，增加元数据块、检索标签、关联上下文
  - v1.0.0 (2026-03-27)：初始版本，创建工程化基础设施模块索引

---

## 关联上下文
→ 关联：[统一配置管理](./unified-configuration-management.md) - 配置模型定义与使用
→ 关联：[结构化日志体系](./structured-logging-system.md) - 日志记录规范与最佳实践
→ 关联：[全局异常处理](./global-exception-handling.md) - 异常处理流程与错误码体系
→ 关联：[测试体系](./testing-framework.md) - 测试规范与质量门禁配置
