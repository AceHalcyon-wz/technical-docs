<!--
元数据
文档编号：DOC-19-CL-003
版本号：v1.0.0
创建日期：2026-03-28
最后更新：2026-03-28
维护者：Agent
关键词：[已知问题, 升级指南, 版本规划]
检索标签：#版本管理 #变更记录 #升级指南
-->

# 已知问题与升级指南

## 一、已知问题

### 当前版本 (0.3.1)

| 编号 | 问题描述 | 影响范围 | 计划修复版本 |
|------|----------|----------|--------------|
| **KNOWN-001** | 长时间运行后WebSocket可能断开 | 数据采集 | 0.4.0 |
| **KNOWN-002** | 温度控制器PID参数需要手动调优 | 温度控制 | 0.4.0 |
| **KNOWN-003** | 大数据量导出时内存占用较高 | 数据导出 | 0.4.0 |

### 已修复问题

| 编号 | 问题描述 | 修复版本 |
|------|----------|----------|
| **FIXED-001** | 电机驱动连接不稳定 | 0.3.0 |
| **FIXED-002** | WebSocket重连处理异常 | 0.3.0 |
| **FIXED-003** | 长时间运行内存泄漏 | 0.3.0 |

---

## 二、升级指南

### 从 0.2.x 升级到 0.3.x

#### 1. 备份数据

```bash
# 备份数据库
cp data/cauc_sep.db data/cauc_sep.db.bak

# 备份配置文件
cp .env .env.bak
```

#### 2. 更新代码

```bash
# 拉取最新代码
git pull origin main

# 更新后端依赖
pip install -r requirements.txt

# 更新前端依赖
cd frontend
npm install
```

#### 3. 数据库迁移

```bash
# 运行数据库迁移脚本
python scripts/migrate_db.py
```

#### 4. 配置更新

更新 `.env` 文件，添加新的配置项：

```env
# JWT认证配置
JWT_SECRET_KEY=your-secret-key
JWT_ALGORITHM=HS256
JWT_EXPIRATION_HOURS=24

# 速率限制配置
RATE_LIMIT_REQUESTS=100
RATE_LIMIT_PERIOD=60

# Prometheus配置
PROMETHEUS_ENABLED=true
PROMETHEUS_PORT=9090
```

#### 5. 重启服务

```bash
# 重启后端服务
python -m uvicorn main:app --reload

# 重启前端服务
cd frontend
npm run dev
```

### API迁移说明

由于 0.3.0 版本引入了 API 版本前缀，需要更新客户端代码：

```javascript
// 旧版本 (0.2.x)
const response = await fetch('/api/motor/status');

// 新版本 (0.3.x)
const response = await fetch('/api/v1/motor/status');
```

---

## 三、版本规划

### 0.4.0 (计划中)

- [ ] 自动PID调优功能
- [ ] WebSocket连接稳定性优化
- [ ] 大数据量导出性能优化
- [ ] 实验模板功能
- [ ] 数据可视化增强

### 0.5.0 (规划中)

- [ ] 多语言支持
- [ ] 移动端适配
- [ ] 远程控制功能
- [ ] 数据云同步

---

## 四、相关文档

- [版本历史记录](./01-version-history.md) - 完整版本历史
- [功能变更记录](./02-feature-changes.md) - API变更、WebSocket变更、配置变更
- [故障排除指南](../troubleshooting-archive/README.md) - 常见问题解决方案

---

## 版本历史

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|---------|------|
| v1.0.0 | 2026-03-28 | 从changelog.md拆分创建 | Agent |
