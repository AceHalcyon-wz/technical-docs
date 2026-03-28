# 界面设计原则

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#前端开发 #UI/UX设计 #设计原则 #一致性 #可用性
- 关联模块：[UI/UX设计规范](./README.md)、[前端组件库](../08-frontend-components)、[开发指南](../09-development-guide)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 一、一致性原则

### 1.1 界面风格一致性

**统一设计语言**

CAUC-SEP项目采用Element Plus作为基础UI组件库，确保界面风格统一。所有界面元素必须遵循以下一致性要求：

```typescript
// ✅ 正确：统一使用Element Plus组件
<el-button type="primary">确认</el-button>
<el-input v-model="value" placeholder="请输入" />

// ❌ 错误：混用不同UI框架
<button class="custom-btn">确认</button>
<input class="custom-input" v-model="value" />
```

**统一色彩体系**

所有界面必须使用项目定义的色彩变量，禁止硬编码颜色值：

```scss
// ✅ 正确：使用CSS变量
.button-primary {
  background-color: var(--el-color-primary);
}

// ❌ 错误：硬编码颜色值
.button-primary {
  background-color: #409eff;
}
```

**统一字体规范**

所有文本必须使用项目定义的字体族和字号：

```scss
// ✅ 正确：使用全局字体变量
.page-title {
  font-size: var(--el-font-size-extra-large);
  font-weight: var(--el-font-weight-primary);
}

// ❌ 错误：硬编码字体值
.page-title {
  font-size: 20px;
  font-weight: 600;
}
```

### 1.2 交互方式一致性

**相同功能使用相同交互模式**

设备控制操作必须遵循统一的交互模式：

```vue
<!-- ✅ 正确：统一的设备控制按钮布局 -->
<template>
  <div class="device-control-panel">
    <!-- 设备连接状态 -->
    <DeviceStatusCard :status="deviceStatus" />
    
    <!-- 控制按钮区域 -->
    <div class="control-buttons">
      <el-button type="primary" @click="handleStart">启动</el-button>
      <el-button type="danger" @click="handleStop">停止</el-button>
      <el-button @click="handleReset">复位</el-button>
    </div>
  </div>
</template>

<!-- ❌ 错误：不同设备使用不同的按钮布局 -->
<template>
  <div class="motor-control">
    <el-button @click="start">启动</el-button>
  </div>
  <div class="temperature-control">
    <el-button type="success" @click="begin">开始</el-button>
  </div>
</template>
```

**相同操作使用相同快捷键**

全局快捷键定义：

| 快捷键 | 功能 | 适用场景 |
|--------|------|---------|
| `Ctrl + S` | 保存配置 | 配置编辑界面 |
| `Ctrl + E` | 紧急停止 | 所有设备控制界面 |
| `Esc` | 取消操作 | 弹窗、抽屉组件 |
| `Enter` | 确认操作 | 表单提交 |

**相同状态使用相同视觉反馈**

设备状态必须使用统一的视觉标识：

```typescript
// ✅ 正确：统一的状态颜色定义
const DEVICE_STATUS_COLORS = {
  connected: 'success',    // 绿色 - 已连接
  disconnected: 'info',    // 灰色 - 未连接
  connecting: 'warning',   // 橙色 - 连接中
  error: 'danger',         // 红色 - 错误
  alarm: 'danger',         // 红色 - 报警
} as const;

// ❌ 错误：不同设备使用不同的状态颜色
const MOTOR_STATUS_COLORS = {
  running: 'primary',      // 蓝色 - 运行中
  stopped: 'default',      // 默认色 - 停止
};
```

### 1.3 视觉元素一致性

**统一图标命名规范**

图标命名必须遵循 `功能-对象-状态` 格式：

```typescript
// ✅ 正确：规范的图标命名
const ICONS = {
  // 设备控制图标
  'device-connect': 'Connection',
  'device-disconnect': 'TurnOff',
  'device-start': 'VideoPlay',
  'device-stop': 'VideoPause',
  
  // 状态图标
  'status-success': 'CircleCheck',
  'status-warning': 'Warning',
  'status-error': 'CircleClose',
  
  // 操作图标
  'action-edit': 'Edit',
  'action-delete': 'Delete',
  'action-save': 'DocumentChecked',
} as const;

// ❌ 错误：不规范的图标命名
const ICONS = {
  'icon1': 'Connection',      // 无语义
  'btn-icon': 'VideoPlay',    // 不明确
  'my-icon': 'Edit',          // 个人化命名
};
```

