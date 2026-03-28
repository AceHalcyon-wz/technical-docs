# 无障碍设计规范

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#前端开发 #UI/UX设计 #无障碍设计 #WCAG #键盘导航
- 关联模块：[UI/UX设计规范](./README.md)、[前端组件库](../08-frontend-components)、[用户体验指南](../11-user-manual)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 一、WCAG 2.2标准要求

### 1.1 WCAG 2.2核心原则

WCAG 2.2（Web Content Accessibility Guidelines）遵循POUR原则：

**可感知性（Perceivable）**

- 所有非文本内容提供文本替代方案
- 所有界面元素提供足够的颜色对比度
- 内容可用不同方式呈现，不丢失信息
- 便于用户查看和听取内容

**可操作性（Operable）**

- 所有功能可通过键盘访问
- 提供足够的时间阅读和使用内容
- 不设计可能引发癫痫的内容
- 提供导航和定位帮助

**可理解性（Understandable）**

- 文本可读、可理解
- 页面外观和操作可预测
- 帮助用户避免和纠正错误

**兼容性（Robust）**

- 兼容当前和未来的用户代理
- 兼容辅助技术

### 1.2 WCAG 2.2等级要求

CAUC-SEP项目遵循WCAG 2.2 AA级标准：

| 等级 | 要求 | 适用场景 |
|------|------|---------|
| A级 | 最低可访问性要求 | 必须满足 |
| AA级 | 标准可访问性要求 | CAUC-SEP项目目标 |
| AAA级 | 增强可访问性要求 | 尽可能满足 |

### 1.3 关键可访问性要求

**颜色对比度要求**

| 元素类型 | 最小对比度 | AA级要求 |
|---------|-----------|---------|
| 正文文本 | 4.5:1 | 必须 |
| 大文本（≥18pt或≥14pt粗体） | 3:1 | 必须 |
| 非文本元素（图标、边框） | 3:1 | 必须 |
| UI组件 | 3:1 | 必须 |

```scss
// ✅ 正确：颜色对比度符合AA级标准
:root {
  // 主要文本色：对比度 7.5:1
  --el-text-color-primary: #303133;
  
  // 常规文本色：对比度 5.1:1
  --el-text-color-regular: #606266;
  
  // 次要文本色：对比度 4.6:1
  --el-text-color-secondary: #909399;
  
  // 占位文本色：对比度 4.5:1
  --el-text-color-placeholder: #a8abb2;
}
```

**键盘可访问性要求**

- 所有交互元素可通过键盘访问
- 焦点顺序符合逻辑
- 焦点可见
- 无键盘陷阱

**文本替代要求**

- 所有图片提供alt文本
- 所有图标提供aria标签
- 所有图表提供文本描述

---

## 二、键盘导航规范

### 2.1 键盘导航基本原则

**焦点管理**

所有交互元素必须可通过Tab键导航，焦点顺序符合逻辑。

```vue
<!-- ✅ 正确：焦点管理 -->
<template>
  <div class="device-control">
    <el-button ref="connectButton" @click="handleConnect">
      连接设备
    </el-button>
    <el-button ref="startButton" @click="handleStart">
      启动设备
    </el-button>
    <el-button ref="stopButton" @click="handleStop">
      停止设备
    </el-button>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';

const connectButton = ref();
const startButton = ref();
const stopButton = ref();

// 页面加载后自动聚焦到第一个按钮
onMounted(() => {
  connectButton.value?.$el?.focus();
});
</script>
```

**焦点可见性**

焦点状态必须清晰可见。

```scss
// ✅ 正确：焦点可见性
.el-button:focus-visible {
  outline: 2px solid var(--el-color-primary);
  outline-offset: 2px;
}

.el-input:focus-visible {
  outline: 2px solid var(--el-color-primary);
  outline-offset: 2px;
}

// ❌ 错误：隐藏焦点轮廓
.el-button:focus {
  outline: none;  // 禁止隐藏焦点轮廓
}
```

