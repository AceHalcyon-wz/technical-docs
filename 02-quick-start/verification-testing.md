# 验证测试

## 📌 元数据
- 文档版本：v2.0
- 最后更新：2026-03-28
- 检索标签：#验证测试 #功能测试 #性能测试 #故障排查
- 关联模块：环境要求、安装配置
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 概述

本文档提供 **CAUC-SEP 自旋电子器件实验平台** 的验证和测试指南，帮助用户确认系统安装正确并能够正常运行。

---

## 1. 验证安装

### 1.1 后端服务验证

#### 检查服务状态

**触发条件**：后端服务启动后
**执行步骤**：
1. 使用 curl 或 PowerShell 发送请求
2. 检查响应状态码和内容

```bash
# 使用 curl 检查
curl http://127.0.0.1:8000

# 或使用 PowerShell
Invoke-WebRequest -Uri http://127.0.0.1:8000 | Select-Object -ExpandProperty Content
```

预期响应：

```json
{
  "name": "CAUC-SEP 自旋电子实验平台",
  "version": "3.5.0",
  "status": "running",
  "devices": {
    "stepper": true,
    "electromagnet": true,
    "temperature": true,
    "piezo": true,
    "ammeter": true
  }
}
```

**输出标准**：
- HTTP 状态码为 200
- 响应 JSON 包含 `name`、`version`、`status` 字段
- `status` 值为 `running`

#### 访问 API 文档

| 文档类型 | 地址 | 说明 |
|---------|------|-----|
| **Swagger UI** | http://127.0.0.1:8000/docs | 交互式 API 文档 |
| **ReDoc** | http://127.0.0.1:8000/redoc | 精美 API 文档 |
| **OpenAPI JSON** | http://127.0.0.1:8000/openapi.json | OpenAPI 规范 |

#### 健康检查接口

**触发条件**：验证系统健康状态
**执行步骤**：
1. 发送健康检查请求
2. 检查各项状态

```bash
# 健康检查
curl http://127.0.0.1:8000/api/health

# 详细健康检查
curl http://127.0.0.1:8000/api/health/detailed
```

预期响应：

```json
{
  "status": "healthy",
  "timestamp": "2024-03-15T10:30:00Z",
  "checks": {
    "database": "ok",
    "devices": "ok",
    "memory": {
      "used_mb": 256,
      "total_mb": 16384,
      "percent": 1.56
    }
  }
}
```

**输出标准**：
- `status` 值为 `healthy`
- 所有检查项状态为 `ok`

### 1.2 前端应用验证

#### 访问前端应用

**触发条件**：前端服务启动后
**执行步骤**：
1. 打开浏览器
2. 访问前端地址
3. 检查页面状态

浏览器访问：http://localhost:5173

预期结果：
- 页面正常加载
- 显示登录界面
- 无控制台错误

#### 检查前端构建

**触发条件**：验证前端构建配置
**执行步骤**：
1. 进入前端目录
2. 执行构建命令
3. 预览构建结果

```bash
cd frontend

# 构建生产版本
npm run build

# 预览构建结果
npm run preview
```

**输出标准**：
- 构建成功，无错误
- `dist` 目录生成
- 预览服务正常运行

### 1.3 数据库验证

**触发条件**：验证数据库连接和表结构
**执行步骤**：
1. 检查数据库文件
2. 查询表结构

```bash
# 检查 SQLite 数据库文件
ls -l backend/cauc_sep.db

# 或使用 Python 检查
cd backend
python -c "
from sqlalchemy import create_engine, inspect
engine = create_engine('sqlite:///./cauc_sep.db')
inspector = inspect(engine)
tables = inspector.get_table_names()
print(f'数据库表: {tables}')
"
```

**输出标准**：
- 数据库文件存在
- 显示数据库表列表

---

## 2. 访问地址汇总

### 2.1 开发环境地址

| 服务 | 地址 | 说明 |
|-----|------|-----|
| **前端应用** | http://localhost:5173 | Vue 开发服务器 |
| **后端 API** | http://127.0.0.1:8000 | FastAPI 服务 |
| **API 文档** | http://127.0.0.1:8000/docs | Swagger UI |
| **ReDoc 文档** | http://127.0.0.1:8000/redoc | ReDoc 文档 |
| **WebSocket** | ws://127.0.0.1:8000/ws | WebSocket 连接 |

### 2.2 生产环境地址

| 服务 | 地址 | 说明 |
|-----|------|-----|
| 应用入口 | https://your-domain.com | 生产环境入口 |
| API 服务 | https://api.your-domain.com | 后端 API |
| WebSocket | wss://api.your-domain.com/ws | 安全 WebSocket |