**统一按钮尺寸规范**

按钮尺寸必须根据使用场景统一选择：

| 尺寸 | 使用场景 | 示例 |
|------|---------|------|
| `large` | 页面主要操作、强调按钮 | 急停按钮、启动按钮 |
| `default` | 常规操作按钮 | 确认、取消、保存 |
| `small` | 表格操作、紧凑布局 | 编辑、删除、查看 |

```vue
<!-- ✅ 正确：根据场景选择按钮尺寸 -->
<template>
  <!-- 页面主要操作 -->
  <el-button type="danger" size="large" @click="emergencyStop">
    紧急停止
  </el-button>
  
  <!-- 常规操作 -->
  <el-button type="primary" @click="handleConfirm">确认</el-button>
  
  <!-- 表格操作 -->
  <el-button size="small" @click="handleEdit">编辑</el-button>
</template>
```

---

## 二、可用性原则

### 2.1 易于理解

**清晰简洁的标签文本**

```vue
<!-- ✅ 正确：清晰简洁的标签 -->
<el-form-item label="目标位置">
  <el-input-number v-model="targetPosition" />
  <span class="unit">脉冲</span>
</el-form-item>

<!-- ❌ 错误：模糊不清的标签 -->
<el-form-item label="参数1">
  <el-input-number v-model="param1" />
</el-form-item>
```

**必要的操作提示**

```vue
<!-- ✅ 正确：提供操作提示 -->
<template>
  <el-tooltip content="目标位置范围：0-50000脉冲" placement="top">
    <el-icon><QuestionFilled /></el-icon>
  </el-tooltip>
  
  <el-input-number
    v-model="targetPosition"
    :min="0"
    :max="50000"
    placeholder="请输入目标位置"
  />
</template>

<!-- ❌ 错误：缺少操作提示 -->
<el-input-number v-model="targetPosition" />
```

**避免专业术语或提供解释**

```vue
<!-- ✅ 正确：提供术语解释 -->
<template>
  <el-form-item label="PR路径编号">
    <el-select v-model="prPath">
      <el-option
        v-for="i in 10"
        :key="i"
        :label="`路径 ${i}`"
        :value="i"
      />
    </el-select>
    <el-tooltip content="PR路径：预编程运动路径，可存储多个运动点位">
      <el-icon><QuestionFilled /></el-icon>
    </el-tooltip>
  </el-form-item>
</template>
```

### 2.2 操作便捷

**优化操作流程**

```vue
<!-- ✅ 正确：优化后的电机控制流程 -->
<template>
  <div class="motor-control">
    <!-- 一键操作：快速定位 -->
    <div class="quick-actions">
      <el-button @click="moveToHome">回原点</el-button>
      <el-button @click="moveToLimit">到限位</el-button>
    </div>
    
    <!-- 精确控制：目标位置输入 -->
    <el-form>
      <el-form-item label="目标位置">
        <el-input-number v-model="targetPosition" />
      </el-form-item>
      <el-button type="primary" @click="absoluteMove">绝对定位</el-button>
    </el-form>
  </div>
</template>

<!-- ❌ 错误：冗长的操作流程 -->
<template>
  <div class="motor-control">
    <el-form>
      <el-form-item label="运动模式">
        <el-select v-model="mode">
          <el-option label="绝对定位" value="absolute" />
        </el-select>
      </el-form-item>
      <el-form-item label="目标位置">
        <el-input-number v-model="targetPosition" />
      </el-form-item>
      <el-form-item label="运动速度">
        <el-input-number v-model="speed" />
      </el-form-item>
      <el-form-item label="加减速时间">
        <el-input-number v-model="acceleration" />
      </el-form-item>
      <el-button type="primary" @click="move">执行运动</el-button>
    </el-form>
  </div>
</template>
```

**提供快捷操作**

```vue
<!-- ✅ 正确：提供快捷操作 -->
<template>
  <div class="temperature-control">
    <!-- 快捷温度设定 -->
    <div class="quick-temperature">
      <el-button @click="setTemperature(25)">常温 (25°C)</el-button>
      <el-button @click="setTemperature(100)">100°C</el-button>
      <el-button @click="setTemperature(200)">200°C</el-button>
    </div>
    
    <!-- 精确温度设定 -->
    <el-input-number v-model="targetTemperature" :min="0" :max="500" />
  </div>
</template>
```

