# 交互设计规范

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#前端开发 #UI/UX设计 #交互设计 #状态反馈 #错误处理
- 关联模块：[UI/UX设计规范](./README.md)、[前端组件库](../08-frontend-components)、[设备控制模块](../04-device-control)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 一、操作流程设计规范

### 1.1 操作流程设计原则

**最小步骤原则**

用户完成一个任务所需的步骤应尽可能少，但不应牺牲安全性和准确性。

```vue
<!-- ✅ 正确：最小步骤设计 -->
<template>
  <div class="motor-control">
    <!-- 快捷操作：一键回原点 -->
    <el-button type="primary" @click="moveToHome">
      回原点
    </el-button>
    
    <!-- 精确控制：目标位置输入 -->
    <el-input-number v-model="targetPosition" />
    <el-button type="primary" @click="absoluteMove">
      绝对定位
    </el-button>
  </div>
</template>

<!-- ❌ 错误：冗长的操作流程 -->
<template>
  <div class="motor-control">
    <el-form :model="form" :rules="rules">
      <el-form-item label="运动模式">
        <el-select v-model="form.mode">
          <el-option label="绝对定位" value="absolute" />
        </el-select>
      </el-form-item>
      <el-form-item label="目标位置">
        <el-input-number v-model="form.targetPosition" />
      </el-form-item>
      <el-form-item label="运动速度">
        <el-input-number v-model="form.speed" />
      </el-form-item>
      <el-form-item label="加减速时间">
        <el-input-number v-model="form.acceleration" />
      </el-form-item>
      <el-button type="primary" @click="submitForm">
        提交
      </el-button>
      <el-button type="primary" @click="executeMove">
        执行运动
      </el-button>
    </el-form>
  </div>
</template>
```

**渐进式披露原则**

复杂功能应分层展示，先展示常用功能，高级功能按需展开。

```vue
<!-- ✅ 正确：渐进式披露设计 -->
<template>
  <div class="motor-control">
    <!-- 基础控制：常用功能 -->
    <div class="basic-control">
      <el-input-number v-model="targetPosition" placeholder="目标位置" />
      <el-button type="primary" @click="absoluteMove">
        绝对定位
      </el-button>
    </div>
    
    <!-- 高级控制：折叠展示 -->
    <el-collapse v-model="activeCollapse">
      <el-collapse-item title="高级设置" name="advanced">
        <el-form>
          <el-form-item label="运动速度">
            <el-input-number v-model="speed" />
          </el-form-item>
          <el-form-item label="加减速时间">
            <el-input-number v-model="acceleration" />
          </el-form-item>
        </el-form>
      </el-collapse-item>
    </el-collapse>
  </div>
</template>
```

**明确路径原则**

用户应始终清楚当前所在位置和下一步操作。

```vue
<!-- ✅ 正确：明确路径设计 -->
<template>
  <div class="experiment-wizard">
    <!-- 步骤指示器 -->
    <el-steps :active="currentStep" finish-status="success">
      <el-step title="选择设备" />
      <el-step title="配置参数" />
      <el-step title="开始实验" />
    </el-steps>
    
    <!-- 当前步骤内容 -->
    <div class="step-content">
      <component :is="currentStepComponent" />
    </div>
    
    <!-- 导航按钮 -->
    <div class="step-navigation">
      <el-button
        v-if="currentStep > 0"
        @click="prevStep"
      >
        上一步
      </el-button>
      <el-button
        v-if="currentStep < 2"
        type="primary"
        @click="nextStep"
      >
        下一步
      </el-button>
      <el-button
        v-if="currentStep === 2"
        type="success"
        @click="startExperiment"
      >
        开始实验
      </el-button>
    </div>
  </div>
</template>
```

### 1.2 设备控制操作流程

**设备连接流程**

