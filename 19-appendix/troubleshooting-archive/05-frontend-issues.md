<!--
元数据
文档编号：DOC-19-TS-005
版本号：v1.0.0
创建日期：2026-03-28
最后更新：2026-03-28
维护者：Agent
关键词：[前端问题, Vue兼容性, Element Plus, API响应, 硬件监控]
检索标签：#故障排除 #前端问题 #Vue兼容性
-->

# 前端常见问题排除

## 一、Vue 3.5 + Element Plus 兼容性问题

### 1.1 症状

访问某些页面（如微电流计控制页面）时显示空白，浏览器控制台报错：

```
TypeError: Cannot destructure property 'render' of 'undefined' as it is undefined.
    at Object.TabNavRenderer [as type]
```

### 1.2 根本原因

**Vue 3.5.x** 与 **Element Plus 2.9.x** 之间的兼容性问题

**Element Plus** 在 **2.13.0** 版本才正式支持 **Vue 3.5**。使用 **Vue 3.5.x** 时必须升级到 **Element Plus 2.13.0** 或更高版本。

### 1.3 兼容性矩阵

| Vue 版本 | Element Plus 2.9.x | Element Plus 2.13.x |
|---------|-------------------|-------------------|
| 3.2.x   | 支持              | 支持              |
| 3.3.x   | 支持              | 支持              |
| 3.4.x   | 支持              | 支持              |
| 3.5.x   | 部分支持 (存在 Bug) | 完全支持          |

### 1.4 解决方案

**升级 Element Plus 到 2.13.5 或更高版本**：

```bash
cd frontend
npm install element-plus@2.13.5 --save
```

### 1.5 相关文件

- `frontend/src/components/experiment/ammeter/AmmeterControl.vue`
- `frontend/src/components/experiment/ammeter/AmmeterWaveform.vue`
- `frontend/package.json`

---

## 二、API 调用响应处理问题

### 2.1 症状

页面加载数据失败，控制台报错：

```
TypeError: Cannot read properties of undefined (reading 'items')
TypeError: Cannot read properties of undefined (reading 'total')
```

### 2.2 根本原因

**前端组件对 API 响应数据结构的错误访问**

`apiRequest` 工具函数返回的格式是包装过的：

```javascript
{
  success: boolean,
  data?: any,      // 实际数据在这里
  message?: string
}
```

但很多组件直接使用 `response.items` 或 `response.total`，导致访问 `undefined` 属性。

### 2.3 解决方案

**使用 `unwrapResponse` 工具函数解包响应数据**：

```javascript
import { unwrapResponse } from '@/utils/request'

// 错误方式
const response = await request.get('/api/v1/user/users')
userList.value = response.items  // undefined!

// 正确方式
const response = await request.get('/api/v1/user/users')
const data = unwrapResponse(response)
userList.value = data.items || []
pagination.total = data.total || 0
```

### 2.4 unwrapResponse 函数说明

```javascript
/**
 * 解包 API 响应数据
 * 
 * @param {Object} response - apiRequest 返回的响应对象
 * @returns {any} 实际的数据
 */
export function unwrapResponse(response) {
  if (!response) {
    return null
  }
  // 如果已经是解包后的数据（直接是对象且有 items 等字段）
  if (response.items || response.total || response.id) {
    return response
  }
  // 如果是 apiRequest 包装的格式
  return response.data || response
}
```

### 2.5 相关文件

- `frontend/src/utils/apiRequest.js` - **unwrapResponse** 函数定义
- `frontend/src/utils/request.js` - 导出 **unwrapResponse**
- `frontend/src/views/settings/Performance.vue` - 性能监控页面
- `frontend/src/views/settings/UserManagement.vue` - 用户管理页面

---

## 三、硬件监控数据不更新

### 3.1 症状

性能监控页面的 CPU、内存、磁盘数据不刷新，显示静态值。

### 3.2 根本原因

未实现自动刷新定时器，或定时器未正确启动。

### 3.3 解决方案

**添加自动刷新定时器**：

```javascript
import { onMounted, onUnmounted } from 'vue'

let autoRefreshTimer = null

onMounted(() => {
  // 初始加载数据
  refreshData()

  // 设置自动刷新（每 1 秒）
  autoRefreshTimer = setInterval(() => {
    loadSummary()
    if (activeTab.value === 'system') {
      loadSystemInfo()
    }
  }, 1000)
})

onUnmounted(() => {
  // 清理定时器
  if (autoRefreshTimer) {
    clearInterval(autoRefreshTimer)
    autoRefreshTimer = null
  }
})
```

### 3.4 相关文件

- `frontend/src/views/settings/Performance.vue`

---

## 四、Element Plus API 弃用警告

### 4.1 症状

控制台显示警告信息：

```
ElementPlusError: [props] [API] type.text is about to be deprecated in version 3.0.0
```

### 4.2 原因

**Element Plus 3.0.0** 将弃用部分 API，需要更新代码。

### 4.3 解决方案

将 `type="text"` 的按钮改为 `type="link"`：

```vue
<!-- 旧版本 -->
<el-button type="text">文本按钮</el-button>

<!-- 新版本 -->
<el-button type="link">链接按钮</el-button>
```

---

## 五、相关文档

- [系统启动故障](./01-system-startup.md) - 端口占用、数据库连接、依赖安装
- [网络通信故障](./03-network-communication.md) - WebSocket、连接超时故障
- [版本历史记录](../changelog-archive/01-version-history.md) - 版本更新内容

---

## 版本历史

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|---------|------|
| v1.0.0 | 2026-03-28 | 从troubleshooting.md拆分创建 | Agent |