**无键盘陷阱**

用户应能通过键盘退出任何组件，不应被困在某个组件中。

```vue
<!-- ✅ 正确：无键盘陷阱 -->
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
    
    <template #footer>
      <el-button @click="handleCancel">取消</el-button>
      <el-button type="primary" @click="handleConfirm">确认</el-button>
    </template>
  </el-dialog>
</template>

<script setup lang="ts">
import { ref, nextTick } from 'vue';

const dialogVisible = ref(false);
const deviceNameInput = ref();
const triggerElement = ref<HTMLElement | null>(null);

function handleDialogOpen() {
  // 保存触发元素
  triggerElement.value = document.activeElement as HTMLElement;
  
  // 聚焦到第一个输入框
  nextTick(() => {
    deviceNameInput.value?.focus();
  });
}

function handleDialogClose() {
  // 焦点返回触发元素
  triggerElement.value?.focus();
}

function handleCancel() {
  dialogVisible.value = false;
}

function handleConfirm() {
  dialogVisible.value = false;
}
</script>
```

### 2.2 快捷键规范

**全局快捷键定义**

| 快捷键 | 功能 | 适用场景 |
|--------|------|---------|
| `Ctrl + S` | 保存配置 | 配置编辑界面 |
| `Ctrl + E` | 紧急停止 | 所有设备控制界面 |
| `Esc` | 取消操作 | 弹窗、抽屉组件 |
| `Enter` | 确认操作 | 表单提交 |
| `Tab` | 下一个焦点 | 所有界面 |
| `Shift + Tab` | 上一个焦点 | 所有界面 |

**快捷键实现**

```vue
<!-- ✅ 正确：快捷键实现 -->
<template>
  <div class="page-container" @keydown="handleKeydown">
    <!-- 页面内容 -->
  </div>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted } from 'vue';
import { useDeviceStore } from '@/stores/device';

const deviceStore = useDeviceStore();

/**
 * 键盘快捷键处理
 * @param event - 键盘事件
 */
function handleKeydown(event: KeyboardEvent) {
  // Ctrl + S：保存配置
  if (event.ctrlKey && event.key === 's') {
    event.preventDefault();
    handleSaveConfig();
  }
  
  // Ctrl + E：紧急停止
  if (event.ctrlKey && event.key === 'e') {
    event.preventDefault();
    handleEmergencyStop();
  }
  
  // Esc：取消操作
  if (event.key === 'Escape') {
    handleCancel();
  }
}

async function handleSaveConfig() {
  // 保存配置逻辑
}

async function handleEmergencyStop() {
  await deviceStore.emergencyStop();
}

function handleCancel() {
  // 取消操作逻辑
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown);
});
</script>
```

### 2.3 设备控制界面键盘导航

**电机控制界面键盘导航**