**支持键盘导航**

```vue
<!-- ✅ 正确：支持键盘导航 -->
<template>
  <div class="control-panel" @keydown="handleKeydown">
    <el-button
      ref="startButton"
      @click="handleStart"
      @keydown.enter="handleStart"
    >
      启动
    </el-button>
    
    <el-button
      ref="stopButton"
      @click="handleStop"
      @keydown.enter="handleStop"
    >
      停止
    </el-button>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const startButton = ref();
const stopButton = ref();

function handleKeydown(event: KeyboardEvent) {
  // Tab键在按钮间切换
  if (event.key === 'Tab') {
    // 默认Tab行为
  }
  // 快捷键 Ctrl+E 触发急停
  if (event.ctrlKey && event.key === 'e') {
    handleEmergencyStop();
  }
}
</script>
```

### 2.3 反馈及时

**操作后立即提供视觉反馈**

```vue
<!-- ✅ 正确：操作后立即反馈 -->
<template>
  <el-button
    type="primary"
    :loading="isMoving"
    :disabled="!isConnected"
    @click="handleMove"
  >
    {{ isMoving ? '运动中...' : '开始运动' }}
  </el-button>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { ElMessage } from 'element-plus';

const isMoving = ref(false);

async function handleMove() {
  isMoving.value = true;
  try {
    await motorApi.absoluteMove({ targetPosition: 10000 });
    ElMessage.success('运动指令下发成功');
  } catch (error) {
    ElMessage.error('运动指令下发失败');
  } finally {
    isMoving.value = false;
  }
}
</script>
```

**长时间操作显示进度指示**

```vue
<!-- ✅ 正确：长时间操作显示进度 -->
<template>
  <div class="experiment-progress">
    <el-progress
      :percentage="progress"
      :status="progressStatus"
      :stroke-width="20"
    />
    <p class="progress-text">{{ progressText }}</p>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

const progress = ref(0);

const progressStatus = computed(() => {
  if (progress.value === 100) return 'success';
  if (progress.value === 0) return '';
  return undefined;
});

const progressText = computed(() => {
  if (progress.value === 0) return '准备开始...';
  if (progress.value === 100) return '实验完成';
  return `正在采集数据... ${progress.value}%`;
});
</script>
```

**错误操作提供明确错误提示**

```vue
<!-- ✅ 正确：明确的错误提示 -->
<template>
  <el-form :model="form" :rules="rules" ref="formRef">
    <el-form-item label="目标位置" prop="targetPosition">
      <el-input-number v-model="form.targetPosition" />
      <span class="unit">脉冲</span>
    </el-form-item>
  </el-form>
</template>

<script setup lang="ts">
import type { FormInstance, FormRules } from 'element-plus';

const rules: FormRules = {
  targetPosition: [
    { required: true, message: '请输入目标位置', trigger: 'blur' },
    {
      validator: (rule, value, callback) => {
        if (value < 0 || value > 50000) {
          callback(new Error('目标位置必须在0-50000脉冲范围内'));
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

---

## 三、可访问性原则

### 3.1 WCAG 2.2标准要求

**可感知性（Perceivable）**

- 所有非文本内容提供文本替代方案
- 所有界面元素提供足够的颜色对比度（至少4.5:1）
- 内容可用不同方式呈现，不丢失信息

**可操作性（Operable）**

- 所有功能可通过键盘访问
- 提供足够的时间阅读和使用内容
- 不设计可能引发癫痫的内容

**可理解性（Understandable）**

- 文本可读、可理解
- 页面外观和操作可预测
- 帮助用户避免和纠正错误

**兼容性（Robust）**

- 兼容当前和未来的用户代理
- 兼容辅助技术

### 3.2 键盘导航支持

**所有交互元素可键盘访问**

```vue
<!-- ✅ 正确：支持键盘访问 -->
<template>
  <div class="device-control">
    <el-button
      ref="connectButton"
      @click="handleConnect"
      @keydown.enter="handleConnect"
      @keydown.space.prevent="handleConnect"
    >
      连接设备
    </el-button>
    
    <el-input
      v-model="searchQuery"
      placeholder="搜索设备"
      @keydown.enter="handleSearch"
    />
  </div>
</template>

