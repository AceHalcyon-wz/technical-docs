# 设备控制 API

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#设备控制 #电机控制 #电磁铁控制 #温度控制 #压电陶瓷 #微电流采集 #Modbus通信 #急停操作 #限位保护
- 关联模块：数据分析API、实验管理API、系统监控API
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

**版本**: v1.0.0  
**最后更新**: 2026-03-28  
**作者**: CAUC-SEP Team

---

## 目录

- [概述](#概述)
- [通用规范](#通用规范)
- [电机控制 API](#电机控制-api)
- [电磁铁控制 API](#电磁铁控制-api)
- [温度控制 API](#温度控制-api)
- [压电陶瓷控制 API](#压电陶瓷控制-api)
- [微电流采集 API](#微电流采集-api)
- [错误码参考](#错误码参考)

---

## 概述

设备控制 API 提供对实验平台所有硬件设备的软件控制能力，包括步进电机、电磁铁、温度控制器、压电陶瓷控制器和微电流计。所有 API 遵循 **RESTful** 设计规范，统一使用 **`/api/v1/`** 版本前缀。

### 技术规格

| 项目 | 规格 |
|------|------|
| 基础路径 | `/api/v1/{device}` |
| 请求格式 | `application/json` |
| 响应格式 | `application/json` |
| 字符编码 | UTF-8 |
| 超时时间 | 默认 30s，**急停操作 1s** |

---

## 通用规范

### 统一响应格式

所有 API 接口返回统一的 JSON 响应格式：

```json
{
  "success": true,
  "message": "操作成功",
  "data": {
    // 响应数据
  },
  "error_code": null,
  "timestamp": "2026-03-28T10:30:00.000Z"
}
```

### 错误响应格式

```json
{
  "success": false,
  "message": "操作失败原因",
  "data": null,
  "error_code": "E1002",
  "detail": "详细错误信息",
  "timestamp": "2026-03-28T10:30:00.000Z"
}
```

### 安全约束

1. **急停优先级**: 所有急停操作具有最高执行优先级，跳过通信队列
2. **限位保护**: 运动控制前必须执行软件限位预校验
3. **状态验证**: 操作前验证设备连接状态和就绪状态
4. **参数校验**: 所有输入参数进行类型和范围验证

---

## 电机控制 API

步进电机控制 API 提供定位、JOG运动、限位配置、PR路径编程等功能。

**基础路径**: `/api/v1/motor`  
**设备型号**: **雷赛 DM2C 驱动器**  
**通信协议**: **Modbus RTU** (RS485/RS232)

### 端点列表

| 方法 | 端点 | 功能 |
|------|------|------|
| GET | `/status` | 获取电机完整状态 |
| POST | `/connect` | 连接电机驱动器 |
| POST | `/disconnect` | 断开电机驱动器 |
| POST | `/move` | 绝对定位运动 |
| POST | `/jog` | JOG 点动运动 |
| POST | `/stop` | 停止运动 |
| POST | `/emergency_stop` | 软件急停 |
| POST | `/reset` | 复位急停状态 |
| POST | `/home` | 回零操作 |
| POST | `/reset_alarm` | 报警复位 |
| GET | `/limits` | 获取限位配置 |
| POST | `/limits` | 设置限位 |
| POST | `/pr/config` | 配置 PR 路径 |
| POST | `/pr/trigger` | 触发 PR 路径 |
| POST | `/pr/sequence` | 执行多 PR 路径联动序列 |
| POST | `/pr/loop` | 执行 PR 路径循环 |
| GET | `/status_word` | 读取状态字 |
| GET | `/alarm_code` | 读取报警代码 |

---

### GET /status

获取电机完整状态信息。

#### 触发条件
- 需要查询电机当前运行状态
- 设备控制前的状态检查
- 实验数据采集时的状态同步

#### 执行步骤
1. 验证设备连接状态
2. 通过 **Modbus RTU** 读取驱动器状态寄存器
3. 解析状态字、位置、速度、报警代码等信息
4. 返回结构化状态数据

#### 输出标准
- 响应时间 ≤ 50ms
- 状态数据完整且格式正确
- 报警代码准确映射

#### 异常处理
- 设备未连接时返回 **`E1002`** 错误
- 通信超时时返回 **`E1007`** 错误并记录日志

#### 请求

```http
GET /api/v1/motor/status
```

#### 响应

```json
{
  "success": true,
  "message": "电机状态查询成功",
  "data": {
    "device_id": "stepper_01",
    "status": "ready",
    "position_mm": 25.500,
    "position_steps": 25500,
    "velocity_mm_s": 0.0,
    "is_moving": false,
    "connected": true,
    "alarm_code": 0,
    "alarm_text": null,
    "status_word": {
      "ready": true,
      "running": false,
      "alarm": false,
      "cmd_complete": true
    }
  }
}
```

#### 状态枚举

| 状态值 | 描述 |
|--------|------|
| **`disconnected`** | 未连接 |
| **`connecting`** | 连接中 |
| **`ready`** | 就绪 |
| **`busy`** | 忙碌（运动中） |
| **`error`** | 错误 |
| **`emergency_stop`** | 急停状态 |

---

### POST /move

执行绝对定位运动。

#### 触发条件
- 用户发起定位运动指令
- 实验流程中的自动定位
- PR路径序列执行

#### 执行步骤
1. 验证设备连接状态和就绪状态
2. 执行**软件限位预校验**，拦截超限位请求
3. 检查驱动器报警状态，报警时拒绝执行
4. 通过 **Modbus RTU** 写入目标位置、速度、加减速参数
5. 等待运动启动确认
6. 返回执行结果

#### 输出标准
- 目标位置在软件限位范围内
- 运动指令下发成功
- 响应包含目标位置信息

#### 异常处理
- 目标位置超限位时返回 **`E3001`** 错误
- 设备未连接时返回 **`E1002`** 错误
- 驱动器报警时返回 **`E1005`** 错误
- 通信失败时记录日志并返回 **`E5002`** 错误

#### 请求

```http
POST /api/v1/motor/move
Content-Type: application/json

{
  "position_mm": 50.0,
  "velocity_mm_s": 100.0,
  "accel_mm_s2": 500.0,
  "decel_mm_s2": 500.0
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`position_mm`** | float | 是 | 软件限位范围内 | 目标位置（毫米） |
| **`velocity_mm_s`** | float | 是 | 1-1000 | 运动速度（毫米/秒） |
| **`accel_mm_s2`** | float | 否 | 10-10000 | 加速度（毫米/秒²），默认 500 |
| **`decel_mm_s2`** | float | 否 | 10-10000 | 减速度（毫米/秒²），默认 500 |

#### 响应

```json
{
  "success": true,
  "message": "运动已启动",
  "data": {
    "target_position_steps": 50000,
    "target_position_mm": 50.0
  }
}
```

#### 错误示例

**超出软件限位**:
```json
{
  "success": false,
  "message": "目标位置超出软件限位",
  "error_code": "E3001",
  "detail": "目标位置 150.000mm 超出软件限位范围 [-100.0mm, 100.0mm]"
}
```

**设备未连接**:
```json
{
  "success": false,
  "message": "设备未连接",
  "error_code": "E1002",
  "detail": "请先调用 /api/v1/motor/connect 连接电机"
}
```

---

### POST /jog

执行 JOG 点动运动。

#### 触发条件
- 用户按下 JOG 控制按钮
- 手动调整电机位置

#### 执行步骤
1. 验证设备连接状态
2. 校验方向参数和速度参数
3. 通过 **Modbus RTU** 启动 JOG 运动
4. 返回执行结果

#### 输出标准
- JOG 运动已启动
- 方向和速度符合请求参数

#### 异常处理
- 参数非法时返回 **`E2001`** 错误
- 设备未连接时返回 **`E1002`** 错误

#### 请求

```http
POST /api/v1/motor/jog
Content-Type: application/json

{
  "direction": 1,
  "velocity_mm_s": 50.0
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`direction`** | int | 是 | 方向：1（正向）或 -1（负向） |
| **`velocity_mm_s`** | float | 是 | JOG 速度（毫米/秒），范围 1-1000 |

#### 响应

```json
{
  "success": true,
  "message": "JOG 正向已启动"
}
```

---

### POST /emergency_stop

执行软件急停，立即停止运动并锁止设备。

#### 触发条件
- 用户点击急停按钮
- 系统检测到危险状态
- 安全保护机制触发

#### 执行步骤
1. **跳过通信队列**，立即执行急停指令
2. 通过 **Modbus RTU** 写入急停寄存器
3. 锁止设备状态，禁止后续运动指令
4. 记录急停操作日志
5. 返回执行结果

#### 输出标准
- 急停指令执行时间 ≤ 1s
- 设备进入 **`emergency_stop`** 状态
- 运动立即停止

#### 异常处理
- 通信失败时记录 FATAL 级别日志
- 急停失败时触发系统级告警

#### 请求

```http
POST /api/v1/motor/emergency_stop
```

#### 响应

```json
{
  "success": true,
  "message": "急停已触发"
}
```

#### 安全说明

- **急停指令具有最高执行优先级**
- 执行后设备进入 **`emergency_stop`** 状态
- 需调用 `/reset` 复位后才能恢复运动

---

### POST /home

执行回零操作。

#### 触发条件
- 系统启动后的初始化
- 位置校准需求
- 实验流程前的归零操作

#### 执行步骤
1. 验证设备连接状态
2. 根据回零模式配置参数
3. 通过 **Modbus RTU** 启动回零
4. 等待回零完成
5. 返回执行结果

#### 输出标准
- 回零运动已启动
- 回零模式符合请求参数

#### 异常处理
- 设备未连接时返回 **`E1002`** 错误
- 回零超时时返回 **`E4004`** 错误

#### 请求

```http
POST /api/v1/motor/home
Content-Type: application/json

{
  "mode": 1
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`mode`** | int | 否 | 回零模式，默认 1 |

#### 回零模式

| 模式值 | 描述 |
|--------|------|
| 0 | 单次找原点 |
| 1 | 双次找原点（推荐） |
| 2 | 找 Z 相脉冲 |

#### 响应

```json
{
  "success": true,
  "message": "回零已启动"
}
```

---

### POST /limits

设置软件限位。

#### 触发条件
- 系统初始化配置
- 用户手动调整限位范围
- 实验参数配置

#### 执行步骤
1. 验证限位参数合法性（负向限位 < 正向限位）
2. 存储限位配置到数据库
3. 更新内存中的限位配置
4. 返回配置结果

#### 输出标准
- 限位配置已更新
- 配置持久化存储

#### 异常处理
- 参数非法时返回 **`E2001`** 错误
- 配置存储失败时返回 **`E7002`** 错误

#### 请求

```http
POST /api/v1/motor/limits
Content-Type: application/json

{
  "positive_mm": 100.0,
  "negative_mm": -100.0,
  "enabled": true
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`positive_mm`** | float | 是 | 正向限位（毫米） |
| **`negative_mm`** | float | 是 | 负向限位（毫米），必须小于 positive_mm |
| **`enabled`** | bool | 否 | 是否启用限位，默认 true |

#### 响应

```json
{
  "success": true,
  "message": "限位已更新: [-100.0mm, 100.0mm]"
}
```

---

### POST /pr/config

配置 PR（程序运行）路径。

#### 触发条件
- PR路径编程配置
- 实验流程预设

#### 执行步骤
1. 验证路径编号和运动模式
2. 校验目标位置在限位范围内
3. 通过 **Modbus RTU** 写入 PR 路径参数
4. 返回配置结果

#### 输出标准
- PR 路径参数已写入驱动器
- 配置可被触发执行

#### 异常处理
- 参数非法时返回 **`E2001`** 错误
- 目标位置超限位时返回 **`E3001`** 错误

#### 请求

```http
POST /api/v1/motor/pr/config
Content-Type: application/json

{
  "path_number": 0,
  "mode": 1,
  "position_mm": 25.0,
  "velocity_mm_s": 100.0,
  "accel_time": 100,
  "decel_time": 100,
  "dwell_time": 0,
  "special_param": 0
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`path_number`** | int | 是 | 0-15 | 路径编号 |
| **`mode`** | int | 是 | 见下表 | 运动模式 |
| **`position_mm`** | float | 是 | 限位范围内 | 目标位置 |
| **`velocity_mm_s`** | float | 是 | 1-1000 | 运动速度 |
| **`accel_time`** | int | 否 | 0-65535 | 加速时间（ms），默认 100 |
| **`decel_time`** | int | 否 | 0-65535 | 减速时间（ms），默认 100 |
| **`dwell_time`** | int | 否 | 0-65535 | 停留时间（ms），默认 0 |
| **`special_param`** | int | 否 | - | 特殊参数 |

#### 运动模式

| 模式值 | 描述 |
|--------|------|
| 0x01 | 绝对位置定位 |
| 0x02 | 相对位置定位 |
| 0x41 | 绝对位置定位（另一种编码） |
| 0x42 | 相对位置定位（另一种编码） |

#### 响应

```json
{
  "success": true,
  "message": "PR路径 0 已配置"
}
```

---

### POST /pr/sequence

执行多 PR 路径联动序列。

#### 触发条件
- 复杂运动轨迹执行
- 多段连续运动控制

#### 执行步骤
1. 验证路径序列有效性
2. 按序列顺序触发各 PR 路径
3. 等待每段运动完成
4. 记录执行结果
5. 返回执行统计

#### 输出标准
- 序列按顺序执行完成
- 返回已执行路径和失败路径列表

#### 异常处理
- 路径执行失败时根据 **`stop_on_error`** 参数决定是否继续
- 记录失败路径信息

#### 请求

```http
POST /api/v1/motor/pr/sequence
Content-Type: application/json

{
  "path_sequence": [0, 1, 2, 3],
  "stop_on_error": true,
  "interval_ms": 100
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`path_sequence`** | int[] | 是 | 路径编号序列 |
| **`stop_on_error`** | bool | 否 | 遇到错误是否停止，默认 true |
| **`interval_ms`** | int | 否 | 路径间间隔时间（ms），默认 100 |

#### 响应

```json
{
  "success": true,
  "message": "PR序列执行完成",
  "data": {
    "executed_paths": [0, 1, 2, 3],
    "failed_paths": [],
    "total_time_ms": 5234
  }
}
```

---

### POST /pr/loop

执行 PR 路径循环。

#### 触发条件
- 循环运动控制
- 周期性实验流程

#### 执行步骤
1. 验证路径序列和循环次数
2. 执行循环运动
3. 记录完成次数
4. 返回执行统计

#### 输出标准
- 循环执行完成
- 返回完成循环次数

#### 异常处理
- 执行失败时根据 **`stop_on_error`** 参数决定是否继续
- 无限循环时需手动停止

#### 请求

```http
POST /api/v1/motor/pr/loop
Content-Type: application/json

{
  "path_sequence": [0, 1],
  "loop_count": 10,
  "stop_on_error": true,
  "interval_ms": 50
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`path_sequence`** | int[] | 是 | 路径编号序列 |
| **`loop_count`** | int | 是 | 循环次数，-1 表示无限循环 |
| **`stop_on_error`** | bool | 否 | 遇到错误是否停止，默认 true |
| **`interval_ms`** | int | 否 | 路径间间隔时间（ms），默认 100 |

#### 响应

```json
{
  "success": true,
  "message": "PR循环执行完成",
  "data": {
    "completed_loops": 10,
    "total_time_ms": 15234
  }
}
```

---

## 电磁铁控制 API

电磁铁控制 API 提供电流设置、扫描模式、磁场-电流校准等功能。

**基础路径**: `/api/v1/electromagnet`  
**最大电流**: 根据设备配置动态确定  
**过流保护阈值**: **10A**

### 端点列表

| 方法 | 端点 | 功能 |
|------|------|------|
| GET | `/status` | 获取电磁铁完整状态 |
| POST | `/current` | 设置恒流模式电流值 |
| POST | `/scan` | 启动扫描模式 |
| POST | `/scan/validate` | 预验证扫描参数 |
| POST | `/scan/stop` | 停止扫描模式 |
| POST | `/scan/pause` | 暂停扫描 |
| POST | `/scan/resume` | 恢复扫描 |
| GET | `/scan/status` | 获取扫描状态 |
| POST | `/calibrate` | 执行磁场-电流校准 |
| GET | `/calibration` | 获取校准数据 |
| DELETE | `/calibration` | 清除校准数据 |
| POST | `/field` | 设置目标磁场值 |
| POST | `/waveform/step` | 执行阶梯波扫描 |
| POST | `/waveform/custom` | 执行自定义波形扫描 |
| POST | `/field_control/start` | 启动磁场闭环控制 |
| POST | `/emergency_stop` | 紧急停止 |

---

### GET /status

获取电磁铁完整状态。

#### 触发条件
- 状态查询
- 实验前设备检查

#### 执行步骤
1. 读取当前电流值
2. 读取磁场传感器数据（如有）
3. 获取扫描状态
4. 检查过流保护状态
5. 返回完整状态

#### 输出标准
- 状态数据完整
- 过流保护状态准确

#### 异常处理
- 设备未连接时返回 **`E1002`** 错误

#### 请求

```http
GET /api/v1/electromagnet/status
```

#### 响应

```json
{
  "success": true,
  "message": "电磁铁状态查询成功",
  "data": {
    "device_id": "electromagnet_01",
    "electromagnet_status": "ready",
    "current_a": 2.5,
    "field_t": 0.5,
    "connected": true,
    "scan_status": {
      "is_scanning": false,
      "mode": null,
      "progress": 0.0
    },
    "overcurrent_triggered": false
  }
}
```

---

### POST /current

设置恒流模式电流值。

#### 触发条件
- 恒流模式电流设置
- 实验参数配置

#### 执行步骤
1. 验证电流值在有效范围内
2. 检查过流保护状态
3. 通过 **Modbus RTU** 写入电流设定值
4. 等待电流稳定
5. 返回执行结果

#### 输出标准
- 电流已设置到目标值
- 响应包含当前电流和限制值

#### 异常处理
- 电流超限时返回 **`E2002`** 错误
- 过流保护触发时返回 **`E1005`** 错误

#### 请求

```http
POST /api/v1/electromagnet/current
Content-Type: application/json

{
  "current": 5.0
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`current`** | float | 是 | 0 - max_current_limit | 目标电流值（安培） |

#### 响应

```json
{
  "success": true,
  "message": "电流已设置为 5.0A",
  "data": {
    "current": 5.0,
    "limit": 10.0
  }
}
```

#### 错误示例

**电流超出范围**:
```json
{
  "success": false,
  "message": "Current 15.0A exceeds device limit 10.0A",
  "error_code": "E2002"
}
```

**过流保护已触发**:
```json
{
  "success": false,
  "message": "过流保护已触发，请先复位",
  "error_code": "E1005",
  "data": {
    "status": "overcurrent"
  }
}
```

---

### POST /scan

启动扫描模式。

#### 触发条件
- 磁滞回线测量
- 磁场扫描实验

#### 执行步骤
1. 验证扫描参数合法性
2. 计算扫描步数和预计时间
3. 启动后台扫描任务
4. 返回扫描启动结果

#### 输出标准
- 扫描任务已启动
- 返回扫描模式和参数

#### 异常处理
- 参数非法时返回 **`E2001`** 错误
- 设备忙碌时返回 **`E1004`** 错误

#### 请求

```http
POST /api/v1/electromagnet/scan
Content-Type: application/json

{
  "mode": "triangular",
  "start_current": 0.0,
  "end_current": 5.0,
  "scan_rate": 0.1,
  "cycles": 1,
  "step_interval_ms": 100
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`mode`** | string | 是 | 扫描模式：**`forward`**、**`reverse`**、**`triangular`** |
| **`start_current`** | float | 是 | 起始电流（A） |
| **`end_current`** | float | 是 | 终止电流（A） |
| **`scan_rate`** | float | 是 | 扫描速率（A/s） |
| **`cycles`** | int | 否 | 循环次数，默认 1 |
| **`step_interval_ms`** | int | 否 | 步进间隔（ms），用于精细控制 |

#### 响应

```json
{
  "success": true,
  "message": "扫描已启动: triangular模式, 0.0A -> 5.0A",
  "data": {
    "mode": "triangular",
    "start_current": 0.0,
    "end_current": 5.0,
    "limit": 10.0
  }
}
```

---

### POST /scan/validate

预验证扫描参数，返回预计扫描时间和警告信息。

#### 触发条件
- 扫描参数预检查
- 实验规划

#### 执行步骤
1. 验证参数范围和合法性
2. 计算预计扫描时间
3. 检查潜在风险
4. 返回验证结果

#### 输出标准
- 返回验证结果和警告信息
- 返回预计扫描时间

#### 异常处理
- 参数非法时返回错误详情

#### 请求

```http
POST /api/v1/electromagnet/scan/validate
Content-Type: application/json

{
  "mode": "triangular",
  "start_current": 0.0,
  "end_current": 5.0,
  "scan_rate": 0.1,
  "cycles": 1
}
```

#### 响应

```json
{
  "success": true,
  "message": "扫描参数验证完成",
  "data": {
    "valid": true,
    "errors": [],
    "warnings": [
      "起始电流 0.0A 接近上限 10.0A"
    ],
    "estimated_duration_s": 100.0
  }
}
```

---

### POST /waveform/step

执行阶梯波扫描。

#### 触发条件
- 阶梯式磁场变化
- 精确控制磁场步进

#### 执行步骤
1. 验证阶梯参数
2. 计算阶梯数量
3. 执行阶梯扫描
4. 返回执行结果

#### 输出标准
- 阶梯扫描已启动
- 返回阶梯数量

#### 异常处理
- 参数非法时返回 **`E2001`** 错误

#### 请求

```http
POST /api/v1/electromagnet/waveform/step
Content-Type: application/json

{
  "start_current": 0.0,
  "end_current": 5.0,
  "step_height": 0.5,
  "hold_time_ms": 1000,
  "ramp_rate": 0.5,
  "bidirectional": true
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`start_current`** | float | 是 | 起始电流（A） |
| **`end_current`** | float | 是 | 终止电流（A） |
| **`step_height`** | float | 是 | 阶梯高度（A） |
| **`hold_time_ms`** | int | 是 | 每阶梯保持时间（ms），最小 10 |
| **`ramp_rate`** | float | 否 | 阶梯间变化速率（A/s），默认 0.5 |
| **`bidirectional`** | bool | 否 | 是否双向扫描，默认 false |

#### 响应

```json
{
  "success": true,
  "message": "阶梯波扫描已启动，共 10 个阶梯",
  "data": {
    "started": true,
    "steps": 10,
    "bidirectional": true
  }
}
```

---

### POST /calibrate

执行磁场-电流校准。

#### 触发条件
- 系统校准
- 磁场测量精度验证

#### 执行步骤
1. 验证校准点数据
2. 执行线性/多项式拟合
3. 存储校准系数
4. 返回校准结果

#### 输出标准
- 校准系数已存储
- 返回校准点数量

#### 异常处理
- 校准点不足时返回 **`E2001`** 错误

#### 请求

```http
POST /api/v1/electromagnet/calibrate
Content-Type: application/json

{
  "calibration_points": [
    {"current": 0.0, "field": 0.0},
    {"current": 1.0, "field": 0.2},
    {"current": 2.0, "field": 0.4},
    {"current": 3.0, "field": 0.6},
    {"current": 4.0, "field": 0.8},
    {"current": 5.0, "field": 1.0}
  ]
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`calibration_points`** | array | 是 | 校准点数组，至少 2 个点 |
| **`calibration_points[].current`** | float | 是 | 电流值（A） |
| **`calibration_points[].field`** | float | 是 | 磁场值（T） |

#### 响应

```json
{
  "success": true,
  "message": "校准完成，共 6 个校准点",
  "data": {
    "point_count": 6
  }
}
```

---

### POST /field_control/start

启动磁场闭环控制（基于磁场传感器的 PID 控制）。

#### 触发条件
- 精确磁场控制
- 磁场稳定性要求高的实验

#### 执行步骤
1. 验证目标磁场和 PID 参数
2. 启动闭环控制任务
3. 持续采样磁场传感器
4. 调整电流输出
5. 返回控制启动结果

#### 输出标准
- 闭环控制已启动
- 返回控制参数

#### 异常处理
- 参数非法时返回 **`E2001`** 错误
- 传感器故障时返回 **`E1005`** 错误

#### 请求

```http
POST /api/v1/electromagnet/field_control/start
Content-Type: application/json

{
  "target_field": 0.5,
  "kp": 1.0,
  "ki": 0.1,
  "kd": 0.01,
  "max_current": 5.0,
  "tolerance": 0.001,
  "sample_interval_ms": 100
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`target_field`** | float | 是 | 0-2T | 目标磁场（T） |
| **`kp`** | float | 否 | - | 比例系数，默认 1.0 |
| **`ki`** | float | 否 | - | 积分系数，默认 0.1 |
| **`kd`** | float | 否 | - | 微分系数，默认 0.01 |
| **`max_current`** | float | 否 | ≤设备限制 | 最大电流限制（A） |
| **`tolerance`** | float | 否 | - | 磁场容差（T），默认 0.001 |
| **`sample_interval_ms`** | int | 否 | - | 采样间隔（ms），默认 100 |

#### 响应

```json
{
  "success": true,
  "message": "磁场闭环控制已启动，目标磁场: 0.5T",
  "data": {
    "started": true,
    "target_field": 0.5,
    "kp": 1.0,
    "ki": 0.1,
    "kd": 0.01
  }
}
```

---

## 温度控制 API

温度控制 API 提供温度设定、PID 参数配置、程序控温等功能。

**基础路径**: `/api/v1/temperature`  
**温度范围**: **77K - 500K**  
**温度单位**: 开尔文（K）

### 端点列表

| 方法 | 端点 | 功能 |
|------|------|------|
| GET | `/status` | 获取温度控制器状态 |
| POST | `/setpoint` | 设置温度设定点 |
| POST | `/pid` | 配置 PID 参数 |
| GET | `/pid` | 获取当前 PID 参数 |
| POST | `/pid/validate` | 验证 PID 参数 |
| POST | `/pid/start` | 启动 PID 控制 |
| POST | `/pid/stop` | 停止 PID 控制 |
| POST | `/program` | 设置并启动温度程序 |
| POST | `/program/stop` | 停止温度程序 |
| POST | `/protection` | 配置温度保护 |
| POST | `/protection/clear` | 清除温度保护状态 |
| POST | `/history` | 获取温度历史记录 |
| POST | `/history/clear` | 清除温度历史记录 |
| GET | `/history/export` | 导出温度历史记录 |

---

### GET /status

获取温度控制器状态。

#### 触发条件
- 温度状态查询
- 实验前设备检查

#### 执行步骤
1. 读取当前温度
2. 读取目标温度
3. 获取 PID 状态
4. 检查保护状态
5. 返回完整状态

#### 输出标准
- 温度数据准确
- 保护状态正确

#### 异常处理
- 设备未连接时返回 **`E1002`** 错误

#### 请求

```http
GET /api/v1/temperature/status
```

#### 响应

```json
{
  "success": true,
  "message": "温度控制器状态查询成功",
  "data": {
    "device_id": "temperature_controller",
    "status": "ready",
    "current_temperature": 298.15,
    "current_temperature_celsius": 25.0,
    "target_temperature": 300.0,
    "target_temperature_celsius": 26.85,
    "heater_power": 15.5,
    "pid_enabled": true,
    "program_running": false,
    "program_segment": 0,
    "protection_active": false,
    "protection_type": null,
    "connected": true,
    "simulation": false
  }
}
```

---

### POST /setpoint

设置温度设定点。

#### 触发条件
- 温度设定
- 恒温实验配置

#### 执行步骤
1. 验证温度范围
2. 写入温度设定值
3. 返回设定结果

#### 输出标准
- 温度设定值已写入
- 返回开尔文和摄氏温度

#### 异常处理
- 温度超限时返回 **`E2002`** 错误

#### 请求

```http
POST /api/v1/temperature/setpoint
Content-Type: application/json

{
  "temperature": 350.0
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`temperature`** | float | 是 | 77-500K | 目标温度（开尔文） |

#### 响应

```json
{
  "success": true,
  "message": "温度设定点已设置为 350.0K (76.9°C)",
  "data": {
    "temperature": 350.0,
    "temperature_celsius": 76.85
  }
}
```

---

### POST /pid

配置 PID 参数。

#### 触发条件
- PID 参数调整
- 温度控制优化

#### 执行步骤
1. 验证 PID 参数范围
2. 写入 PID 参数
3. 返回配置结果

#### 输出标准
- PID 参数已更新
- 返回完整参数配置

#### 异常处理
- 参数超限时返回 **`E2002`** 错误

#### 请求

```http
POST /api/v1/temperature/pid
Content-Type: application/json

{
  "kp": 10.0,
  "ki": 0.5,
  "kd": 1.0,
  "setpoint": 300.0
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`kp`** | float | 是 | 0.1-100 | 比例系数 |
| **`ki`** | float | 是 | 0.001-10 | 积分系数 |
| **`kd`** | float | 是 | 0.001-10 | 微分系数 |
| **`setpoint`** | float | 是 | 77-500K | 设定温度（K） |

#### 响应

```json
{
  "success": true,
  "message": "PID参数已更新: Kp=10.0, Ki=0.5, Kd=1.0, setpoint=300.0K",
  "data": {
    "kp": 10.0,
    "ki": 0.5,
    "kd": 1.0,
    "setpoint": 300.0
  }
}
```

---

### POST /program

设置并启动多段温度程序。

#### 触发条件
- 程序控温
- 复杂温度曲线实验

#### 执行步骤
1. 验证程序段参数
2. 配置温度程序
3. 启动程序执行
4. 返回程序信息

#### 输出标准
- 温度程序已启动
- 返回程序段数量

#### 异常处理
- 参数非法时返回 **`E2001`** 错误

#### 请求

```http
POST /api/v1/temperature/program
Content-Type: application/json

{
  "segments": [
    {
      "target_temperature": 350.0,
      "ramp_rate": 2.0,
      "hold_time": 600
    },
    {
      "target_temperature": 300.0,
      "ramp_rate": -1.0,
      "hold_time": 300
    }
  ]
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`segments`** | array | 是 | 温度程序段数组 |
| **`segments[].target_temperature`** | float | 是 | 目标温度（K） |
| **`segments[].ramp_rate`** | float | 是 | 升降温速率（K/min），正值为升温，负值为降温 |
| **`segments[].hold_time`** | int | 是 | 保持时间（秒） |

#### 响应

```json
{
  "success": true,
  "message": "温度程序已启动，共 2 个程序段",
  "data": {
    "segment_count": 2
  }
}
```

---

### POST /protection

配置温度保护参数。

#### 触发条件
- 安全保护配置
- 温度限制设置

#### 执行步骤
1. 验证保护参数
2. 存储保护配置
3. 返回配置结果

#### 输出标准
- 保护参数已配置
- 返回保护阈值

#### 异常处理
- 参数非法时返回 **`E2001`** 错误

#### 请求

```http
POST /api/v1/temperature/protection
Content-Type: application/json

{
  "max_temperature": 450.0,
  "min_temperature": 100.0,
  "max_deviation": 10.0
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`max_temperature`** | float | 是 | 高温保护阈值（K） |
| **`min_temperature`** | float | 是 | 低温保护阈值（K） |
| **`max_deviation`** | float | 是 | 最大温度偏差（K） |

#### 响应

```json
{
  "success": true,
  "message": "保护配置已更新: 高温=450.0K, 低温=100.0K",
  "data": {
    "max_temperature": 450.0,
    "min_temperature": 100.0
  }
}
```

---

## 压电陶瓷控制 API

压电陶瓷控制 API 提供电压/位移控制、校准管理等功能。

**基础路径**: `/api/v1/piezo`  
**电压范围**: **0-150V**  
**位移范围**: **0-100μm**

### 端点列表

| 方法 | 端点 | 功能 |
|------|------|------|
| GET | `/status` | 获取压电陶瓷控制器状态 |
| POST | `/voltage` | 设置电压值（开环模式） |
| GET | `/voltage` | 获取当前电压值 |
| POST | `/displacement` | 设置位移值（闭环模式） |
| GET | `/displacement` | 获取当前位移值 |
| POST | `/control_mode` | 切换控制模式 |
| GET | `/mode` | 获取当前控制模式 |
| POST | `/calibration/point` | 添加校准点 |
| POST | `/calibrate/perform` | 执行校准拟合 |
| GET | `/calibration` | 获取校准数据 |
| DELETE | `/calibrate` | 清除校准数据 |
| POST | `/zero` | 归零位置 |
| POST | `/max_extend` | 最大伸展 |

---

### POST /voltage

设置压电陶瓷电压（开环控制）。

#### 触发条件
- 开环电压控制
- 快速电压调整

#### 执行步骤
1. 验证电压范围
2. 写入电压设定值
3. 读取当前位移
4. 返回执行结果

#### 输出标准
- 电压已设置
- 返回电压和位移值

#### 异常处理
- 电压超限时返回 **`E2002`** 错误

#### 请求

```http
POST /api/v1/piezo/voltage
Content-Type: application/json

{
  "voltage_v": 75.0
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`voltage_v`** | float | 是 | 0-150V | 目标电压值 |

#### 响应

```json
{
  "success": true,
  "message": "电压已设置为 75.000V",
  "data": {
    "current_voltage_v": 75.0,
    "current_displacement_um": 50.0
  }
}
```

---

### POST /displacement

设置压电陶瓷位移（闭环控制）。

#### 触发条件
- 闭环位移控制
- 精确位移定位

#### 执行步骤
1. 验证位移范围
2. 根据校准数据计算电压
3. 写入电压设定值
4. 返回执行结果

#### 输出标准
- 位移已设置
- 返回电压和位移值

#### 异常处理
- 位移超限时返回 **`E2002`** 错误
- 未校准时返回 **`E1008`** 错误

#### 请求

```http
POST /api/v1/piezo/displacement
Content-Type: application/json

{
  "displacement_um": 50.0
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`displacement_um`** | float | 是 | 0-100μm | 目标位移值 |

#### 响应

```json
{
  "success": true,
  "message": "位移已设置为 50.000μm",
  "data": {
    "current_voltage_v": 75.0,
    "current_displacement_um": 50.0
  }
}
```

---

### POST /calibration/point

添加校准点。

#### 触发条件
- 压电陶瓷校准
- 电压-位移关系标定

#### 执行步骤
1. 验证校准点参数
2. 存储校准点数据
3. 返回校准点信息

#### 输出标准
- 校准点已添加
- 返回校准点数据

#### 异常处理
- 参数非法时返回 **`E2001`** 错误

#### 请求

```http
POST /api/v1/piezo/calibration/point
Content-Type: application/json

{
  "voltage_v": 75.0,
  "displacement_um": 50.0
}
```

#### 响应

```json
{
  "success": true,
  "message": "校准点已添加: 75.0V -> 50.0μm",
  "data": {
    "voltage_v": 75.0,
    "displacement_um": 50.0
  }
}
```

---

## 微电流采集 API

微电流采集 API 提供多通道同步采集、滤波处理、信噪比计算等功能。

**基础路径**: `/api/v1/ammeter`  
**通道数**: **4**  
**采样率**: **1Hz - 1kHz**  
**电流范围**: **1pA - 1mA**

### 端点列表

| 方法 | 端点 | 功能 |
|------|------|------|
| GET | `/status` | 获取设备状态信息 |
| POST | `/start` | 启动微电流采集 |
| POST | `/stop` | 停止微电流采集 |
| GET | `/data` | 获取实时采集数据 |
| POST | `/channel/config` | 配置指定通道参数 |
| POST | `/clear_buffer` | 清空数据缓冲区 |
| GET | `/snr/{channel}` | 获取指定通道信噪比 |

---

### GET /status

获取设备状态信息。

#### 触发条件
- 设备状态查询
- 采集前检查

#### 执行步骤
1. 读取设备连接状态
2. 获取采样率配置
3. 读取缓冲区使用情况
4. 返回完整状态

#### 输出标准
- 状态数据完整
- 缓冲区信息准确

#### 异常处理
- 设备未连接时返回 **`E1002`** 错误

#### 请求

```http
GET /api/v1/ammeter/status
```

#### 响应

```json
{
  "device_id": "picoammeter",
  "status": "ready",
  "simulation": false,
  "sample_rate": 100.0,
  "is_acquiring": false,
  "buffer_usage": [0, 0, 0, 0],
  "channel_configs": [
    {
      "enabled": true,
      "range": "1uA",
      "filter": "none",
      "offset": 0.0
    }
  ]
}
```

---

### POST /start

启动微电流采集。

#### 触发条件
- 开始数据采集
- 实验测量启动

#### 执行步骤
1. 验证采样率和通道配置
2. 初始化采集缓冲区
3. 启动采集任务
4. 返回启动结果

#### 输出标准
- 采集已启动
- 返回采样率和通道配置

#### 异常处理
- 参数非法时返回 **`E2001`** 错误
- 设备忙碌时返回 **`E1004`** 错误

#### 请求

```http
POST /api/v1/ammeter/start
Content-Type: application/json

{
  "sample_rate": 100.0,
  "channels": [0, 1, 2, 3],
  "buffer_size": 1000
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`sample_rate`** | float | 是 | 1-1000 | 采样率（Hz） |
| **`channels`** | int[] | 否 | 0-3 | 启用的通道列表，默认全部 |
| **`buffer_size`** | int | 否 | - | 缓冲区大小，默认 1000 |

#### 响应

```json
{
  "success": true,
  "message": "采集已启动，采样率 100.0Hz",
  "data": {
    "sample_rate": 100.0,
    "channels": [0, 1, 2, 3]
  }
}
```

---

### GET /data

获取实时采集数据。

#### 触发条件
- 实时数据读取
- 数据分析处理

#### 执行步骤
1. 从缓冲区读取数据
2. 应用滤波处理
3. 计算信噪比
4. 返回数据列表

#### 输出标准
- 数据格式正确
- 包含时间戳和信噪比

#### 异常处理
- 缓冲区为空时返回空数据

#### 请求

```http
GET /api/v1/ammeter/data?channel=0&count=10
```

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`channel`** | int | 否 | 通道号（0-3），不指定则返回所有通道 |
| **`count`** | int | 否 | 获取数据点数量，不指定则仅返回最新数据 |

#### 响应

```json
{
  "success": true,
  "message": "Retrieved 10 data points",
  "is_acquiring": true,
  "data": [
    {
      "channel": 0,
      "current_pa": 150.5,
      "timestamp": 123.456,
      "snr_db": 45.2,
      "raw_current_pa": 151.2,
      "noise_rms_pa": 0.8,
      "signal_rms_pa": 150.5
    }
  ]
}
```

---

### POST /channel/config

配置指定通道参数。

#### 触发条件
- 通道参数配置
- 量程和滤波设置

#### 执行步骤
1. 验证通道号和参数
2. 配置量程和滤波
3. 返回配置结果

#### 输出标准
- 通道已配置
- 返回配置参数

#### 异常处理
- 通道号非法时返回 **`E2001`** 错误

#### 请求

```http
POST /api/v1/ammeter/channel/config
Content-Type: application/json

{
  "channel": 0,
  "enabled": true,
  "current_range": "1uA",
  "filter_type": "lowpass",
  "filter_cutoff": 10.0,
  "filter_window": 5,
  "offset": 0.0
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`channel`** | int | 是 | 通道号（0-3） |
| **`enabled`** | bool | 否 | 是否启用 |
| **`current_range`** | string | 否 | 电流量程 |
| **`filter_type`** | string | 否 | 滤波类型：**`none`**、**`lowpass`**、**`moving_average`**、**`median`** |
| **`filter_cutoff`** | float | 否 | 低通滤波截止频率（Hz） |
| **`filter_window`** | int | 否 | 滤波窗口大小 |
| **`offset`** | float | 否 | 电流偏移校准值（pA） |

#### 电流量程选项

| 量程 | 分辨率 |
|------|--------|
| **`1nA`** | 1pA |
| **`10nA`** | 10pA |
| **`100nA`** | 100pA |
| **`1uA`** | 1nA |
| **`10uA`** | 10nA |
| **`100uA`** | 100nA |
| **`1mA`** | 1μA |

#### 响应

```json
{
  "success": true,
  "message": "Channel 0 configured"
}
```

---

### GET /snr/{channel}

获取指定通道的信噪比。

#### 触发条件
- 信噪比分析
- 信号质量评估

#### 执行步骤
1. 读取指定通道数据
2. 计算信号和噪声 RMS
3. 计算信噪比
4. 返回计算结果

#### 输出标准
- 信噪比计算准确
- 返回窗口大小

#### 异常处理
- 通道号非法时返回 **`E2001`** 错误
- 数据不足时返回 **`E2001`** 错误

#### 请求

```http
GET /api/v1/ammeter/snr/0?window_size=100
```

#### 路径参数

| 参数 | 类型 | 描述 |
|------|------|------|
| **`channel`** | int | 通道号（0-3） |

#### 查询参数

| 参数 | 类型 | 描述 |
|------|------|------|
| **`window_size`** | int | 计算窗口大小 |

#### 响应

```json
{
  "success": true,
  "message": "SNR计算成功",
  "data": {
    "channel": 0,
    "snr_db": 45.2,
    "window_size": 100
  }
}
```

---

## 错误码参考

### 设备错误 (E1xxx)

| 错误码 | 名称 | 描述 |
|--------|------|------|
| **E1001** | DEVICE_NOT_INITIALIZED | 设备未初始化 |
| **E1002** | DEVICE_NOT_CONNECTED | 设备未连接 |
| **E1003** | DEVICE_IN_EMERGENCY_STOP | 设备处于急停状态 |
| **E1004** | DEVICE_BUSY | 设备忙碌 |
| **E1005** | DEVICE_ERROR | 设备故障 |
| **E1006** | DEVICE_NOT_FOUND | 设备不存在 |
| **E1007** | DEVICE_TIMEOUT | 设备响应超时 |
| **E1008** | DEVICE_CALIBRATION_POSITION | 设备校准位置错误 |

### 参数错误 (E2xxx)

| 错误码 | 名称 | 描述 |
|--------|------|------|
| **E2001** | INVALID_PARAMETER | 无效参数 |
| **E2002** | PARAM_OUT_OF_RANGE | 参数超限 |
| **E2003** | MISSING_PARAMETER | 参数缺失 |
| **E2004** | PARAM_TYPE_ERROR | 参数类型错误 |
| **E2005** | PARAM_FORMAT_ERROR | 参数格式错误 |
| **E2006** | PARAM_DUPLICATE | 参数重复 |

### 限位错误 (E3xxx)

| 错误码 | 名称 | 描述 |
|--------|------|------|
| **E3001** | SOFT_LIMIT_EXCEEDED | 软件限位超限 |
| **E3002** | HARDWARE_LIMIT_TRIGGERED | 硬件限位触发 |
| **E3003** | LIMIT_LOCKOUT_ACTIVE | 限位锁定激活 |
| **E3004** | LIMIT_VERIFICATION_FAILED | 限位验证失败 |
| **E3005** | LIMIT_SYNC_FAILED | 限位同步失败 |
| **E3006** | LIMIT_CONFIG_INVALID | 限位配置无效 |

### 操作错误 (E4xxx)

| 错误码 | 名称 | 描述 |
|--------|------|------|
| **E4001** | OPERATION_FAILED | 操作失败 |
| **E4002** | MOTION_FAILED | 运动失败 |
| **E4003** | CONNECTION_FAILED | 连接失败 |
| **E4004** | OPERATION_TIMEOUT | 操作超时 |
| **E4005** | OPERATION_CANCELLED | 操作已取消 |
| **E4006** | OPERATION_NOT_ALLOWED | 操作不允许 |
| **E4007** | OPERATION_IN_PROGRESS | 操作进行中 |

### 系统错误 (E5xxx)

| 错误码 | 名称 | 描述 |
|--------|------|------|
| **E5001** | INTERNAL_ERROR | 内部错误 |
| **E5002** | COMMUNICATION_ERROR | 通信错误 |
| **E5003** | TIMEOUT_ERROR | 超时错误 |
| **E5000** | DATABASE_ERROR | 数据库错误 |
| **E5005** | CACHE_ERROR | 缓存错误 |
| **E5006** | FILE_SYSTEM_ERROR | 文件系统错误 |
| **E5007** | CONFIG_ERROR | 配置错误 |
| **E5008** | SERVICE_UNAVAILABLE | 服务不可用 |

---

## 调用示例

### Python 示例

```python
import httpx
import asyncio

BASE_URL = "http://localhost:8000/api/v1"

async def motor_control_example():
    """电机控制完整示例"""
    async with httpx.AsyncClient(timeout=30.0) as client:
        # 1. 连接电机
        response = await client.post(f"{BASE_URL}/motor/connect")
        print(f"连接结果: {response.json()}")
        
        # 2. 设置限位
        response = await client.post(
            f"{BASE_URL}/motor/limits",
            json={"positive_mm": 100.0, "negative_mm": -100.0}
        )
        print(f"限位设置: {response.json()}")
        
        # 3. 执行绝对定位
        response = await client.post(
            f"{BASE_URL}/motor/move",
            json={
                "position_mm": 50.0,
                "velocity_mm_s": 100.0
            }
        )
        print(f"运动结果: {response.json()}")
        
        # 4. 查询状态
        response = await client.get(f"{BASE_URL}/motor/status")
        print(f"电机状态: {response.json()}")

async def electromagnet_scan_example():
    """电磁铁扫描示例"""
    async with httpx.AsyncClient(timeout=60.0) as client:
        # 1. 验证扫描参数
        response = await client.post(
            f"{BASE_URL}/electromagnet/scan/validate",
            json={
                "mode": "triangular",
                "start_current": 0.0,
                "end_current": 5.0,
                "scan_rate": 0.1,
                "cycles": 1
            }
        )
        print(f"参数验证: {response.json()}")
        
        # 2. 启动扫描
        response = await client.post(
            f"{BASE_URL}/electromagnet/scan",
            json={
                "mode": "triangular",
                "start_current": 0.0,
                "end_current": 5.0,
                "scan_rate": 0.1,
                "cycles": 1
            }
        )
        print(f"扫描启动: {response.json()}")

if __name__ == "__main__":
    asyncio.run(motor_control_example())
```

### cURL 示例

```bash
# 获取电机状态
curl -X GET http://localhost:8000/api/v1/motor/status

# 执行电机定位
curl -X POST http://localhost:8000/api/v1/motor/move \
  -H "Content-Type: application/json" \
  -d '{"position_mm": 50.0, "velocity_mm_s": 100.0}'

# 设置电磁铁电流
curl -X POST http://localhost:8000/api/v1/electromagnet/current \
  -H "Content-Type: application/json" \
  -d '{"current": 5.0}'

# 启动温度程序
curl -X POST http://localhost:8000/api/v1/temperature/program \
  -H "Content-Type: application/json" \
  -d '{
    "segments": [
      {"target_temperature": 350.0, "ramp_rate": 2.0, "hold_time": 600}
    ]
  }'

# 启动微电流采集
curl -X POST http://localhost:8000/api/v1/ammeter/start \
  -H "Content-Type: application/json" \
  -d '{"sample_rate": 100.0, "channels": [0, 1, 2, 3]}'

# 紧急停止（所有设备）
curl -X POST http://localhost:8000/api/v1/motor/emergency_stop
curl -X POST http://localhost:8000/api/v1/electromagnet/emergency_stop
```

---

## 安全注意事项

1. **急停操作**: 所有设备均支持急停操作，**急停指令具有最高执行优先级**
2. **限位保护**: 运动控制前必须配置软件限位，防止机械撞机
3. **过流保护**: 电磁铁具有过流保护机制，触发后需手动复位
4. **温度保护**: 温控系统具有过温/欠温保护，触发后需清除保护状态
5. **实验值守**: 实验运行时必须有人值守，禁止无人值守运行

---

## 关联上下文

→ 关联：[API概览 - 错误码体系](./00-api-overview.md#错误码体系)
→ 关联：[数据分析API - 磁滞回线分析](./02-data-analysis-api.md#磁滞回线分析-api)
→ 关联：[实验管理API - 实验创建与启动](./03-experiment-management-api.md#实验创建与启动-api)
→ 关联：[系统监控API - 设备健康检查](./04-system-monitoring-api.md#get-healthdevices)

---

## 📋 版本历史

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本发布，完成设备控制API文档 | CAUC-SEP Team |

---

**文档版本**: v1.0.0  
**API 版本**: v1  
**维护团队**: CAUC-SEP Team
