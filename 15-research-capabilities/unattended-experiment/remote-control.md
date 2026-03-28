# 远程监控与控制

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#无人值守 #远程控制 #远程监控 #Web界面 #远程操作
- 关联模块：自动监控、断点恢复、前端架构
- 适用范围：Trae Agent 提示词、RAG检索、项目开发


<!--
文件名: remote-control.md
路径: docs/technical-docs/15-research-capabilities/unattended-experiment/remote-control.md
功能: 实验状态远程监控机制技术文档，定义WebSocket推送、邮件通知、短信告警服务
关键词: WebSocket, 邮件通知, 短信告警, 远程监控, 实时推送
作者: Tech Writer Agent
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: 2.0.0
依赖: backend.services.monitoring
-->

**版本**: v2.0.0  
**更新日期**: 2026-03-28  
**所属模块**: [长时程无人值守实验](./README.md)  

---

## 目录

- [WebSocket实时推送](#websocket实时推送)
  - [监控数据模型](#监控数据模型)
  - [WebSocket推送服务](#websocket推送服务)
  - [WebSocket路由](#websocket路由)
- [邮件通知服务](#邮件通知服务)
  - [邮件服务配置](#邮件服务配置)
  - [邮件告警服务](#邮件告警服务)
- [短信告警服务](#短信告警服务)
  - [短信服务配置](#短信服务配置)
  - [短信告警服务实现](#短信告警服务实现)
- [统一告警服务](#统一告警服务)
- [相关文档](#相关文档)

---

## WebSocket实时推送

### 1. 监控数据模型

```python
from enum import Enum


class ExperimentStatus(str, Enum):
    """实验状态枚举"""
    
    CREATED = "created"              # 已创建
    INITIALIZING = "initializing"    # 初始化中
    RUNNING = "running"              # 运行中
    PAUSED = "paused"                # 已暂停
    DERATING = "derating"            # 降额运行中
    COMPLETED = "completed"          # 已完成
    FAILED = "failed"                # 失败
    CANCELLED = "cancelled"          # 已取消
    LOCKED = "locked"                # 已锁定（致命级异常）


class ExperimentProgress(BaseModel):
    """
    实验进度模型
    
    实时推送实验进度信息，支持前端实时显示。
    """
    
    # === 基本信息 ===
    experiment_id: str = Field(..., description="实验ID")
    experiment_name: str = Field(..., description="实验名称")
    status: ExperimentStatus = Field(..., description="实验状态")
    
    # === 进度信息 ===
    progress: float = Field(default=0.0, ge=0.0, le=100.0, description="完成进度 (0-100)")
    current_step: int = Field(default=0, description="当前步骤")
    total_steps: int = Field(default=0, description="总步骤数")
    step_name: Optional[str] = Field(None, description="当前步骤名称")
    step_progress: float = Field(default=0.0, description="当前步骤进度 (0-100)")
    
    # === 时间信息 ===
    start_time: Optional[datetime] = Field(None, description="开始时间")
    elapsed_time: float = Field(default=0.0, description="已用时间 (s)")
    estimated_remaining: Optional[float] = Field(None, description="预计剩余时间 (s)")
    
    # === 数据信息 ===
    data_points_collected: int = Field(default=0, description="已采集数据点数")
    data_size: int = Field(default=0, description="数据大小 (bytes)")
    data_rate: float = Field(default=0.0, description="数据采集速率 (points/s)")
    
    # === 设备状态 ===
    device_status: Dict[str, str] = Field(default_factory=dict, description="设备状态")
    device_temperatures: Dict[str, float] = Field(default_factory=dict, description="设备温度 (°C)")
    device_voltages: Dict[str, float] = Field(default_factory=dict, description="设备电压 (V)")
    device_currents: Dict[str, float] = Field(default_factory=dict, description="设备电流 (A)")
    
    # === 异常信息 ===
    exception_count: int = Field(default=0, description="异常数量")
    warning_count: int = Field(default=0, description="警告数量")
    last_exception: Optional[str] = Field(None, description="最近异常消息")
    last_exception_time: Optional[datetime] = Field(None, description="最近异常时间")
    
    # === 系统指标 ===
    cpu_usage: float = Field(default=0.0, description="CPU使用率 (%)")
    memory_usage: float = Field(default=0.0, description="内存使用率 (%)")
    disk_usage: float = Field(default=0.0, description="磁盘使用率 (%)")
    
    # === 更新时间 ===
    update_time: datetime = Field(default_factory=datetime.now, description="更新时间")


class MonitoringMetrics(BaseModel):
    """
    监控指标模型
    
    实时推送系统监控指标。
    """
    
    # === 系统指标 ===
    cpu_usage: float = Field(default=0.0, description="CPU使用率 (%)")
    memory_usage: float = Field(default=0.0, description="内存使用率 (%)")
    disk_usage: float = Field(default=0.0, description="磁盘使用率 (%)")
    network_latency: float = Field(default=0.0, description="网络延迟 (ms)")
    
    # === 设备指标 ===
    device_temperatures: Dict[str, float] = Field(default_factory=dict, description="设备温度")
    device_voltages: Dict[str, float] = Field(default_factory=dict, description="设备电压")
    device_currents: Dict[str, float] = Field(default_factory=dict, description="设备电流")
    device_powers: Dict[str, float] = Field(default_factory=dict, description="设备功率 (W)")
    
    # === 通信指标 ===
    communication_latency: float = Field(default=0.0, description="通信延迟 (ms)")
    communication_errors: int = Field(default=0, description="通信错误数")
    communication_retries: int = Field(default=0, description="通信重试数")
    
    # === 数据指标 ===
    data_rate: float = Field(default=0.0, description="数据采集速率 (points/s)")
    data_integrity: float = Field(default=100.0, description="数据完整性 (%)")
    data_buffer_size: int = Field(default=0, description="数据缓冲区大小")
    
    # === 时间戳 ===
    timestamp: datetime = Field(default_factory=datetime.now, description="时间戳")
```

### 2. WebSocket推送服务

```python
from fastapi import WebSocket
from typing import Dict, Set
import json


class MonitoringWebSocketService:
    """
    监控WebSocket服务
    
    提供实验状态、监控指标的实时推送能力。
    """
    
    def __init__(self):
        """初始化WebSocket服务"""
        self._connections: Dict[str, Set[WebSocket]] = {}
        self._experiment_status: Dict[str, ExperimentProgress] = {}
        self._last_broadcast: Dict[str, datetime] = {}
        self._broadcast_interval = 0.1  # 100ms刷新间隔
    
    async def connect(self, websocket: WebSocket, experiment_id: str) -> None:
        """
        建立WebSocket连接
        
        Args:
            websocket: WebSocket连接对象
            experiment_id: 实验ID
        """
        await websocket.accept()
        
        if experiment_id not in self._connections:
            self._connections[experiment_id] = set()
        self._connections[experiment_id].add(websocket)
        
        # 发送当前状态
        if experiment_id in self._experiment_status:
            await self._send_status(websocket, self._experiment_status[experiment_id])
        
        logger.info(f"WebSocket连接建立: {experiment_id}, 当前连接数: {len(self._connections[experiment_id])}")
    
    async def disconnect(self, websocket: WebSocket, experiment_id: str) -> None:
        """
        断开WebSocket连接
        
        Args:
            websocket: WebSocket连接对象
            experiment_id: 实验ID
        """
        if experiment_id in self._connections:
            self._connections[experiment_id].discard(websocket)
            
            if not self._connections[experiment_id]:
                del self._connections[experiment_id]
        
        logger.info(f"WebSocket连接断开: {experiment_id}")
    
    async def broadcast_status(
        self,
        progress: ExperimentProgress,
        force: bool = False
    ) -> None:
        """
        广播实验状态
        
        Args:
            progress: 实验进度对象
            force: 是否强制广播（忽略刷新间隔）
        """
        # 检查刷新间隔
        if not force:
            last_time = self._last_broadcast.get(progress.experiment_id)
            if last_time:
                elapsed = (datetime.now() - last_time).total_seconds()
                if elapsed < self._broadcast_interval:
                    return
        
        # 更新状态
        self._experiment_status[progress.experiment_id] = progress
        self._last_broadcast[progress.experiment_id] = datetime.now()
        
        # 广播到所有连接
        if progress.experiment_id in self._connections:
            for websocket in self._connections[progress.experiment_id]:
                try:
                    await self._send_status(websocket, progress)
                except Exception as e:
                    logger.error(f"WebSocket发送失败: {str(e)}")
    
    async def broadcast_metrics(
        self,
        experiment_id: str,
        metrics: MonitoringMetrics
    ) -> None:
        """
        广播监控指标
        
        Args:
            experiment_id: 实验ID
            metrics: 监控指标对象
        """
        if experiment_id in self._connections:
            message = {
                "type": "metrics",
                "data": metrics.model_dump()
            }
            
            for websocket in self._connections[experiment_id]:
                try:
                    await websocket.send_json(message)
                except Exception as e:
                    logger.error(f"WebSocket发送失败: {str(e)}")
    
    async def broadcast_alert(
        self,
        experiment_id: str,
        alert: dict,
        level: str = "warning"
    ) -> None:
        """
        广播告警
        
        Args:
            experiment_id: 实验ID
            alert: 告警信息
            level: 告警等级
        """
        if experiment_id in self._connections:
            message = {
                "type": "alert",
                "level": level,
                "data": alert,
                "timestamp": datetime.now().isoformat()
            }
            
            for websocket in self._connections[experiment_id]:
                try:
                    await websocket.send_json(message)
                except Exception as e:
                    logger.error(f"WebSocket发送失败: {str(e)}")
    
    async def _send_status(
        self,
        websocket: WebSocket,
        progress: ExperimentProgress
    ) -> None:
        """发送状态消息"""
        message = {
            "type": "status",
            "data": progress.model_dump()
        }
        await websocket.send_json(message)
```

### 3. WebSocket路由

```python
from fastapi import APIRouter, WebSocket, WebSocketDisconnect

router = APIRouter()
ws_service = MonitoringWebSocketService()


@router.websocket("/ws/experiment/{experiment_id}")
async def experiment_monitoring_websocket(
    websocket: WebSocket,
    experiment_id: str
):
    """
    实验监控WebSocket端点
    
    Args:
        websocket: WebSocket连接对象
        experiment_id: 实验ID
    
    功能:
        1. 实时推送实验状态（100ms刷新）
        2. 实时推送监控指标
        3. 实时推送告警信息
    """
    await ws_service.connect(websocket, experiment_id)
    
    try:
        while True:
            # 接收客户端消息
            data = await websocket.receive_json()
            
            # 处理订阅请求
            if data.get("type") == "subscribe":
                # 订阅特定指标
                pass
            
            elif data.get("type") == "unsubscribe":
                # 取消订阅
                pass
            
            elif data.get("type") == "ping":
                # 心跳响应
                await websocket.send_json({"type": "pong"})
    
    except WebSocketDisconnect:
        await ws_service.disconnect(websocket, experiment_id)
    
    except Exception as e:
        logger.error(f"WebSocket异常: {str(e)}")
        await ws_service.disconnect(websocket, experiment_id)
```

---

## 邮件通知服务

### 1. 邮件服务配置

```python
from pydantic import BaseModel, EmailStr


class EmailConfig(BaseModel):
    """
    邮件服务配置
    
    支持SMTP协议的邮件发送服务。
    """
    
    # === SMTP配置 ===
    smtp_server: str = Field(..., description="SMTP服务器地址")
    smtp_port: int = Field(default=587, description="SMTP端口")
    smtp_username: str = Field(..., description="SMTP用户名")
    smtp_password: str = Field(..., description="SMTP密码")
    use_tls: bool = Field(default=True, description="是否使用TLS")
    
    # === 发件人配置 ===
    sender_email: EmailStr = Field(..., description="发件人邮箱")
    sender_name: str = Field(default="CAUC-SEP", description="发件人名称")
    
    # === 重试配置 ===
    max_retries: int = Field(default=3, description="最大重试次数")
    retry_interval: float = Field(default=5.0, description="重试间隔 (s)")


class AlertEmailTemplate(BaseModel):
    """告警邮件模板"""
    
    subject: str = Field(..., description="邮件主题")
    body: str = Field(..., description="邮件正文")
    html_body: Optional[str] = Field(None, description="HTML格式正文")
```

### 2. 邮件告警服务

```python
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from jinja2 import Template


class EmailAlertService:
    """
    邮件告警服务
    
    提供分级邮件告警能力，支持模板渲染。
    """
    
    def __init__(self, config: EmailConfig):
        """
        初始化邮件告警服务
        
        Args:
            config: 邮件服务配置
        """
        self.config = config
        self._templates = self._load_templates()
    
    async def send_alert(
        self,
        recipients: List[str],
        exception: ExperimentException,
        experiment_info: dict
    ) -> bool:
        """
        发送告警邮件
        
        Args:
            recipients: 收件人列表
            exception: 异常对象
            experiment_info: 实验信息
        
        Returns:
            bool: 发送是否成功
        """
        # 渲染邮件模板
        template = self._templates.get(exception.level, self._templates["default"])
        subject, body, html_body = self._render_template(
            template,
            exception,
            experiment_info
        )
        
        # 构建邮件
        message = MIMEMultipart("alternative")
        message["From"] = f"{self.config.sender_name} <{self.config.sender_email}>"
        message["To"] = ", ".join(recipients)
        message["Subject"] = subject
        
        # 添加正文
        message.attach(MIMEText(body, "plain", "utf-8"))
        if html_body:
            message.attach(MIMEText(html_body, "html", "utf-8"))
        
        # 发送邮件（带重试）
        for attempt in range(self.config.max_retries):
            try:
                with smtplib.SMTP(
                    self.config.smtp_server,
                    self.config.smtp_port
                ) as server:
                    if self.config.use_tls:
                        server.starttls()
                    server.login(
                        self.config.smtp_username,
                        self.config.smtp_password
                    )
                    server.sendmail(
                        self.config.sender_email,
                        recipients,
                        message.as_string()
                    )
                
                logger.info(f"告警邮件已发送至: {recipients}")
                return True
            
            except Exception as e:
                logger.error(f"发送告警邮件失败 (尝试 {attempt + 1}): {e}")
                if attempt < self.config.max_retries - 1:
                    await asyncio.sleep(self.config.retry_interval)
        
        return False
    
    def _render_template(
        self,
        template: AlertEmailTemplate,
        exception: ExperimentException,
        experiment_info: dict
    ) -> tuple:
        """渲染邮件模板"""
        context = {
            "exception": exception,
            "experiment": experiment_info,
            "timestamp": datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        }
        
        subject = Template(template.subject).render(**context)
        body = Template(template.body).render(**context)
        html_body = Template(template.html_body).render(**context) if template.html_body else None
        
        return subject, body, html_body
    
    def _load_templates(self) -> Dict[str, AlertEmailTemplate]:
        """加载邮件模板"""
        return {
            ExceptionLevel.WARNING: AlertEmailTemplate(
                subject="[CAUC-SEP 预警] 实验 {{ experiment.name }} 发生异常",
                body="""
实验 {{ experiment.name }} 发生预警级异常：

异常等级: {{ exception.level.name }}
异常类别: {{ exception.category }}
异常消息: {{ exception.message }}
发生时间: {{ timestamp }}

系统正在自动处理，请关注实验状态。
                """,
                html_body="""
<h2 style="color: #FFA500;">实验异常预警</h2>
<p><strong>实验名称:</strong> {{ experiment.name }}</p>
<p><strong>异常等级:</strong> {{ exception.level.name }}</p>
<p><strong>异常类别:</strong> {{ exception.category }}</p>
<p><strong>异常消息:</strong> {{ exception.message }}</p>
<p><strong>发生时间:</strong> {{ timestamp }}</p>
<p style="color: #666;">系统正在自动处理，请关注实验状态。</p>
                """
            ),
            ExceptionLevel.ERROR: AlertEmailTemplate(
                subject="[CAUC-SEP 报警] 实验 {{ experiment.name }} 已暂停",
                body="""
实验 {{ experiment.name }} 发生报警级异常，已暂停：

异常等级: {{ exception.level.name }}
异常类别: {{ exception.category }}
异常消息: {{ exception.message }}
详细信息: {{ exception.detail }}
发生时间: {{ timestamp }}

实验已暂停，数据已保存，请尽快处理。
                """,
                html_body=None
            ),
            ExceptionLevel.CRITICAL: AlertEmailTemplate(
                subject="[CAUC-SEP 严重] 实验 {{ experiment.name }} 需要立即处理",
                body="""
实验 {{ experiment.name }} 发生严重异常：

异常等级: {{ exception.level.name }}
异常类别: {{ exception.category }}
异常消息: {{ exception.message }}
详细信息: {{ exception.detail }}
发生时间: {{ timestamp }}

请立即处理！
                """,
                html_body=None
            ),
            ExceptionLevel.FATAL: AlertEmailTemplate(
                subject="[CAUC-SEP 致命] 实验 {{ experiment.name }} 已紧急停机",
                body="""
实验 {{ experiment.name }} 发生致命异常，已触发紧急停机：

异常等级: {{ exception.level.name }}
异常类别: {{ exception.category }}
异常消息: {{ exception.message }}
详细信息: {{ exception.detail }}
发生时间: {{ timestamp }}

数据已自动保存，设备已安全停机，请立即检查设备和数据！
                """,
                html_body="""
<h2 style="color: #FF0000;">致命异常 - 紧急停机</h2>
<p><strong>实验名称:</strong> {{ experiment.name }}</p>
<p><strong>异常等级:</strong> {{ exception.level.name }}</p>
<p><strong>异常类别:</strong> {{ exception.category }}</p>
<p><strong>异常消息:</strong> {{ exception.message }}</p>
<p><strong>详细信息:</strong> {{ exception.detail }}</p>
<p><strong>发生时间:</strong> {{ timestamp }}</p>
<p style="color: #FF0000; font-weight: bold;">数据已自动保存，设备已安全停机，请立即检查设备和数据！</p>
                """
            ),
            "default": AlertEmailTemplate(
                subject="[CAUC-SEP] 实验异常通知",
                body="""
实验 {{ experiment.name }} 发生异常：

异常等级: {{ exception.level.name }}
异常类别: {{ exception.category }}
异常消息: {{ exception.message }}
发生时间: {{ timestamp }}
                """,
                html_body=None
            )
        }
```

---

## 短信告警服务

### 1. 短信服务配置

```python
class SmsConfig(BaseModel):
    """
    短信服务配置
    
    支持阿里云、腾讯云等短信服务API。
    """
    
    # === 服务商配置 ===
    provider: str = Field(..., description="短信服务商: aliyun/tencent")
    access_key: str = Field(..., description="AccessKey")
    secret_key: str = Field(..., description="SecretKey")
    
    # === 签名和模板 ===
    sign_name: str = Field(..., description="短信签名")
    template_code: str = Field(..., description="短信模板代码")
    
    # === 重试配置 ===
    max_retries: int = Field(default=3, description="最大重试次数")
    retry_interval: float = Field(default=5.0, description="重试间隔 (s)")
    
    # === 告警配置 ===
    alert_cooldown: int = Field(default=300, description="告警冷却时间 (s)")
    max_alerts_per_hour: int = Field(default=10, description="每小时最大告警数")
```

### 2. 短信告警服务实现

```python
import aiohttp


class SmsAlertService:
    """
    短信告警服务
    
    提供短信告警能力，支持冷却时间和频率限制。
    """
    
    def __init__(self, config: SmsConfig):
        """
        初始化短信告警服务
        
        Args:
            config: 短信服务配置
        """
        self.config = config
        self._last_alert_time: Dict[str, datetime] = {}
        self._alert_count: Dict[str, int] = {}
    
    async def send_alert(
        self,
        phone_numbers: List[str],
        exception: ExperimentException,
        experiment_info: dict
    ) -> bool:
        """
        发送短信告警
        
        Args:
            phone_numbers: 手机号列表
            exception: 异常对象
            experiment_info: 实验信息
        
        Returns:
            bool: 发送是否成功
        """
        # 检查冷却时间和频率限制
        if not self._check_alert_permission(exception.experiment_id):
            logger.warning(f"短信告警冷却中或超过频率限制: {exception.experiment_id}")
            return False
        
        # 构建短信内容
        message = self._build_message(exception, experiment_info)
        
        # 发送短信（带重试）
        for attempt in range(self.config.max_retries):
            try:
                success = await self._send_sms(phone_numbers, message)
                
                if success:
                    # 更新告警记录
                    self._update_alert_record(exception.experiment_id)
                    logger.info(f"短信告警已发送至: {phone_numbers}")
                    return True
            
            except Exception as e:
                logger.error(f"发送短信告警失败 (尝试 {attempt + 1}): {e}")
                if attempt < self.config.max_retries - 1:
                    await asyncio.sleep(self.config.retry_interval)
        
        return False
    
    def _check_alert_permission(self, experiment_id: str) -> bool:
        """
        检查告警权限
        
        Args:
            experiment_id: 实验ID
        
        Returns:
            bool: 是否允许发送告警
        """
        now = datetime.now()
        
        # 检查冷却时间
        last_time = self._last_alert_time.get(experiment_id)
        if last_time:
            elapsed = (now - last_time).total_seconds()
            if elapsed < self.config.alert_cooldown:
                return False
        
        # 检查频率限制
        hour_key = now.strftime("%Y%m%d%H")
        count = self._alert_count.get(hour_key, 0)
        if count >= self.config.max_alerts_per_hour:
            return False
        
        return True
    
    def _update_alert_record(self, experiment_id: str) -> None:
        """更新告警记录"""
        now = datetime.now()
        self._last_alert_time[experiment_id] = now
        
        hour_key = now.strftime("%Y%m%d%H")
        self._alert_count[hour_key] = self._alert_count.get(hour_key, 0) + 1
    
    def _build_message(
        self,
        exception: ExperimentException,
        experiment_info: dict
    ) -> str:
        """构建短信内容"""
        return (
            f"【CAUC-SEP】实验{experiment_info.get('name', '')}发生"
            f"{exception.level.name}级异常：{exception.message}。"
            f"时间：{datetime.now().strftime('%H:%M:%S')}"
        )
    
    async def _send_sms(self, phone_numbers: List[str], message: str) -> bool:
        """
        发送短信
        
        Args:
            phone_numbers: 手机号列表
            message: 短信内容
        
        Returns:
            bool: 发送是否成功
        """
        # 根据服务商调用不同的API
        if self.config.provider == "aliyun":
            return await self._send_aliyun_sms(phone_numbers, message)
        elif self.config.provider == "tencent":
            return await self._send_tencent_sms(phone_numbers, message)
        else:
            logger.error(f"不支持的短信服务商: {self.config.provider}")
            return False
    
    async def _send_aliyun_sms(
        self,
        phone_numbers: List[str],
        message: str
    ) -> bool:
        """发送阿里云短信"""
        # 实现阿里云短信API调用
        # 文档：https://help.aliyun.com/document_detail/101414.html
        return True
    
    async def _send_tencent_sms(
        self,
        phone_numbers: List[str],
        message: str
    ) -> bool:
        """发送腾讯云短信"""
        # 实现腾讯云短信API调用
        # 文档：https://cloud.tencent.com/document/product/382
        return True
```

---

## 统一告警服务

```python
class UnifiedAlertService:
    """
    统一告警服务
    
    整合WebSocket、邮件、短信告警，提供统一的告警接口。
    """
    
    def __init__(
        self,
        ws_service: MonitoringWebSocketService,
        email_service: EmailAlertService,
        sms_service: SmsAlertService
    ):
        """
        初始化统一告警服务
        
        Args:
            ws_service: WebSocket服务
            email_service: 邮件服务
            sms_service: 短信服务
        """
        self.ws_service = ws_service
        self.email_service = email_service
        self.sms_service = sms_service
    
    async def send_alert(
        self,
        exception: ExperimentException,
        experiment_info: dict,
        alert_config: dict
    ) -> None:
        """
        发送告警
        
        Args:
            exception: 异常对象
            experiment_info: 实验信息
            alert_config: 告警配置
        """
        methods = alert_config.get("methods", [])
        recipients = alert_config.get("recipients", {})
        
        # 并行发送所有告警
        tasks = []
        
        if "popup" in methods:
            tasks.append(self._send_popup_alert(exception))
        
        if "email" in methods:
            email_recipients = recipients.get("email", [])
            tasks.append(self._send_email_alert(exception, experiment_info, email_recipients))
        
        if "sms" in methods:
            sms_recipients = recipients.get("sms", [])
            tasks.append(self._send_sms_alert(exception, experiment_info, sms_recipients))
        
        await asyncio.gather(*tasks, return_exceptions=True)
    
    async def _send_popup_alert(self, exception: ExperimentException) -> None:
        """发送弹窗告警"""
        alert = {
            "level": exception.level.name,
            "category": exception.category,
            "message": exception.message,
            "detail": exception.detail,
            "timestamp": exception.timestamp.isoformat()
        }
        await self.ws_service.broadcast_alert(
            exception.experiment_id,
            alert,
            exception.level.name.lower()
        )
    
    async def _send_email_alert(
        self,
        exception: ExperimentException,
        experiment_info: dict,
        recipients: List[str]
    ) -> None:
        """发送邮件告警"""
        if recipients:
            await self.email_service.send_alert(recipients, exception, experiment_info)
    
    async def _send_sms_alert(
        self,
        exception: ExperimentException,
        experiment_info: dict,
        recipients: List[str]
    ) -> None:
        """发送短信告警"""
        if recipients:
            await self.sms_service.send_alert(recipients, exception, experiment_info)
```

---

## 相关文档

- [返回模块概述](./README.md)
- [自动监控与异常处理](./auto-monitoring.md)
- [断点续存与数据持久化](./data-persistence.md)
- [WebSocket协议](../../06-通信协议/WebSocket协议.md)
- [监控告警](../../10-部署运维/监控告警.md)

---

## 版本信息

| 项目 | 版本 |
|------|------|
| 文档版本 | v2.0.0 |
| 最后更新 | 2026-03-28 |
| 维护团队 | CAUC-SEP 开发团队 |
