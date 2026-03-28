<!--
元数据
文档编号：DOC-19-TS-002
版本号：v1.0.0
创建日期：2026-03-28
最后更新：2026-03-28
维护者：Agent
关键词：[设备连接, Modbus通信, 步进电机, 电磁铁, 限位保护]
检索标签：#故障排除 #设备连接 #Modbus通信
-->

# 设备连接故障排除

## 一、无法连接设备

**症状**: 点击"连接"按钮后显示连接失败

**排查步骤**:

1. 检查USB-RS485转换器驱动是否正确安装
2. 确认COM口号正确（设备管理器查看）
3. 检查**Modbus**参数配置（波特率、数据位、校验位）
4. 确认设备已上电且指示灯正常
5. 检查串口是否被其他程序占用

**解决方案**:

```python
# 检查串口是否可用
import serial.tools.list_ports

ports = serial.tools.list_ports.comports()
for port in ports:
    print(f"Port: {port.device}, Desc: {port.description}")
```

---

## 二、Modbus通信超时

**症状**: 读取状态或发送命令时超时

**可能原因**:
- 波特率不匹配
- 从站地址错误
- 通信线路干扰
- 设备响应慢

**解决方案**:

```python
# 增加超时时间
dm2c = LeadshineDM2C("stepper_01", {
    "port": "COM3",
    "baudrate": 115200,
    "timeout": 2.0,  # 增加超时到2秒
})
```

---

## 三、步进电机无响应

**症状**: 发送命令后设备无反应

**排查步骤**:

```bash
# 1. 检查设备连接状态
curl http://localhost:8000/api/devices/status

# 2. 检查串口连接
# Windows
mode
# Linux
ls -la /dev/ttyUSB* /dev/ttyACM*

# 3. 检查设备日志
tail -f logs/device.log

# 4. 重启设备服务
curl -X POST http://localhost:8000/api/devices/stepper_01/restart
```

**解决方案**:
- 检查物理连接（USB线、电源）
- 确认设备驱动已安装
- 检查波特率配置是否正确
- 尝试重新插拔设备

---

## 四、电磁铁控制异常

**症状**: 电磁铁无法正常吸合/释放

**排查步骤**:

```bash
# 检查GPIO状态
curl http://localhost:8000/api/devices/electromagnet_01/status

# 手动测试
curl -X POST http://localhost:8000/api/devices/electromagnet_01/command \
  -H "Content-Type: application/json" \
  -d '{"action": "activate"}'
```

**解决方案**:
- 检查电源电压是否正常
- 确认**GPIO**引脚配置正确
- 检查电磁铁是否过热保护
- 验证控制信号电平

---

## 五、运动被限位拒绝

**症状**: 发送移动命令后返回"目标位置超出软件限位"

**解决方案**:

1. 检查当前限位设置：

```http
GET /api/v1/motor/limits
```

2. 调整限位范围：

```http
POST /api/v1/motor/limits
Content-Type: application/json

{
  "positive_mm": 100.0,
  "negative_mm": -100.0
}
```

---

## 六、电机不运动

**排查步骤**:

1. 检查设备状态是否为"ready"
2. 检查报警代码是否为0
3. 检查使能状态
4. 检查硬件连接（电机线、电源）

**解决方案**:

```python
# 读取详细状态
status = await dm2c.read_status()
print(f"Status: {status['status']}")
print(f"Alarm: {status['alarm_text']}")
print(f"Enabled: {status['status_word']['enabled']}")
```

---

## 七、相关文档

- [系统启动故障](./01-system-startup.md) - 端口占用、数据库连接、依赖安装
- [网络通信故障](./03-network-communication.md) - WebSocket、连接超时故障
- [错误代码参考](./06-error-codes.md) - HTTP状态码、业务错误码、设备报警代码

---

## 版本历史

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|---------|------|
| v1.0.0 | 2026-03-28 | 从troubleshooting.md拆分创建 | Agent |