```vue
<!-- ✅ 正确：设备连接流程 -->
<template>
  <div class="device-connection">
    <!-- 步骤1：选择设备 -->
    <div v-if="step === 0" class="step-select-device">
      <h3>选择设备</h3>
      <el-select v-model="selectedDevice" placeholder="请选择设备">
        <el-option
          v-for="device in availableDevices"
          :key="device.id"
          :label="device.name"
          :value="device.id"
        />
      </el-select>
      <el-button
        type="primary"
        :disabled="!selectedDevice"
        @click="nextStep"
      >
        下一步
      </el-button>
    </div>
    
    <!-- 步骤2：配置参数 -->
    <div v-if="step === 1" class="step-config">
      <h3>配置连接参数</h3>
      <el-form :model="connectionConfig">
        <el-form-item label="串口">
          <el-select v-model="connectionConfig.port">
            <el-option
              v-for="port in availablePorts"
              :key="port"
              :label="port"
              :value="port"
            />
          </el-select>
        </el-form-item>
        <el-form-item label="波特率">
          <el-select v-model="connectionConfig.baudrate">
            <el-option label="9600" :value="9600" />
            <el-option label="19200" :value="19200" />
            <el-option label="38400" :value="38400" />
            <el-option label="57600" :value="57600" />
            <el-option label="115200" :value="115200" />
          </el-select>
        </el-form-item>
      </el-form>
      <div class="step-actions">
        <el-button @click="prevStep">上一步</el-button>
        <el-button type="primary" @click="nextStep">下一步</el-button>
      </div>
    </div>
    
    <!-- 步骤3：连接设备 -->
    <div v-if="step === 2" class="step-connect">
      <h3>连接设备</h3>
      <div class="connection-status">
        <el-tag :type="connectionStatusType">
          {{ connectionStatusText }}
        </el-tag>
      </div>
      <el-button
        type="primary"
        :loading="isConnecting"
        @click="connectDevice"
      >
        连接设备
      </el-button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { ElMessage } from 'element-plus';

const step = ref(0);
const selectedDevice = ref('');
const isConnecting = ref(false);
const isConnected = ref(false);

const connectionStatusType = computed(() => {
  if (isConnected.value) return 'success';
  if (isConnecting.value) return 'warning';
  return 'info';
});

const connectionStatusText = computed(() => {
  if (isConnected.value) return '已连接';
  if (isConnecting.value) return '连接中...';
  return '未连接';
});

function nextStep() {
  step.value++;
}

function prevStep() {
  step.value--;
}

async function connectDevice() {
  isConnecting.value = true;
  try {
    await deviceApi.connect(selectedDevice.value, connectionConfig);
    isConnected.value = true;
    ElMessage.success('设备连接成功');
  } catch (error) {
    ElMessage.error('设备连接失败');
  } finally {
    isConnecting.value = false;
  }
}
</script>
```

**电机运动控制流程**

```vue
<!-- ✅ 正确：电机运动控制流程 -->
<template>
  <div class="motor-control-flow">
    <!-- 前置检查：设备连接状态 -->
    <div v-if="!isConnected" class="check-connection">
      <el-alert
        title="设备未连接"
        type="warning"
        description="请先连接设备后再执行运动操作"
        show-icon
      />
      <el-button type="primary" @click="goToConnection">
        前往连接
      </el-button>
    </div>
    
    <!-- 前置检查：设备报警状态 -->
    <div v-else-if="isAlarm" class="check-alarm">
      <el-alert
        title="设备处于报警状态"
        type="error"
        description="请先复位设备报警后再执行运动操作"
        show-icon
      />
      <el-button type="primary" @click="resetAlarm">
        复位报警
      </el-button>
    </div>
    
    <!-- 运动控制界面 -->
    <div v-else class="motor-control">
      <!-- 目标位置输入 -->
      <el-form :model="moveForm" :rules="moveRules" ref="moveFormRef">
        <el-form-item label="目标位置" prop="targetPosition">
          <el-input-number
            v-model="moveForm.targetPosition"
            :min="minPosition"
            :max="maxPosition"
          />
          <span class="unit">脉冲</span>
        </el-form-item>
        
        <!-- 限位校验提示 -->
        <el-alert
          v-if="!isPositionInLimit"
          title="目标位置超出软件限位范围"
          type="warning"
          :closable="false"
          show-icon
        />
      </el-form>
      
      <!-- 控制按钮 -->
      <div class="control-buttons">
        <el-button
          type="primary"
          :loading="isMoving"
          :disabled="moveButtonDisabled"
          @click="handleMove"
        >
          {{ isMoving ? '运动中...' : '开始运动' }}
        </el-button>
        <el-button @click="handleStop">停止</el-button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import type { FormInstance, FormRules } from 'element-plus';

const isConnected = ref(true);
const isAlarm = ref(false);
const isMoving = ref(false);
const moveFormRef = ref<FormInstance>();

const moveForm = ref({
  targetPosition: 0,
});

const moveRules: FormRules = {
  targetPosition: [
    { required: true, message: '请输入目标位置', trigger: 'blur' },
  ],
};

const isPositionInLimit = computed(() => {
  const { minPosition, maxPosition } = deviceStore.motorLimitConfig;
  return moveForm.value.targetPosition >= minPosition &&
         moveForm.value.targetPosition <= maxPosition;
});

const moveButtonDisabled = computed(() => {
  return !isConnected.value || isAlarm.value || isMoving.value;
});

async function handleMove() {
  // 表单验证
  if (!moveFormRef.value) return;
  await moveFormRef.value.validate();
  
  // 限位校验
  if (!isPositionInLimit.value) {
    try {
      await ElMessageBox.confirm(
        '目标位置超出软件限位范围，强制运动可能导致机械撞机，是否继续？',
        '安全警告',
        { type: 'warning', confirmButtonText: '继续', cancelButtonText: '取消' }
      );
    } catch {
      return;
    }
  }
  
  // 执行运动
  isMoving.value = true;
  try {
    await motorApi.absoluteMove({
      targetPosition: moveForm.value.targetPosition,
      speed: 500,
    });
    ElMessage.success('运动指令下发成功');
  } catch (error) {
    ElMessage.error('运动指令下发失败');
  } finally {
    isMoving.value = false;
  }
}
</script>
```