```vue
<!-- ✅ 正确：电机控制界面键盘导航 -->
<template>
  <div
    class="motor-control-panel"
    @keydown="handleKeydown"
    tabindex="0"
    role="application"
    aria-label="步进电机控制面板"
  >
    <!-- 目标位置输入 -->
    <el-form-item label="目标位置">
      <el-input-number
        ref="targetPositionInput"
        v-model="targetPosition"
        :min="0"
        :max="50000"
        aria-label="目标位置，单位脉冲"
      />
    </el-form-item>
    
    <!-- 运动速度输入 -->
    <el-form-item label="运动速度">
      <el-input-number
        v-model="moveSpeed"
        :min="100"
        :max="5000"
        aria-label="运动速度，单位脉冲每秒"
      />
    </el-form-item>
    
    <!-- 控制按钮 -->
    <div class="control-buttons">
      <el-button
        type="primary"
        :loading="isMoving"
        :disabled="moveButtonDisabled"
        @click="handleMove"
        @keydown.enter="handleMove"
      >
        绝对定位
      </el-button>
      
      <el-button
        type="danger"
        @click="handleStop"
        @keydown.enter="handleStop"
      >
        停止
      </el-button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { ElMessage } from 'element-plus';
import { useDeviceStore } from '@/stores/device';

const deviceStore = useDeviceStore();
const targetPositionInput = ref();
const targetPosition = ref(0);
const moveSpeed = ref(500);
const isMoving = ref(false);

const isConnected = computed(() => deviceStore.isConnected);
const isAlarm = computed(() => deviceStore.isAlarm);

const moveButtonDisabled = computed(() => {
  return !isConnected.value || isAlarm.value || isMoving.value;
});

/**
 * 键盘导航处理
 */
function handleKeydown(event: KeyboardEvent) {
  // Tab键：焦点循环
  if (event.key === 'Tab') {
    // 默认Tab行为
  }
  
  // Enter键：执行运动
  if (event.key === 'Enter' && !moveButtonDisabled.value) {
    handleMove();
  }
  
  // Space键：停止运动
  if (event.key === ' ' && isMoving.value) {
    event.preventDefault();
    handleStop();
  }
}

async function handleMove() {
  isMoving.value = true;
  try {
    await deviceStore.motorApi.absoluteMove({
      targetPosition: targetPosition.value,
      speed: moveSpeed.value,
    });
    ElMessage.success('运动指令下发成功');
  } catch (error) {
    ElMessage.error('运动指令下发失败');
  } finally {
    isMoving.value = false;
  }
}

async function handleStop() {
  await deviceStore.motorApi.stop();
  ElMessage.success('运动已停止');
}

onMounted(() => {
  // 自动聚焦到目标位置输入框
  targetPositionInput.value?.focus();
});
</script>
```

---

## 三、屏幕阅读器支持规范

### 3.1 语义化HTML

**使用语义化标签**

```vue
<!-- ✅ 正确：语义化HTML -->
<template>
  <main role="main" aria-label="设备控制面板">
    <header>
      <h1>步进电机控制</h1>
    </header>
    
    <nav aria-label="主导航">
      <el-menu>
        <el-menu-item>设备控制</el-menu-item>
        <el-menu-item>实验管理</el-menu-item>
        <el-menu-item>数据分析</el-menu-item>
      </el-menu>
    </nav>
    
    <section aria-labelledby="status-heading">
      <h2 id="status-heading">设备状态</h2>
      <div role="status" aria-live="polite">
        {{ deviceStatus }}
      </div>
    </section>
    
    <section aria-labelledby="control-heading">
      <h2 id="control-heading">运动控制</h2>
      <!-- 控制内容 -->
    </section>
    
    <aside aria-label="快捷操作">
      <!-- 快捷操作内容 -->
    </aside>
    
    <footer>
      <p>CAUC-SEP设备测控系统</p>
    </footer>
  </main>
</template>

<!-- ❌ 错误：非语义化HTML -->
<template>
  <div>
    <div>步进电机控制</div>
    <div>
      <div>设备控制</div>
      <div>实验管理</div>
      <div>数据分析</div>
    </div>
    <div>
      <div>设备状态</div>
      <div>{{ deviceStatus }}</div>
    </div>
  </div>
</template>
```

### 3.2 ARIA标签

**提供ARIA标签**

```vue
<!-- ✅ 正确：ARIA标签 -->
<template>
  <div class="device-control">
    <!-- 按钮ARIA标签 -->
    <el-button
      type="primary"
      :aria-label="isMoving ? '运动中，点击停止' : '开始运动'"
      :aria-pressed="isMoving"
      @click="handleMove"
    >
      <el-icon v-if="isMoving"><Loading /></el-icon>
      <span>{{ isMoving ? '停止' : '启动' }}</span>
    </el-button>
    
    <!-- 进度条ARIA标签 -->
    <el-progress
      :percentage="progress"
      :aria-label="`运动进度：${progress}%`"
      aria-valuemin="0"
      aria-valuemax="100"
      :aria-valuenow="progress"
    />
    
    <!-- 状态指示ARIA标签 -->
    <div
      role="status"
      aria-live="polite"
      aria-atomic="true"
    >
      {{ statusMessage }}
    </div>
    
    <!-- 报警提示ARIA标签 -->
    <el-alert
      v-if="isAlarm"
      role="alert"
      aria-live="assertive"
      title="设备报警"
      type="error"
    >
      {{ alarmMessage }}
    </el-alert>
  </div>
</template>
```