<script setup lang="ts">
import { onMounted, ref } from 'vue';

const connectButton = ref();

// 页面加载后自动聚焦到第一个按钮
onMounted(() => {
  connectButton.value?.$el?.focus();
});
</script>
```

**焦点管理**

```vue
<!-- ✅ 正确：焦点管理 -->
<template>
  <el-dialog
    v-model="dialogVisible"
    @open="handleDialogOpen"
    @close="handleDialogClose"
  >
    <el-form>
      <el-form-item label="设备名称">
        <el-input ref="deviceNameInput" v-model="deviceName" />
      </el-form-item>
    </el-form>
  </el-dialog>
</template>

<script setup lang="ts">
import { ref, nextTick } from 'vue';

const deviceNameInput = ref();

function handleDialogOpen() {
  // 对话框打开后，聚焦到第一个输入框
  nextTick(() => {
    deviceNameInput.value?.focus();
  });
}

function handleDialogClose() {
  // 对话框关闭后，焦点返回触发元素
  // ...
}
</script>
```

### 3.3 屏幕阅读器支持

**提供语义化标签**

```vue
<!-- ✅ 正确：语义化标签 -->
<template>
  <main role="main" aria-label="设备控制面板">
    <header>
      <h1>步进电机控制</h1>
    </header>
    
    <section aria-labelledby="status-heading">
      <h2 id="status-heading">设备状态</h2>
      <div role="status" aria-live="polite">
        {{ deviceStatus }}
      </div>
    </section>
    
    <section aria-labelledby="control-heading">
      <h2 id="control-heading">运动控制</h2>
      <!-- 控制按钮 -->
    </section>
  </main>
</template>
```

**提供ARIA标签**

```vue
<!-- ✅ 正确：ARIA标签 -->
<template>
  <div class="motor-control">
    <el-button
      type="primary"
      :aria-label="isMoving ? '运动中，点击停止' : '开始运动'"
      :aria-pressed="isMoving"
      @click="handleMove"
    >
      <el-icon v-if="isMoving"><Loading /></el-icon>
      <span>{{ isMoving ? '停止' : '启动' }}</span>
    </el-button>
    
    <el-progress
      :percentage="progress"
      :aria-label="`运动进度：${progress}%`"
      aria-valuemin="0"
      aria-valuemax="100"
      :aria-valuenow="progress"
    />
  </div>
</template>
```

---

## 四、反馈性原则

### 4.1 操作反馈

**按钮点击反馈**

```vue
<!-- ✅ 正确：按钮点击反馈 -->
<template>
  <el-button
    type="primary"
    :loading="isLoading"
    :disabled="!isConnected"
    @click="handleClick"
  >
    <template #icon>
      <el-icon v-if="!isLoading"><Check /></el-icon>
    </template>
    {{ buttonText }}
  </el-button>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

const isLoading = ref(false);
const isConnected = ref(true);

const buttonText = computed(() => {
  if (isLoading.value) return '处理中...';
  return '确认';
});
</script>
```

**表单提交反馈**

```vue
<!-- ✅ 正确：表单提交反馈 -->
<template>
  <el-form
    ref="formRef"
    :model="form"
    :rules="rules"
    @submit.prevent="handleSubmit"
  >
    <el-form-item label="目标位置" prop="targetPosition">
      <el-input-number v-model="form.targetPosition" />
    </el-form-item>
    
    <el-form-item>
      <el-button
        type="primary"
        native-type="submit"
        :loading="isSubmitting"
      >
        提交
      </el-button>
    </el-form-item>
  </el-form>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { ElMessage } from 'element-plus';
import type { FormInstance } from 'element-plus';

const formRef = ref<FormInstance>();
const isSubmitting = ref(false);

async function handleSubmit() {
  if (!formRef.value) return;
  
  await formRef.value.validate();
  
  isSubmitting.value = true;
  try {
    await submitForm();
    ElMessage.success('提交成功');
    formRef.value.resetFields();
  } catch (error) {
    ElMessage.error('提交失败，请重试');
  } finally {
    isSubmitting.value = false;
  }
}
</script>
```

**设备控制操作反馈**

```vue
<!-- ✅ 正确：设备控制操作反馈 -->
<template>
  <div class="motor-control">
    <el-button
      type="primary"
      :loading="isMoving"
      :disabled="moveButtonDisabled"
      @click="handleMove"
    >
      {{ moveButtonText }}
    </el-button>
    
    <!-- 实时状态反馈 -->
    <div class="status-feedback">
      <el-tag :type="statusType">
        {{ statusText }}
      </el-tag>
      <span class="position">当前位置：{{ currentPosition }} 脉冲</span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { ElMessage } from 'element-plus';

