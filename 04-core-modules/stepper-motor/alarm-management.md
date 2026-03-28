<!--
文件名: alarm-management.md
路径: docs/technical-docs/04-core-modules/stepper-motor/alarm-management.md
功能: 报警管理与IO端口配置文档
作者: Tech Writer
创建日期: 2026-03-28
依赖: DM2C-RS556驱动器
安全约束: 报警状态下禁止运动，需手动清除
-->

# 报警管理与IO端口配置

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#报警管理 #IO端口 #DI配置 #DO配置 #DM2C
- 关联文档：[运动控制基础](./motor-control-basics.md)、[DI端口联动](./di-port-logic.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [报警代码映射](#报警代码映射)
- [读取报警信息](#读取报警信息)
- [清除报警](#清除报警)
- [IO端口配置](#io端口配置)
- [参数管理](#参数管理)
- [安全约束](#安全约束)

---

## 概述

报警管理模块提供完整的报警检测、查询、清除功能，确保设备安全运行。IO端口配置支持DI/DO端口的灵活配置，实现硬件信号联动。

### 报警级别

| 级别 | 说明 | 处理方式 |
|------|------|---------|
| CRITICAL | 严重故障 | 立即停机，需手动检查 |
| WARNING | 警告 | 记录日志，可继续运行 |
| INFO | 信息 | 仅记录日志 |

---

## 报警代码映射

### 报警代码表

| 代码 | 名称 | 严重程度 | 可能原因 |
|------|------|----------|----------|
| 0x01 | 过流保护 | CRITICAL | 电机绕组短路、负载过大 |
| 0x02 | 过压保护 | CRITICAL | 输入电压过高、减速过快 |
| 0x40 | 电流采样故障 | CRITICAL | 驱动器内部电路损坏 |
| 0x80 | 锁轴故障 | CRITICAL | 电机缺相、机械卡死 |
| 0x100 | 参数自整定故障 | WARNING | 电机未连接、负载过大 |
| 0x200 | EEPROM故障 | WARNING | EEPROM损坏、写入中断 |
| 0x210 | IO配置重复 | WARNING | 多个输入端子配置相同功能 |

### 报警代码详细信息

```python
ALARM_CODE_MAP = {
    0x01: {
        "name": "过流保护",
        "name_en": "Over Current",
        "severity": "CRITICAL",
        "description": "电机电流超过额定值",
        "possible_causes": [
            "电机绕组短路",
            "负载过大",
            "驱动器故障"
        ],
        "solutions": [
            "检查电机绕组电阻",
            "降低负载或增大驱动器容量",
            "更换驱动器"
        ]
    },
    0x02: {
        "name": "过压保护",
        "name_en": "Over Voltage",
        "severity": "CRITICAL",
        "description": "母线电压超过额定值",
        "possible_causes": [
            "输入电压过高",
            "减速过快导致能量回馈",
            "制动电阻未连接"
        ],
        "solutions": [
            "检查输入电压",
            "增加减速时间",
            "连接制动电阻"
        ]
    },
    # ... 其他报警代码
}
```

---

## 读取报警信息

### 读取报警代码

```python
# 读取报警代码
alarm_code = await dm2c.read_alarm_code()
print(f"报警代码: 0x{alarm_code:04X}")
```

### 获取详细报警信息

```python
# 获取详细报警信息（中文）
alarm_info = await dm2c.get_alarm_details(language="zh")
print(f"报警名称: {alarm_info['name']}")
print(f"报警描述: {alarm_info['description']}")
print(f"严重程度: {alarm_info['severity']}")
print(f"可能原因: {alarm_info['possible_causes']}")
print(f"解决方案: {alarm_info['solutions']}")

# 获取英文信息
alarm_info_en = await dm2c.get_alarm_details(language="en")
```

### 报警信息数据结构

```python
{
    "code": 0x01,
    "name": "过流保护",
    "name_en": "Over Current",
    "severity": "CRITICAL",
    "description": "电机电流超过额定值",
    "possible_causes": [
        "电机绕组短路",
        "负载过大",
        "驱动器故障"
    ],
    "solutions": [
        "检查电机绕组电阻",
        "降低负载或增大驱动器容量",
        "更换驱动器"
    ]
}
```

---

## 清除报警

### 清除报警方法

```python
# 清除当前报警
success = await dm2c.clear_alarm()

# 复位历史报警（向后兼容）
await dm2c.reset_alarm()
```

### 清除报警流程

```python
async def clear_alarm(self) -> bool:
    """
    清除当前报警。

    Returns:
        bool: 清除是否成功

    安全约束:
        1. 报警状态下禁止运动
        2. 清除报警前需排除故障原因
        3. 清除报警后需手动复位设备状态
    """
    # 写入控制字清除报警
    success = await self._write_register(REG_CONTROL_WORD, 0x0010)
    
    if success:
        # 验证报警是否清除
        alarm_code = await self.read_alarm_code()
        if alarm_code == 0:
            logger.info("Alarm cleared successfully")
            return True
        else:
            logger.error(f"Failed to clear alarm, code: 0x{alarm_code:04X}")
            return False
    
    return False
```

---

## IO端口配置

### DI功能代码

| 代码 | 功能 | 说明 |
|------|------|------|
| 0x00 | 无效输入 | 禁用端口 |
| 0x07 | 报警清除 | 触发时清除报警 |
| 0x08 | 使能 | 触发时使能驱动器 |
| 0x20 | 触发命令(CTRG) | 触发PR路径 |
| 0x21 | 回零触发(HOME) | 触发回零 |
| 0x22 | 强制急停(STP) | 紧急停止 |
| 0x23 | 正向JOG(PJOG) | 正向点动 |
| 0x24 | 反向JOG(NJOG) | 反向点动 |
| 0x25 | 正向限位(POT) | 正向限位信号 |
| 0x26 | 反向限位(NOT) | 负向限位信号 |
| 0x27 | 原点信号(ORG) | 原点信号 |

### DO功能代码

| 代码 | 功能 | 说明 |
|------|------|------|
| 0x00 | 无效输出 | 禁用端口 |
| 0x20 | 指令完成(CMD_OK) | 指令执行完成时输出 |
| 0x21 | 路径完成(MC_OK) | PR路径完成时输出 |
| 0x22 | 回零完成(HOME_OK) | 回零完成时输出 |
| 0x23 | 到位完成(INP) | 到位信号输出 |
| 0x24 | 抱闸输出(BRK) | 抱闸控制输出 |
| 0x25 | 报警输出(ALM) | 报警时输出 |

### 配置IO端口

```python
# 配置DI1为使能信号（常开）
await dm2c.configure_di(1, 0x08)

# 配置DI1为使能信号（常闭，+0x80）
await dm2c.configure_di(1, 0x88)

# 配置DI4为正向限位
await dm2c.configure_di(4, 0x25)

# 配置DO1为报警输出
await dm2c.configure_do(1, 0x25)

# 批量配置DI
results = await dm2c.configure_all_di({
    1: 0x88,  # DI1: 使能（常闭）
    2: 0x23,  # DI2: 正向JOG
    3: 0x24,  # DI3: 反向JOG
    4: 0x25,  # DI4: 正限位
    5: 0x26,  # DI5: 负限位
})
```

### 读取IO状态

```python
# 读取DI状态
di_status = await dm2c.read_di_status()
print(f"DI1: {di_status['di1']}")
print(f"激活的DI: {di_status['active']}")

# 读取DO状态
do_status = await dm2c.read_do_status()
print(f"DO1: {do_status['do1']}")

# 读取所有IO状态
io_status = await dm2c.read_io_status()
```

### IO配置寄存器

| 寄存器名称 | 地址 | 功能说明 |
|------------|------|----------|
| DI1配置 | 0x0145 (Pr4.02) | 数字输入1功能配置 |
| DI2配置 | 0x0147 (Pr4.03) | 数字输入2功能配置 |
| DI状态 | 0x0179 (Pr4.28) | 数字输入端口状态 |
| DO1配置 | 0x0157 (Pr4.11) | 数字输出1功能配置 |
| DO状态 | 0x017B (Pr4.29) | 数字输出端口状态 |

---

## 参数管理

### 保存参数

```python
# 保存参数到EEPROM
await dm2c.save_parameters()
```

### 恢复出厂设置

```python
# 恢复出厂设置
await dm2c.factory_reset()
```

### 在线修改通信参数

```python
# 读取当前通信配置
config = await dm2c.read_communication_config()
print(f"波特率: {config.baudrate}")
print(f"从站地址: {config.slave_id}")

# 修改通信参数（需在9600波特率下）
result = await dm2c.write_communication_config(
    baudrate=115200,
    slave_id=2,
    data_type=4
)

if result["success"]:
    print("参数修改成功，请保存并重新上电")
    await dm2c.save_parameters()
```

---

## 安全约束

### 报警状态处理

1. **禁止运动**：报警状态下禁止任何运动指令
2. **状态检查**：运动前检查设备状态，非READY状态拒绝执行
3. **手动清除**：报警需手动清除，排除故障原因

### IO配置安全

1. **冲突检测**：检测多个DI端口配置相同功能
2. **限位优先**：限位信号配置具有最高优先级
3. **参数保存**：IO配置修改后需保存到EEPROM

### 参数管理安全

1. **参数校验**：参数修改前进行合法性校验
2. **保存确认**：参数保存后需确认生效
3. **恢复谨慎**：恢复出厂设置需谨慎操作

---

## 相关文档

- [运动控制基础](./motor-control-basics.md) - 基础运动控制操作
- [DI端口联动](./di-port-logic.md) - DI信号触发逻辑
- [代码示例](./code-examples.md) - 完整控制流程示例

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| v2.2.0 | 2026-03-28 | Tech Writer | 从主文档拆分，独立成文 |
