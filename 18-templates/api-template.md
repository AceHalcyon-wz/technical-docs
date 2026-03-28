# API 文档模板规范

## 📌 元数据
- 文档版本：v1.1.0
- 最后更新：2026-03-28
- 检索标签：#文档模板 #API文档 #接口规范 #RESTful #设备控制 #错误码 #WebSocket
- 关联模块：后端API层、前端API封装、设备驱动层
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

> 适用于 CAUC-SEP 项目所有 REST API 接口文档

---

## 一、接口文档基础模板

```markdown
# <接口名称>

## 接口概述

<接口功能的简明描述>

## 基本信息

| 项目 | 说明 |
|------|------|
| **接口路径** | `GET/POST/PUT/DELETE /api/v1/<path>` |
| **请求方式** | GET / POST / PUT / DELETE |
| **认证方式** | 无需认证 / Bearer Token / API Key |
| **权限要求** | 无 / 需要特定权限 |
| **请求超时** | 5000ms（默认） |

## 请求参数

### Query Parameters（GET请求）

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| param1 | string | 是 | - | 参数说明 |
| param2 | integer | 否 | 10 | 参数说明 |

### Request Body（POST/PUT请求）

```json
{
  "field1": "value1",
  "field2": 100
}
```

### Body 参数说明

| 字段名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| field1 | string | 是 | - | 字段说明 |
| field2 | integer | 否 | 0 | 字段说明，取值范围：0-100 |

## 响应格式

### 成功响应

**状态码：200 OK**

```json
{
  "code": 0,
  "msg": "success",
  "data": {
    "result": "value"
  }
}
```

### 响应字段说明

| 字段名 | 类型 | 说明 |
|--------|------|------|
| **code** | integer | 业务状态码，0表示成功 |
| **msg** | string | 响应消息 |
| **data** | object | 响应数据 |
| data.result | string | 结果说明 |

## 错误响应

### 错误码列表

| **错误码** | HTTP状态码 | 说明 |
|--------|------------|------|
| **10001** | 400 | 参数校验失败 |
| **10002** | 401 | 未授权访问 |
| **10003** | 403 | 权限不足 |
| **10004** | 404 | 资源不存在 |
| **20001** | 500 | 设备通信失败 |
| **20002** | 500 | 设备处于报警状态 |

### 错误响应示例

```json
{
  "code": 10001,
  "msg": "参数校验失败：target_position 超出范围",
  "data": null
}
```

## 调用示例

### cURL 示例

```bash
curl -X POST "http://localhost:8000/api/v1/motor/move" \
  -H "Content-Type: application/json" \
  -d '{
    "target_position": 10000,
    "speed": 500
  }'
```

### Python 示例

```python
import requests

response = requests.post(
    "http://localhost:8000/api/v1/motor/move",
    json={
        "target_position": 10000,
        "speed": 500
    }
)
print(response.json())
```

### TypeScript 示例

```typescript
import { axios } from '@/utils/request';

const response = await axios.post('/api/v1/motor/move', {
  target_position: 10000,
  speed: 500
});
console.log(response.data);
```

## 注意事项

1. <注意事项1>
2. <注意事项2>

## 相关接口

- [相关接口1](./link1.md)
- [相关接口2](./link2.md)
```

---

## 二、设备控制类接口模板

