## 📌 元数据
- 文档版本：v1.1.0
- 最后更新：2026-03-28
- 检索标签：#文档模板 #TypeScript #Vue3 #JSDoc #注释规范 #组合式API #前端开发 #ElementPlus
- 关联模块：前端组件库、开发指南、文档模板
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

# TypeScript/Vue 文档注释模板规范

> 适用于 CAUC-SEP 项目所有 TypeScript/Vue 前端代码（Vue3 + Element Plus 架构）

---

## 一、文件头注释模板

所有 `.ts`、`.vue`、`.js` 文件必须在文件头部添加 **JSDoc** 格式注释：

```typescript
/**
 * @file <文件名>.<扩展名>
 * @path <项目内相对路径>
 * @description <简明扼要的功能描述，不超过100字>
 * @author <作者名>
 * @date <YYYY-MM-DD>
 * @dependencies <主要依赖库及版本>
 * @safety <涉及设备控制、数据安全的文件必须标注安全约束>
 *
 * @example
 * // 使用示例（可选）
 * import { xxx } from '@/xxx';
 */
```

### 示例 - TypeScript 文件

```typescript
/**
 * @file motor-api.ts
 * @path frontend/src/api/motor-api.ts
 * @description 步进电机控制API封装，统一请求拦截、响应处理、异常重试
 * @author Agent
 * @date 2026-03-15
 * @dependencies axios 1.8.3, @/utils/unwrapResponse, zod 3.22+
 * @safety 急停相关接口必须跳过请求队列，优先执行，超时重试3次
 *
 * @example
 * import { MotorApiService } from '@/api/motor-api';
 * const motorApi = new MotorApiService();
 * await motorApi.absoluteMove({ targetPosition: 10000, speed: 500 });
 */
```

### 示例 - Vue 组件文件

```typescript
/**
 * @file MotorControlPanel.vue
 * @path frontend/src/views/MotorControlPanel.vue
 * @description 步进电机控制主页面，包含基础运动控制、PR路径配置、IO端口管理
 * @author Agent
 * @date 2026-03-15
 * @dependencies vue 3.4+, element-plus 2.5+, @/composables/use-motor-status
 * @safety 所有运动操作必须二次确认，急停按钮全局置顶，限位异常实时告警
 */
```

---

## 二、类注释模板

所有公共类必须使用 **JSDoc** 格式添加注释：

```typescript
/**
 * <类的简明功能描述>
 *
 * @remarks
 * <详细说明类的职责、设计意图、使用场景>
 *
 * @example
 * ```typescript
 * const instance = new ClassName();
 * instance.method();
 * ```
 *
 * @see <相关类或文档链接>
 */
```

### 示例

```typescript
/**
 * 步进电机API服务类
 *
 * @remarks
 * 所有接口统一使用unwrapResponse解包，内置3次超时重试机制
 * 急停接口优先执行，跳过请求队列，保障最高优先级
 *
 * @example
 * ```typescript
 * const motorApi = new MotorApiService();
 * const result = await motorApi.absoluteMove({
 *   targetPosition: 10000,
 *   speed: 500
 * });
 * ```
 *
 * @see {@link MotorStatus} 电机状态类型定义
 * @see {@link https://api-docs.example.com | API文档}
 */
export class MotorApiService {
  // ...
}
```

---

## 三、函数/方法注释模板

所有公共函数和方法必须使用完整的 **JSDoc** 格式：

```typescript
/**
 * <函数功能的简明描述>
 *
 * @remarks
 * <详细说明函数的行为、使用场景、注意事项>
 *
 * @param <paramName> - <参数描述>
 * @param <paramName> - <参数描述>
 *   - <子选项或约束说明>
 *
 * @returns <返回值描述>
 *
 * @throws {<ErrorType>} <异常触发条件>
 *
 * @example
 * ```typescript
 * <使用示例代码>
 * ```
 *
 * @see <相关函数或文档链接>
 */
```

### 示例