**ARIA角色定义**

| ARIA角色 | 使用场景 | 示例 |
|---------|---------|------|
| `button` | 可点击元素 | `<div role="button">` |
| `link` | 链接元素 | `<span role="link">` |
| `navigation` | 导航区域 | `<nav role="navigation">` |
| `main` | 主内容区域 | `<main role="main">` |
| `status` | 状态信息 | `<div role="status">` |
| `alert` | 警告信息 | `<div role="alert">` |
| `dialog` | 对话框 | `<div role="dialog">` |
| `application` | 应用程序 | `<div role="application">` |

### 3.3 实时区域

**实时区域定义**

```vue
<!-- ✅ 正确：实时区域 -->
<template>
  <div class="real-time-status">
    <!-- 状态更新：使用aria-live="polite" -->
    <div
      role="status"
      aria-live="polite"
      aria-atomic="true"
    >
      {{ statusMessage }}
    </div>
    
    <!-- 报警提示：使用aria-live="assertive" -->
    <div
      v-if="isAlarm"
      role="alert"
      aria-live="assertive"
      aria-atomic="true"
    >
      {{ alarmMessage }}
    </div>
    
    <!-- 进度更新：使用aria-live="polite" -->
    <div
      role="status"
      aria-live="polite"
      aria-atomic="true"
    >
      当前进度：{{ progress }}%
    </div>
  </div>
</template>
```

**实时区域类型**

| 类型 | aria-live值 | 使用场景 | 示例 |
|------|------------|---------|------|
| 礼貌更新 | `polite` | 常规状态更新 | 进度更新、状态变化 |
| 强制更新 | `assertive` | 紧急信息 | 报警提示、错误信息 |
| 静默更新 | `off` | 不需要通知的更新 | 后台数据更新 |

### 3.4 图片和图标

**图片替代文本**

```vue
<!-- ✅ 正确：图片替代文本 -->
<template>
  <div class="image-examples">
    <!-- 装饰性图片：使用空alt -->
    <img src="/images/decoration.png" alt="" />
    
    <!-- 信息性图片：提供描述性alt -->
    <img
      src="/images/device.png"
      alt="步进电机设备外观图"
    />
    
    <!-- 功能性图片：提供功能描述 -->
    <img
      src="/icons/play.png"
      alt="播放"
      @click="handlePlay"
    />
    
    <!-- 复杂图片：提供详细描述 -->
    <figure>
      <img
        src="/images/circuit-diagram.png"
        alt="电路连接示意图"
        aria-describedby="circuit-description"
      />
      <figcaption id="circuit-description">
        电路连接示意图：展示了步进电机驱动器与控制器的连接方式
      </figcaption>
    </figure>
  </div>
</template>
```

**图标ARIA标签**

```vue
<!-- ✅ 正确：图标ARIA标签 -->
<template>
  <div class="icon-examples">
    <!-- 装饰性图标：使用aria-hidden -->
    <el-icon aria-hidden="true"><Star /></el-icon>
    
    <!-- 功能性图标：提供aria-label -->
    <el-button
      :icon="Edit"
      aria-label="编辑设备配置"
      @click="handleEdit"
    />
    
    <!-- 状态图标：提供aria-label -->
    <el-icon
      :color="statusColor"
      :aria-label="statusText"
    >
      <component :is="statusIcon" />
    </el-icon>
  </div>
</template>
```

---

## 四、设备控制界面无障碍设计示例