```markdown
# 电机绝对定位运动

## 接口概述

控制步进电机执行绝对定位运动，移动到指定的脉冲位置。

## 基本信息

| 项目 | 说明 |
|------|------|
| **接口路径** | `POST /api/v1/motor/move` |
| **请求方式** | POST |
| **认证方式** | 无需认证 |
| **权限要求** | 无 |
| **请求超时** | 5000ms |

## 请求参数

### Request Body

```json
{
  "target_position": 10000,
  "speed": 500,
  "acceleration": 100
}
```

### Body 参数说明

| 字段名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| **target_position** | integer | 是 | - | 目标脉冲位置，范围：0-50000 |
| **speed** | integer | 是 | - | 运动速度，单位：脉冲/秒，范围：100-5000 |
| **acceleration** | integer | 否 | 100 | 加减速时间，单位：ms，范围：10-1000 |

## 响应格式

### 成功响应

**状态码：200 OK**

```json
{
  "code": 0,
  "msg": "运动指令下发成功",
  "data": {
    "success": true,
    "current_position": 0,
    "target_position": 10000
  }
}
```

### 响应字段说明

| 字段名 | 类型 | 说明 |
|--------|------|------|
| **code** | integer | 业务状态码，0表示成功 |
| **msg** | string | 响应消息 |
| data.success | boolean | 指令是否成功下发 |
| data.current_position | integer | 当前位置 |
| data.target_position | integer | 目标位置 |

## 错误响应

### 错误码列表

| **错误码** | HTTP状态码 | 说明 |
|--------|------------|------|
| **10001** | 400 | 参数校验失败 |
| **20001** | 500 | 设备通信失败 |
| **20002** | 500 | 设备处于报警状态 |
| **20003** | 400 | 目标位置超出软件限位范围 |

### 错误响应示例

**参数校验失败**

```json
{
  "code": 10001,
  "msg": "参数校验失败：target_position 必须在 0-50000 范围内",
  "data": null
}
```

**设备处于报警状态**

```json
{
  "code": 20002,
  "msg": "设备处于报警状态，请先复位报警",
  "data": {
    "alarm_code": 10,
    "alarm_message": "过流保护触发"
  }
}
```

**目标位置超出限位**

```json
{
  "code": 20003,
  "msg": "目标位置 60000 超出软件限位范围 [0, 50000]",
  "data": {
    "target_position": 60000,
    "min_limit": 0,
    "max_limit": 50000
  }
}
```

## 调用示例

### cURL 示例

```bash
curl -X POST "http://localhost:8000/api/v1/motor/move" \
  -H "Content-Type: application/json" \
  -d '{
    "target_position": 10000,
    "speed": 500
  }'
```

### Python 示例

```python
import requests

response = requests.post(
    "http://localhost:8000/api/v1/motor/move",
    json={
        "target_position": 10000,
        "speed": 500
    }
)

if response.status_code == 200:
    result = response.json()
    if result["code"] == 0:
        print(f"运动指令下发成功，目标位置：{result['data']['target_position']}")
    else:
        print(f"执行失败：{result['msg']}")
```

### TypeScript 示例

```typescript
import { MotorApiService } from '@/api/motor-api';

const motorApi = new MotorApiService();

try {
  const result = await motorApi.absoluteMove({
    targetPosition: 10000,
    speed: 500
  });
  console.log('运动指令下发成功');
} catch (error) {
  console.error('执行失败:', error);
}
```

## 安全约束

1. **限位校验**：运动指令下发前必须执行软件限位校验，超出限位范围直接拦截
2. **报警检测**：设备处于报警状态时，禁止执行任何运动指令
3. **通信超时**：通信失败时自动重试3次，重试失败触发安全停机
4. **操作日志**：所有运动指令必须记录操作日志，包含时间、参数、结果

## 注意事项

1. 运动指令为异步执行，接口返回仅表示指令下发成功
2. 可通过 **WebSocket** 订阅 `motor/status` 主题获取实时位置更新
3. 运动过程中可调用**急停接口**立即停止

## 相关接口

- [电机状态查询](./motor-status.md)
- [电机急停](./motor-emergency-stop.md)
- [电机JOG控制](./motor-jog.md)
```

---

## 三、数据查询类接口模板