```typescript
/**
 * 执行电机绝对定位运动
 *
 * @remarks
 * 该方法会自动执行参数校验，校验失败时抛出 ValidationError
 * 请求失败时会自动重试最多3次，使用指数退避策略
 *
 * @param request - 电机运动请求参数
 * @param request.targetPosition - 目标脉冲位置，范围0-50000
 * @param request.speed - 运动速度，单位脉冲/秒
 * @param request.acceleration - 加减速时间，单位ms，默认100
 *
 * @returns Promise<boolean> 指令执行结果
 *   - true: 指令成功下发
 *   - false: 指令执行失败
 *
 * @throws {ValidationError} 参数校验失败
 * @throws {ApiRequestError} 接口请求失败
 *
 * @example
 * ```typescript
 * const motorApi = new MotorApiService();
 * const result = await motorApi.absoluteMove({
 *   targetPosition: 10000,
 *   speed: 500
 * });
 * console.log(result ? '成功' : '失败');
 * ```
 *
 * @see {@link MotorMoveRequest} 请求参数类型
 */
async absoluteMove(request: MotorMoveRequest): Promise<boolean> {
  // ...
}
```

---

## 四、接口/类型注释模板

### 4.1 接口注释

```typescript
/**
 * <接口的简明功能描述>
 *
 * @remarks
 * <详细说明接口的用途、设计意图>
 *
 * @example
 * ```typescript
 * const data: IInterfaceName = {
 *   // ...
 * };
 * ```
 */
export interface IInterfaceName {
  /** <属性描述> */
  propertyName: string;

  /** <属性描述> */
  optionalProperty?: number;
}
```

### 4.2 类型别名注释

```typescript
/**
 * <类型的简明功能描述>
 *
 * @remarks
 * <详细说明类型的用途、取值范围>
 */
export type TypeName = 'value1' | 'value2' | 'value3';

/**
 * 电机控制模式类型
 *
 * @remarks
 * - jog: 点动模式
 * - absolute: 绝对定位模式
 * - pr: PR路径模式
 */
export type MotorControlMode = 'jog' | 'absolute' | 'pr';
```

### 4.3 枚举注释

```typescript
/**
 * <枚举的简明功能描述>
 *
 * @remarks
 * <详细说明枚举的用途、使用场景>
 */
export enum EnumName {
  /** <成员描述> */
  MEMBER_ONE = 'value1',

  /** <成员描述> */
  MEMBER_TWO = 'value2',
}

/**
 * 设备连接状态枚举
 *
 * @remarks
 * 用于表示设备的实时连接状态，前端根据状态显示不同的UI
 */
export enum DeviceConnectStatus {
  /** 未连接 */
  DISCONNECTED = 'disconnected',
  /** 连接中 */
  CONNECTING = 'connecting',
  /** 已连接 */
  CONNECTED = 'connected',
  /** 连接错误 */
  ERROR = 'error',
}
```

---

## 五、Vue 组件注释模板

### 5.1 组件整体注释

```vue
<script setup lang="ts">
/**
 * @file ComponentName.vue
 * @path <项目内相对路径>
 * @description <组件功能描述>
 * @author <作者名>
 * @date <YYYY-MM-DD>
 * @safety <安全约束说明>
 *
 * @emits <event-name> - <事件描述>
 * @emits <event-name> - <事件描述>
 *
 * @example
 * ```vue
 * <ComponentName
 *   :prop1="value1"
 *   @event1="handleEvent"
 * />
 * ```
 */
```

### 5.2 Props 注释规范

```typescript
/**
 * 组件Props定义
 */
interface Props {
  /** 设备ID，与后端设备模块名一致 */
  deviceId: string;

  /** 初始位置值，单位：脉冲 */
  initialPosition?: number;

  /** 是否禁用控制，默认false */
  disabled?: boolean;
}

const props = withDefaults(defineProps<Props>(), {
  initialPosition: 0,
  disabled: false,
});
```

### 5.3 Emits 注释规范

```typescript
/**
 * 组件事件定义
 */
const emit = defineEmits<{
  /** 位置变化事件，返回新位置值 */
  (e: 'position-change', position: number): void;

  /** 报警事件，返回报警代码 */
  (e: 'alarm', alarmCode: number): void;

  /** 连接状态变化事件 */
  (e: 'connection-change', isConnected: boolean): void;
}>();
```

### 5.4 完整组件示例