---

## 3. 服务状态检查

### 3.1 后端服务检查

#### 检查进程状态

**Windows (PowerShell)**：

**触发条件**：验证后端服务运行状态
**执行步骤**：
1. 执行进程查询命令
2. 检查端口占用

```powershell
# 检查 Python 进程
Get-Process python -ErrorAction SilentlyContinue | Select-Object Id, ProcessName, StartTime

# 检查端口占用
Get-NetTCPConnection -LocalPort 8000 -ErrorAction SilentlyContinue
```

**输出标准**：
- 显示 Python 进程信息
- 端口 **8000** 处于监听状态

**Linux/macOS**：

```bash
# 检查进程
ps aux | grep python | grep main.py

# 检查端口
lsof -i :8000
# 或
netstat -tlnp | grep 8000
```

#### 检查日志

**触发条件**：排查服务异常
**执行步骤**：
1. 查看日志文件
2. 检查错误信息

```bash
# 查看后端日志
tail -f backend/logs/app.log

# 或直接查看控制台输出
```

### 3.2 前端服务检查

#### 检查进程状态

**Windows (PowerShell)**：

**触发条件**：验证前端服务运行状态
**执行步骤**：
1. 执行进程查询命令
2. 检查端口占用

```powershell
# 检查 Node 进程
Get-Process node -ErrorAction SilentlyContinue | Select-Object Id, ProcessName, StartTime

# 检查端口占用
Get-NetTCPConnection -LocalPort 5173 -ErrorAction SilentlyContinue
```

**输出标准**：
- 显示 Node 进程信息
- 端口 **5173** 处于监听状态

**Linux/macOS**：

```bash
# 检查进程
ps aux | grep node | grep vite

# 检查端口
lsof -i :5173
```

### 3.3 设备连接检查

#### 检查设备状态

**触发条件**：验证设备连接状态
**执行步骤**：
1. 发送设备状态查询请求
2. 检查响应内容

```bash
# 通过 API 检查设备状态
curl http://127.0.0.1:8000/api/devices/status
```

预期响应：

```json
{
  "devices": [
    {
      "id": "stepper_01",
      "name": "步进电机",
      "type": "stepper",
      "status": "connected",
      "simulation": true
    },
    {
      "id": "electromagnet_01",
      "name": "电磁铁",
      "type": "electromagnet",
      "status": "connected",
      "simulation": true
    }
  ]
}
```

**输出标准**：
- 返回设备列表
- 设备 `status` 为 `connected`

#### 检查串口连接

**Windows (PowerShell)**：

**触发条件**：验证串口设备连接
**执行步骤**：
1. 列出所有串口
2. 检查特定串口状态

```powershell
# 列出所有串口
Get-WMIObject Win32_SerialPort | Format-Table DeviceID, Description

# 检查特定串口
mode COM3
```

**输出标准**：显示可用串口列表

**Linux**：

```bash
# 列出串口设备
ls -l /dev/ttyUSB* /dev/ttyACM* 2>/dev/null

# 检查串口权限
ls -l /dev/ttyUSB0
# 应显示: crw-rw---- 1 root dialout ...
```

---

## 4. 功能测试

### 4.1 用户认证测试

#### 注册新用户

**触发条件**：测试用户注册功能
**执行步骤**：
1. 发送注册请求
2. 检查响应内容

```bash
# 使用 curl 注册
curl -X POST http://127.0.0.1:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com",
    "password": "Test123456"
  }'
```

预期响应：

```json
{
  "message": "用户注册成功",
  "user": {
    "id": 1,
    "username": "testuser",
    "email": "test@example.com"
  }
}
```

**输出标准**：
- HTTP 状态码为 201
- 返回用户信息

#### 用户登录

**触发条件**：测试用户登录功能
**执行步骤**：
1. 发送登录请求
2. 获取访问令牌

```bash
# 登录获取令牌
curl -X POST http://127.0.0.1:8000/api/auth/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=testuser&password=Test123456"
```

预期响应：

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in": 1800
}
```

**输出标准**：
- 返回 `access_token`
- `token_type` 为 `bearer`

#### 访问受保护接口

**触发条件**：测试认证保护机制
**执行步骤**：
1. 使用令牌访问接口
2. 检查响应状态

```bash
# 使用令牌访问
curl http://127.0.0.1:8000/api/auth/me \
  -H "Authorization: Bearer <your_access_token>"
```

**输出标准**：
- 返回当前用户信息
- 无认证错误

### 4.2 设备控制测试

#### 步进电机测试

**触发条件**：测试步进电机控制功能
**执行步骤**：
1. 获取电机状态
2. 发送运动指令
3. 停止电机

```bash
# 获取电机状态
curl http://127.0.0.1:8000/api/devices/stepper/stepper_01/status

