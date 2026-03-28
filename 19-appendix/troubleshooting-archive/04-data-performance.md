<!--
元数据
文档编号：DOC-19-TS-004
版本号：v1.0.0
创建日期：2026-03-28
最后更新：2026-03-28
维护者：Agent
关键词：[数据处理, 性能问题, 内存泄漏, CPU占用, 响应时间]
检索标签：#故障排除 #数据处理 #性能问题
-->

# 数据处理与性能问题排除

## 一、数据采集异常

**症状**: 皮安表数据异常或无数据

**排查步骤**:

1. 检查采样率设置是否合理
2. 检查通道配置是否正确
3. 检查缓冲区是否溢出
4. 检查信号接地

**解决方案**:

```http
# 检查设备状态
GET /api/ammeter/status

# 重新配置通道
POST /api/ammeter/channel/config
Content-Type: application/json

{
  "channel": 0,
  "enabled": true,
  "current_range": "1uA",
  "filter_type": "lowpass",
  "filter_cutoff": 10.0
}
```

---

## 二、温度控制不稳定

**症状**: 温度波动大，无法稳定在设定值

**可能原因**:
- **PID**参数不合适
- 传感器位置不当
- 加热/冷却功率不足
- 环境温度变化大

**解决方案**:

1. 使用自动调谐功能
2. 手动调整**PID**参数
3. 检查传感器连接

```http
# 设置PID参数
POST /api/temperature/pid
Content-Type: application/json

{
  "kp": 2.0,
  "ki": 0.5,
  "kd": 0.1,
  "setpoint": 300.0
}
```

---

## 三、响应速度慢

**症状**: API响应时间长，界面卡顿

**可能原因**:
- 数据库查询慢
- **WebSocket**推送频率过高
- 内存占用过大

**解决方案**:

1. 调整**WebSocket**推送频率：

```javascript
// 降低推送频率
send({
  type: 'frequency_update',
  mode: 'slow',
  interval: 500
})
```

2. 优化数据库查询：

```sql
-- 添加索引
CREATE INDEX idx_experiment_created_at ON experiments(created_at);
CREATE INDEX idx_audit_timestamp ON audit_logs(timestamp);
```

---

## 四、CPU使用率过高

**诊断步骤**:

```bash
# 1. 查看进程CPU使用
top -p $(pgrep -f "uvicorn|python")

# 2. 查看线程详情
ps -eLf | grep python

# 3. 使用性能分析
python -m cProfile -o profile.stats main.py
```

**常见原因与解决方案**:

| 原因 | 解决方案 |
|------|----------|
| 无限循环 | 检查代码逻辑，添加退出条件 |
| 频繁GC | 优化对象创建，使用对象池 |
| 大量计算 | 使用异步处理或任务队列 |
| 死锁 | 检查锁的使用，使用超时机制 |

---

## 五、内存泄漏

**诊断步骤**:

```bash
# 1. 监控内存使用
watch -n 1 'ps aux | grep python | grep -v grep'

# 2. 使用内存分析工具
pip install memory_profiler
python -m memory_profiler main.py

# 3. 检查对象引用
python -c "import gc; gc.collect(); print(len(gc.get_objects()))"
```

**解决方案**:

```python
# 1. 及时释放资源
def process_data():
    data = load_large_file()
    try:
        result = process(data)
    finally:
        del data  # 显式释放
    return result

# 2. 使用生成器
def read_large_file(path):
    with open(path) as f:
        for line in f:
            yield line

# 3. 限制缓存大小
from functools import lru_cache

@lru_cache(maxsize=1000)
def expensive_function(param):
    return compute(param)
```

---

## 六、响应时间过长

**诊断步骤**:

```bash
# 1. 检查API响应时间
curl -w "Time: %{time_total}s\n" http://localhost:8000/api/health

# 2. 分析慢查询
# 启用SQL日志
export SQLALCHEMY_ECHO=true

# 3. 检查数据库索引
sqlite3 data/cauc_sep.db ".indexes"
```

**解决方案**:

```python
# 1. 添加数据库索引
CREATE INDEX idx_device_status ON devices(status);

# 2. 使用分页查询
@app.get("/api/devices")
async def list_devices(page: int = 1, size: int = 20):
    offset = (page - 1) * size
    return db.query(Device).offset(offset).limit(size).all()

# 3. 启用响应压缩
from fastapi.middleware.gzip import GZipMiddleware
app.add_middleware(GZipMiddleware, minimum_size=1000)
```

---

## 七、相关文档

- [系统启动故障](./01-system-startup.md) - 端口占用、数据库连接、依赖安装
- [设备连接故障](./02-device-connection.md) - 设备连接、Modbus通信故障
- [错误代码参考](./06-error-codes.md) - HTTP状态码、业务错误码、设备报警代码

---

## 版本历史

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|---------|------|
| v1.0.0 | 2026-03-28 | 从troubleshooting.md拆分创建 | Agent |