const isMoving = ref(false);
const isConnected = ref(true);
const isAlarm = ref(false);
const currentPosition = ref(0);

const moveButtonDisabled = computed(() => {
  return !isConnected.value || isAlarm.value || isMoving.value;
});

const moveButtonText = computed(() => {
  if (isMoving.value) return '运动中...';
  return '开始运动';
});

const statusType = computed(() => {
  if (isAlarm.value) return 'danger';
  if (isMoving.value) return 'warning';
  if (isConnected.value) return 'success';
  return 'info';
});

const statusText = computed(() => {
  if (isAlarm.value) return '报警';
  if (isMoving.value) return '运动中';
  if (isConnected.value) return '已连接';
  return '未连接';
});

async function handleMove() {
  isMoving.value = true;
  try {
    await motorApi.absoluteMove({ targetPosition: 10000 });
    ElMessage.success('运动指令下发成功');
  } catch (error) {
    ElMessage.error('运动指令下发失败');
  } finally {
    isMoving.value = false;
  }
}
</script>
```

### 4.2 状态反馈

**设备连接状态反馈**

```vue
<!-- ✅ 正确：设备连接状态反馈 -->
<template>
  <div class="device-status">
    <el-tag :type="connectionStatusType" size="large">
      <el-icon v-if="isConnecting"><Loading /></el-icon>
      {{ connectionStatusText }}
    </el-tag>
    
    <el-button
      v-if="!isConnected"
      type="primary"
      :loading="isConnecting"
      @click="handleConnect"
    >
      连接设备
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

<script setup lang="ts">
import { ref, computed } from 'vue';
import { ElMessage } from 'element-plus';

const isConnected = ref(false);
const isConnecting = ref(false);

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