### 4.1 设备状态卡片无障碍设计

```vue
<!-- DeviceStatusCard.vue -->
<script setup lang="ts">
/**
 * @file DeviceStatusCard.vue
 * @path frontend/src/components/device/DeviceStatusCard.vue
 * @description 设备状态卡片组件，支持屏幕阅读器访问
 * @author Agent
 * @date 2026-03-28
 * @accessibility: 所有状态信息支持屏幕阅读器实时播报
 */

import { computed } from 'vue';
import type { DeviceStatus } from '@/types/device';

interface Props {
  status: DeviceStatus;
  isConnected: boolean;
  isAlarm: boolean;
}

const props = defineProps<Props>();

const connectionStatusText = computed(() => {
  return props.isConnected ? '已连接' : '未连接';
});

const alarmStatusText = computed(() => {
  return props.isAlarm ? '报警' : '正常';
});

const statusSummary = computed(() => {
  return `设备状态：${connectionStatusText.value}，当前位置${props.status.currentPosition}脉冲，运动速度${props.status.currentSpeed}脉冲每秒，报警状态${alarmStatusText.value}`;
});
</script>

<template>
  <el-card
    class="device-status-card"
    role="region"
    aria-label="设备状态卡片"
  >
    <template #header>
      <h2 id="status-card-title">设备状态</h2>
    </template>
    
    <!-- 状态摘要（屏幕阅读器专用） -->
    <div
      class="sr-only"
      role="status"
      aria-live="polite"
      aria-atomic="true"
    >
      {{ statusSummary }}
    </div>
    
    <!-- 可视化状态展示 -->
    <dl class="status-list">
      <div class="status-item">
        <dt>连接状态</dt>
        <dd>
          <el-tag
            :type="isConnected ? 'success' : 'info'"
            :aria-label="`连接状态：${connectionStatusText}`"
          >
            {{ connectionStatusText }}
          </el-tag>
        </dd>
      </div>
      
      <div class="status-item">
        <dt>当前位置</dt>
        <dd>
          <span class="value">{{ status.currentPosition }}</span>
          <span class="unit">脉冲</span>
        </dd>
      </div>
      
      <div class="status-item">
        <dt>运动速度</dt>
        <dd>
          <span class="value">{{ status.currentSpeed }}</span>
          <span class="unit">脉冲/秒</span>
        </dd>
      </div>
      
      <div class="status-item">
        <dt>报警状态</dt>
        <dd>
          <el-tag
            :type="isAlarm ? 'danger' : 'success'"
            :aria-label="`报警状态：${alarmStatusText}`"
          >
            {{ alarmStatusText }}
          </el-tag>
        </dd>
      </div>
    </dl>
  </el-card>
</template>

<style scoped lang="scss">
.device-status-card {
  margin-bottom: 16px;
}

.status-list {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 16px;
  margin: 0;
}

.status-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
  
  dt {
    font-size: 14px;
    color: var(--el-text-color-regular);
  }
  
  dd {
    display: flex;
    align-items: baseline;
    gap: 4px;
    margin: 0;
    
    .value {
      font-size: 16px;
      font-weight: 500;
      color: var(--el-text-color-primary);
    }
    
    .unit {
      font-size: 12px;
      color: var(--el-text-color-secondary);
    }
  }
}

// 屏幕阅读器专用样式
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
</style>
```

### 4.2 急停按钮无障碍设计