---

## 二、状态反馈设计规范

### 2.1 状态反馈设计原则

**实时性原则**

状态变化应立即反馈，不应有延迟。

```vue
<!-- ✅ 正确：实时状态反馈 -->
<template>
  <div class="motor-status">
    <!-- 实时位置显示 -->
    <div class="real-time-position">
      <span class="label">当前位置：</span>
      <span class="value">{{ currentPosition }}</span>
      <span class="unit">脉冲</span>
    </div>
    
    <!-- 运动状态指示 -->
    <el-tag :type="statusType" size="large">
      <el-icon v-if="isMoving"><Loading /></el-icon>
      {{ statusText }}
    </el-tag>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue';

const currentPosition = ref(0);
const isMoving = ref(false);
const isAlarm = ref(false);

const statusType = computed(() => {
  if (isAlarm.value) return 'danger';
  if (isMoving.value) return 'warning';
  return 'success';
});

const statusText = computed(() => {
  if (isAlarm.value) return '报警';
  if (isMoving.value) return '运动中';
  return '就绪';
});

// 启动实时状态轮询
let pollingTimer: number | null = null;

onMounted(() => {
  pollingTimer = window.setInterval(async () => {
    const status = await motorApi.getStatus();
    currentPosition.value = status.position;
    isMoving.value = status.isMoving;
    isAlarm.value = status.isAlarm;
  }, 100);
});

onUnmounted(() => {
  if (pollingTimer) {
    clearInterval(pollingTimer);
  }
});
</script>
```

**可见性原则**

状态变化应通过视觉元素明确展示。

```vue
<!-- ✅ 正确：可见的状态反馈 -->
<template>
  <div class="device-status-panel">
    <!-- 连接状态 -->
    <div class="status-item">
      <span class="status-label">连接状态</span>
      <el-tag :type="connectionStatusType">
        {{ connectionStatusText }}
      </el-tag>
    </div>
    
    <!-- 运动状态 -->
    <div class="status-item">
      <span class="status-label">运动状态</span>
      <el-tag :type="motionStatusType">
        {{ motionStatusText }}
      </el-tag>
    </div>
    
    <!-- 报警状态 -->
    <div class="status-item">
      <span class="status-label">报警状态</span>
      <el-tag :type="alarmStatusType">
        {{ alarmStatusText }}
      </el-tag>
    </div>
    
    <!-- 报警详情 -->
    <el-alert
      v-if="isAlarm"
      :title="`设备报警：${alarmMessage}`"
      type="error"
      :closable="false"
      show-icon
    >
      <template #default>
        <p>报警代码：{{ alarmCode }}</p>
        <el-button type="primary" size="small" @click="resetAlarm">
          复位报警
        </el-button>
      </template>
    </el-alert>
  </div>
</template>
```

**可理解性原则**

状态信息应使用用户易懂的语言，避免技术术语。

