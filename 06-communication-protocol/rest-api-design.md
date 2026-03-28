<!--

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#通信协议 #RESTfulAPI #API设计 #统一响应格式 #业务错误码 #JWT认证 #反模式示例
- 关联模块：[Modbus协议](./modbus-protocol.md)、[WebSocket协议](./websocket/README.md)、API参考、前端架构、后端架构
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

@file REST-API设计.md
@path docs/technical-docs/06-通信协议/REST-API设计.md
@description CAUC-SEP自旋电子器件实验平台REST API设计规范文档，定义统一响应格式、业务错误码体系、RESTful设计规范及反模式示例
@author CAUC-SEP Team
@date 2026-03-28
@version v2.0
@dependencies FastAPI 0.109+, Pydantic 2.5+
@safety 所有设备控制接口必须包含参数校验与安全兜底逻辑
-->

# CAUC-SEP REST API 设计规范

**版本**: v2.0
**创建日期**: 2026-03-15
**最后更新**: 2026-03-28
**适用范围**: CAUC-SEP后端API
**文档状态**: 正式发布

---

## 目录

1. [概述](#概述)
2. [API设计原则](#api设计原则)
3. [统一API版本前缀规范](#统一api版本前缀规范)
4. [统一响应格式规范](#统一响应格式规范)
5. [统一业务错误码规范](#统一业务错误码规范)
6. [RESTful设计规范](#restful设计规范)
7. [API设计反模式示例](#api设计反模式示例)
8. [认证授权机制](#认证授权机制)
9. [速率限制策略](#速率限制策略)
10. [请求参数验证](#请求参数验证)
11. [API接口示例](#api接口示例)
12. [故障排除指南](#故障排除指南)
13. [附录](#附录)

---

## 概述

CAUC-SEP自旋电子器件实验平台采用RESTful API设计风格，提供设备控制、数据管理、用户认证等接口。本文档定义API设计原则、统一响应格式、业务错误码体系、RESTful规范及反模式示例。

### 设计目标

| 目标 | 说明 |
|------|------|
| 一致性 | 所有接口遵循统一的设计规范 |
| 可预测性 | 接口行为符合开发者直觉 |
| 安全性 | 完整的认证授权与参数校验 |
| 可维护性 | 清晰的错误码与详细的文档 |
| 向后兼容 | 版本管理确保API稳定性 |

### API特点

- **RESTful风格**: 严格遵循REST架构约束
- **统一响应格式**: 标准化的`code/message/data`响应结构
- **完善错误码体系**: 分层设计的业务错误码
- **JWT认证**: 安全的令牌认证机制
- **速率限制**: 防止API滥用
- **版本管理**: 支持多版本共存

---

## API设计原则

### RESTful核心约束

| 约束 | 说明 | 实现要求 |
|------|------|----------|
| 资源导向 | URL表示资源，HTTP方法表示操作 | 所有URL使用名词，禁止动词 |
| 无状态 | 每个请求包含所有必要信息 | 禁止服务端Session存储 |
| 统一接口 | 标准化的资源操作方式 | 遵循HTTP方法语义 |
| 分层系统 | 支持中间层代理和缓存 | 合理使用缓存控制头 |
| 按需代码 | 可选的代码传输 | 不适用 |

### 设计原则清单

```markdown
[ ] URL使用名词复数形式
[ ] HTTP方法语义正确
[ ] 响应格式统一
[ ] 错误码语义明确
[ ] 版本前缀完整
[ ] 认证机制完善
[ ] 参数校验严格
[ ] 文档更新及时
```

---

## 统一API版本前缀规范

### 版本前缀强制要求

**所有API接口必须使用`/api/v1/`版本前缀，禁止无版本号的接口新增。**

### 基础URL结构

```
{协议}://{域名}:{端口}/api/v{主版本号}/{资源路径}
```

**示例**:

```
http://localhost:8000/api/v1/devices
http://localhost:8000/api/v1/motor/status
http://localhost:8000/api/v1/experiments
```

### 版本前缀规范表

| 规范项 | 要求 | 正确示例 | 错误示例 |
|--------|------|----------|----------|
| 版本格式 | `/api/v{N}/` | `/api/v1/` | `/api/1/`, `/v1/` |
| 版本号 | 从1开始递增 | `v1`, `v2` | `v1.0`, `v1.1` |
| 路径位置 | 紧跟域名端口后 | `/api/v1/devices` | `/devices/api/v1` |
| 必须性 | 所有接口必须包含 | - | `/devices` |

### 版本兼容性规则

| 变更类型 | 版本要求 | 说明 |
|----------|----------|------|
| 新增接口 | 同主版本 | 向后兼容 |
| 新增响应字段 | 同主版本 | 向后兼容 |
| 新增可选参数 | 同主版本 | 向后兼容 |
| 修改接口行为 | 新主版本 | 破坏性变更 |
| 删除接口 | 新主版本 | 破坏性变更 |
| 修改参数类型 | 新主版本 | 破坏性变更 |

### 版本生命周期

| 阶段 | 持续时间 | 响应头标识 | 说明 |
|------|----------|------------|------|
| Current | - | - | 当前活跃版本 |
| Deprecated | 6个月 | `Deprecation: true` | 已弃用但仍可用 |
| Sunset | - | `Sunset: {日期}` | 已下线，不可用 |

**弃用响应头示例**:

```http
HTTP/1.1 200 OK
Deprecation: true
Sunset: Sat, 01 Sep 2026 00:00:00 GMT
Link: </api/v2/devices>; rel="successor-version"
```

---

## 统一响应格式规范

### 响应结构定义

所有API响应必须使用统一的`code/message/data`结构：

```typescript
/**
 * 统一API响应结构
 */
interface IAPIResponse<T = unknown> {
  /** 业务状态码，0表示成功，非0表示失败 */
  code: number;
  /** 人类可读的消息，用于前端展示 */
  message: string;
  /** 响应数据，成功时返回业务数据，失败时可为null或错误详情 */
  data: T | null;
  /** 可选：分页信息，仅列表接口返回 */
  pagination?: IPagination;
  /** 可选：请求追踪ID，用于日志关联 */
  trace_id?: string;
}

/**
 * 分页信息结构
 */
interface IPagination {
  /** 当前页码，从1开始 */
  page: number;
  /** 每页数量 */
  page_size: number;
  /** 总记录数 */
  total: number;
  /** 总页数 */
  total_pages: number;
}
```

### 成功响应格式

#### 单个资源查询

```json
{
  "code": 0,
  "message": "查询成功",
  "data": {
    "id": "stepper_01",
    "type": "stepper",
    "status": "ready",
    "position_mm": 10.5,
    "connected": true
  },
  "trace_id": "req_20260328_001"
}
```

#### 资源列表查询

```json
{
  "code": 0,
  "message": "查询成功",
  "data": [
    {
      "id": "stepper_01",
      "type": "stepper",
      "status": "ready"
    },
    {
      "id": "temp_01",
      "type": "temperature",
      "status": "connected"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 100,
    "total_pages": 5
  },
  "trace_id": "req_20260328_002"
}
```

#### 创建资源成功

```json
{
  "code": 0,
  "message": "创建成功",
  "data": {
    "id": 123,
    "name": "新实验",
    "created_at": "2026-03-28T10:30:00Z"
  },
  "trace_id": "req_20260328_003"
}
```

#### 更新资源成功

```json
{
  "code": 0,
  "message": "更新成功",
  "data": {
    "id": 123,
    "name": "更新后的实验",
    "updated_at": "2026-03-28T10:35:00Z"
  },
  "trace_id": "req_20260328_004"
}
```

#### 删除资源成功

```json
{
  "code": 0,
  "message": "删除成功",
  "data": null,
  "trace_id": "req_20260328_005"
}
```

#### 操作执行成功（无返回数据）

```json
{
  "code": 0,
  "message": "操作执行成功",
  "data": null,
  "trace_id": "req_20260328_006"
}
```

### 错误响应格式

#### 业务错误响应

```json
{
  "code": 10001,
  "message": "设备未连接",
  "data": {
    "error_detail": "请先连接设备后再执行操作",
    "device_id": "stepper_01",
    "suggestion": "调用 POST /api/v1/devices/stepper_01/connect 接口连接设备"
  },
  "trace_id": "req_20260328_007"
}
```

#### 参数校验错误响应

```json
{
  "code": 20001,
  "message": "参数验证失败",
  "data": {
    "error_detail": "请求参数不符合要求",
    "fields": [
      {
        "field": "position",
        "message": "位置值超出范围，有效范围: -50000 ~ 50000",
        "value": 100000,
        "constraint": "min=-50000, max=50000"
      },
      {
        "field": "velocity",
        "message": "速度值不能为空",
        "value": null,
        "constraint": "required"
      }
    ]
  },
  "trace_id": "req_20260328_008"
}
```

#### 认证错误响应

```json
{
  "code": 30001,
  "message": "认证失败",
  "data": {
    "error_detail": "令牌已过期",
    "expired_at": "2026-03-28T09:00:00Z",
    "suggestion": "请使用刷新令牌获取新的访问令牌"
  },
  "trace_id": "req_20260328_009"
}
```

#### 系统错误响应

```json
{
  "code": 50001,
  "message": "服务器内部错误",
  "data": {
    "error_detail": "数据库连接失败",
    "suggestion": "请稍后重试，若问题持续请联系管理员"
  },
  "trace_id": "req_20260328_010"
}
```

### 响应字段说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `code` | number | 是 | 业务状态码，0表示成功，非0表示失败 |
| `message` | string | 是 | 人类可读的消息，用于前端展示 |
| `data` | T \| null | 是 | 响应数据，成功时返回业务数据，失败时返回错误详情或null |
| `pagination` | object | 否 | 分页信息，仅列表接口返回 |
| `trace_id` | string | 否 | 请求追踪ID，用于日志关联与问题排查 |

### 响应码规则

| code值 | 含义 | 说明 |
|--------|------|------|
| 0 | 成功 | 操作成功完成 |
| 1xxxx | 设备相关错误 | 设备通信、控制、状态相关错误 |
| 2xxxx | 参数相关错误 | 参数校验、格式、类型相关错误 |
| 3xxxx | 认证授权错误 | 认证、权限、令牌相关错误 |
| 4xxxx | 业务逻辑错误 | 业务规则、状态冲突相关错误 |
| 5xxxx | 系统错误 | 服务器、数据库、网络相关错误 |

### Python实现示例

```python
from typing import Generic, TypeVar, Optional, List, Any
from pydantic import BaseModel, Field

T = TypeVar("T")


class PaginationInfo(BaseModel):
    """分页信息模型。"""

    page: int = Field(..., ge=1, description="当前页码")
    page_size: int = Field(..., ge=1, le=100, description="每页数量")
    total: int = Field(..., ge=0, description="总记录数")
    total_pages: int = Field(..., ge=0, description="总页数")


class APIResponse(BaseModel, Generic[T]):
    """
    统一API响应模型。

    所有API接口必须使用此模型包装响应数据，
    确保响应格式统一，便于前端统一处理。
    """

    code: int = Field(..., description="业务状态码，0表示成功")
    message: str = Field(..., description="响应消息")
    data: Optional[T] = Field(default=None, description="响应数据")
    pagination: Optional[PaginationInfo] = Field(default=None, description="分页信息")
    trace_id: Optional[str] = Field(default=None, description="请求追踪ID")

    @classmethod
    def success(
        cls,
        data: T,
        message: str = "操作成功",
        pagination: Optional[PaginationInfo] = None,
        trace_id: Optional[str] = None,
    ) -> "APIResponse[T]":
        """
        创建成功响应。

        Args:
            data: 响应数据
            message: 响应消息
            pagination: 分页信息
            trace_id: 请求追踪ID

        Returns:
            APIResponse: 统一响应模型实例
        """
        return cls(
            code=0,
            message=message,
            data=data,
            pagination=pagination,
            trace_id=trace_id,
        )

    @classmethod
    def error(
        cls,
        code: int,
        message: str,
        data: Optional[Any] = None,
        trace_id: Optional[str] = None,
    ) -> "APIResponse":
        """
        创建错误响应。

        Args:
            code: 错误码
            message: 错误消息
            data: 错误详情
            trace_id: 请求追踪ID

        Returns:
            APIResponse: 统一响应模型实例
        """
        return cls(
            code=code,
            message=message,
            data=data,
            trace_id=trace_id,
        )


class FieldError(BaseModel):
    """字段错误详情。"""

    field: str = Field(..., description="错误字段名")
    message: str = Field(..., description="错误消息")
    value: Any = Field(default=None, description="错误值")
    constraint: Optional[str] = Field(default=None, description="约束条件")


class ValidationErrorData(BaseModel):
    """参数校验错误数据。"""

    error_detail: str = Field(..., description="错误详情")
    fields: List[FieldError] = Field(default_factory=list, description="字段错误列表")
```

---

## 统一业务错误码规范

### 错误码设计原则

1. **分层设计**: 错误码按模块分层，便于定位问题
2. **语义明确**: 错误码与错误信息一一对应
3. **可扩展性**: 预留足够的编码空间
4. **国际化支持**: 错误消息支持多语言

### 错误码编码规则

```
错误码格式: XXYYZ
  XX: 模块编码 (01-99)
  YY: 错误类型编码 (01-99)
  Z: 具体错误序号 (1-9)
```

### 完整错误码体系

#### 0xxxx - 成功状态码

| 错误码 | 错误标识 | HTTP状态码 | 说明 |
|--------|----------|------------|------|
| 0 | SUCCESS | 200 | 操作成功 |

#### 1xxxx - 设备相关错误码

| 错误码 | 错误标识 | HTTP状态码 | 说明 | 建议处理方式 |
|--------|----------|------------|------|--------------|
| 10001 | DEVICE_NOT_FOUND | 404 | 设备不存在 | 检查设备ID是否正确 |
| 10002 | DEVICE_NOT_CONNECTED | 400 | 设备未连接 | 先调用连接接口 |
| 10003 | DEVICE_ALREADY_CONNECTED | 409 | 设备已连接 | 无需重复连接 |
| 10004 | DEVICE_BUSY | 409 | 设备忙碌中 | 等待当前操作完成 |
| 10005 | DEVICE_ALARM | 500 | 设备报警 | 查看报警代码并处理 |
| 10006 | DEVICE_TIMEOUT | 504 | 设备响应超时 | 检查通信线路 |
| 10007 | DEVICE_COMMUNICATION_ERROR | 500 | 设备通信错误 | 检查串口连接 |
| 10008 | DEVICE_NOT_SUPPORTED | 400 | 不支持的设备类型 | 检查设备类型配置 |
| 10009 | DEVICE_INIT_FAILED | 500 | 设备初始化失败 | 检查设备参数配置 |
| 10010 | DEVICE_DISCONNECT_FAILED | 500 | 设备断开失败 | 强制断开后重试 |

#### 11xxx - 电机控制错误码

| 错误码 | 错误标识 | HTTP状态码 | 说明 | 建议处理方式 |
|--------|----------|------------|------|--------------|
| 11001 | MOTOR_SOFT_LIMIT_EXCEEDED | 400 | 软件限位超出 | 检查目标位置是否在限位范围内 |
| 11002 | MOTOR_HARD_LIMIT_TRIGGERED | 400 | 硬件限位触发 | 执行回零操作 |
| 11003 | MOTOR_ALARM_ACTIVE | 400 | 电机处于报警状态 | 先清除报警 |
| 11004 | MOTOR_NOT_ENABLED | 400 | 电机未使能 | 先使能电机 |
| 11005 | MOTOR_MOVING | 409 | 电机正在运动中 | 等待运动完成或停止 |
| 11006 | MOTOR_HOME_FAILED | 500 | 回零失败 | 检查限位开关 |
| 11007 | MOTOR_POSITION_INVALID | 400 | 位置值无效 | 检查位置参数 |
| 11008 | MOTOR_VELOCITY_INVALID | 400 | 速度值无效 | 检查速度参数 |
| 11009 | MOTOR_PR_PATH_NOT_FOUND | 404 | PR路径不存在 | 检查路径编号 |
| 11010 | MOTOR_PR_PATH_INVALID | 400 | PR路径参数无效 | 检查路径配置 |

#### 12xxx - 磁场控制错误码

| 错误码 | 错误标识 | HTTP状态码 | 说明 | 建议处理方式 |
|--------|----------|------------|------|--------------|
| 12001 | FIELD_OUT_OF_RANGE | 400 | 磁场值超出范围 | 检查目标磁场值 |
| 12002 | FIELD_RAMP_FAILED | 500 | 磁场爬升失败 | 检查电源状态 |
| 12003 | FIELD_STABILITY_ERROR | 500 | 磁场稳定性异常 | 等待磁场稳定 |
| 12004 | FIELD_CONTROLLER_ALARM | 500 | 磁场控制器报警 | 查看报警信息 |

#### 13xxx - 温度控制错误码

| 错误码 | 错误标识 | HTTP状态码 | 说明 | 建议处理方式 |
|--------|----------|------------|------|--------------|
| 13001 | TEMPERATURE_OUT_OF_RANGE | 400 | 温度值超出范围 | 检查目标温度值 |
| 13002 | TEMPERATURE_SENSOR_ERROR | 500 | 温度传感器错误 | 检查传感器连接 |
| 13003 | TEMPERATURE_CONTROLLER_ALARM | 500 | 温度控制器报警 | 查看报警信息 |
| 13004 | TEMPERATURE_STABILITY_ERROR | 500 | 温度稳定性异常 | 等待温度稳定 |

#### 2xxxx - 参数相关错误码

| 错误码 | 错误标识 | HTTP状态码 | 说明 | 建议处理方式 |
|--------|----------|------------|------|--------------|
| 20001 | VALIDATION_ERROR | 400 | 参数验证失败 | 检查参数格式和范围 |
| 20002 | INVALID_JSON | 400 | JSON格式错误 | 检查请求体格式 |
| 20003 | MISSING_PARAMETER | 400 | 缺少必要参数 | 补充必填参数 |
| 20004 | INVALID_PARAMETER_TYPE | 400 | 参数类型错误 | 检查参数类型 |
| 20005 | PARAMETER_OUT_OF_RANGE | 400 | 参数值超出范围 | 检查参数范围 |
| 20006 | INVALID_ENUM_VALUE | 400 | 枚举值无效 | 检查枚举值 |
| 20007 | DUPLICATE_PARAMETER | 400 | 重复参数 | 检查参数唯一性 |
| 20008 | INVALID_DATE_FORMAT | 400 | 日期格式错误 | 使用ISO 8601格式 |

#### 3xxxx - 认证授权错误码

| 错误码 | 错误标识 | HTTP状态码 | 说明 | 建议处理方式 |
|--------|----------|------------|------|--------------|
| 30001 | UNAUTHORIZED | 401 | 未认证 | 先登录获取令牌 |
| 30002 | TOKEN_EXPIRED | 401 | 令牌已过期 | 使用刷新令牌 |
| 30003 | TOKEN_INVALID | 401 | 令牌无效 | 重新登录 |
| 30004 | TOKEN_REVOKED | 401 | 令牌已撤销 | 重新登录 |
| 30005 | PERMISSION_DENIED | 403 | 权限不足 | 联系管理员 |
| 30006 | ROLE_INSUFFICIENT | 403 | 角色权限不足 | 联系管理员 |
| 30007 | LOGIN_FAILED | 401 | 登录失败 | 检查用户名密码 |
| 30008 | ACCOUNT_LOCKED | 403 | 账户已锁定 | 联系管理员 |
| 30009 | PASSWORD_EXPIRED | 401 | 密码已过期 | 修改密码 |
| 30010 | REFRESH_TOKEN_INVALID | 401 | 刷新令牌无效 | 重新登录 |

#### 4xxxx - 业务逻辑错误码

| 错误码 | 错误标识 | HTTP状态码 | 说明 | 建议处理方式 |
|--------|----------|------------|------|--------------|
| 40001 | RESOURCE_NOT_FOUND | 404 | 资源不存在 | 检查资源ID |
| 40002 | RESOURCE_ALREADY_EXISTS | 409 | 资源已存在 | 使用其他标识 |
| 40003 | RESOURCE_CONFLICT | 409 | 资源冲突 | 解决冲突后重试 |
| 40004 | INVALID_STATE | 400 | 状态无效 | 检查当前状态 |
| 40005 | OPERATION_NOT_ALLOWED | 403 | 操作不允许 | 检查操作条件 |

#### 41xxx - 实验相关错误码

| 错误码 | 错误标识 | HTTP状态码 | 说明 | 建议处理方式 |
|--------|----------|------------|------|--------------|
| 41001 | EXPERIMENT_NOT_FOUND | 404 | 实验不存在 | 检查实验ID |
| 41002 | EXPERIMENT_RUNNING | 409 | 实验正在运行 | 等待完成或停止 |
| 41003 | EXPERIMENT_COMPLETED | 409 | 实验已完成 | 无法修改已完成实验 |
| 41004 | EXPERIMENT_FAILED | 500 | 实验执行失败 | 查看错误日志 |
| 41005 | EXPERIMENT_PAUSED | 409 | 实验已暂停 | 恢复或终止实验 |
| 41006 | EXPERIMENT_DATA_NOT_FOUND | 404 | 实验数据不存在 | 检查数据ID |
| 41007 | EXPERIMENT_EXPORT_FAILED | 500 | 实验数据导出失败 | 检查存储空间 |

#### 5xxxx - 系统错误码

| 错误码 | 错误标识 | HTTP状态码 | 说明 | 建议处理方式 |
|--------|----------|------------|------|--------------|
| 50001 | INTERNAL_ERROR | 500 | 内部服务器错误 | 稍后重试或联系管理员 |
| 50002 | DATABASE_ERROR | 500 | 数据库错误 | 稍后重试 |
| 50003 | SERVICE_UNAVAILABLE | 503 | 服务不可用 | 稍后重试 |
| 50004 | EXTERNAL_SERVICE_ERROR | 502 | 外部服务错误 | 稍后重试 |
| 50005 | CONFIGURATION_ERROR | 500 | 配置错误 | 联系管理员 |

#### 6xxxx - 速率限制错误码

| 错误码 | 错误标识 | HTTP状态码 | 说明 | 建议处理方式 |
|--------|----------|------------|------|--------------|
| 60001 | RATE_LIMIT_EXCEEDED | 429 | 请求过于频繁 | 稍后重试 |
| 60002 | RATE_LIMIT_BLOCKED | 429 | 已被临时阻止 | 等待解封 |

### 错误码Python定义

```python
from enum import IntEnum


class ErrorCode(IntEnum):
    """
    业务错误码枚举。

    所有错误码必须在此定义，确保全局唯一性。
    错误码按模块分层，便于定位问题。
    """

    # === 成功状态码 ===
    SUCCESS = 0

    # === 1xxxx 设备相关错误码 ===
    DEVICE_NOT_FOUND = 10001
    DEVICE_NOT_CONNECTED = 10002
    DEVICE_ALREADY_CONNECTED = 10003
    DEVICE_BUSY = 10004
    DEVICE_ALARM = 10005
    DEVICE_TIMEOUT = 10006
    DEVICE_COMMUNICATION_ERROR = 10007
    DEVICE_NOT_SUPPORTED = 10008
    DEVICE_INIT_FAILED = 10009
    DEVICE_DISCONNECT_FAILED = 10010

    # === 11xxx 电机控制错误码 ===
    MOTOR_SOFT_LIMIT_EXCEEDED = 11001
    MOTOR_HARD_LIMIT_TRIGGERED = 11002
    MOTOR_ALARM_ACTIVE = 11003
    MOTOR_NOT_ENABLED = 11004
    MOTOR_MOVING = 11005
    MOTOR_HOME_FAILED = 11006
    MOTOR_POSITION_INVALID = 11007
    MOTOR_VELOCITY_INVALID = 11008
    MOTOR_PR_PATH_NOT_FOUND = 11009
    MOTOR_PR_PATH_INVALID = 11010

    # === 12xxx 磁场控制错误码 ===
    FIELD_OUT_OF_RANGE = 12001
    FIELD_RAMP_FAILED = 12002
    FIELD_STABILITY_ERROR = 12003
    FIELD_CONTROLLER_ALARM = 12004

    # === 13xxx 温度控制错误码 ===
    TEMPERATURE_OUT_OF_RANGE = 13001
    TEMPERATURE_SENSOR_ERROR = 13002
    TEMPERATURE_CONTROLLER_ALARM = 13003
    TEMPERATURE_STABILITY_ERROR = 13004

    # === 2xxxx 参数相关错误码 ===
    VALIDATION_ERROR = 20001
    INVALID_JSON = 20002
    MISSING_PARAMETER = 20003
    INVALID_PARAMETER_TYPE = 20004
    PARAMETER_OUT_OF_RANGE = 20005
    INVALID_ENUM_VALUE = 20006
    DUPLICATE_PARAMETER = 20007
    INVALID_DATE_FORMAT = 20008

    # === 3xxxx 认证授权错误码 ===
    UNAUTHORIZED = 30001
    TOKEN_EXPIRED = 30002
    TOKEN_INVALID = 30003
    TOKEN_REVOKED = 30004
    PERMISSION_DENIED = 30005
    ROLE_INSUFFICIENT = 30006
    LOGIN_FAILED = 30007
    ACCOUNT_LOCKED = 30008
    PASSWORD_EXPIRED = 30009
    REFRESH_TOKEN_INVALID = 30010

    # === 4xxxx 业务逻辑错误码 ===
    RESOURCE_NOT_FOUND = 40001
    RESOURCE_ALREADY_EXISTS = 40002
    RESOURCE_CONFLICT = 40003
    INVALID_STATE = 40004
    OPERATION_NOT_ALLOWED = 40005

    # === 41xxx 实验相关错误码 ===
    EXPERIMENT_NOT_FOUND = 41001
    EXPERIMENT_RUNNING = 41002
    EXPERIMENT_COMPLETED = 41003
    EXPERIMENT_FAILED = 41004
    EXPERIMENT_PAUSED = 41005
    EXPERIMENT_DATA_NOT_FOUND = 41006
    EXPERIMENT_EXPORT_FAILED = 41007

    # === 5xxxx 系统错误码 ===
    INTERNAL_ERROR = 50001
    DATABASE_ERROR = 50002
    SERVICE_UNAVAILABLE = 50003
    EXTERNAL_SERVICE_ERROR = 50004
    CONFIGURATION_ERROR = 50005

    # === 6xxxx 速率限制错误码 ===
    RATE_LIMIT_EXCEEDED = 60001
    RATE_LIMIT_BLOCKED = 60002


# 错误码与消息映射
ERROR_MESSAGES: dict[int, str] = {
    ErrorCode.SUCCESS: "操作成功",
    ErrorCode.DEVICE_NOT_FOUND: "设备不存在",
    ErrorCode.DEVICE_NOT_CONNECTED: "设备未连接",
    ErrorCode.DEVICE_ALREADY_CONNECTED: "设备已连接",
    ErrorCode.DEVICE_BUSY: "设备忙碌中",
    ErrorCode.DEVICE_ALARM: "设备报警",
    ErrorCode.DEVICE_TIMEOUT: "设备响应超时",
    ErrorCode.DEVICE_COMMUNICATION_ERROR: "设备通信错误",
    ErrorCode.DEVICE_NOT_SUPPORTED: "不支持的设备类型",
    ErrorCode.DEVICE_INIT_FAILED: "设备初始化失败",
    ErrorCode.DEVICE_DISCONNECT_FAILED: "设备断开失败",
    ErrorCode.MOTOR_SOFT_LIMIT_EXCEEDED: "软件限位超出",
    ErrorCode.MOTOR_HARD_LIMIT_TRIGGERED: "硬件限位触发",
    ErrorCode.MOTOR_ALARM_ACTIVE: "电机处于报警状态",
    ErrorCode.MOTOR_NOT_ENABLED: "电机未使能",
    ErrorCode.MOTOR_MOVING: "电机正在运动中",
    ErrorCode.MOTOR_HOME_FAILED: "回零失败",
    ErrorCode.MOTOR_POSITION_INVALID: "位置值无效",
    ErrorCode.MOTOR_VELOCITY_INVALID: "速度值无效",
    ErrorCode.MOTOR_PR_PATH_NOT_FOUND: "PR路径不存在",
    ErrorCode.MOTOR_PR_PATH_INVALID: "PR路径参数无效",
    ErrorCode.FIELD_OUT_OF_RANGE: "磁场值超出范围",
    ErrorCode.FIELD_RAMP_FAILED: "磁场爬升失败",
    ErrorCode.FIELD_STABILITY_ERROR: "磁场稳定性异常",
    ErrorCode.FIELD_CONTROLLER_ALARM: "磁场控制器报警",
    ErrorCode.TEMPERATURE_OUT_OF_RANGE: "温度值超出范围",
    ErrorCode.TEMPERATURE_SENSOR_ERROR: "温度传感器错误",
    ErrorCode.TEMPERATURE_CONTROLLER_ALARM: "温度控制器报警",
    ErrorCode.TEMPERATURE_STABILITY_ERROR: "温度稳定性异常",
    ErrorCode.VALIDATION_ERROR: "参数验证失败",
    ErrorCode.INVALID_JSON: "JSON格式错误",
    ErrorCode.MISSING_PARAMETER: "缺少必要参数",
    ErrorCode.INVALID_PARAMETER_TYPE: "参数类型错误",
    ErrorCode.PARAMETER_OUT_OF_RANGE: "参数值超出范围",
    ErrorCode.INVALID_ENUM_VALUE: "枚举值无效",
    ErrorCode.DUPLICATE_PARAMETER: "重复参数",
    ErrorCode.INVALID_DATE_FORMAT: "日期格式错误",
    ErrorCode.UNAUTHORIZED: "未认证",
    ErrorCode.TOKEN_EXPIRED: "令牌已过期",
    ErrorCode.TOKEN_INVALID: "令牌无效",
    ErrorCode.TOKEN_REVOKED: "令牌已撤销",
    ErrorCode.PERMISSION_DENIED: "权限不足",
    ErrorCode.ROLE_INSUFFICIENT: "角色权限不足",
    ErrorCode.LOGIN_FAILED: "登录失败",
    ErrorCode.ACCOUNT_LOCKED: "账户已锁定",
    ErrorCode.PASSWORD_EXPIRED: "密码已过期",
    ErrorCode.REFRESH_TOKEN_INVALID: "刷新令牌无效",
    ErrorCode.RESOURCE_NOT_FOUND: "资源不存在",
    ErrorCode.RESOURCE_ALREADY_EXISTS: "资源已存在",
    ErrorCode.RESOURCE_CONFLICT: "资源冲突",
    ErrorCode.INVALID_STATE: "状态无效",
    ErrorCode.OPERATION_NOT_ALLOWED: "操作不允许",
    ErrorCode.EXPERIMENT_NOT_FOUND: "实验不存在",
    ErrorCode.EXPERIMENT_RUNNING: "实验正在运行",
    ErrorCode.EXPERIMENT_COMPLETED: "实验已完成",
    ErrorCode.EXPERIMENT_FAILED: "实验执行失败",
    ErrorCode.EXPERIMENT_PAUSED: "实验已暂停",
    ErrorCode.EXPERIMENT_DATA_NOT_FOUND: "实验数据不存在",
    ErrorCode.EXPERIMENT_EXPORT_FAILED: "实验数据导出失败",
    ErrorCode.INTERNAL_ERROR: "内部服务器错误",
    ErrorCode.DATABASE_ERROR: "数据库错误",
    ErrorCode.SERVICE_UNAVAILABLE: "服务不可用",
    ErrorCode.EXTERNAL_SERVICE_ERROR: "外部服务错误",
    ErrorCode.CONFIGURATION_ERROR: "配置错误",
    ErrorCode.RATE_LIMIT_EXCEEDED: "请求过于频繁",
    ErrorCode.RATE_LIMIT_BLOCKED: "已被临时阻止",
}
```

---

## RESTful设计规范

### HTTP方法语义规范

| 方法 | 语义 | 幂等性 | 安全性 | 请求体 | 响应体 | 使用场景 |
|------|------|--------|--------|--------|--------|----------|
| GET | 获取资源 | 是 | 是 | 否 | 是 | 查询操作 |
| POST | 创建资源/执行操作 | 否 | 否 | 是 | 是 | 创建资源、执行动作 |
| PUT | 完整更新资源 | 是 | 否 | 是 | 是 | 全量更新 |
| PATCH | 部分更新资源 | 否 | 否 | 是 | 是 | 部分更新 |
| DELETE | 删除资源 | 是 | 否 | 否 | 可选 | 删除操作 |

### URL设计规范

#### 资源命名规则

| 规则 | 说明 | 正确示例 | 错误示例 |
|------|------|----------|----------|
| 使用名词 | URL表示资源 | `/api/v1/devices` | `/api/v1/getDevices` |
| 使用复数 | 集合资源用复数 | `/api/v1/motors` | `/api/v1/motor` |
| 使用小写 | 全部小写字母 | `/api/v1/experiments` | `/api/v1/Experiments` |
| 连字符分隔 | 多词用连字符 | `/api/v1/device-types` | `/api/v1/deviceTypes` |
| 避免嵌套 | 最多2层嵌套 | `/api/v1/devices/{id}/status` | `/api/v1/devices/{id}/status/history/detail` |

#### URL模板规范

```
# 资源集合操作
GET    /api/v1/{resources}              # 获取资源列表
POST   /api/v1/{resources}              # 创建新资源

# 单个资源操作
GET    /api/v1/{resources}/{id}         # 获取单个资源
PUT    /api/v1/{resources}/{id}         # 完整更新资源
PATCH  /api/v1/{resources}/{id}         # 部分更新资源
DELETE /api/v1/{resources}/{id}         # 删除资源

# 子资源操作
GET    /api/v1/{resources}/{id}/{sub}   # 获取子资源列表
POST   /api/v1/{resources}/{id}/{sub}   # 创建子资源

# 资源动作操作（仅限无法用名词表达的场景）
POST   /api/v1/{resources}/{id}/actions/{action}  # 执行资源动作
```

### RESTful接口设计示例

#### 设备管理接口

| 方法 | URL | 说明 | 请求体 | 响应体 |
|------|-----|------|--------|--------|
| GET | `/api/v1/devices` | 获取设备列表 | - | 设备列表 |
| GET | `/api/v1/devices/{id}` | 获取单个设备 | - | 设备详情 |
| POST | `/api/v1/devices/{id}/actions/connect` | 连接设备 | 连接参数 | 连接结果 |
| POST | `/api/v1/devices/{id}/actions/disconnect` | 断开设备 | - | 断开结果 |
| GET | `/api/v1/devices/{id}/status` | 获取设备状态 | - | 状态信息 |

#### 电机控制接口

| 方法 | URL | 说明 | 请求体 | 响应体 |
|------|-----|------|--------|--------|
| GET | `/api/v1/motors/{id}/status` | 获取电机状态 | - | 状态信息 |
| POST | `/api/v1/motors/{id}/actions/move` | 电机运动 | 运动参数 | 运动结果 |
| POST | `/api/v1/motors/{id}/actions/stop` | 电机停止 | - | 停止结果 |
| POST | `/api/v1/motors/{id}/actions/home` | 电机回零 | - | 回零结果 |
| POST | `/api/v1/motors/{id}/actions/emergency-stop` | 紧急停止 | - | 急停结果 |
| GET | `/api/v1/motors/{id}/pr-paths` | 获取PR路径列表 | - | PR路径列表 |
| POST | `/api/v1/motors/{id}/pr-paths` | 配置PR路径 | PR配置 | 配置结果 |

#### 实验管理接口

| 方法 | URL | 说明 | 请求体 | 响应体 |
|------|-----|------|--------|--------|
| GET | `/api/v1/experiments` | 获取实验列表 | - | 实验列表 |
| POST | `/api/v1/experiments` | 创建实验 | 实验配置 | 实验详情 |
| GET | `/api/v1/experiments/{id}` | 获取实验详情 | - | 实验详情 |
| PUT | `/api/v1/experiments/{id}` | 更新实验 | 实验配置 | 实验详情 |
| DELETE | `/api/v1/experiments/{id}` | 删除实验 | - | - |
| POST | `/api/v1/experiments/{id}/actions/start` | 启动实验 | - | 启动结果 |
| POST | `/api/v1/experiments/{id}/actions/stop` | 停止实验 | - | 停止结果 |
| GET | `/api/v1/experiments/{id}/data` | 获取实验数据 | - | 数据列表 |

### HTTP状态码规范

| 状态码 | 说明 | 使用场景 |
|--------|------|----------|
| 200 | OK | 成功响应（GET/PUT/PATCH/DELETE） |
| 201 | Created | 资源创建成功（POST） |
| 204 | No Content | 成功但无返回内容（DELETE） |
| 400 | Bad Request | 请求参数错误 |
| 401 | Unauthorized | 未认证 |
| 403 | Forbidden | 无权限 |
| 404 | Not Found | 资源不存在 |
| 409 | Conflict | 资源冲突 |
| 422 | Unprocessable Entity | 语义错误 |
| 429 | Too Many Requests | 请求过于频繁 |
| 500 | Internal Server Error | 服务器内部错误 |
| 502 | Bad Gateway | 外部服务错误 |
| 503 | Service Unavailable | 服务不可用 |
| 504 | Gateway Timeout | 网关超时 |

---

## API设计反模式示例

### 反模式1: URL中使用动词

#### 错误示例

```http
GET /api/v1/getDevices
GET /api/v1/getMotorStatus
POST /api/v1/createExperiment
POST /api/v1/deleteExperiment?id=123
POST /api/v1/moveMotor
```

**问题分析**:
- URL中包含动词，违反RESTful资源导向原则
- HTTP方法已表达操作语义，URL中重复表达
- 导致接口命名不一致，增加理解成本

#### 正确示例

```http
GET /api/v1/devices
GET /api/v1/motors/{id}/status
POST /api/v1/experiments
DELETE /api/v1/experiments/{id}
POST /api/v1/motors/{id}/actions/move
```

**改进说明**:
- URL仅表示资源，使用名词
- HTTP方法表达操作语义
- 动作类操作使用`/actions/{action}`子路径

---

### 反模式2: 响应格式不统一

#### 错误示例

```json
// 接口A: 直接返回数据
{
  "id": "stepper_01",
  "status": "ready"
}

// 接口B: 使用success字段
{
  "success": true,
  "data": {...}
}

// 接口C: 使用status字段
{
  "status": "ok",
  "result": {...}
}

// 接口D: 嵌套多层
{
  "response": {
    "header": {"code": 0},
    "body": {"data": {...}}
  }
}
```

**问题分析**:
- 不同接口响应格式不一致
- 前端需要针对不同格式编写解析逻辑
- 增加维护成本和出错概率

#### 正确示例

```json
// 所有接口统一使用code/message/data结构
{
  "code": 0,
  "message": "操作成功",
  "data": {
    "id": "stepper_01",
    "status": "ready"
  },
  "trace_id": "req_20260328_001"
}
```

**改进说明**:
- 统一使用`code/message/data`结构
- `code`为数值类型，0表示成功
- `message`为人类可读消息
- `data`承载业务数据或错误详情

---

### 反模式3: 错误处理不规范

#### 错误示例

```json
// 示例A: 仅返回HTTP状态码，无错误详情
HTTP/1.1 400 Bad Request

// 示例B: 错误信息过于简单
{
  "error": "参数错误"
}

// 示例C: 暴露内部实现细节
{
  "error": "java.lang.NullPointerException at com.cauc.DeviceService.connect(DeviceService.java:123)"
}

// 示例D: 错误码不统一
{
  "code": "ERR_001",
  "message": "设备错误"
}
{
  "code": "DEVICE_ERROR",
  "message": "设备错误"
}
```

**问题分析**:
- 错误信息不完整，无法定位问题
- 暴露内部实现细节，存在安全风险
- 错误码格式不统一，无法程序化处理

#### 正确示例

```json
{
  "code": 10002,
  "message": "设备未连接",
  "data": {
    "error_detail": "请先连接设备后再执行操作",
    "device_id": "stepper_01",
    "suggestion": "调用 POST /api/v1/devices/stepper_01/actions/connect 接口连接设备"
  },
  "trace_id": "req_20260328_007"
}
```

**改进说明**:
- 使用统一的数值错误码
- 提供清晰的错误消息
- 包含错误详情和处理建议
- 提供追踪ID便于日志关联

---

### 反模式4: 滥用GET方法

#### 错误示例

```http
// 使用GET执行写操作
GET /api/v1/motor/move?position=10000&velocity=500

// 使用GET删除资源
GET /api/v1/experiment/delete?id=123

// 使用GET执行复杂操作
GET /api/v1/device/reset?device_id=stepper_01
```

**问题分析**:
- GET方法应为安全、幂等的查询操作
- 写操作使用GET会被浏览器缓存、预加载
- 无法在请求体传递复杂参数
- 违反HTTP语义规范

#### 正确示例

```http
// 使用POST执行写操作
POST /api/v1/motors/{id}/actions/move
Content-Type: application/json

{
  "position": 10000,
  "velocity": 500
}

// 使用DELETE删除资源
DELETE /api/v1/experiments/{id}

// 使用POST执行动作
POST /api/v1/devices/{id}/actions/reset
```

**改进说明**:
- GET仅用于查询操作
- 创建/执行动作使用POST
- 删除使用DELETE
- 更新使用PUT/PATCH

---

### 反模式5: 缺少版本前缀

#### 错误示例

```http
GET /devices
GET /motor/status
POST /experiment/create
```

**问题分析**:
- 缺少版本前缀，无法进行版本管理
- API升级时无法保持向后兼容
- 客户端无法选择API版本

#### 正确示例

```http
GET /api/v1/devices
GET /api/v1/motors/{id}/status
POST /api/v1/experiments
```

**改进说明**:
- 所有接口必须包含版本前缀
- 版本前缀格式: `/api/v{N}/`
- 主版本号从1开始递增

---

### 反模式6: 嵌套层级过深

#### 错误示例

```http
GET /api/v1/users/{userId}/experiments/{expId}/devices/{devId}/motors/{motorId}/status/history/detail
```

**问题分析**:
- URL嵌套层级过深，增加理解难度
- 路由解析复杂，性能下降
- 难以维护和扩展

#### 正确示例

```http
// 方案1: 使用查询参数过滤
GET /api/v1/motors/{motorId}/status/history?user_id={userId}&experiment_id={expId}

// 方案2: 直接访问资源
GET /api/v1/motors/{motorId}/status/history

// 方案3: 使用复合资源
GET /api/v1/experiment-devices/{expDeviceId}/motors/{motorId}/status
```

**改进说明**:
- URL嵌套层级不超过2层
- 使用查询参数进行过滤
- 复杂关系通过资源ID直接访问

---

### 反模式7: 参数传递不规范

#### 错误示例

```http
// 示例A: 复杂参数通过URL传递
GET /api/v1/motor/move?position=10000&velocity=500&acceleration=100&deceleration=100&mode=abs

// 示例B: 使用POST传递查询参数
POST /api/v1/devices/query
{
  "type": "stepper",
  "status": "connected"
}

// 示例C: 混合使用路径参数和查询参数表达同一含义
GET /api/v1/devices/stepper_01?type=stepper_01
```

**问题分析**:
- 复杂参数通过URL传递，可读性差
- 查询操作使用POST，无法缓存
- 参数表达方式不一致

#### 正确示例

```http
// 示例A: 复杂参数使用请求体
POST /api/v1/motors/{id}/actions/move
Content-Type: application/json

{
  "position": 10000,
  "velocity": 500,
  "acceleration": 100,
  "deceleration": 100,
  "mode": "abs"
}

// 示例B: 查询参数用于过滤
GET /api/v1/devices?type=stepper&status=connected

// 示例C: 路径参数用于标识资源
GET /api/v1/devices/stepper_01
```

**改进说明**:
- 复杂参数使用请求体传递
- 查询参数用于过滤、分页
- 路径参数用于标识资源

---

### 反模式8: 响应数据冗余

#### 错误示例

```json
{
  "code": 0,
  "message": "查询成功",
  "data": {
    "device": {
      "device_id": "stepper_01",
      "device_type": "stepper",
      "device_status": "ready",
      "device_position": 10000,
      "device_velocity": 500,
      "device_connected": true,
      "device_alarm": false,
      "device_alarm_code": 0
    }
  }
}
```

**问题分析**:
- 字段名冗余，重复使用`device_`前缀
- 增加数据传输量
- 前端解析冗余

#### 正确示例

```json
{
  "code": 0,
  "message": "查询成功",
  "data": {
    "id": "stepper_01",
    "type": "stepper",
    "status": "ready",
    "position": 10000,
    "velocity": 500,
    "connected": true,
    "alarm": false,
    "alarm_code": 0
  }
}
```

**改进说明**:
- 字段名简洁明了
- 避免冗余前缀
- 保持语义清晰

---

### 反模式9: 缺少分页支持

#### 错误示例

```http
GET /api/v1/experiments

// 响应返回所有数据
{
  "code": 0,
  "message": "查询成功",
  "data": [
    // ... 数千条实验记录
  ]
}
```

**问题分析**:
- 大数据量查询导致性能问题
- 前端渲染卡顿
- 网络传输耗时长

#### 正确示例

```http
GET /api/v1/experiments?page=1&page_size=20&sort=created_at&order=desc

// 响应包含分页信息
{
  "code": 0,
  "message": "查询成功",
  "data": [
    // ... 20条实验记录
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 1500,
    "total_pages": 75
  }
}
```

**改进说明**:
- 列表接口必须支持分页
- 提供分页元数据
- 支持排序参数

---

### 反模式10: 安全机制缺失

#### 错误示例

```http
// 示例A: 敏感操作无认证
POST /api/v1/motor/emergency-stop

// 示例B: 无参数校验
POST /api/v1/motor/move
{
  "position": 999999999999,
  "velocity": -100
}

// 示例C: 直接返回数据库错误
{
  "code": 50001,
  "message": "数据库错误: Duplicate entry 'stepper_01' for key 'PRIMARY'"
}
```

**问题分析**:
- 敏感操作缺少认证授权
- 参数未校验，可能导致安全问题
- 暴露数据库结构，存在注入风险

#### 正确示例

```http
// 示例A: 敏感操作需要认证和权限
POST /api/v1/motors/{id}/actions/emergency-stop
Authorization: Bearer {token}
X-Require-Permission: operation:emergency_stop

// 示例B: 参数严格校验
POST /api/v1/motors/{id}/actions/move
{
  "position": 10000,  // 范围: -50000 ~ 50000
  "velocity": 500     // 范围: 1 ~ 10000
}

// 示例C: 统一错误响应
{
  "code": 40002,
  "message": "资源已存在",
  "data": {
    "error_detail": "设备ID已存在",
    "suggestion": "请使用其他设备ID"
  }
}
```

**改进说明**:
- 所有接口需要认证（除登录接口）
- 敏感操作需要权限校验
- 参数严格校验，防止非法输入
- 错误响应不暴露内部细节

---

## 认证授权机制

### JWT认证机制

系统采用JWT（JSON Web Token）进行身份认证。

#### 令牌类型

| 类型 | 有效期 | 用途 | 存储位置 |
|------|--------|------|----------|
| Access Token | 24小时 | API访问认证 | 内存/SessionStorage |
| Refresh Token | 7天 | 刷新访问令牌 | HttpOnly Cookie |

#### 认证接口

**登录接口**:

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "password123"
}
```

**响应**:

```json
{
  "code": 0,
  "message": "登录成功",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "bearer",
    "expires_in": 86400
  }
}
```

**刷新令牌**:

```http
POST /api/v1/auth/refresh
Content-Type: application/json

{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**登出接口**:

```http
POST /api/v1/auth/logout
Authorization: Bearer {token}
```

### 角色权限控制

#### 角色定义

| 角色 | 说明 | 权限范围 |
|------|------|----------|
| `admin` | 管理员 | 所有权限 |
| `user` | 普通用户 | 设备控制、实验管理、数据分析 |
| `guest` | 访客 | 只读权限 |

#### 权限定义

```python
from enum import Enum


class Permission(str, Enum):
    """权限枚举。"""

    # 设备控制权限
    DEVICE_READ = "device:read"
    DEVICE_WRITE = "device:write"
    DEVICE_CONTROL = "device:control"
    DEVICE_CALIBRATE = "device:calibrate"

    # 实验管理权限
    EXPERIMENT_READ = "experiment:read"
    EXPERIMENT_WRITE = "experiment:write"
    EXPERIMENT_DELETE = "experiment:delete"
    EXPERIMENT_EXPORT = "experiment:export"

    # 数据分析权限
    ANALYSIS_READ = "analysis:read"
    ANALYSIS_WRITE = "analysis:write"

    # 用户管理权限
    USER_READ = "user:read"
    USER_WRITE = "user:write"
    USER_DELETE = "user:delete"

    # 系统管理权限
    SYSTEM_CONFIG = "system:config"
    SYSTEM_LOGS = "system:logs"
    SYSTEM_HEALTH = "system:health"

    # 敏感操作权限
    EMERGENCY_STOP = "operation:emergency_stop"
    FACTORY_RESET = "operation:factory_reset"
```

---

## 速率限制策略

### 限制策略

| 端点类型 | 每分钟请求数 | 突发大小 | 说明 |
|----------|--------------|----------|------|
| 默认 | 1000 | 20 | 普通API |
| 敏感操作 | 30 | 10 | 急停、重置等 |
| 认证操作 | 1000 | 100 | 登录、登出 |
| 数据导出 | 60 | 30 | 实验数据导出 |

### 响应头

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 995
X-RateLimit-Reset: 60
```

### 超限响应

```json
{
  "code": 60001,
  "message": "请求过于频繁，请稍后再试",
  "data": {
    "error_detail": "已达到请求限制",
    "retry_after": 45
  }
}
```

---

## 请求参数验证

### Pydantic模型验证

```python
from pydantic import BaseModel, Field, field_validator


class MotorMoveRequest(BaseModel):
    """
    电机运动请求模型。

    所有参数必须经过严格校验，防止非法参数传入硬件驱动层。
    """

    device_id: str = Field(
        ...,
        min_length=1,
        max_length=64,
        description="设备唯一标识",
        examples=["stepper_01"],
    )
    mode: str = Field(
        ...,
        pattern="^(abs|rel|jog)$",
        description="运动模式: abs-绝对定位, rel-相对定位, jog-点动",
    )
    position: int = Field(
        ...,
        ge=-50000,
        le=50000,
        description="目标位置，单位: 脉冲，范围: -50000 ~ 50000",
    )
    velocity: int = Field(
        default=500,
        ge=1,
        le=10000,
        description="运动速度，单位: 脉冲/秒，范围: 1 ~ 10000",
    )
    acceleration: int = Field(
        default=100,
        ge=1,
        le=10000,
        description="加速度，单位: 脉冲/秒²，范围: 1 ~ 10000",
    )
    deceleration: int = Field(
        default=100,
        ge=1,
        le=10000,
        description="减速度，单位: 脉冲/秒²，范围: 1 ~ 10000",
    )

    @field_validator("device_id")
    @classmethod
    def validate_device_id(cls, v: str) -> str:
        """
        验证设备ID。

        Args:
            v: 设备ID字符串

        Returns:
            str: 验证后的设备ID

        Raises:
            ValueError: 设备ID格式无效
        """
        # 移除首尾空白
        v = v.strip()
        # 检查是否包含非法字符
        if not v.replace("_", "").replace("-", "").isalnum():
            raise ValueError("设备ID只能包含字母、数字、下划线和连字符")
        return v
```

---

## API接口示例

### 设备管理接口

#### 获取设备列表

```http
GET /api/v1/devices?type=stepper&status=connected&page=1&page_size=20
Authorization: Bearer {token}
```

**响应**:

```json
{
  "code": 0,
  "message": "查询成功",
  "data": [
    {
      "id": "stepper_01",
      "type": "stepper",
      "status": "ready",
      "connected": true
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

#### 连接设备

```http
POST /api/v1/devices/stepper_01/actions/connect
Authorization: Bearer {token}
Content-Type: application/json

{
  "port": "COM3",
  "baudrate": 115200,
  "slave_id": 1
}
```

**响应**:

```json
{
  "code": 0,
  "message": "设备连接成功",
  "data": {
    "id": "stepper_01",
    "connected": true,
    "connected_at": "2026-03-28T10:30:00Z"
  }
}
```

### 电机控制接口

#### 执行绝对定位运动

```http
POST /api/v1/motors/stepper_01/actions/move
Authorization: Bearer {token}
Content-Type: application/json

{
  "mode": "abs",
  "position": 50000,
  "velocity": 10000,
  "acceleration": 5000,
  "deceleration": 5000
}
```

**响应**:

```json
{
  "code": 0,
  "message": "运动指令下发成功",
  "data": {
    "task_id": "task_001",
    "target_position": 50000,
    "estimated_time": 5.0
  }
}
```

#### 紧急停止

```http
POST /api/v1/motors/stepper_01/actions/emergency-stop
Authorization: Bearer {token}
```

**响应**:

```json
{
  "code": 0,
  "message": "紧急停止已执行",
  "data": {
    "id": "stepper_01",
    "stopped": true,
    "stopped_at": "2026-03-28T10:35:00Z"
  }
}
```

---

## 故障排除指南

### 常见错误诊断

#### 认证失败 (code: 30001-30010)

**诊断步骤**:

1. 检查Authorization头格式: `Bearer {token}`
2. 确认令牌未过期
3. 检查令牌是否被撤销

**解决方案**:

```python
def check_token_status(token: str) -> dict:
    """
    检查令牌状态。

    Args:
        token: JWT令牌

    Returns:
        dict: 令牌状态信息
    """
    try:
        payload = decode_token(token)
        return {
            "valid": True,
            "user_id": payload.sub,
            "role": payload.role,
            "expires_at": payload.exp,
        }
    except Exception as e:
        return {"valid": False, "error": str(e)}
```

#### 参数校验失败 (code: 20001-20008)

**诊断步骤**:

1. 检查请求体JSON格式
2. 验证参数类型
3. 检查必填字段
4. 验证参数范围

**解决方案**:

```python
from pydantic import ValidationError

try:
    request = MotorMoveRequest(**request_data)
except ValidationError as e:
    errors = [
        {"field": str(err["loc"][0]), "message": err["msg"], "value": err.get("input")}
        for err in e.errors()
    ]
    return APIResponse.error(
        code=ErrorCode.VALIDATION_ERROR,
        message="参数验证失败",
        data={"error_detail": "请求参数不符合要求", "fields": errors},
    )
```

---

## 附录

### A. 错误码快速查询表

| 错误码范围 | 模块 | 说明 |
|------------|------|------|
| 0 | 成功 | 操作成功 |
| 1xxxx | 设备 | 设备相关错误 |
| 11xxx | 电机 | 电机控制错误 |
| 12xxx | 磁场 | 磁场控制错误 |
| 13xxx | 温度 | 温度控制错误 |
| 2xxxx | 参数 | 参数相关错误 |
| 3xxxx | 认证 | 认证授权错误 |
| 4xxxx | 业务 | 业务逻辑错误 |
| 41xxx | 实验 | 实验相关错误 |
| 5xxxx | 系统 | 系统错误 |
| 6xxxx | 限流 | 速率限制错误 |

### B. HTTP状态码与业务错误码映射

| HTTP状态码 | 业务错误码范围 | 说明 |
|------------|----------------|------|
| 200 | 0 | 成功 |
| 400 | 2xxxx | 参数错误 |
| 401 | 30001-30004, 30007-30010 | 认证失败 |
| 403 | 30005-30006 | 权限不足 |
| 404 | 10001, 40001, 41001, 41006 | 资源不存在 |
| 409 | 10003-10004, 11005, 40002-40003, 41002-41003, 41005 | 资源冲突 |
| 429 | 60001-60002 | 速率限制 |
| 500 | 10005-10007, 10009-10010, 11006, 12002-12004, 13002-13004, 41004, 41007, 50001-50005 | 服务器错误 |
| 504 | 10006 | 超时 |

### C. 参考资料

- [RESTful API设计指南](https://restfulapi.net/)
- [OpenAPI规范](https://swagger.io/specification/)
- [JWT RFC 7519](https://tools.ietf.org/html/rfc7519)
- [HTTP语义 RFC 7231](https://tools.ietf.org/html/rfc7231)

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | CAUC-SEP Team | 统一响应格式为`code/message/data`结构，完善业务错误码体系，新增API设计反模式示例章节，统一API版本前缀规范，新增错误码Python定义代码 |
| v1.0.0 | 2026-03-15 | CAUC-SEP Team | 初始版本，包含API设计原则、统一响应格式、错误码定义、认证授权机制、速率限制策略、API版本管理、参数验证规范、代码示例、故障排除指南 |
