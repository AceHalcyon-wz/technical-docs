<!--
元数据
文档编号：DOC-19-TS-003
版本号：v1.0.0
创建日期：2026-03-28
最后更新：2026-03-28
维护者：Agent
关键词：[网络通信, WebSocket, 连接超时, 代理配置]
检索标签：#故障排除 #网络通信 #WebSocket
-->

# 网络通信故障排除

## 一、WebSocket连接失败

**症状**: **WebSocket**连接无法建立

**错误信息**:
```
WebSocket connection to 'ws://localhost:8000/ws' failed
```

**解决方案**:

```javascript
// 检查后端服务是否运行
fetch('http://localhost:8000/api/health')
  .then(r => console.log('后端服务正常'))
  .catch(e => console.error('后端服务未启动'))

// 检查WebSocket URL配置
const wsUrl = import.meta.env.VITE_WS_URL || 'ws://localhost:8000/ws'

// 检查代理配置 (vite.config.js)
export default defineConfig({
  server: {
    proxy: {
      '/ws': {
        target: 'ws://localhost:8000',
        ws: true
      }
    }
  }
})
```

---

## 二、WebSocket频繁断开

**症状**: 实时数据推送中断，需要频繁重连

**可能原因**:
- 网络不稳定
- 服务器超时设置过短
- 客户端心跳未正常发送

**解决方案**:

```javascript
// 调整心跳间隔
const { connect } = useWebSocket({
  url: 'ws://localhost:8000/ws/motor',
  heartbeatInterval: 15000,  // 15秒心跳
  reconnectInterval: 2000,   // 2秒重连
  maxReconnectAttempts: 5,
})
```

---

## 三、连接超时

**诊断步骤**:

```bash
# 1. 测试网络连通性
ping -c 4 localhost
ping -c 4 8.8.8.8

# 2. 检查端口监听
netstat -tlnp | grep 8000

# 3. 测试API响应
curl -v --connect-timeout 5 http://localhost:8000/api/health
```

**解决方案**:

```python
# 调整超时配置
HTTP_TIMEOUT = 30  # 秒
WEBSOCKET_TIMEOUT = 60  # 秒

# 添加重试机制
import httpx
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=10))
async def fetch_with_retry(url):
    async with httpx.AsyncClient(timeout=HTTP_TIMEOUT) as client:
        return await client.get(url)
```

---

## 四、CORS跨域问题

**症状**: 前端请求后端API时出现跨域错误

**错误信息**:
```
Access to XMLHttpRequest at 'http://localhost:8000/api/xxx' from origin 'http://localhost:5173' has been blocked by CORS policy
```

**解决方案**:

```python
# 后端配置CORS
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## 五、代理配置问题

**症状**: 开发环境下API请求失败

**解决方案**:

```javascript
// vite.config.js
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8000',
        changeOrigin: true,
      },
      '/ws': {
        target: 'ws://localhost:8000',
        ws: true,
      },
    },
  },
})
```

---

## 六、相关文档

- [系统启动故障](./01-system-startup.md) - 端口占用、数据库连接、依赖安装
- [设备连接故障](./02-device-connection.md) - 设备连接、Modbus通信故障
- [前端常见问题](./05-frontend-issues.md) - Vue兼容性、API响应处理问题

---

## 版本历史

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|---------|------|
| v1.0.0 | 2026-03-28 | 从troubleshooting.md拆分创建 | Agent |