```vue
<!-- ✅ 正确：可理解的状态信息 -->
<template>
  <div class="status-display">
    <!-- 使用用户易懂的语言 -->
    <el-tag :type="statusType">
      {{ statusText }}
    </el-tag>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';

const statusText = computed(() => {
  switch (deviceStatus.value) {
    case 'connected':
      return '设备已连接，可以开始操作';
    case 'disconnected':
      return '设备未连接，请先连接设备';
    case 'connecting':
      return '正在连接设备...';
    case 'error':
      return '设备连接失败，请检查连接线缆';
    default:
      return '未知状态';
  }
});
</script>

<!-- ❌ 错误：使用技术术语 -->
<template>
  <div class="status-display">
    <el-tag>{{ deviceStatus }}</el-tag>
  </div>
</template>
```

### 2.2 设备状态反馈

**设备连接状态反馈**

```vue
<!-- ✅ 正确：设备连接状态反馈 -->
<template>
  <div class="connection-status">
    <!-- 状态指示器 -->
    <div class="status-indicator">
      <div
        class="indicator-dot"
        :class="{
          'connected': isConnected,
          'connecting': isConnecting,
          'disconnected': !isConnected && !isConnecting
        }"
      />
      <span class="status-text">{{ connectionStatusText }}</span>
    </div>
    
    <!-- 连接信息 -->
    <div v-if="isConnected" class="connection-info">
      <p><strong>设备名称：</strong>{{ deviceName }}</p>
      <p><strong>串口：</strong>{{ portName }}</p>
      <p><strong>波特率：</strong>{{ baudrate }}</p>
    </div>
    
    <!-- 连接按钮 -->
    <el-button
      v-if="!isConnected"
      type="primary"
      :loading="isConnecting"
      @click="handleConnect"
    >
      {{ isConnecting ? '连接中...' : '连接设备' }}
    </el-button>
    
    <el-button
      v-else
      type="danger"
      @click="handleDisconnect"
    >
      断开连接
    </el-button>
  </div>
</template>

<style scoped>
.status-indicator {
  display: flex;
  align-items: center;
  gap: 8px;
}

.indicator-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  animation: pulse 2s infinite;
}

.indicator-dot.connected {
  background-color: var(--el-color-success);
}

.indicator-dot.connecting {
  background-color: var(--el-color-warning);
}

.indicator-dot.disconnected {
  background-color: var(--el-color-info);
  animation: none;
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}
</style>
```

**设备运动状态反馈**

```vue
<!-- ✅ 正确：设备运动状态反馈 -->
<template>
  <div class="motion-status">
    <!-- 运动状态指示 -->
    <el-tag :type="motionStatusType" size="large">
      <el-icon v-if="isMoving"><Loading /></el-icon>
      {{ motionStatusText }}
    </el-tag>
    
    <!-- 实时位置显示 -->
    <div class="position-display">
      <div class="position-item">
        <span class="label">当前位置</span>
        <span class="value">{{ currentPosition }}</span>
        <span class="unit">脉冲</span>
      </div>
      
      <div class="position-item">
        <span class="label">目标位置</span>
        <span class="value">{{ targetPosition }}</span>
        <span class="unit">脉冲</span>
      </div>
      
      <div class="position-item">
        <span class="label">运动速度</span>
        <span class="value">{{ currentSpeed }}</span>
        <span class="unit">脉冲/秒</span>
      </div>
    </div>
    
    <!-- 运动进度条 -->
    <el-progress
      v-if="isMoving"
      :percentage="motionProgress"
      :stroke-width="20"
      :format="progressFormat"
    />
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';

const motionProgress = computed(() => {
  if (targetPosition.value === startPosition.value) return 0;
  const total = Math.abs(targetPosition.value - startPosition.value);
  const current = Math.abs(currentPosition.value - startPosition.value);
  return Math.round((current / total) * 100);
});

function progressFormat(percentage: number) {
  return `${percentage}%`;
}
</script>
```

**设备报警状态反馈**