```vue
<!-- EmergencyStopButton.vue -->
<script setup lang="ts">
/**
 * @file EmergencyStopButton.vue
 * @path frontend/src/components/common/EmergencyStopButton.vue
 * @description 全局急停按钮组件，支持键盘快捷键和屏幕阅读器
 * @author Agent
 * @date 2026-03-28
 * @accessibility: 支持Ctrl+E快捷键，屏幕阅读器实时播报急停状态
 * @safety: 急停指令必须优先执行，跳过请求队列，保障最高优先级
 */

import { ref, onMounted, onUnmounted } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import { useDeviceStore } from '@/stores/device';

const deviceStore = useDeviceStore();
const isStopping = ref(false);
const emergencyStopStatus = ref('');

/**
 * 执行紧急停止
 */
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
    emergencyStopStatus.value = '正在执行紧急停止...';
    
    await deviceStore.emergencyStop();
    
    emergencyStopStatus.value = '设备已紧急停止';
    ElMessage.warning('设备已紧急停止');
  } catch (error) {
    emergencyStopStatus.value = '紧急停止已取消';
  } finally {
    isStopping.value = false;
  }
}

/**
 * 键盘快捷键处理
 */
function handleKeydown(event: KeyboardEvent) {
  if (event.ctrlKey && event.key === 'e') {
    event.preventDefault();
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

<template>
  <div class="emergency-stop-container">
    <!-- 急停状态播报（屏幕阅读器专用） -->
    <div
      v-if="emergencyStopStatus"
      class="sr-only"
      role="alert"
      aria-live="assertive"
      aria-atomic="true"
    >
      {{ emergencyStopStatus }}
    </div>
    
    <!-- 急停按钮 -->
    <el-button
      type="danger"
      size="large"
      :loading="isStopping"
      :aria-label="isStopping ? '正在执行紧急停止' : '紧急停止，快捷键Ctrl+E'"
      :aria-busy="isStopping"
      class="emergency-stop-button"
      @click="handleEmergencyStop"
    >
      <el-icon><SwitchButton /></el-icon>
      <span>{{ isStopping ? '急停中...' : '紧急停止' }}</span>
    </el-button>
    
    <!-- 快捷键提示 -->
    <div class="shortcut-hint" aria-hidden="true">
      快捷键：Ctrl + E
    </div>
  </div>
</template>

<style scoped lang="scss">
.emergency-stop-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.emergency-stop-button {
  width: 120px;
  height: 60px;
  font-size: 18px;
  font-weight: bold;
  
  .el-icon {
    margin-right: 8px;
  }
}

.shortcut-hint {
  font-size: 12px;
  color: var(--el-text-color-secondary);
}

// 屏幕阅读器专用样式
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
</style>
```

### 4.3 实时数据图表无障碍设计