```markdown
# 实验数据查询

## 接口概述

查询指定实验的数据记录，支持分页、时间范围筛选。

## 基本信息

| 项目 | 说明 |
|------|------|
| **接口路径** | `GET /api/v1/experiments/{experiment_id}/data` |
| **请求方式** | GET |
| **认证方式** | 无需认证 |
| **权限要求** | 无 |
| **请求超时** | 10000ms |

## 路径参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| **experiment_id** | string | 是 | 实验唯一标识 |

## Query Parameters

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| **page** | integer | 否 | 1 | 页码，从1开始 |
| **page_size** | integer | 否 | 20 | 每页数量，范围：1-100 |
| **start_time** | string | 否 | - | 开始时间，ISO 8601格式 |
| **end_time** | string | 否 | - | 结束时间，ISO 8601格式 |
| **data_type** | string | 否 | all | 数据类型：all/voltage/current/resistance |

## 响应格式

### 成功响应

**状态码：200 OK**

```json
{
  "code": 0,
  "msg": "success",
  "data": {
    "total": 1000,
    "page": 1,
    "page_size": 20,
    "items": [
      {
        "id": "data_001",
        "timestamp": "2026-03-15T10:30:00Z",
        "voltage": 1.234,
        "current": 0.000567,
        "resistance": 2175.4
      }
    ]
  }
}
```

### 响应字段说明

| 字段名 | 类型 | 说明 |
|--------|------|------|
| **code** | integer | 业务状态码 |
| **msg** | string | 响应消息 |
| data.total | integer | 总记录数 |
| data.page | integer | 当前页码 |
| data.page_size | integer | 每页数量 |
| data.items | array | 数据记录列表 |
| data.items[].id | string | 数据记录ID |
| data.items[].timestamp | string | 时间戳，ISO 8601格式 |
| data.items[].voltage | number | 电压值，单位：V |
| data.items[].current | number | 电流值，单位：A |
| data.items[].resistance | number | 电阻值，单位：Ω |

## 错误响应

| **错误码** | HTTP状态码 | 说明 |
|--------|------------|------|
| **10004** | 404 | 实验不存在 |
| **10001** | 400 | 参数校验失败 |

## 调用示例

### cURL 示例

```bash
curl -X GET "http://localhost:8000/api/v1/experiments/exp_001/data?page=1&page_size=20"
```

### Python 示例

```python
import requests

response = requests.get(
    "http://localhost:8000/api/v1/experiments/exp_001/data",
    params={
        "page": 1,
        "page_size": 20,
        "start_time": "2026-03-15T00:00:00Z",
        "end_time": "2026-03-15T23:59:59Z"
    }
)
data = response.json()["data"]
print(f"共 {data['total']} 条记录")
```

### TypeScript 示例

```typescript
import { axios } from '@/utils/request';

const response = await axios.get('/api/v1/experiments/exp_001/data', {
  params: {
    page: 1,
    page_size: 20
  }
});
const { total, items } = response.data.data;
```

## 注意事项

1. 大数据量查询建议使用时间范围筛选，避免全量加载
2. 分页查询最大支持每页100条记录
3. 时间参数必须使用 **ISO 8601** 格式

## 相关接口

- [实验列表查询](./experiment-list.md)
- [实验数据导出](./experiment-export.md)
```

---

## 四、WebSocket 接口模板

```markdown
# 电机状态实时推送

## 接口概述

通过 **WebSocket** 订阅电机状态实时更新。

## 基本信息

| 项目 | 说明 |
|------|------|
| **连接地址** | `ws://localhost:8000/ws/motor/status` |
| **协议** | WebSocket |
| **认证方式** | 无需认证 |

## 连接示例

### JavaScript 示例

```javascript
const ws = new WebSocket('ws://localhost:8000/ws/motor/status');

ws.onopen = () => {
  console.log('WebSocket 连接已建立');
  
  // 订阅电机状态
  ws.send(JSON.stringify({
    action: 'subscribe',
    topic: 'motor/status',
    device_id: 'motor_1'
  }));
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('收到状态更新:', data);
};

ws.onerror = (error) => {
  console.error('WebSocket 错误:', error);
};

ws.onclose = () => {
  console.log('WebSocket 连接已关闭');
};
```

## 消息格式

### 订阅请求

```json
{
  "action": "subscribe",
  "topic": "motor/status",
  "device_id": "motor_1"
}
```

### 取消订阅

```json
{
  "action": "unsubscribe",
  "topic": "motor/status"
}
```

### 状态推送消息

```json
{
  "topic": "motor/status",
  "timestamp": "2026-03-15T10:30:00.123Z",
  "data": {
    "device_id": "motor_1",
    "position": 5000,
    "speed": 500,
    "is_moving": true,
    "alarm_code": 0,
    "is_connected": true
  }
}
```

### 消息字段说明