```vue
<!-- ✅ 正确：设备报警状态反馈 -->
<template>
  <div class="alarm-status">
    <!-- 报警提示条 -->
    <el-alert
      v-if="isAlarm"
      :title="`设备报警：${alarmMessage}`"
      type="error"
      :closable="false"
      show-icon
    >
      <template #default>
        <div class="alarm-details">
          <p><strong>报警代码：</strong>{{ alarmCode }}</p>
          <p><strong>报警时间：</strong>{{ alarmTime }}</p>
          <p><strong>报警原因：</strong>{{ alarmReason }}</p>
          <p><strong>解决建议：</strong>{{ alarmSolution }}</p>
        </div>
        
        <div class="alarm-actions">
          <el-button type="primary" size="small" @click="resetAlarm">
            复位报警
          </el-button>
          <el-button size="small" @click="viewAlarmHistory">
            查看历史
          </el-button>
        </div>
      </template>
    </el-alert>
    
    <!-- 报警历史记录 -->
    <el-drawer
      v-model="showAlarmHistory"
      title="报警历史记录"
      direction="rtl"
      size="400px"
    >
      <el-timeline>
        <el-timeline-item
          v-for="alarm in alarmHistory"
          :key="alarm.id"
          :timestamp="alarm.timestamp"
          type="danger"
        >
          <p><strong>报警代码：</strong>{{ alarm.code }}</p>
          <p><strong>报警信息：</strong>{{ alarm.message }}</p>
          <p><strong>处理状态：</strong>{{ alarm.status }}</p>
        </el-timeline-item>
      </el-timeline>
    </el-drawer>
  </div>
</template>
```

---

## 三、错误处理设计规范

### 3.1 错误处理设计原则

**明确性原则**

错误信息应明确指出错误原因和位置。

```vue
<!-- ✅ 正确：明确的错误信息 -->
<template>
  <el-form :model="form" :rules="rules" ref="formRef">
    <el-form-item label="目标位置" prop="targetPosition">
      <el-input-number v-model="form.targetPosition" />
      <span class="unit">脉冲</span>
    </el-form-item>
  </el-form>
</template>

<script setup lang="ts">
import type { FormRules } from 'element-plus';

const rules: FormRules = {
  targetPosition: [
    { required: true, message: '请输入目标位置', trigger: 'blur' },
    {
      validator: (rule, value, callback) => {
        if (value < 0) {
          callback(new Error('目标位置不能小于0'));
        } else if (value > 50000) {
          callback(new Error('目标位置不能大于50000'));
        } else {
          callback();
        }
      },
      trigger: 'blur'
    }
  ]
};
</script>

<!-- ❌ 错误：模糊的错误信息 -->
<script setup lang="ts">
const rules: FormRules = {
  targetPosition: [
    { required: true, message: '必填', trigger: 'blur' },
    {
      validator: (rule, value, callback) => {
        if (value < 0 || value > 50000) {
          callback(new Error('参数错误'));
        } else {
          callback();
        }
      },
      trigger: 'blur'
    }
  ]
};
</script>
```

**可操作性原则**

错误信息应提供具体的解决建议。

```vue
<!-- ✅ 正确：可操作的错误信息 -->
<template>
  <el-alert
    v-if="error"
    :title="error.title"
    type="error"
    :closable="false"
    show-icon
  >
    <template #default>
      <p><strong>错误原因：</strong>{{ error.reason }}</p>
      <p><strong>解决建议：</strong>{{ error.solution }}</p>
      
      <div class="error-actions">
        <el-button type="primary" size="small" @click="handleRetry">
          重试
        </el-button>
        <el-button size="small" @click="handleHelp">
          查看帮助
        </el-button>
      </div>
    </template>
  </el-alert>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const error = ref<{
  code: string;
  title: string;
  reason: string;
  solution: string;
} | null>(null);

// 错误信息配置
const ERROR_CONFIG: Record<string, { title: string; reason: string; solution: string }> = {
  'DEVICE_NOT_CONNECTED': {
    title: '设备未连接',
    reason: '设备未连接或连接已断开',
    solution: '请检查设备连接线缆，然后重新连接设备',
  },
  'POSITION_OUT_OF_LIMIT': {
    title: '目标位置超出限位',
    reason: '目标位置超出软件限位范围',
    solution: '请调整目标位置到限位范围内，或修改软件限位配置',
  },
  'DEVICE_ALARM': {
    title: '设备报警',
    reason: '设备处于报警状态',
    solution: '请先复位设备报警，然后再执行操作',
  },
  'COMMUNICATION_TIMEOUT': {
    title: '通信超时',
    reason: '设备通信超时',
    solution: '请检查通信线缆连接，或重启设备',
  },
};
</script>
```

**分级原则**

错误应根据严重程度分级处理。