```vue
<script setup lang="ts">
/**
 * @file MotorControlPanel.vue
 * @path frontend/src/views/MotorControlPanel.vue
 * @description 步进电机控制主页面，包含基础运动控制、PR路径配置、IO端口管理
 * @author Agent
 * @date 2026-03-15
 * @safety 所有运动操作必须二次确认，急停按钮全局置顶，限位异常实时告警
 *
 * @emits motor-alarm - 电机报警事件，返回报警代码
 * @emits position-change - 位置变化事件，返回新位置值
 */

import { ref, computed, watch, onMounted, onUnmounted } from 'vue';
import { useRouter } from 'vue-router';
import { ElMessage, ElMessageBox } from 'element-plus';

import { useDeviceStore } from '@/stores/device';
import { useMotorStatus } from '@/composables/use-motor-status';
import type { MotorMoveRequest, MotorPRConfig } from '@/types/motor';

import MotorStatusCard from '@/components/motor/MotorStatusCard.vue';
import EmergencyStopButton from '@/components/common/EmergencyStopButton.vue';

// === Props定义 ===
interface Props {
  /** 设备ID */
  deviceId?: string;
}

const props = withDefaults(defineProps<Props>(), {
  deviceId: 'motor_1',
});

// === Emits定义 ===
const emit = defineEmits<{
  /** 电机报警事件 */
  (e: 'motor-alarm', alarmCode: number): void;
  /** 位置变化事件 */
  (e: 'position-change', position: number): void;
}>();

// === 组合式函数 ===
const router = useRouter();
const deviceStore = useDeviceStore();
const {
  motorStatus,
  isConnected,
  isAlarm,
  realTimePosition,
  refreshMotorStatus,
} = useMotorStatus();

// === 响应式状态 ===
/** 运动加载状态 */
const isMoveLoading = ref(false);

/** 目标位置 */
const targetPosition = ref(0);

/** 运动速度 */
const moveSpeed = ref(500);

// === 计算属性 ===
/** 目标位置是否在软件限位范围内 */
const isPositionInLimit = computed(() => {
  const { minPosition, maxPosition } = deviceStore.motorLimitConfig;
  return targetPosition.value >= minPosition && targetPosition.value <= maxPosition;
});

/** 运动按钮是否禁用 */
const moveButtonDisabled = computed(() => {
  return !isConnected.value || isAlarm.value || !isPositionInLimit.value || isMoveLoading.value;
});

// === 方法 ===
/**
 * 执行绝对定位运动
 *
 * @param force - 是否强制忽略限位校验，默认false
 */
async function handleAbsoluteMove(force = false): Promise<void> {
  // 前置安全校验
  if (!force && !isPositionInLimit.value) {
    ElMessage.error('目标位置超出软件限位范围');
    return;
  }

  // 二次确认（仅限位外强制运动）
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
    ElMessage.error(`运动指令下发失败: ${(error as Error).message || '未知错误'}`);
    console.error('[MotorControl] 运动执行失败:', error);
  } finally {
    isMoveLoading.value = false;
  }
}

// === 生命周期 ===
onMounted(() => {
  refreshMotorStatus();
  deviceStore.startMotorStatusPolling();
});

onUnmounted(() => {
  // 组件销毁时必须停止轮询，避免内存泄漏
  deviceStore.stopMotorStatusPolling();
});

// === 监听器 ===
watch(isAlarm, (newVal) => {
  if (newVal) {
    emit('motor-alarm', motorStatus.value.alarm_code);
    ElMessage.error(`电机报警，报警代码: ${motorStatus.value.alarm_code}`);
  }
});
</script>

<template>
  <div class="motor-control-panel">
    <!-- 组件模板内容 -->
  </div>
</template>

<style scoped lang="scss">
.motor-control-panel {
  // 样式内容
}
</style>
```

---

## 六、组合式函数注释模板