# 移动电机
curl -X POST http://127.0.0.1:8000/api/devices/stepper/stepper_01/move \
  -H "Content-Type: application/json" \
  -d '{"position": 10.0, "speed": 500}'

# 停止电机
curl -X POST http://127.0.0.1:8000/api/devices/stepper/stepper_01/stop
```

**输出标准**：
- 状态查询返回电机信息
- 运动指令返回成功
- 停止指令返回成功

#### 电磁铁测试

**触发条件**：测试电磁铁控制功能
**执行步骤**：
1. 设置电流值
2. 获取当前状态

```bash
# 设置电流
curl -X POST http://127.0.0.1:8000/api/devices/electromagnet/electromagnet_01/set_current \
  -H "Content-Type: application/json" \
  -d '{"current": 5.0}'

# 获取当前状态
curl http://127.0.0.1:8000/api/devices/electromagnet/electromagnet_01/status
```

**输出标准**：
- 电流设置成功
- 状态查询返回当前电流值

### 4.3 实验流程测试

#### 创建实验

**触发条件**：测试实验创建功能
**执行步骤**：
1. 发送创建请求
2. 获取实验 ID

```bash
# 创建新实验
curl -X POST http://127.0.0.1:8000/api/experiments/create \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your_token>" \
  -d '{
    "name": "测试实验",
    "description": "验证测试实验",
    "type": "hysteresis"
  }'
```

#### 执行实验

**触发条件**：测试实验执行流程
**执行步骤**：
1. 启动实验
2. 查询状态
3. 停止实验

```bash
# 启动实验
curl -X POST http://127.0.0.1:8000/api/experiments/<experiment_id>/start

# 查询实验状态
curl http://127.0.0.1:8000/api/experiments/<experiment_id>/status

# 停止实验
curl -X POST http://127.0.0.1:8000/api/experiments/<experiment_id>/stop
```

**输出标准**：
- 实验启动成功
- 状态查询返回实验进度
- 实验停止成功

### 4.4 WebSocket 连接测试

#### 使用 JavaScript 测试

**触发条件**：测试 WebSocket 实时通信
**执行步骤**：
1. 创建 WebSocket 连接
2. 发送订阅消息
3. 接收实时数据

```javascript
// 在浏览器控制台执行
const ws = new WebSocket('ws://127.0.0.1:8000/ws')

ws.onopen = () => {
  console.log('WebSocket 连接成功')
  ws.send(JSON.stringify({ type: 'subscribe', channel: 'device_status' }))
}

ws.onmessage = (event) => {
  console.log('收到消息:', JSON.parse(event.data))
}

ws.onerror = (error) => {
  console.error('WebSocket 错误:', error)
}

ws.onclose = () => {
  console.log('WebSocket 连接关闭')
}
```

**输出标准**：
- 连接成功日志
- 收到订阅确认消息
- 收到实时数据推送

#### 使用 Python 测试

**触发条件**：使用 Python 测试 WebSocket
**执行步骤**：
1. 安装 websockets 库
2. 执行测试脚本

```python
import asyncio
import websockets
import json

async def test_websocket():
    """测试 WebSocket 连接"""
    uri = "ws://127.0.0.1:8000/ws"
    
    async with websockets.connect(uri) as websocket:
        # 发送订阅消息
        await websocket.send(json.dumps({
            "type": "subscribe",
            "channel": "device_status"
        }))
        
        # 接收消息
        while True:
            message = await websocket.recv()
            data = json.loads(message)
            print(f"收到消息: {data}")
            
            if data.get("type") == "connected":
                print("WebSocket 连接成功")
                break

# 运行测试
asyncio.run(test_websocket())
```

**输出标准**：
- 显示连接成功
- 收到订阅确认消息

---

## 5. 自动化测试

### 5.1 后端单元测试

**触发条件**：运行后端测试套件
**执行步骤**：
1. 进入后端目录
2. 执行测试命令
3. 查看测试报告

```bash
cd backend

# 运行所有测试
pytest

# 运行特定测试文件
pytest tests/test_devices.py

# 生成覆盖率报告
pytest --cov=. --cov-report=html

# 详细输出
pytest -v --tb=short
```

**输出标准**：
- 所有测试通过
- 覆盖率报告生成

### 5.2 前端单元测试

**触发条件**：运行前端测试套件
**执行步骤**：
1. 进入前端目录
2. 执行测试命令
3. 查看测试报告

```bash
cd frontend

# 运行测试
npm run test