```vue
<!-- ✅ 正确：分级错误处理 -->
<template>
  <div class="error-handling">
    <!-- 轻微错误：提示信息 -->
    <el-message
      v-if="errorLevel === 'info'"
      type="info"
      :message="errorMessage"
    />
    
    <!-- 一般错误：警告提示 -->
    <el-message
      v-if="errorLevel === 'warning'"
      type="warning"
      :message="errorMessage"
    />
    
    <!-- 严重错误：错误提示 -->
    <el-alert
      v-if="errorLevel === 'error'"
      :title="errorTitle"
      type="error"
      :description="errorMessage"
      show-icon
      closable
    />
    
    <!-- 致命错误：阻塞操作 -->
    <el-dialog
      v-if="errorLevel === 'fatal'"
      v-model="showFatalError"
      title="严重错误"
      width="500px"
      :close-on-click-modal="false"
      :close-on-press-escape="false"
      :show-close="false"
    >
      <el-alert
        :title="errorTitle"
        type="error"
        :description="errorMessage"
        show-icon
        :closable="false"
      />
      <template #footer>
        <el-button type="primary" @click="handleRestart">
          重启应用
        </el-button>
      </template>
    </el-dialog>
  </div>
</template>
```

### 3.2 设备控制错误处理

**通信错误处理**

```vue
<!-- ✅ 正确：通信错误处理 -->
<template>
  <div class="communication-error-handling">
    <!-- 通信状态指示 -->
    <el-tag :type="communicationStatusType">
      {{ communicationStatusText }}
    </el-tag>
    
    <!-- 通信错误提示 -->
    <el-alert
      v-if="communicationError"
      :title="communicationError.title"
      type="error"
      :closable="false"
      show-icon
    >
      <template #default>
        <p><strong>错误原因：</strong>{{ communicationError.reason }}</p>
        <p><strong>解决建议：</strong>{{ communicationError.solution }}</p>
        
        <div class="error-actions">
          <el-button
            type="primary"
            size="small"
            :loading="isRetrying"
            @click="handleRetry"
          >
            重试连接
          </el-button>
          <el-button size="small" @click="handleDisconnect">
            断开连接
          </el-button>
        </div>
      </template>
    </el-alert>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { ElMessage } from 'element-plus';

const isRetrying = ref(false);
const communicationError = ref<{
  title: string;
  reason: string;
  solution: string;
} | null>(null);

async function handleRetry() {
  isRetrying.value = true;
  try {
    await deviceApi.reconnect();
    communicationError.value = null;
    ElMessage.success('设备重新连接成功');
  } catch (error) {
    ElMessage.error('设备重新连接失败');
  } finally {
    isRetrying.value = false;
  }
}
</script>
```

**参数错误处理**

```vue
<!-- ✅ 正确：参数错误处理 -->
<template>
  <div class="parameter-error-handling">
    <el-form :model="form" :rules="rules" ref="formRef">
      <el-form-item label="目标位置" prop="targetPosition">
        <el-input-number
          v-model="form.targetPosition"
          :min="0"
          :max="50000"
          @change="handlePositionChange"
        />
        <span class="unit">脉冲</span>
        
        <!-- 参数范围提示 -->
        <div class="parameter-hint">
          <el-icon><InfoFilled /></el-icon>
          <span>范围：0-50000脉冲</span>
        </div>
      </el-form-item>
      
      <!-- 限位校验提示 -->
      <el-alert
        v-if="!isPositionInLimit"
        title="目标位置超出软件限位范围"
        type="warning"
        :closable="false"
        show-icon
      >
        <template #default>
          <p>软件限位范围：{{ minPosition }} - {{ maxPosition }} 脉冲</p>
          <p>当前目标位置：{{ form.targetPosition }} 脉冲</p>
        </template>
      </el-alert>
    </el-form>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import type { FormInstance, FormRules } from 'element-plus';

const formRef = ref<FormInstance>();
const form = ref({
  targetPosition: 0,
});

const rules: FormRules = {
  targetPosition: [
    { required: true, message: '请输入目标位置', trigger: 'blur' },
    {
      type: 'number',
      min: 0,
      max: 50000,
      message: '目标位置必须在0-50000范围内',
      trigger: 'blur'
    }
  ]
};

const isPositionInLimit = computed(() => {
  return form.value.targetPosition >= minPosition.value &&
         form.value.targetPosition <= maxPosition.value;
});

function handlePositionChange(value: number) {
  // 实时校验参数范围
  if (value < 0 || value > 50000) {
    ElMessage.warning('目标位置超出有效范围');
  }
}
</script>
```

---

## 四、确认机制设计规范