```typescript
/**
 * @file use-motor-status.ts
 * @path frontend/src/composables/use-motor-status.ts
 * @description 电机状态管理组合式函数，封装状态获取、轮询、订阅逻辑
 * @author Agent
 * @date 2026-03-15
 */

import { ref, computed, onMounted, onUnmounted } from 'vue';
import { useDeviceStore } from '@/stores/device';
import type { MotorStatus } from '@/types/motor';

/**
 * 电机状态管理组合式函数
 *
 * @remarks
 * 提供电机实时状态获取、自动轮询、报警监听能力
 * 组件销毁时自动停止轮询和订阅，避免内存泄漏
 *
 * @param autoRefresh - 是否自动刷新状态，默认true
 * @param refreshInterval - 刷新间隔，单位ms，默认100ms
 *
 * @returns 返回对象包含以下属性：
 *   - motorStatus: 电机状态响应式引用
 *   - isConnected: 是否已连接
 *   - isAlarm: 是否处于报警状态
 *   - realTimePosition: 实时位置
 *   - refreshMotorStatus: 手动刷新状态方法
 *   - startPolling: 启动轮询方法
 *   - stopPolling: 停止轮询方法
 *
 * @example
 * ```typescript
 * const {
 *   motorStatus,
 *   isConnected,
 *   refreshMotorStatus
 * } = useMotorStatus(true, 100);
 * ```
 */
export function useMotorStatus(
  autoRefresh = true,
  refreshInterval = 100
): {
  motorStatus: ReturnType<typeof ref<MotorStatus>>;
  isConnected: ReturnType<typeof computed<boolean>>;
  isAlarm: ReturnType<typeof computed<boolean>>;
  realTimePosition: ReturnType<typeof computed<number>>;
  refreshMotorStatus: () => Promise<void>;
  startPolling: () => void;
  stopPolling: () => void;
} {
  // 实现逻辑...
}
```

---

## 七、常量定义注释规范

```typescript
/**
 * API基础路径配置
 */
const API_BASE_URL = '/api/v1';

/**
 * 电机默认配置
 */
const MOTOR_CONFIG = {
  /** 默认运动速度，单位：脉冲/秒 */
  DEFAULT_SPEED: 500,
  /** 最大位置限位，单位：脉冲 */
  MAX_POSITION: 50000,
  /** 最小位置限位，单位：脉冲 */
  MIN_POSITION: 0,
} as const;

/**
 * 设备连接超时时间，单位：ms
 */
const DEVICE_CONNECT_TIMEOUT = 5000;
```

---

## 八、特殊标记规范

### 8.1 TODO 标记

```typescript
// TODO: 2026-04-15 添加曲线降采样优化 [P2-中]
// TODO: 2026-05-01 实现WebSocket实时推送 [P1-高]
```

### 8.2 FIXME 标记

```typescript
// FIXME: 内存泄漏风险 - WebSocket订阅未正确卸载 [P0-紧急]
// FIXME: 类型定义不完整，需要补充可选字段 [P1-高]
```

### 8.3 NOTE 标记

```typescript
// NOTE: 此处故意不使用解构，保持Vue响应式引用
// NOTE: 该方法仅在组件内部使用，外部请使用 publicMethod
```

### 8.4 SAFETY 标记

```typescript
// SAFETY: 急停指令必须优先执行，禁止修改执行顺序
// SAFETY: 此处为安全校验逻辑，禁止修改！
```

---

## 九、检查清单

提交代码前请确认：

- [ ] 文件头注释完整，包含功能、作者、依赖、安全约束
- [ ] 所有公共类有完整的 **JSDoc**
- [ ] 所有公共函数有完整的 **@param/@returns/@throws/@example**
- [ ] 接口/类型定义有完整注释
- [ ] Vue组件Props/Emits有完整注释
- [ ] 行内注释说明「为什么」，不重复代码逻辑
- [ ] 安全相关代码有 **`SAFETY`** 标记
- [ ] 常量定义有注释说明用途
- [ ] 无冗余注释、无调试代码（console.log）、无注释掉的代码块

---

## 关联上下文

→ 关联：[18-templates-Python模板](python-template.md)
→ 关联：[18-templates-API模板](api-template.md)
→ 关联：[18-templates-安全约束模板](security-constraint-template.md)
→ 关联：[08-frontend-components-组件库概览](../08-frontend-components/component-library-overview.md)
→ 关联：[08-frontend-components-组合式函数](../08-frontend-components/composable-functions.md)
→ 关联：[09-development-guide-代码规范](../09-development-guide/code-standards.md)