```vue
<!-- RealTimeChart.vue -->
<script setup lang="ts">
/**
 * @file RealTimeChart.vue
 * @path frontend/src/components/charts/RealTimeChart.vue
 * @description 实时数据图表组件，支持屏幕阅读器访问
 * @author Agent
 * @date 2026-03-28
 * @accessibility: 提供图表数据文本描述，支持键盘导航
 */

import { ref, computed, onMounted, onUnmounted } from 'vue';
import * as echarts from 'echarts';

interface Props {
  data: number[];
  label: string;
  unit: string;
}

const props = defineProps<Props>();

const chartRef = ref<HTMLElement>();
const chartInstance = ref<echarts.ECharts>();
const focusedPointIndex = ref(0);

// 图表数据摘要（屏幕阅读器专用）
const chartSummary = computed(() => {
  if (props.data.length === 0) {
    return `${props.label}图表暂无数据`;
  }
  
  const min = Math.min(...props.data);
  const max = Math.max(...props.data);
  const avg = props.data.reduce((a, b) => a + b, 0) / props.data.length;
  
  return `${props.label}图表，共${props.data.length}个数据点，最小值${min.toFixed(2)}${props.unit}，最大值${max.toFixed(2)}${props.unit}，平均值${avg.toFixed(2)}${props.unit}`;
});

// 当前聚焦数据点描述
const focusedPointDescription = computed(() => {
  if (props.data.length === 0 || focusedPointIndex.value >= props.data.length) {
    return '';
  }
  
  return `第${focusedPointIndex.value + 1}个数据点，值${props.data[focusedPointIndex.value].toFixed(2)}${props.unit}`;
});

/**
 * 键盘导航处理
 */
function handleKeydown(event: KeyboardEvent) {
  if (event.key === 'ArrowLeft') {
    event.preventDefault();
    focusedPointIndex.value = Math.max(0, focusedPointIndex.value - 1);
  } else if (event.key === 'ArrowRight') {
    event.preventDefault();
    focusedPointIndex.value = Math.min(props.data.length - 1, focusedPointIndex.value + 1);
  }
}

onMounted(() => {
  if (chartRef.value) {
    chartInstance.value = echarts.init(chartRef.value);
    // 初始化图表配置...
  }
});

onUnmounted(() => {
  chartInstance.value?.dispose();
});
</script>

<template>
  <div class="real-time-chart">
    <!-- 图表标题 -->
    <h3 id="chart-title">{{ label }}</h3>
    
    <!-- 图表摘要（屏幕阅读器专用） -->
    <div
      class="sr-only"
      role="img"
      :aria-label="chartSummary"
    />
    
    <!-- 当前聚焦数据点描述（屏幕阅读器专用） -->
    <div
      v-if="focusedPointDescription"
      class="sr-only"
      role="status"
      aria-live="polite"
      aria-atomic="true"
    >
      {{ focusedPointDescription }}
    </div>
    
    <!-- 图表容器 -->
    <div
      ref="chartRef"
      class="chart-container"
      tabindex="0"
      role="application"
      :aria-label="`${label}图表，使用左右方向键浏览数据点`"
      @keydown="handleKeydown"
    />
    
    <!-- 数据表格（屏幕阅读器专用） -->
    <table class="sr-only">
      <caption>{{ label }}数据表</caption>
      <thead>
        <tr>
          <th scope="col">序号</th>
          <th scope="col">值（{{ unit }}）</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(value, index) in data" :key="index">
          <td>{{ index + 1 }}</td>
          <td>{{ value.toFixed(2) }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped lang="scss">
.real-time-chart {
  background-color: var(--color-bg-card);
  border-radius: 4px;
  padding: 16px;
}

.chart-container {
  width: 100%;
  height: 300px;
  
  &:focus {
    outline: 2px solid var(--el-color-primary);
    outline-offset: 2px;
  }
}

// 屏幕阅读器专用样式
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
</style>
```

---

## 五、无障碍设计检查清单

### 5.1 WCAG 2.2标准检查

- [ ] 颜色对比度符合AA级标准（正文4.5:1，大文本3:1）
- [ ] 所有交互元素可通过键盘访问
- [ ] 焦点顺序符合逻辑
- [ ] 焦点状态清晰可见
- [ ] 无键盘陷阱
- [ ] 所有图片提供alt文本
- [ ] 所有图标提供aria标签

### 5.2 键盘导航检查

- [ ] 所有交互元素可通过Tab键导航
- [ ] 焦点管理合理
- [ ] 焦点可见性符合规范
- [ ] 无键盘陷阱
- [ ] 全局快捷键定义清晰
- [ ] 快捷键实现正确
- [ ] 设备控制界面键盘导航完整

### 5.3 屏幕阅读器支持检查

- [ ] 使用语义化HTML标签
- [ ] 提供ARIA标签
- [ ] 实时区域定义正确
- [ ] 图片替代文本完整
- [ ] 图标ARIA标签完整
- [ ] 图表提供文本描述
- [ ] 表格提供标题和表头

### 5.4 设备控制界面无障碍检查

- [ ] 设备状态卡片支持屏幕阅读器
- [ ] 急停按钮支持键盘快捷键
- [ ] 实时数据图表支持键盘导航
- [ ] 报警提示实时播报
- [ ] 状态变化实时播报
- [ ] 错误信息清晰可理解

### 5.5 测试验证检查

- [ ] 使用键盘完成所有操作
- [ ] 使用屏幕阅读器测试所有功能
- [ ] 使用颜色对比度检测工具验证
- [ ] 使用无障碍检测工具验证
- [ ] 真实用户测试反馈

