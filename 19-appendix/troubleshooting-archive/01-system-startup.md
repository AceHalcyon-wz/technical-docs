<!--
元数据
文档编号：DOC-19-TS-001
版本号：v1.0.0
创建日期：2026-03-28
最后更新：2026-03-28
维护者：Agent
关键词：[系统启动, 启动故障, 端口占用, 数据库连接, 依赖安装]
检索标签：#故障排除 #系统启动 #启动故障
-->

# 系统启动故障排除

## 一、后端服务启动失败

### 1.1 端口被占用

**症状**: 服务启动时报端口绑定错误

**错误信息**:
```
OSError: [Errno 10048] error while attempting to bind on address ('0.0.0.0', 8000)
```

**解决方案**:

```bash
# Windows - 查找占用端口的进程
netstat -ano | findstr :8000

# 结束进程（替换PID为实际进程ID）
taskkill /PID <PID> /F

# 或修改配置使用其他端口
python -m uvicorn main:app --port 8001
```

---

### 1.2 数据库连接失败

**症状**: 服务启动时数据库连接错误

**错误信息**:
```
sqlalchemy.exc.OperationalError: (sqlite3.OperationalError) unable to open database file
```

**解决方案**:

```bash
# 检查数据库文件路径
ls -la data/

# 创建数据目录
mkdir -p data

# 检查文件权限
chmod 755 data/

# 如果数据库损坏，重新初始化
rm data/cauc_sep.db
python scripts/init_db.py
```

---

### 1.3 依赖安装失败

**症状**: pip install 找不到包版本

**错误信息**:
```
ERROR: Could not find a version that satisfies the requirement xxx
```

**解决方案**:

```bash
# 更新pip
python -m pip install --upgrade pip

# 使用国内镜像源
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

# 清除缓存重新安装
pip cache purge
pip install -r requirements.txt --no-cache-dir
```

---

## 二、前端服务启动失败

### 2.1 npm install 失败

**症状**: npm 安装依赖失败

**错误信息**:
```
npm ERR! network request to https://registry.npmjs.org/xxx failed
```

**解决方案**:

```bash
# 使用国内镜像源
npm config set registry https://registry.npmmirror.com

# 清除缓存
npm cache clean --force

# 删除node_modules重新安装
rm -rf node_modules package-lock.json
npm install
```

---

### 2.2 Vite 构建失败

**症状**: Vite 构建时找不到文件

**错误信息**:
```
Error: ENOENT: no such file or directory, open 'xxx'
```

**解决方案**:

```bash
# 清除构建缓存
rm -rf node_modules/.vite

# 检查文件是否存在
ls -la src/

# 重新启动开发服务器
npm run dev -- --force
```

---

## 三、服务健康检查

### 3.1 健康检查脚本

```bash
#!/bin/bash
# diagnose.sh - 系统诊断脚本

echo "=== CAUC-SEP 系统诊断 ==="
echo ""

# 1. 检查后端服务
echo "1. 检查后端服务..."
if curl -s http://localhost:8000/api/health > /dev/null; then
    echo "   [OK] 后端服务正常"
else
    echo "   [ERROR] 后端服务异常"
fi

# 2. 检查前端服务
echo "2. 检查前端服务..."
if curl -s http://localhost:5173 > /dev/null; then
    echo "   [OK] 前端服务正常"
else
    echo "   [ERROR] 前端服务异常"
fi

# 3. 检查数据库
echo "3. 检查数据库..."
if [ -f "data/cauc_sep.db" ]; then
    echo "   [OK] 数据库文件存在"
    SIZE=$(stat -f%z "data/cauc_sep.db" 2>/dev/null || stat -c%s "data/cauc_sep.db")
    echo "   数据库大小: $SIZE bytes"
else
    echo "   [ERROR] 数据库文件不存在"
fi

echo ""
echo "=== 诊断完成 ==="
```

### 3.2 使用诊断API

```bash
# 获取完整健康状态
curl http://localhost:8000/api/health | jq

# 获取设备状态
curl http://localhost:8000/api/devices/status | jq
```

---

## 四、相关文档

- [设备连接故障](./02-device-connection.md) - 设备连接、Modbus通信故障
- [网络通信故障](./03-network-communication.md) - WebSocket、连接超时故障
- [前端常见问题](./05-frontend-issues.md) - Vue兼容性、API响应处理问题

---

## 版本历史

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|---------|------|
| v1.0.0 | 2026-03-28 | 从troubleshooting.md拆分创建 | Agent |