| 字段名 | 类型 | 说明 |
|--------|------|------|
| **topic** | string | 消息主题 |
| **timestamp** | string | 时间戳，ISO 8601格式 |
| data.device_id | string | 设备ID |
| data.position | integer | 当前位置，单位：脉冲 |
| data.speed | integer | 当前速度，单位：脉冲/秒 |
| data.is_moving | boolean | 是否正在运动 |
| data.alarm_code | integer | 报警代码，0表示正常 |
| data.is_connected | boolean | 是否已连接 |

## 推送频率

- 正常状态：100ms 间隔
- 运动中：50ms 间隔
- 报警状态：立即推送

## 注意事项

1. 页面切换时必须取消订阅，避免内存泄漏
2. 连接断开后应实现自动重连机制
3. 大量设备订阅时建议合并订阅请求

## 相关接口

- [电机状态查询](./motor-status.md)
- [WebSocket 连接管理](./websocket-manager.md)
```

---

## 五、错误码定义模板

```markdown
# 错误码定义

## 错误码格式

错误码为5位数字，格式：`XXYYY`

- `XX`：错误类别（前两位）
- `YYY`：具体错误（后三位）

## 错误类别

| 类别码 | 说明 | 范围 |
|--------|------|------|
| **10xxx** | 参数错误 | 10001-10999 |
| **20xxx** | 设备错误 | 20001-20999 |
| **30xxx** | 数据错误 | 30001-30999 |
| **40xxx** | 系统错误 | 40001-40999 |

## 参数错误（10xxx）

| **错误码** | 说明 | 解决方案 |
|--------|------|----------|
| **10001** | 参数校验失败 | 检查参数格式和取值范围 |
| **10002** | 缺少必填参数 | 补充必填参数 |
| **10003** | 参数类型错误 | 检查参数类型 |

## 设备错误（20xxx）

| **错误码** | 说明 | 解决方案 |
|--------|------|----------|
| **20001** | 设备通信失败 | 检查设备连接，重试操作 |
| **20002** | 设备处于报警状态 | 先复位报警再操作 |
| **20003** | 目标位置超出限位 | 调整目标位置到限位范围内 |
| **20004** | 设备未连接 | 先建立设备连接 |
| **20005** | 设备忙 | 等待当前操作完成 |

## 数据错误（30xxx）

| **错误码** | 说明 | 解决方案 |
|--------|------|----------|
| **30001** | 数据不存在 | 检查资源ID是否正确 |
| **30002** | 数据已存在 | 使用更新接口或删除后重建 |
| **30003** | 数据格式错误 | 检查数据格式 |

## 系统错误（40xxx）

| **错误码** | 说明 | 解决方案 |
|--------|------|----------|
| **40001** | 系统内部错误 | 联系管理员，查看日志 |
| **40002** | 服务不可用 | 稍后重试 |
| **40003** | 数据库错误 | 联系管理员 |

## 统一响应格式

```json
{
  "code": <错误码>,
  "msg": "<错误描述>",
  "data": <错误详情或null>
}
```

## 错误处理最佳实践

### 前端处理

```typescript
try {
  const response = await api.request();
  if (response.data.code !== 0) {
    // 业务错误处理
    handleBusinessError(response.data.code, response.data.msg);
  }
} catch (error) {
  // 网络错误处理
  handleNetworkError(error);
}
```

### 后端处理

```python
from fastapi import HTTPException

def raise_business_error(code: int, msg: str, data: Any = None):
    """抛出业务异常"""
    raise HTTPException(
        status_code=400,
        detail={
            "code": code,
            "msg": msg,
            "data": data
        }
    )
```
```

---

## 六、检查清单

编写API文档前请确认：

- [ ] 接口路径使用 `/api/v1/` 版本前缀
- [ ] 所有参数有完整的类型、必填、默认值说明
- [ ] 成功响应和错误响应都有示例
- [ ] **错误码**列表完整，包含解决方案
- [ ] 提供多种语言的调用示例（cURL、Python、TypeScript）
- [ ] **安全约束**说明清晰
- [ ] 相关接口链接正确

---

## 关联上下文
→ 关联：[python-template.md-后端API实现规范](./python-template.md)
→ 关联：[typescript-vue-template.md-前端API封装规范](./typescript-vue-template.md)
→ 关联：[security-constraint-template.md-安全约束标注](./security-constraint-template.md)
→ 关联：[document-quality-checklist.md-文档质量检查](./document-quality-checklist.md)