### 4.1 确认机制设计原则

**必要确认原则**

高风险操作必须经过用户确认。

```vue
<!-- ✅ 正确：必要确认设计 -->
<template>
  <div class="high-risk-operation">
    <el-button type="danger" @click="handleDelete">
      删除设备配置
    </el-button>
  </div>
</template>

<script setup lang="ts">
import { ElMessageBox, ElMessage } from 'element-plus';

async function handleDelete() {
  try {
    await ElMessageBox.confirm(
      '删除设备配置后无法恢复，确认删除？',
      '删除确认',
      {
        type: 'warning',
        confirmButtonText: '确认删除',
        cancelButtonText: '取消',
      }
    );
    
    await deviceApi.deleteConfig();
    ElMessage.success('设备配置已删除');
  } catch (error) {
    // 用户取消或操作失败
  }
}
</script>
```

**二次确认原则**

关键操作应进行二次确认。

```vue
<!-- ✅ 正确：二次确认设计 -->
<template>
  <div class="critical-operation">
    <el-button type="danger" @click="handleEmergencyStop">
      紧急停止
    </el-button>
  </div>
</template>

<script setup lang="ts">
import { ElMessageBox, ElMessage } from 'element-plus';

async function handleEmergencyStop() {
  try {
    // 第一次确认
    await ElMessageBox.confirm(
      '确认执行紧急停止？所有设备将立即停止运行。',
      '紧急停止确认',
      {
        type: 'warning',
        confirmButtonText: '确认',
        cancelButtonText: '取消',
      }
    );
    
    // 第二次确认
    await ElMessageBox.confirm(
      '紧急停止将中断所有正在进行的实验，确认继续？',
      '二次确认',
      {
        type: 'error',
        confirmButtonText: '确认急停',
        cancelButtonText: '取消',
      }
    );
    
    await deviceApi.emergencyStop();
    ElMessage.warning('设备已紧急停止');
  } catch (error) {
    // 用户取消
  }
}
</script>
```

**可撤销原则**

非破坏性操作应提供撤销选项。

```vue
<!-- ✅ 正确：可撤销设计 -->
<template>
  <div class="reversible-operation">
    <el-button type="primary" @click="handleMove">
      开始运动
    </el-button>
  </div>
</template>

<script setup lang="ts">
import { ElMessage } from 'element-plus';

async function handleMove() {
  await motorApi.absoluteMove({ targetPosition: 10000 });
  
  // 提供撤销选项
  ElMessage({
    type: 'success',
    message: '运动指令已下发',
    duration: 5000,
    showClose: true,
    action: {
      text: '撤销',
      onClick: async () => {
        await motorApi.stop();
        ElMessage.success('运动已停止');
      }
    }
  });
}
</script>
```

### 4.2 设备控制确认机制

**运动操作确认**

```vue
<!-- ✅ 正确：运动操作确认 -->
<template>
  <div class="motor-move-confirmation">
    <el-button
      type="primary"
      :loading="isMoving"
      @click="handleMove"
    >
      开始运动
    </el-button>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { ElMessageBox, ElMessage } from 'element-plus';

const isMoving = ref(false);

async function handleMove() {
  // 限位外运动需要确认
  if (!isPositionInLimit.value) {
    try {
      await ElMessageBox.confirm(
        '目标位置超出软件限位范围，强制运动可能导致机械撞机，是否继续？',
        '安全警告',
        {
          type: 'warning',
          confirmButtonText: '继续',
          cancelButtonText: '取消',
        }
      );
    } catch {
      return;
    }
  }
  
  // 大距离运动需要确认
  if (Math.abs(targetPosition.value - currentPosition.value) > 10000) {
    try {
      await ElMessageBox.confirm(
        `运动距离较大（${Math.abs(targetPosition.value - currentPosition.value)}脉冲），确认继续？`,
        '运动确认',
        {
          type: 'info',
          confirmButtonText: '确认',
          cancelButtonText: '取消',
        }
      );
    } catch {
      return;
    }
  }
  
  // 执行运动
  isMoving.value = true;
  try {
    await motorApi.absoluteMove({ targetPosition: targetPosition.value });
    ElMessage.success('运动指令下发成功');
  } catch (error) {
    ElMessage.error('运动指令下发失败');
  } finally {
    isMoving.value = false;
  }
}
</script>
```

**急停操作确认**