# 运行测试（单次）
npm run test:run

# 生成覆盖率报告
npm run test:coverage

# UI 模式运行测试
npm run test:ui
```

**输出标准**：
- 所有测试通过
- 覆盖率报告生成

### 5.3 端到端测试

**触发条件**：运行 E2E 测试
**执行步骤**：
1. 进入前端目录
2. 执行 E2E 测试命令
3. 查看测试报告

```bash
cd frontend

# 运行 E2E 测试
npm run test:e2e

# UI 模式运行 E2E 测试
npm run test:e2e:ui

# 调试模式
npm run test:e2e:debug

# 查看测试报告
npm run test:e2e:report
```

**输出标准**：
- 所有 E2E 测试通过
- 测试报告生成

---

## 6. 性能测试

### 6.1 API 性能测试

使用 `locust` 进行负载测试：

```python
# locustfile.py
from locust import HttpUser, task, between

class APIUser(HttpUser):
    """API 负载测试用户"""
    wait_time = between(1, 3)
    
    @task
    def get_status(self):
        """测试状态接口"""
        self.client.get("/")
    
    @task
    def get_devices(self):
        """测试设备列表接口"""
        self.client.get("/api/devices/status")
    
    @task
    def health_check(self):
        """测试健康检查接口"""
        self.client.get("/api/health")
```

**触发条件**：进行 API 性能测试
**执行步骤**：
1. 安装 locust
2. 运行负载测试
3. 查看 Web UI

```bash
# 安装 locust
pip install locust

# 运行测试
locust -f locustfile.py --host http://127.0.0.1:8000

# 访问 Web UI
# http://localhost:8089
```

**输出标准**：
- 显示请求统计
- 显示响应时间分布
- 显示错误率

### 6.2 数据库性能测试

**触发条件**：测试数据库性能
**执行步骤**：
1. 执行性能测试脚本
2. 查看测试结果

```python
import time
from sqlalchemy import create_engine, text

def test_database_performance():
    """测试数据库性能"""
    engine = create_engine('sqlite:///./cauc_sep.db')
    
    # 测试写入性能
    start = time.time()
    with engine.connect() as conn:
        for i in range(1000):
            conn.execute(text(
                "INSERT INTO experiments (name, status) VALUES (:name, :status)"
            ), {"name": f"test_{i}", "status": "pending"})
        conn.commit()
    write_time = time.time() - start
    print(f"写入 1000 条记录耗时: {write_time:.2f}s")
    
    # 测试读取性能
    start = time.time()
    with engine.connect() as conn:
        result = conn.execute(text("SELECT * FROM experiments"))
        rows = result.fetchall()
    read_time = time.time() - start
    print(f"读取 {len(rows)} 条记录耗时: {read_time:.2f}s")
```

**输出标准**：
- 显示写入耗时
- 显示读取耗时

---

## 7. 常见问题排查

### 7.1 后端无法启动

**问题**：`ModuleNotFoundError: No module named 'xxx'`

**解决方案**：

```bash
# 检查虚拟环境是否激活
which python  # Linux/macOS
where python  # Windows

# 重新安装依赖
pip install -r requirements.txt
```

**问题**：`Address already in use`

**解决方案**：

```bash
# 查找占用端口的进程
# Windows
netstat -ano | findstr :8000
taskkill /PID <PID> /F

# Linux/macOS
lsof -i :8000
kill -9 <PID>

# 或更换端口
uvicorn main:app --port 8001
```

### 7.2 前端无法启动

**问题**：`EADDRINUSE: address already in use :::5173`

**解决方案**：

```bash
# 更换端口
npm run dev -- --port 5174

# 或结束占用进程
# Windows
netstat -ano | findstr :5173
taskkill /PID <PID> /F

# Linux/macOS
lsof -i :5173
kill -9 <PID>
```

**问题**：`Failed to resolve import`

**解决方案**：

```bash
# 清除缓存重新安装
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
```

### 7.3 设备连接失败

**问题**：`SerialException: could not open port`

**解决方案**：

1. 检查串口是否被其他程序占用
2. 检查串口号是否正确
3. 检查权限（Linux 需要加入 dialout 组）
4. 启用仿真模式测试

```python
# 启用仿真模式
device_config = {
    "simulation": True,
    # ...
}
```

### 7.4 WebSocket 连接失败

**问题**：`WebSocket connection failed`

**解决方案**：

1. 检查后端服务是否运行
2. 检查 WebSocket 路径是否正确
3. 检查防火墙设置
4. 检查 CORS 配置

```python
# 检查 CORS 配置
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### 7.5 数据库错误

**问题**：`Database is locked`

**解决方案**：