async function handleConnect() {
  isConnecting.value = true;
  try {
    await deviceApi.connect();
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

**设备报警状态反馈**

```vue
<!-- ✅ 正确：设备报警状态反馈 -->
<template>
  <div class="alarm-feedback">
    <!-- 报警提示条 -->
    <el-alert
      v-if="isAlarm"
      :title="`设备报警：${alarmMessage}`"
      type="error"
      :closable="false"
      show-icon
    >
      <template #default>
        <p>报警代码：{{ alarmCode }}</p>
        <el-button type="primary" size="small" @click="handleResetAlarm">
          复位报警
        </el-button>
      </template>
    </el-alert>
    
    <!-- 报警历史记录 -->
    <el-timeline v-if="alarmHistory.length > 0">
      <el-timeline-item
        v-for="alarm in alarmHistory"
        :key="alarm.id"
        :timestamp="alarm.timestamp"
        type="danger"
      >
        {{ alarm.message }}
      </el-timeline-item>
    </el-timeline>
  </div>
</template>
```

### 4.3 错误反馈

**清晰的错误信息**

```vue
<!-- ✅ 正确：清晰的错误信息 -->
<template>
  <el-alert
    v-if="errorMessage"
    :title="errorTitle"
    type="error"
    :description="errorMessage"
    show-icon
    closable
    @close="clearError"
  >
    <template #default>
      <p><strong>错误原因：</strong>{{ errorReason }}</p>
      <p><strong>解决建议：</strong>{{ errorSolution }}</p>
    </template>
  </el-alert>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

const error = ref<{
  code: string;
  message: string;
  reason: string;
  solution: string;
} | null>(null);

const errorTitle = computed(() => {
  if (!error.value) return '';
  return `错误 ${error.value.code}`;
});

const errorMessage = computed(() => {
  return error.value?.message || '';
});

const errorReason = computed(() => {
  return error.value?.reason || '';
});

const errorSolution = computed(() => {
  return error.value?.solution || '';
});

function clearError() {
  error.value = null;
}
</script>
```

**错误恢复建议**

```typescript
// ✅ 正确：提供错误恢复建议
const ERROR_SOLUTIONS: Record<string, { reason: string; solution: string }> = {
  'DEVICE_NOT_CONNECTED': {
    reason: '设备未连接或连接已断开',
    solution: '请检查设备连接线缆，然后重新连接设备',
  },
  'POSITION_OUT_OF_LIMIT': {
    reason: '目标位置超出软件限位范围',
    solution: '请调整目标位置到限位范围内，或修改软件限位配置',
  },
  'DEVICE_ALARM': {
    reason: '设备处于报警状态',
    solution: '请先复位设备报警，然后再执行操作',
  },
  'COMMUNICATION_TIMEOUT': {
    reason: '设备通信超时',
    solution: '请检查通信线缆连接，或重启设备',
  },
};
```

---

## 五、设备控制场景设计原则示例

### 5.1 电机控制界面

**一致性原则应用**

```vue
<!-- ✅ 正确：电机控制界面一致性设计 -->
<template>
  <div class="motor-control-panel">
    <!-- 统一的页面头部 -->
    <header class="panel-header">
      <h2>步进电机控制</h2>
      <EmergencyStopButton />
    </header>
    
    <!-- 统一的设备状态卡片 -->
    <DeviceStatusCard
      :status="motorStatus"
      :is-connected="isConnected"
      :is-alarm="isAlarm"
    />
    
    <!-- 统一的控制按钮布局 -->
    <div class="control-buttons">
      <el-button
        type="primary"
        :loading="isMoving"
        :disabled="moveButtonDisabled"
        @click="handleMove"
      >
        绝对定位
      </el-button>
      <el-button @click="handleReset">复位</el-button>
    </div>
  </div>
</template>
```

**可用性原则应用**

```vue
<!-- ✅ 正确：电机控制界面可用性设计 -->
<template>
  <div class="motor-control">
    <!-- 快捷操作 -->
    <div class="quick-actions">
      <el-button @click="moveToHome">回原点</el-button>
      <el-button @click="moveToLimit">到限位</el-button>
    </div>
    
    <!-- 精确控制 -->
    <el-form>
      <el-form-item label="目标位置">
        <el-input-number
          v-model="targetPosition"
          :min="minPosition"
          :max="maxPosition"
        />
        <el-tooltip content="目标位置范围：0-50000脉冲">
          <el-icon><QuestionFilled /></el-icon>
        </el-tooltip>
      </el-form-item>
    </el-form>
  </div>
</template>
```

**反馈性原则应用**

```vue
<!-- ✅ 正确：电机控制界面反馈设计 -->
<template>
  <div class="motor-control">
    <!-- 运动状态反馈 -->
    <el-tag :type="statusType">
      {{ statusText }}
    </el-tag>
    
    <!-- 实时位置反馈 -->
    <div class="position-feedback">
      当前位置：{{ currentPosition }} 脉冲
    </div>
    
    <!-- 运动按钮带加载状态 -->
    <el-button
      type="primary"
      :loading="isMoving"
      @click="handleMove"
    >
      {{ isMoving ? '运动中...' : '开始运动' }}
    </el-button>
  </div>
</template>
```

### 5.2 急停操作界面

**一致性原则应用**

```vue
<!-- ✅ 正确：急停按钮一致性设计 -->
<template>
  <div class="emergency-stop">
    <!-- 统一的急停按钮样式 -->
    <el-button
      type="danger"
      size="large"
      :icon="SwitchButton"
      @click="handleEmergencyStop"
    >
      紧急停止
    </el-button>
  </div>
</template>

<style scoped>
.emergency-stop {
  position: fixed;
  top: 16px;
  right: 16px;
  z-index: 9999;
}

.el-button--danger {
  width: 120px;
  height: 60px;
  font-size: 18px;
  font-weight: bold;
}
</style>
```

**可用性原则应用**

```vue
<!-- ✅ 正确：急停操作可用性设计 -->
<template>
  <div class="emergency-stop">
    <!-- 急停按钮始终可见 -->
    <el-button
      type="danger"
      size="large"
      @click="handleEmergencyStop"
    >
      紧急停止
    </el-button>
    
    <!-- 快捷键提示 -->
    <el-tooltip content="快捷键：Ctrl + E" placement="bottom">
      <el-icon><InfoFilled /></el-icon>
    </el-tooltip>
  </div>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted } from 'vue';

function handleKeydown(event: KeyboardEvent) {
  if (event.ctrlKey && event.key === 'e') {
    handleEmergencyStop();
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown);
});
</script>
```

**反馈性原则应用**

```vue
<!-- ✅ 正确：急停操作反馈设计 -->
<template>
  <div class="emergency-stop">
    <el-button
      type="danger"
      size="large"
      :loading="isStopping"
      @click="handleEmergencyStop"
    >
      {{ isStopping ? '急停中...' : '紧急停止' }}
    </el-button>
    
    <!-- 急停状态反馈 -->
    <el-alert
      v-if="isEmergencyStopped"
      title="设备已紧急停止"
      type="warning"
      :closable="false"
      show-icon
    >
      <template #default>
        <p>所有设备已停止运行</p>
        <el-button type="primary" size="small" @click="handleReset">
          复位设备
        </el-button>
      </template>
    </el-alert>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';

const isStopping = ref(false);
const isEmergencyStopped = ref(false);

async function handleEmergencyStop() {
  try {
    await ElMessageBox.confirm(
      '确认执行紧急停止？所有设备将立即停止运行。',
      '紧急停止确认',
      {
        type: 'warning',
        confirmButtonText: '确认急停',
        cancelButtonText: '取消',
      }
    );
    
    isStopping.value = true;
    await deviceApi.emergencyStop();
    isEmergencyStopped.value = true;
    ElMessage.warning('设备已紧急停止');
  } catch (error) {
    // 用户取消或操作失败
  } finally {
    isStopping.value = false;
  }
}
</script>
```

---

## 六、设计原则检查清单

### 6.1 一致性检查

- [ ] 所有界面使用统一的UI组件库（Element Plus）
- [ ] 所有颜色使用CSS变量，无硬编码颜色值
- [ ] 所有字体使用全局字体变量
- [ ] 相同功能使用相同的交互模式
- [ ] 相同操作使用相同的快捷键
- [ ] 相同状态使用相同的视觉反馈
- [ ] 图标命名遵循 `功能-对象-状态` 格式
- [ ] 按钮尺寸根据使用场景统一选择

### 6.2 可用性检查

- [ ] 标签文本清晰简洁
- [ ] 提供必要的操作提示和帮助信息
- [ ] 专业术语提供解释
- [ ] 操作流程优化，步骤最少化
- [ ] 提供快捷操作和批量操作
- [ ] 支持键盘导航和快捷键
- [ ] 操作后立即提供视觉反馈
- [ ] 长时间操作显示进度指示
- [ ] 错误信息清晰、具体、可操作

### 6.3 可访问性检查

- [ ] 所有界面元素支持键盘访问
- [ ] 提供足够的颜色对比度（至少4.5:1）
- [ ] 提供文本替代方案（alt文本、aria标签）
- [ ] 使用语义化HTML标签
- [ ] 提供ARIA标签增强可访问性
- [ ] 焦点管理合理
- [ ] 支持屏幕阅读器访问

### 6.4 反馈性检查

- [ ] 按钮点击提供加载状态反馈
- [ ] 表单提交提供成功/失败反馈
- [ ] 设备控制操作提供实时状态反馈
- [ ] 设备连接状态实时显示
- [ ] 设备报警状态醒目提示
- [ ] 错误信息包含原因和解决建议
- [ ] 长时间操作提供取消选项
- [ ] 状态变化有明确的视觉提示

---

## 七、关联上下文

### 7.1 关联技术文档

- **视觉设计规范**：[visual-design.md](./visual-design.md) - 色彩、字体、间距、图标规范
- **交互设计规范**：[interaction-design.md](./interaction-design.md) - 操作流程、状态反馈、错误处理
- **组件设计规范**：[component-design.md](./component-design.md) - 组件命名、结构、状态规范
- **响应式设计规范**：[responsive-design.md](./responsive-design.md) - 断点定义、布局适配
- **无障碍设计规范**：[accessibility-design.md](./accessibility-design.md) - WCAG标准、键盘导航

### 7.2 关联代码模块

- **前端架构**：`frontend/src/` - Vue3 + TypeScript + Element Plus
- **组件库**：`frontend/src/components/` - 基于设计规范开发的组件
- **样式系统**：`frontend/src/styles/` - 全局样式变量和混合器

### 7.3 设备控制场景应用

本设计原则特别适用于以下设备控制场景：

- **电机控制界面**：运动控制、PR路径配置、IO端口管理
- **温度控制界面**：温度设定、实时监控、报警处理
- **急停操作界面**：全局急停按钮、报警提示、安全确认