```vue
<!-- ✅ 正确：急停操作确认 -->
<template>
  <div class="emergency-stop-confirmation">
    <el-button
      type="danger"
      size="large"
      :loading="isStopping"
      @click="handleEmergencyStop"
    >
      紧急停止
    </el-button>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { ElMessageBox, ElMessage } from 'element-plus';

const isStopping = ref(false);

async function handleEmergencyStop() {
  try {
    await ElMessageBox.confirm(
      '确认执行紧急停止？所有设备将立即停止运行。',
      '紧急停止确认',
      {
        type: 'warning',
        confirmButtonText: '确认急停',
        cancelButtonText: '取消',
        distinguishCancelAndClose: true,
      }
    );
    
    isStopping.value = true;
    await deviceApi.emergencyStop();
    ElMessage.warning('设备已紧急停止');
  } catch (error) {
    if (error === 'cancel') {
      ElMessage.info('已取消紧急停止');
    }
  } finally {
    isStopping.value = false;
  }
}
</script>
```

**配置修改确认**

```vue
<!-- ✅ 正确：配置修改确认 -->
<template>
  <div class="config-modification">
    <el-form :model="config" ref="configFormRef">
      <el-form-item label="软件限位-最小值">
        <el-input-number v-model="config.minPosition" />
      </el-form-item>
      <el-form-item label="软件限位-最大值">
        <el-input-number v-model="config.maxPosition" />
      </el-form-item>
      
      <el-button type="primary" @click="handleSaveConfig">
        保存配置
      </el-button>
    </el-form>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { ElMessageBox, ElMessage } from 'element-plus';

const config = ref({
  minPosition: 0,
  maxPosition: 50000,
});

async function handleSaveConfig() {
  // 配置修改确认
  try {
    await ElMessageBox.confirm(
      '修改软件限位配置可能影响设备安全，确认保存？',
      '配置修改确认',
      {
        type: 'warning',
        confirmButtonText: '确认保存',
        cancelButtonText: '取消',
      }
    );
    
    await deviceApi.updateConfig(config.value);
    ElMessage.success('配置已保存');
  } catch (error) {
    // 用户取消
  }
}
</script>
```

---

## 五、交互设计检查清单

### 5.1 操作流程检查

- [ ] 操作步骤最小化，无冗余步骤
- [ ] 复杂功能采用渐进式披露设计
- [ ] 用户始终清楚当前所在位置
- [ ] 提供明确的导航路径
- [ ] 支持快捷操作和批量操作
- [ ] 操作流程符合用户心智模型

### 5.2 状态反馈检查

- [ ] 状态变化立即反馈，无延迟
- [ ] 状态信息使用视觉元素明确展示
- [ ] 状态信息使用用户易懂的语言
- [ ] 设备连接状态实时显示
- [ ] 设备运动状态实时更新
- [ ] 设备报警状态醒目提示

### 5.3 错误处理检查

- [ ] 错误信息明确指出错误原因和位置
- [ ] 错误信息提供具体的解决建议
- [ ] 错误根据严重程度分级处理
- [ ] 通信错误提供重试选项
- [ ] 参数错误实时校验
- [ ] 错误恢复流程清晰

### 5.4 确认机制检查

- [ ] 高风险操作必须经过用户确认
- [ ] 关键操作进行二次确认
- [ ] 非破坏性操作提供撤销选项
- [ ] 运动操作根据风险级别确认
- [ ] 急停操作提供确认对话框
- [ ] 配置修改提供确认提示

---

## 六、关联上下文

### 6.1 关联技术文档

- **设计原则**：[design-principles.md](./design-principles.md) - 一致性、可用性、可访问性、反馈性原则
- **组件设计规范**：[component-design.md](./component-design.md) - 组件状态、交互逻辑实现
- **无障碍设计规范**：[accessibility-design.md](./accessibility-design.md) - 键盘导航、屏幕阅读器支持

### 6.2 关联代码模块

- **设备控制组件**：`frontend/src/components/device/` - 设备状态卡片、控制面板
- **API服务层**：`frontend/src/api/` - 设备控制API封装
- **状态管理**：`frontend/src/stores/` - Pinia状态管理

### 6.3 设备控制场景应用

本交互设计规范特别适用于以下场景：

- **设备连接流程**：设备选择、参数配置、连接建立
- **运动控制流程**：参数输入、限位校验、运动执行、状态反馈
- **急停操作流程**：二次确认、指令下发、状态更新