```python
# SQLite 并发限制，使用连接池
from sqlalchemy import create_engine

engine = create_engine(
    'sqlite:///./cauc_sep.db',
    connect_args={'check_same_thread': False},
    pool_size=10,
    max_overflow=20
)
```

---

## 8. 验证清单

完成以下验证步骤确认系统正常：

### 8.1 基础验证

- [ ] Python 环境正确（**3.13+**）
- [ ] Node.js 环境正确（**22+**）
- [ ] 后端依赖安装成功
- [ ] 前端依赖安装成功
- [ ] 后端服务启动成功
- [ ] 前端服务启动成功

### 8.2 功能验证

- [ ] 访问 API 文档成功（`/docs`）
- [ ] 健康检查接口正常（`/api/health`）
- [ ] 用户注册登录正常
- [ ] 设备状态查询正常
- [ ] WebSocket 连接正常
- [ ] 前端页面加载正常

### 8.3 设备验证（仿真模式）

- [ ] 步进电机控制正常
- [ ] 电磁铁控制正常
- [ ] 温度控制器正常
- [ ] 压电陶瓷正常
- [ ] 电流表读取正常

### 8.4 测试验证

- [ ] 后端单元测试通过
- [ ] 前端单元测试通过
- [ ] E2E 测试通过

---

## 9. 下一步

验证测试完成后，您可以：

1. 阅读 [用户手册](../../USER_MANUAL.md) 了解详细功能
2. 查看 [API 文档](../../api/) 了解接口详情
3. 参考 [开发指南](../../DEVELOPER_GUIDE.md) 进行二次开发
4. 查看 [故障排除](../../troubleshooting.md) 解决常见问题

---

## 附录：快速验证脚本

### 完整验证脚本（Windows PowerShell）

**触发条件**：快速验证系统安装状态
**执行步骤**：
1. 将脚本保存为 `verify_installation.ps1`
2. 以管理员权限执行
3. 查看验证结果

```powershell
# 保存为 verify_installation.ps1

Write-Host "=== CAUC-SEP 安装验证 ===" -ForegroundColor Cyan

# 1. 检查后端服务
Write-Host "`n[1] 检查后端服务..." -ForegroundColor Yellow
try {
    $response = Invoke-WebRequest -Uri "http://127.0.0.1:8000" -UseBasicParsing
    $data = $response.Content | ConvertFrom-Json
    Write-Host "  服务状态: $($data.status)" -ForegroundColor Green
    Write-Host "  版本: $($data.version)" -ForegroundColor Green
} catch {
    Write-Host "  后端服务未启动或无法访问" -ForegroundColor Red
    exit 1
}

# 2. 检查前端服务
Write-Host "`n[2] 检查前端服务..." -ForegroundColor Yellow
try {
    $response = Invoke-WebRequest -Uri "http://localhost:5173" -UseBasicParsing
    Write-Host "  前端服务运行正常" -ForegroundColor Green
} catch {
    Write-Host "  前端服务未启动或无法访问" -ForegroundColor Red
}

# 3. 检查 API 文档
Write-Host "`n[3] 检查 API 文档..." -ForegroundColor Yellow
try {
    $response = Invoke-WebRequest -Uri "http://127.0.0.1:8000/docs" -UseBasicParsing
    Write-Host "  API 文档可访问: http://127.0.0.1:8000/docs" -ForegroundColor Green
} catch {
    Write-Host "  API 文档无法访问" -ForegroundColor Red
}

# 4. 检查健康状态
Write-Host "`n[4] 检查健康状态..." -ForegroundColor Yellow
try {
    $response = Invoke-WebRequest -Uri "http://127.0.0.1:8000/api/health" -UseBasicParsing
    $health = $response.Content | ConvertFrom-Json
    Write-Host "  健康状态: $($health.status)" -ForegroundColor Green
} catch {
    Write-Host "  健康检查失败" -ForegroundColor Red
}

Write-Host "`n=== 验证完成 ===" -ForegroundColor Cyan
Write-Host "前端应用: http://localhost:5173" -ForegroundColor White
Write-Host "API 文档: http://127.0.0.1:8000/docs" -ForegroundColor White
```

运行验证：

```powershell
# 执行验证脚本
.\verify_installation.ps1
```

**输出标准**：
- 绿色标记：验证通过
- 红色标记：验证失败，需排查

---

## 关联上下文

→ 关联：[环境要求 - 环境检查脚本](./environment-requirements.md#6-环境检查脚本)
→ 关联：[安装配置 - 安装验证](./installation-configuration.md#9-安装验证)
→ 关联：[故障排除 - 常见问题](../../troubleshooting.md)