---

## 六、无障碍测试工具

### 6.1 自动化测试工具

| 工具名称 | 功能 | 使用场景 |
|---------|------|---------|
| axe DevTools | 自动检测无障碍问题 | Chrome扩展 |
| WAVE | 可视化无障碍检测 | 浏览器扩展 |
| Lighthouse | 综合性能和无障碍检测 | Chrome内置 |
| Pa11y | 命令行无障碍检测 | CI/CD集成 |

### 6.2 屏幕阅读器测试

| 屏幕阅读器 | 操作系统 | 使用场景 |
|-----------|---------|---------|
| NVDA | Windows | 开发测试 |
| JAWS | Windows | 企业测试 |
| VoiceOver | macOS/iOS | Apple设备测试 |
| TalkBack | Android | Android设备测试 |

### 6.3 键盘测试流程

1. **Tab键导航测试**
   - 使用Tab键遍历所有交互元素
   - 验证焦点顺序符合逻辑
   - 验证焦点状态清晰可见

2. **快捷键测试**
   - 测试所有全局快捷键
   - 验证快捷键不冲突
   - 验证快捷键提示清晰

3. **表单测试**
   - 使用键盘完成表单填写
   - 验证表单验证反馈
   - 验证错误提示可访问

### 6.4 屏幕阅读器测试流程

1. **页面导航测试**
   - 使用标题导航（H键）
   - 使用地标导航（D键）
   - 使用列表导航（L键）

2. **交互元素测试**
   - 测试按钮可访问性
   - 测试链接可访问性
   - 测试表单控件可访问性

3. **实时更新测试**
   - 测试状态更新播报
   - 测试报警提示播报
   - 测试进度更新播报

---

## 七、参考资源

### 7.1 WCAG 2.2标准

- [WCAG 2.2官方文档](https://www.w3.org/TR/WCAG22/)
- [WCAG 2.2快速参考](https://www.w3.org/WAI/WCAG22/quickref/)
- [WCAG 2.2理解文档](https://www.w3.org/WAI/WCAG22/Understanding/)

### 7.2 ARIA规范

- [WAI-ARIA规范](https://www.w3.org/TR/wai-aria/)
- [WAI-ARIA创作实践](https://www.w3.org/WAI/ARIA/apg/)
- [ARIA标签使用指南](https://www.w3.org/WAI/tutorials/labels/)

### 7.3 无障碍测试工具

- [axe DevTools](https://www.deque.com/axe/devtools/)
- [WAVE Web Accessibility Evaluation Tool](https://wave.webaim.org/)
- [Pa11y](https://pa11y.org/)

### 7.4 屏幕阅读器文档

- [NVDA用户指南](https://www.nvaccess.org/files/nvda/documentation/userGuide.html)
- [VoiceOver用户指南](https://support.apple.com/guide/voiceover/welcome/mac)
- [JAWS文档](https://www.freedomscientific.com/products/software/jaws/)

---

## 八、关联上下文

### 8.1 关联技术文档

- **设计原则**：[design-principles.md](./design-principles.md) - 可访问性原则
- **交互设计规范**：[interaction-design.md](./interaction-design.md) - 键盘导航、错误处理
- **组件设计规范**：[component-design.md](./component-design.md) - 组件无障碍设计

### 8.2 关联代码模块

- **无障碍组件**：`frontend/src/components/common/` - 急停按钮等无障碍组件
- **ARIA工具**：`frontend/src/utils/aria.ts` - ARIA标签工具函数
- **焦点管理**：`frontend/src/composables/use-focus.ts` - 焦点管理组合式函数

### 8.3 设备控制界面无障碍要点

- **急停按钮**：支持Ctrl+E快捷键，屏幕阅读器实时播报
- **设备状态卡片**：提供状态摘要，支持屏幕阅读器访问
- **实时数据图表**：提供数据文本描述，支持键盘导航
