# 组件设计规范

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#前端开发 #UI/UX设计 #组件设计 #命名规范 #Vue组件
- 关联模块：[UI/UX设计规范](./README.md)、[前端组件库](../08-frontend-components)、[Vue开发规范](../09-development-guide/02-frontend-development.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 一、组件命名规范

### 1.1 组件文件命名

**PascalCase命名法**

Vue组件文件必须使用PascalCase命名法，文件名与组件名保持一致。

```
// ✅ 正确：PascalCase命名
MotorControlPanel.vue
DeviceStatusCard.vue
EmergencyStopButton.vue
TemperatureMonitor.vue

// ❌ 错误：其他命名方式
motor-control-panel.vue
motorControlPanel.vue
motor_control_panel.vue
```

**组件命名层级**

组件命名遵循「基础通用组件-业务通用组件-页面组件」三级规范。

```
// 基础通用组件（Base前缀）
BaseButton.vue
BaseInput.vue
BaseCard.vue

// 业务通用组件（功能前缀）
DeviceStatusCard.vue
MotorControlPanel.vue
TemperatureMonitor.vue

// 页面组件（Page后缀）
MotorControlPage.vue
ExperimentManagementPage.vue
```

### 1.2 组件内部命名

**Props命名**

Props必须使用camelCase命名法，语义清晰。

```typescript
// ✅ 正确：Props命名
interface Props {
  deviceStatus: DeviceStatus;
  isConnected: boolean;
  isAlarm: boolean;
  targetPosition: number;
  currentPosition: number;
}

const props = withDefaults(defineProps<Props>(), {
  isConnected: false,
  isAlarm: false,
  targetPosition: 0,
  currentPosition: 0,
});

// ❌ 错误：不规范的Props命名
interface Props {
  status: any;              // 类型不明确
  connected: boolean;       // 缺少is前缀
  alarm: boolean;           // 缺少is前缀
  pos: number;              // 缩写不清晰
}
```

**Emits命名**

Emits必须使用kebab-case命名法，遵循Vue规范。

```typescript
// ✅ 正确：Emits命名
const emit = defineEmits<{
  (e: 'device-connect', deviceId: string): void;
  (e: 'device-disconnect'): void;
  (e: 'position-change', position: number): void;
  (e: 'motor-alarm', alarmCode: number): void;
}>();

// ❌ 错误：不规范的Emits命名
const emit = defineEmits<{
  (e: 'deviceConnect', deviceId: string): void;    // 使用camelCase
  (e: 'DeviceDisconnect'): void;                   // 使用PascalCase
  (e: 'pos_change', position: number): void;       // 使用snake_case
}>();
```

**变量与方法命名**

变量和方法必须使用camelCase命名法，语义清晰。

```typescript
// ✅ 正确：变量与方法命名
const isConnected = ref(false);
const isMoving = ref(false);
const targetPosition = ref(0);

function handleConnect() {}
function handleDisconnect() {}
function handleMove() {}

// ❌ 错误：不规范的命名
const connected = ref(false);          // 缺少is前缀
const moving = ref(false);             // 缺少is前缀
const pos = ref(0);                    // 缩写不清晰

function connect() {}                  // 缺少handle前缀
function disconnect() {}               // 缺少handle前缀
function move() {}                     // 缺少handle前缀
```

---

## 二、组件结构规范

### 2.1 单文件组件结构

**标准组件结构**

Vue单文件组件必须遵循以下结构顺序：

```vue
<!-- MotorControlPanel.vue -->
<script setup lang="ts">
/**
 * @file MotorControlPanel.vue
 * @path frontend/src/components/motor/MotorControlPanel.vue
 * @description 步进电机控制面板组件，提供运动控制、PR路径配置、IO端口管理
 * @author Agent
 * @date 2026-03-28
 * @safety: 所有运动操作必须二次确认，急停按钮全局置顶，限位异常实时告警
 */

// 1. 导入顺序：Vue核心 → 第三方库 → 路由/状态管理 → 本地工具/类型 → 子组件
import { ref, computed, watch, onMounted, onUnmounted } from 'vue';
import { useRouter } from 'vue-router';
import { ElMessage, ElMessageBox } from 'element-plus';
import { debounce } from 'lodash-es';

import { useDeviceStore } from '@/stores/device';
import { useMotorStatus } from '@/composables/use-motor-status';
import { formatMotorPosition } from '@/utils/format';
import type { MotorMoveRequest, MotorPRConfig } from '@/types/motor';

import MotorStatusCard from '@/components/motor/MotorStatusCard.vue';
import PRPathConfig from '@/components/motor/PRPathConfig.vue';
import EmergencyStopButton from '@/components/common/EmergencyStopButton.vue';

// 2. Props/Emits定义
interface Props {
  deviceId: string;
  autoRefresh?: boolean;
}

const props = withDefaults(defineProps<Props>(), {
  autoRefresh: true,
});

const emit = defineEmits<{
  (e: 'motor-alarm', alarmCode: number): void;
  (e: 'position-change', position: number): void;
}>();

// 3. 组合式函数调用
const router = useRouter();
const deviceStore = useDeviceStore();
const {
  motorStatus,
  isConnected,
  isAlarm,
  realTimePosition,
  refreshMotorStatus,
} = useMotorStatus(props.deviceId);

// 4. 响应式状态
const isMoveLoading = ref(false);
const targetPosition = ref(0);
const moveSpeed = ref(500);
const isJogging = ref(false);

// 5. 计算属性
const isPositionInLimit = computed(() => {
  const { minPosition, maxPosition } = deviceStore.motorLimitConfig;
  return targetPosition.value >= minPosition && targetPosition.value <= maxPosition;
});

const moveButtonDisabled = computed(() => {
  return !isConnected.value || isAlarm.value || !isPositionInLimit.value || isMoveLoading.value;
});

// 6. 方法
async function handleAbsoluteMove(force = false): Promise<void> {
  if (!force && !isPositionInLimit.value) {
    ElMessage.error('目标位置超出软件限位范围');
    return;
  }

  if (force) {
    try {
      await ElMessageBox.confirm(
        '当前目标位置超出软件限位范围，强制运动可能导致机械撞机，是否继续？',
        '安全警告',
        { type: 'warning', confirmButtonText: '继续', cancelButtonText: '取消' }
      );
    } catch {
      return;
    }
  }

  isMoveLoading.value = true;
  try {
    const request: MotorMoveRequest = {
      targetPosition: targetPosition.value,
      speed: moveSpeed.value,
    };
    await deviceStore.motorApi.absoluteMove(request);
    ElMessage.success('运动指令下发成功');
    emit('position-change', targetPosition.value);
  } catch (error) {
    ElMessage.error(`运动指令下发失败: ${error.message || '未知错误'}`);
  } finally {
    isMoveLoading.value = false;
  }
}

// 7. 生命周期与副作用
onMounted(() => {
  refreshMotorStatus();
  if (props.autoRefresh) {
    deviceStore.startMotorStatusPolling();
  }
});

onUnmounted(() => {
  deviceStore.stopMotorStatusPolling();
});

watch(isAlarm, (newVal) => {
  if (newVal) {
    emit('motor-alarm', motorStatus.value.alarm_code);
    ElMessage.error(`电机报警，报警代码: ${motorStatus.value.alarm_code}`);
  }
});
</script>

<template>
  <div class="motor-control-panel">
    <!-- 顶部安全操作区 -->
    <header class="panel-header">
      <h2>步进电机控制</h2>
      <EmergencyStopButton class="emergency-stop-btn" />
    </header>

    <!-- 设备状态卡片 -->
    <MotorStatusCard
      :status="motorStatus"
      :is-connected="isConnected"
      :is-alarm="isAlarm"
    />

    <!-- 控制按钮区域 -->
    <div class="control-buttons">
      <el-button
        type="primary"
        :loading="isMoveLoading"
        :disabled="moveButtonDisabled"
        @click="handleAbsoluteMove"
      >
        绝对定位
      </el-button>
    </div>
  </div>
</template>

<style scoped lang="scss">
.motor-control-panel {
  padding: 16px 24px;
  background: var(--color-bg-page);
  min-height: 100vh;

  &__header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 16px;
    padding-bottom: 16px;
    border-bottom: 1px solid var(--color-border-light);
  }

  .emergency-stop-btn {
    width: 120px;
    height: 60px;
    font-size: 18px;
    font-weight: bold;
  }
}
</style>
```

### 2.2 组件拆分规范

**组件拆分原则**

- 单一职责原则：每个组件只负责一个功能
- 可复用原则：可复用的逻辑应提取为独立组件
- 可测试原则：组件应易于单元测试
- 性能优化原则：大型组件应拆分为小组件

**组件拆分示例**

```vue
<!-- ✅ 正确：组件拆分 -->
<!-- MotorControlPage.vue - 页面组件 -->
<template>
  <div class="motor-control-page">
    <MotorStatusCard :status="motorStatus" />
    <MotorControlPanel
      :device-id="deviceId"
      @position-change="handlePositionChange"
    />
    <MotorPRConfig v-model:config="prConfig" />
  </div>
</template>

<!-- MotorStatusCard.vue - 业务通用组件 -->
<template>
  <el-card class="motor-status-card">
    <div class="status-item">
      <span class="label">连接状态</span>
      <el-tag :type="connectionStatusType">{{ connectionStatusText }}</el-tag>
    </div>
    <div class="status-item">
      <span class="label">当前位置</span>
      <span class="value">{{ currentPosition }}</span>
      <span class="unit">脉冲</span>
    </div>
  </el-card>
</template>

<!-- MotorControlPanel.vue - 业务通用组件 -->
<template>
  <el-card class="motor-control-panel">
    <el-form>
      <el-form-item label="目标位置">
        <el-input-number v-model="targetPosition" />
      </el-form-item>
    </el-form>
    <el-button type="primary" @click="handleMove">绝对定位</el-button>
  </el-card>
</template>

<!-- ❌ 错误：未拆分的大型组件 -->
<template>
  <div class="motor-control-page">
    <!-- 所有内容都在一个组件中，超过500行 -->
    <el-card>
      <div class="status">...</div>
      <div class="control">...</div>
      <div class="pr-config">...</div>
      <div class="io-config">...</div>
      <div class="alarm-history">...</div>
    </el-card>
  </div>
</template>
```

---

## 三、组件状态规范

### 3.1 组件状态类型

**加载状态**

所有异步操作必须提供加载状态反馈。

```vue
<!-- ✅ 正确：加载状态 -->
<template>
  <el-button
    type="primary"
    :loading="isLoading"
    :disabled="isLoading"
    @click="handleSubmit"
  >
    {{ isLoading ? '处理中...' : '提交' }}
  </el-button>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const isLoading = ref(false);

async function handleSubmit() {
  isLoading.value = true;
  try {
    await submitData();
  } finally {
    isLoading.value = false;
  }
}
</script>
```

**禁用状态**

所有交互元素必须提供禁用状态。

```vue
<!-- ✅ 正确：禁用状态 -->
<template>
  <el-button
    type="primary"
    :disabled="!isConnected || isAlarm"
    @click="handleMove"
  >
    开始运动
  </el-button>
</template>

<script setup lang="ts">
import { computed } from 'vue';

const isConnected = ref(false);
const isAlarm = ref(false);

const moveButtonDisabled = computed(() => {
  return !isConnected.value || isAlarm.value;
});
</script>
```

**错误状态**

所有错误必须提供明确的错误反馈。

```vue
<!-- ✅ 正确：错误状态 -->
<template>
  <div class="component-error">
    <el-alert
      v-if="error"
      :title="error.title"
      type="error"
      :description="error.message"
      show-icon
      closable
      @close="clearError"
    >
      <template #default>
        <p><strong>解决建议：</strong>{{ error.solution }}</p>
      </template>
    </el-alert>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const error = ref<{
  title: string;
  message: string;
  solution: string;
} | null>(null);

function clearError() {
  error.value = null;
}
</script>
```

**空状态**

所有列表、数据展示必须提供空状态。

```vue
<!-- ✅ 正确：空状态 -->
<template>
  <div class="device-list">
    <el-empty
      v-if="devices.length === 0"
      description="暂无设备"
    >
      <el-button type="primary" @click="handleAddDevice">
        添加设备
      </el-button>
    </el-empty>
    
    <el-table v-else :data="devices">
      <el-table-column prop="name" label="设备名称" />
      <el-table-column prop="status" label="状态" />
    </el-table>
  </div>
</template>
```

### 3.2 设备控制组件状态

**设备连接状态**

```vue
<!-- ✅ 正确：设备连接状态 -->
<template>
  <div class="device-connection-status">
    <!-- 状态指示器 -->
    <div class="status-indicator">
      <div
        class="indicator-dot"
        :class="{
          'connected': isConnected,
          'connecting': isConnecting,
          'disconnected': !isConnected && !isConnecting,
          'error': connectionError
        }"
      />
      <span class="status-text">{{ connectionStatusText }}</span>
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

<script setup lang="ts">
import { ref, computed } from 'vue';

const isConnected = ref(false);
const isConnecting = ref(false);
const connectionError = ref(false);

const connectionStatusText = computed(() => {
  if (connectionError.value) return '连接错误';
  if (isConnected.value) return '已连接';
  if (isConnecting.value) return '连接中...';
  return '未连接';
});
</script>

<style scoped lang="scss">
.indicator-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  
  &.connected {
    background-color: var(--el-color-success);
  }
  
  &.connecting {
    background-color: var(--el-color-warning);
    animation: pulse 2s infinite;
  }
  
  &.disconnected {
    background-color: var(--el-color-info);
  }
  
  &.error {
    background-color: var(--el-color-danger);
  }
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}
</style>
```

**设备运动状态**

```vue
<!-- ✅ 正确：设备运动状态 -->
<template>
  <div class="device-motion-status">
    <!-- 运动状态标签 -->
    <el-tag :type="motionStatusType" size="large">
      <el-icon v-if="isMoving"><Loading /></el-icon>
      {{ motionStatusText }}
    </el-tag>
    
    <!-- 运动进度 -->
    <el-progress
      v-if="isMoving"
      :percentage="motionProgress"
      :stroke-width="20"
    />
    
    <!-- 实时位置 -->
    <div class="position-display">
      <span class="label">当前位置</span>
      <span class="value">{{ currentPosition }}</span>
      <span class="unit">脉冲</span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

const isMoving = ref(false);
const isAlarm = ref(false);
const currentPosition = ref(0);
const targetPosition = ref(10000);
const startPosition = ref(0);

const motionStatusType = computed(() => {
  if (isAlarm.value) return 'danger';
  if (isMoving.value) return 'warning';
  return 'success';
});

const motionStatusText = computed(() => {
  if (isAlarm.value) return '报警';
  if (isMoving.value) return '运动中';
  return '就绪';
});

const motionProgress = computed(() => {
  if (targetPosition.value === startPosition.value) return 0;
  const total = Math.abs(targetPosition.value - startPosition.value);
  const current = Math.abs(currentPosition.value - startPosition.value);
  return Math.round((current / total) * 100);
});
</script>
```

---

## 四、组件文档规范

### 4.1 组件文件头注释

**标准文件头注释格式**

```vue
<script setup lang="ts">
/**
 * @file MotorControlPanel.vue
 * @path frontend/src/components/motor/MotorControlPanel.vue
 * @description 步进电机控制面板组件，提供运动控制、PR路径配置、IO端口管理
 * @author Agent
 * @date 2026-03-28
 * @dependencies element-plus, @/composables/use-motor-status
 * @safety: 所有运动操作必须二次确认，急停按钮全局置顶，限位异常实时告警
 */
</script>
```

### 4.2 Props文档注释

**Props JSDoc注释格式**

```typescript
interface Props {
  /**
   * 设备唯一标识
   * @example 'motor-001'
   */
  deviceId: string;
  
  /**
   * 是否自动刷新状态
   * @default true
   */
  autoRefresh?: boolean;
  
  /**
   * 目标位置，单位脉冲
   * @min 0
   * @max 50000
   */
  targetPosition?: number;
}

const props = withDefaults(defineProps<Props>(), {
  autoRefresh: true,
  targetPosition: 0,
});
```

### 4.3 Emits文档注释

**Emits JSDoc注释格式**

```typescript
/**
 * 设备控制事件定义
 */
const emit = defineEmits<{
  /**
   * 设备连接成功事件
   * @param deviceId - 设备唯一标识
   */
  (e: 'device-connect', deviceId: string): void;
  
  /**
   * 设备断开连接事件
   */
  (e: 'device-disconnect'): void;
  
  /**
   * 位置变化事件
   * @param position - 当前位置，单位脉冲
   */
  (e: 'position-change', position: number): void;
  
  /**
   * 电机报警事件
   * @param alarmCode - 报警代码
   */
  (e: 'motor-alarm', alarmCode: number): void;
}>();
```

### 4.4 方法文档注释

**方法JSDoc注释格式**

```typescript
/**
 * 执行电机绝对定位运动
 * 
 * @param force - 是否强制忽略限位校验，默认false
 * @returns Promise<void>
 * @throws {ValidationError} 参数校验失败
 * @throws {DeviceAlarmError} 设备处于报警状态
 * 
 * @example
 * ```typescript
 * // 正常运动
 * await handleAbsoluteMove();
 * 
 * // 强制运动（忽略限位）
 * await handleAbsoluteMove(true);
 * ```
 * 
 * @safety
 * - 运动前必须执行限位校验
 * - 报警状态下禁止运动
 * - 超限位运动需要二次确认
 */
async function handleAbsoluteMove(force = false): Promise<void> {
  // 实现逻辑...
}
```

---

## 五、Vue组件设计示例

### 5.1 设备状态卡片组件

```vue
<!-- DeviceStatusCard.vue -->
<script setup lang="ts">
/**
 * @file DeviceStatusCard.vue
 * @path frontend/src/components/device/DeviceStatusCard.vue
 * @description 设备状态卡片组件，展示设备连接状态、运动状态、报警状态
 * @author Agent
 * @date 2026-03-28
 * @dependencies element-plus
 */

import { computed } from 'vue';
import type { DeviceStatus } from '@/types/device';

interface Props {
  /**
   * 设备状态数据
   */
  status: DeviceStatus;
  
  /**
   * 是否已连接
   */
  isConnected: boolean;
  
  /**
   * 是否报警
   */
  isAlarm: boolean;
}

const props = defineProps<Props>();

const connectionStatusType = computed(() => {
  if (props.isConnected) return 'success';
  return 'info';
});

const connectionStatusText = computed(() => {
  return props.isConnected ? '已连接' : '未连接';
});

const alarmStatusType = computed(() => {
  return props.isAlarm ? 'danger' : 'success';
});

const alarmStatusText = computed(() => {
  return props.isAlarm ? '报警' : '正常';
});
</script>

<template>
  <el-card class="device-status-card">
    <template #header>
      <div class="card-header">
        <span>设备状态</span>
      </div>
    </template>
    
    <div class="status-items">
      <div class="status-item">
        <span class="label">连接状态</span>
        <el-tag :type="connectionStatusType">
          {{ connectionStatusText }}
        </el-tag>
      </div>
      
      <div class="status-item">
        <span class="label">当前位置</span>
        <span class="value">{{ status.currentPosition }}</span>
        <span class="unit">脉冲</span>
      </div>
      
      <div class="status-item">
        <span class="label">运动速度</span>
        <span class="value">{{ status.currentSpeed }}</span>
        <span class="unit">脉冲/秒</span>
      </div>
      
      <div class="status-item">
        <span class="label">报警状态</span>
        <el-tag :type="alarmStatusType">
          {{ alarmStatusText }}
        </el-tag>
      </div>
    </div>
  </el-card>
</template>

<style scoped lang="scss">
.device-status-card {
  margin-bottom: 16px;
  
  .card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  
  .status-items {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
  }
  
  .status-item {
    display: flex;
    align-items: center;
    gap: 8px;
    
    .label {
      font-size: 14px;
      color: var(--el-text-color-regular);
    }
    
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
</style>
```

### 5.2 急停按钮组件

```vue
<!-- EmergencyStopButton.vue -->
<script setup lang="ts">
/**
 * @file EmergencyStopButton.vue
 * @path frontend/src/components/common/EmergencyStopButton.vue
 * @description 全局急停按钮组件，提供紧急停止功能，支持快捷键操作
 * @author Agent
 * @date 2026-03-28
 * @safety: 急停指令必须优先执行，跳过请求队列，保障最高优先级
 */

import { ref, onMounted, onUnmounted } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import { useDeviceStore } from '@/stores/device';

const deviceStore = useDeviceStore();
const isStopping = ref(false);

/**
 * 执行紧急停止
 * @safety: 急停操作需要二次确认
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
    await deviceStore.emergencyStop();
    ElMessage.warning('设备已紧急停止');
  } catch (error) {
    // 用户取消
  } finally {
    isStopping.value = false;
  }
}

/**
 * 键盘快捷键处理
 * @param event - 键盘事件
 */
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

<template>
  <el-button
    type="danger"
    size="large"
    :loading="isStopping"
    class="emergency-stop-button"
    @click="handleEmergencyStop"
  >
    <el-icon><SwitchButton /></el-icon>
    <span>{{ isStopping ? '急停中...' : '紧急停止' }}</span>
  </el-button>
</template>

<style scoped lang="scss">
.emergency-stop-button {
  width: 120px;
  height: 60px;
  font-size: 18px;
  font-weight: bold;
  
  .el-icon {
    margin-right: 8px;
  }
}
</style>
```

---

## 六、反模式示例

### 6.1 命名反模式

```vue
<!-- ❌ 错误：不规范的命名 -->
<script setup lang="ts">
// 不规范的Props命名
interface Props {
  status: any;              // 类型不明确
  connected: boolean;       // 缺少is前缀
  pos: number;              // 缩写不清晰
}

// 不规范的变量命名
const loading = ref(false);  // 缺少is前缀
const pos = ref(0);          // 缩写不清晰

// 不规范的方法命名
function submit() {}         // 缺少handle前缀
function move() {}           // 缺少handle前缀
</script>
```

### 6.2 结构反模式

```vue
<!-- ❌ 错误：不规范的结构 -->
<script setup lang="ts">
// 导入顺序混乱
import { ref } from 'vue';
import MotorStatusCard from '@/components/motor/MotorStatusCard.vue';
import { ElMessage } from 'element-plus';
import { useDeviceStore } from '@/stores/device';

// 响应式状态和方法混在一起
const isConnected = ref(false);
function handleConnect() {}
const isMoving = ref(false);
function handleMove() {}
const targetPosition = ref(0);
</script>

<template>
  <!-- 模板过于复杂，逻辑应提取到计算属性 -->
  <div>
    <el-button
      v-if="isConnected && !isAlarm && targetPosition >= minPosition && targetPosition <= maxPosition"
      @click="handleMove"
    >
      开始运动
    </el-button>
  </div>
</template>
```

### 6.3 状态管理反模式

```vue
<!-- ❌ 错误：不规范的状态管理 -->
<script setup lang="ts">
// 缺少加载状态
async function handleSubmit() {
  await submitData();  // 无加载状态反馈
}

// 缺少错误处理
async function handleMove() {
  await motorApi.absoluteMove({ targetPosition: 10000 });
  // 无错误处理
}

// 缺少禁用状态
<el-button @click="handleMove">开始运动</el-button>
// 未检查设备连接状态、报警状态
</script>
```

### 6.4 文档注释反模式

```vue
<!-- ❌ 错误：不规范的文档注释 -->
<script setup lang="ts">
// 缺少文件头注释

interface Props {
  deviceId: string;  // 缺少Props注释
}

const emit = defineEmits<{
  (e: 'position-change', position: number): void;  // 缺少Emits注释
}>();

// 缺少方法注释
async function handleMove() {
  // 实现逻辑...
}
</script>
```

---

## 七、组件设计检查清单

### 7.1 命名规范检查

- [ ] 组件文件使用PascalCase命名法
- [ ] Props使用camelCase命名法，语义清晰
- [ ] Emits使用kebab-case命名法
- [ ] 变量和方法使用camelCase命名法
- [ ] 布尔类型变量使用is前缀
- [ ] 事件处理方法使用handle前缀

### 7.2 结构规范检查

- [ ] 单文件组件结构顺序正确
- [ ] 导入顺序符合规范
- [ ] Props/Emits定义完整
- [ ] 响应式状态按功能分组
- [ ] 计算属性语义化命名
- [ ] 方法按功能分组
- [ ] 生命周期钩子成对出现

### 7.3 状态规范检查

- [ ] 异步操作提供加载状态
- [ ] 交互元素提供禁用状态
- [ ] 错误提供明确反馈
- [ ] 列表提供空状态
- [ ] 设备连接状态完整
- [ ] 设备运动状态完整

### 7.4 文档规范检查

- [ ] 文件头注释完整
- [ ] Props注释完整
- [ ] Emits注释完整
- [ ] 方法注释完整
- [ ] 安全约束标注清晰
- [ ] 示例代码完整

---

## 八、关联上下文

### 8.1 关联技术文档

- **设计原则**：[design-principles.md](./design-principles.md) - 一致性、可用性原则
- **交互设计规范**：[interaction-design.md](./interaction-design.md) - 状态反馈、错误处理
- **视觉设计规范**：[visual-design.md](./visual-design.md) - 色彩、字体、间距规范

### 8.2 关联代码模块

- **基础组件**：`frontend/src/components/base/` - 基础通用组件
- **业务组件**：`frontend/src/components/device/` - 设备控制业务组件
- **页面组件**：`frontend/src/views/` - 页面级组件

### 8.3 Vue3组件开发最佳实践

- **组合式API**：使用`<script setup lang="ts">`语法
- **类型定义**：所有Props、Emits必须定义完整TypeScript类型
- **状态管理**：使用Pinia进行全局状态管理
- **性能优化**：使用`computed`、`watch`进行响应式优化
