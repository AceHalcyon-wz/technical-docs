# 响应式设计规范

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#前端开发 #UI/UX设计 #响应式设计 #断点定义 #布局适配
- 关联模块：[UI/UX设计规范](./README.md)、[前端组件库](../08-frontend-components)、[样式系统](../08-frontend-components/03-style-guide.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 一、断点定义

### 1.1 断点体系

CAUC-SEP项目采用Element Plus断点体系，定义5个主要断点：

```scss
// 断点定义
$breakpoints: (
  'xs': 0,        // 超小屏幕（手机竖屏）
  'sm': 576px,    // 小屏幕（手机横屏）
  'md': 768px,    // 中等屏幕（平板竖屏）
  'lg': 992px,    // 大屏幕（平板横屏、小桌面）
  'xl': 1200px,   // 超大屏幕（桌面显示器）
);

// 媒体查询Mixin
@mixin respond-to($breakpoint) {
  @if map-has-key($breakpoints, $breakpoint) {
    @media (min-width: map-get($breakpoints, $breakpoint)) {
      @content;
    }
  }
}

@mixin respond-down($breakpoint) {
  @if map-has-key($breakpoints, $breakpoint) {
    @media (max-width: map-get($breakpoints, $breakpoint) - 1) {
      @content;
    }
  }
}
```

### 1.2 断点应用场景

| 断点 | 屏幕宽度 | 典型设备 | 应用场景 |
|------|---------|---------|---------|
| `xs` | 0-575px | 手机竖屏 | 单列布局、大按钮、简化导航 |
| `sm` | 576-767px | 手机横屏 | 单列布局、折叠面板、底部导航 |
| `md` | 768-991px | 平板竖屏 | 双列布局、侧边栏折叠、Tab导航 |
| `lg` | 992-1199px | 平板横屏、小桌面 | 多列布局、侧边栏展开、完整导航 |
| `xl` | ≥1200px | 桌面显示器 | 多列布局、完整功能、优化间距 |

```scss
// ✅ 正确：断点应用
.page-container {
  padding: 16px;
  
  @include respond-to('md') {
    padding: 24px;
  }
  
  @include respond-to('lg') {
    padding: 32px;
  }
  
  @include respond-to('xl') {
    padding: 40px;
  }
}
```

---

## 二、布局适配规范

### 2.1 栅格系统

**栅格配置**

CAUC-SEP项目使用Element Plus栅格系统，默认24列栅格。

```vue
<!-- ✅ 正确：栅格系统应用 -->
<template>
  <div class="page-layout">
    <el-row :gutter="16">
      <!-- 设备状态卡片 -->
      <el-col :xs="24" :sm="24" :md="12" :lg="8" :xl="6">
        <DeviceStatusCard />
      </el-col>
      
      <!-- 控制面板 -->
      <el-col :xs="24" :sm="24" :md="12" :lg="16" :xl="18">
        <MotorControlPanel />
      </el-col>
    </el-row>
  </div>
</template>
```

**栅格响应式配置表**

| 断点 | 列宽 | 间距 | 适用场景 |
|------|------|------|---------|
| `xs` | 24列（全宽） | 8px | 单列布局 |
| `sm` | 24列（全宽） | 12px | 单列布局 |
| `md` | 12列（半宽） | 16px | 双列布局 |
| `lg` | 8列（1/3宽） | 20px | 多列布局 |
| `xl` | 6列（1/4宽） | 24px | 多列布局 |

### 2.2 容器宽度

**容器最大宽度定义**

```scss
// 容器最大宽度
:root {
  --container-max-width: 1200px;
  --container-padding-xs: 16px;
  --container-padding-sm: 20px;
  --container-padding-md: 24px;
  --container-padding-lg: 32px;
  --container-padding-xl: 40px;
}

.container {
  width: 100%;
  max-width: var(--container-max-width);
  margin: 0 auto;
  padding: 0 var(--container-padding-xs);
  
  @include respond-to('sm') {
    padding: 0 var(--container-padding-sm);
  }
  
  @include respond-to('md') {
    padding: 0 var(--container-padding-md);
  }
  
  @include respond-to('lg') {
    padding: 0 var(--container-padding-lg);
  }
  
  @include respond-to('xl') {
    padding: 0 var(--container-padding-xl);
  }
}
```

### 2.3 侧边栏适配

**侧边栏响应式设计**

```vue
<!-- ✅ 正确：侧边栏响应式设计 -->
<template>
  <div class="page-layout">
    <!-- 移动端：抽屉式侧边栏 -->
    <el-drawer
      v-if="isMobile"
      v-model="sidebarVisible"
      direction="ltr"
      :size="280"
    >
      <Sidebar />
    </el-drawer>
    
    <!-- 桌面端：固定侧边栏 -->
    <aside v-else class="sidebar" :class="{ 'is-collapsed': isCollapsed }">
      <Sidebar />
    </aside>
    
    <!-- 主内容区 -->
    <main class="main-content">
      <router-view />
    </main>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue';

const sidebarVisible = ref(false);
const isCollapsed = ref(false);
const windowWidth = ref(window.innerWidth);

const isMobile = computed(() => windowWidth.value < 768);

function handleResize() {
  windowWidth.value = window.innerWidth;
  if (isMobile.value) {
    sidebarVisible.value = false;
  }
}

onMounted(() => {
  window.addEventListener('resize', handleResize);
});

onUnmounted(() => {
  window.removeEventListener('resize', handleResize);
});
</script>

<style scoped lang="scss">
.page-layout {
  display: flex;
  min-height: 100vh;
}

.sidebar {
  width: 240px;
  transition: width 0.3s;
  
  &.is-collapsed {
    width: 64px;
  }
  
  @include respond-down('md') {
    display: none;
  }
}

.main-content {
  flex: 1;
  min-width: 0;
}
</style>
```

### 2.4 导航栏适配

**导航栏响应式设计**

```vue
<!-- ✅ 正确：导航栏响应式设计 -->
<template>
  <header class="navbar">
    <!-- Logo -->
    <div class="navbar-brand">
      <img src="@/assets/logo.png" alt="CAUC-SEP" />
      <span v-if="!isMobile">CAUC-SEP设备测控系统</span>
    </div>
    
    <!-- 桌面端导航菜单 -->
    <nav v-if="!isMobile" class="navbar-menu">
      <el-menu mode="horizontal" :default-active="activeMenu">
        <el-menu-item index="control">设备控制</el-menu-item>
        <el-menu-item index="experiment">实验管理</el-menu-item>
        <el-menu-item index="analysis">数据分析</el-menu-item>
        <el-menu-item index="settings">系统设置</el-menu-item>
      </el-menu>
    </nav>
    
    <!-- 移动端汉堡菜单 -->
    <el-button
      v-if="isMobile"
      :icon="Menu"
      @click="toggleMobileMenu"
    />
    
    <!-- 急停按钮（始终显示） -->
    <EmergencyStopButton class="navbar-emergency-stop" />
  </header>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { Menu } from '@element-plus/icons-vue';

const isMobile = ref(false);
const mobileMenuVisible = ref(false);

function checkMobile() {
  isMobile.value = window.innerWidth < 768;
}

function toggleMobileMenu() {
  mobileMenuVisible.value = !mobileMenuVisible.value;
}

onMounted(() => {
  checkMobile();
  window.addEventListener('resize', checkMobile);
});

onUnmounted(() => {
  window.removeEventListener('resize', checkMobile);
});
</script>

<style scoped lang="scss">
.navbar {
  display: flex;
  align-items: center;
  height: 60px;
  padding: 0 16px;
  background-color: var(--color-bg-card);
  border-bottom: 1px solid var(--el-border-color-light);
  
  @include respond-to('lg') {
    padding: 0 24px;
  }
}

.navbar-brand {
  display: flex;
  align-items: center;
  gap: 12px;
  
  img {
    height: 32px;
  }
  
  span {
    font-size: 16px;
    font-weight: 600;
  }
}

.navbar-menu {
  flex: 1;
  display: flex;
  justify-content: center;
}

.navbar-emergency-stop {
  margin-left: auto;
}
</style>
```

---

## 三、字体适配规范

### 3.1 字号适配

**响应式字号定义**

```scss
// 响应式字号
:root {
  // 基础字号（移动端）
  --font-size-base: 14px;
  --font-size-large: 16px;
  --font-size-xl: 18px;
  --font-size-2xl: 20px;
  --font-size-3xl: 24px;
  
  // 桌面端字号
  @include respond-to('md') {
    --font-size-base: 14px;
    --font-size-large: 18px;
    --font-size-xl: 20px;
    --font-size-2xl: 24px;
    --font-size-3xl: 28px;
  }
  
  @include respond-to('lg') {
    --font-size-base: 16px;
    --font-size-large: 20px;
    --font-size-xl: 24px;
    --font-size-2xl: 28px;
    --font-size-3xl: 32px;
  }
}
```

**字号适配应用**

```vue
<!-- ✅ 正确：字号适配应用 -->
<template>
  <div class="page-container">
    <h1 class="page-title">设备控制面板</h1>
    <h2 class="section-title">步进电机控制</h2>
    <p class="body-text">请输入目标位置</p>
  </div>
</template>

<style scoped lang="scss">
.page-title {
  font-size: var(--font-size-3xl);
  font-weight: 600;
  margin-bottom: 16px;
}

.section-title {
  font-size: var(--font-size-2xl);
  font-weight: 600;
  margin-bottom: 12px;
}

.body-text {
  font-size: var(--font-size-base);
  line-height: 1.5;
}
</style>
```

### 3.2 行高适配

**响应式行高定义**

```scss
// 响应式行高
:root {
  // 移动端行高
  --line-height-base: 1.4;
  --line-height-large: 1.6;
  
  // 桌面端行高
  @include respond-to('md') {
    --line-height-base: 1.5;
    --line-height-large: 1.8;
  }
}
```

---

## 四、设备控制界面响应式设计示例

### 4.1 电机控制界面响应式设计

```vue
<!-- MotorControlPage.vue -->
<script setup lang="ts">
/**
 * @file MotorControlPage.vue
 * @path frontend/src/views/MotorControlPage.vue
 * @description 步进电机控制页面，响应式布局适配不同屏幕尺寸
 * @author Agent
 * @date 2026-03-28
 */

import { ref, computed, onMounted, onUnmounted } from 'vue';
import { useDeviceStore } from '@/stores/device';
import { useMotorStatus } from '@/composables/use-motor-status';
import DeviceStatusCard from '@/components/device/DeviceStatusCard.vue';
import MotorControlPanel from '@/components/motor/MotorControlPanel.vue';
import MotorPRConfig from '@/components/motor/MotorPRConfig.vue';
import EmergencyStopButton from '@/components/common/EmergencyStopButton.vue';

const deviceStore = useDeviceStore();
const { motorStatus, isConnected, isAlarm } = useMotorStatus();

const windowWidth = ref(window.innerWidth);
const isMobile = computed(() => windowWidth.value < 768);
const isTablet = computed(() => windowWidth.value >= 768 && windowWidth.value < 992);

function handleResize() {
  windowWidth.value = window.innerWidth;
}

onMounted(() => {
  window.addEventListener('resize', handleResize);
});

onUnmounted(() => {
  window.removeEventListener('resize', handleResize);
});
</script>

<template>
  <div class="motor-control-page">
    <!-- 页面标题 -->
    <header class="page-header">
      <h1>步进电机控制</h1>
      <!-- 移动端：急停按钮置顶 -->
      <EmergencyStopButton v-if="isMobile" class="mobile-emergency-stop" />
    </header>
    
    <!-- 响应式布局 -->
    <el-row :gutter="isMobile ? 8 : 16">
      <!-- 设备状态卡片 -->
      <el-col :xs="24" :sm="24" :md="12" :lg="8" :xl="6">
        <DeviceStatusCard
          :status="motorStatus"
          :is-connected="isConnected"
          :is-alarm="isAlarm"
        />
      </el-col>
      
      <!-- 控制面板 -->
      <el-col :xs="24" :sm="24" :md="12" :lg="16" :xl="18">
        <el-tabs v-model="activeTab" class="control-tabs">
          <!-- 基础控制 -->
          <el-tab-pane label="基础控制" name="control">
            <MotorControlPanel :device-id="deviceId" />
          </el-tab-pane>
          
          <!-- PR路径配置 -->
          <el-tab-pane label="PR路径" name="pr">
            <MotorPRConfig v-model:config="prConfig" />
          </el-tab-pane>
        </el-tabs>
      </el-col>
    </el-row>
    
    <!-- 桌面端：固定急停按钮 -->
    <EmergencyStopButton v-if="!isMobile" class="desktop-emergency-stop" />
  </div>
</template>

<style scoped lang="scss">
.motor-control-page {
  padding: 16px;
  min-height: 100vh;
  background-color: var(--color-bg-page);
  
  @include respond-to('md') {
    padding: 24px;
  }
  
  @include respond-to('lg') {
    padding: 32px;
  }
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  
  h1 {
    font-size: var(--font-size-2xl);
    font-weight: 600;
  }
  
  @include respond-to('md') {
    margin-bottom: 24px;
    
    h1 {
      font-size: var(--font-size-3xl);
    }
  }
}

.mobile-emergency-stop {
  width: 100px;
  height: 50px;
}

.desktop-emergency-stop {
  position: fixed;
  top: 80px;
  right: 24px;
  z-index: 999;
}

.control-tabs {
  background-color: var(--color-bg-card);
  border-radius: 4px;
  padding: 16px;
  
  @include respond-to('md') {
    padding: 24px;
  }
}
</style>
```

### 4.2 实验管理界面响应式设计

```vue
<!-- ExperimentManagementPage.vue -->
<script setup lang="ts">
/**
 * @file ExperimentManagementPage.vue
 * @path frontend/src/views/ExperimentManagementPage.vue
 * @description 实验管理页面，响应式布局适配不同屏幕尺寸
 * @author Agent
 * @date 2026-03-28
 */

import { ref, computed, onMounted, onUnmounted } from 'vue';
import ExperimentList from '@/components/experiment/ExperimentList.vue';
import ExperimentDetail from '@/components/experiment/ExperimentDetail.vue';
import ExperimentConfig from '@/components/experiment/ExperimentConfig.vue';

const windowWidth = ref(window.innerWidth);
const isMobile = computed(() => windowWidth.value < 768);
const isTablet = computed(() => windowWidth.value >= 768 && windowWidth.value < 992);

const activeExperiment = ref<string | null>(null);
const showDetail = ref(false);

function handleResize() {
  windowWidth.value = window.innerWidth;
}

onMounted(() => {
  window.addEventListener('resize', handleResize);
});

onUnmounted(() => {
  window.removeEventListener('resize', handleResize);
});

function handleSelectExperiment(id: string) {
  activeExperiment.value = id;
  if (isMobile.value) {
    showDetail.value = true;
  }
}
</script>

<template>
  <div class="experiment-management-page">
    <!-- 页面标题 -->
    <header class="page-header">
      <h1>实验管理</h1>
      <el-button type="primary" @click="handleCreateExperiment">
        新建实验
      </el-button>
    </header>
    
    <!-- 响应式布局 -->
    <div class="experiment-layout">
      <!-- 移动端：抽屉式详情 -->
      <template v-if="isMobile">
        <ExperimentList @select="handleSelectExperiment" />
        
        <el-drawer
          v-model="showDetail"
          direction="rtl"
          :size="280"
          title="实验详情"
        >
          <ExperimentDetail
            v-if="activeExperiment"
            :experiment-id="activeExperiment"
          />
        </el-drawer>
      </template>
      
      <!-- 桌面端：左右分栏 -->
      <template v-else>
        <el-row :gutter="16">
          <!-- 实验列表 -->
          <el-col :span="isTablet ? 12 : 8">
            <ExperimentList @select="handleSelectExperiment" />
          </el-col>
          
          <!-- 实验详情 -->
          <el-col :span="isTablet ? 12 : 16">
            <ExperimentDetail
              v-if="activeExperiment"
              :experiment-id="activeExperiment"
            />
            <el-empty v-else description="请选择实验" />
          </el-col>
        </el-row>
      </template>
    </div>
  </div>
</template>

<style scoped lang="scss">
.experiment-management-page {
  padding: 16px;
  min-height: 100vh;
  background-color: var(--color-bg-page);
  
  @include respond-to('md') {
    padding: 24px;
  }
  
  @include respond-to('lg') {
    padding: 32px;
  }
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  
  h1 {
    font-size: var(--font-size-2xl);
    font-weight: 600;
  }
  
  @include respond-to('md') {
    margin-bottom: 24px;
    
    h1 {
      font-size: var(--font-size-3xl);
    }
  }
}

.experiment-layout {
  background-color: var(--color-bg-card);
  border-radius: 4px;
  padding: 16px;
  
  @include respond-to('md') {
    padding: 24px;
  }
}
</style>
```

---

## 五、响应式设计最佳实践

### 5.1 移动优先原则

**移动优先设计流程**

```scss
// ✅ 正确：移动优先设计
.component {
  // 移动端样式（默认）
  padding: 16px;
  font-size: 14px;
  
  // 平板样式
  @include respond-to('md') {
    padding: 24px;
    font-size: 16px;
  }
  
  // 桌面样式
  @include respond-to('lg') {
    padding: 32px;
    font-size: 18px;
  }
}

// ❌ 错误：桌面优先设计
.component {
  // 桌面样式（默认）
  padding: 32px;
  font-size: 18px;
  
  // 平板样式
  @include respond-down('lg') {
    padding: 24px;
    font-size: 16px;
  }
  
  // 移动样式
  @include respond-down('md') {
    padding: 16px;
    font-size: 14px;
  }
}
```

### 5.2 触摸友好设计

**触摸目标尺寸**

```scss
// 触摸目标最小尺寸：44x44px
.touch-target {
  min-width: 44px;
  min-height: 44px;
  padding: 12px;
}

// 按钮触摸友好设计
.el-button {
  min-height: 44px;
  padding: 12px 20px;
  
  @include respond-to('md') {
    min-height: 36px;
    padding: 8px 16px;
  }
}
```

**触摸间距**

```scss
// 触摸元素间距：至少8px
.touch-elements {
  display: flex;
  gap: 8px;
  
  @include respond-to('md') {
    gap: 12px;
  }
}
```

### 5.3 性能优化

**图片响应式加载**

```vue
<!-- ✅ 正确：图片响应式加载 -->
<template>
  <img
    :src="imageSrc"
    :srcset="imageSrcset"
    :sizes="imageSizes"
    alt="设备图片"
    loading="lazy"
  />
</template>

<script setup lang="ts">
import { computed } from 'vue';

const imageSrc = computed(() => {
  if (isMobile.value) {
    return '/images/device-mobile.jpg';
  }
  return '/images/device-desktop.jpg';
});

const imageSrcset = computed(() => {
  return '/images/device-mobile.jpg 576w, /images/device-tablet.jpg 768w, /images/device-desktop.jpg 1200w';
});

const imageSizes = computed(() => {
  return '(max-width: 576px) 576px, (max-width: 768px) 768px, 1200px';
});
</script>
```

**组件懒加载**

```vue
<!-- ✅ 正确：组件懒加载 -->
<template>
  <div class="page-container">
    <DeviceStatusCard />
    
    <!-- 懒加载大型组件 -->
    <Suspense>
      <template #default>
        <LazyMotorControlPanel />
      </template>
      <template #fallback>
        <el-skeleton :rows="10" animated />
      </template>
    </Suspense>
  </div>
</template>

<script setup lang="ts">
import { defineAsyncComponent } from 'vue';
import DeviceStatusCard from '@/components/device/DeviceStatusCard.vue';

const LazyMotorControlPanel = defineAsyncComponent(() =>
  import('@/components/motor/MotorControlPanel.vue')
);
</script>
```

---

## 六、响应式设计检查清单

### 6.1 断点检查

- [ ] 使用项目定义的断点体系
- [ ] 断点应用场景符合规范
- [ ] 媒体查询使用Mixin
- [ ] 断点覆盖所有主要设备尺寸

### 6.2 布局适配检查

- [ ] 使用Element Plus栅格系统
- [ ] 栅格响应式配置正确
- [ ] 容器宽度适配不同屏幕
- [ ] 侧边栏响应式设计合理
- [ ] 导航栏响应式设计合理

### 6.3 字体适配检查

- [ ] 字号响应式定义正确
- [ ] 行高响应式定义正确
- [ ] 字体适配应用场景正确
- [ ] 移动端字体可读性良好

### 6.4 设备控制界面检查

- [ ] 电机控制界面响应式设计合理
- [ ] 实验管理界面响应式设计合理
- [ ] 急停按钮在所有屏幕尺寸下可见
- [ ] 设备状态卡片响应式布局正确

### 6.5 最佳实践检查

- [ ] 遵循移动优先原则
- [ ] 触摸目标尺寸符合规范（至少44x44px）
- [ ] 触摸间距符合规范（至少8px）
- [ ] 图片响应式加载优化
- [ ] 组件懒加载优化
- [ ] 性能优化措施到位

---

## 七、关联上下文

### 7.1 关联技术文档

- **视觉设计规范**：[visual-design.md](./visual-design.md) - 字体适配、间距适配
- **组件设计规范**：[component-design.md](./component-design.md) - 组件响应式设计
- **无障碍设计规范**：[accessibility-design.md](./accessibility-design.md) - 移动端无障碍

### 7.2 关联代码模块

- **布局组件**：`frontend/src/layouts/` - 响应式布局容器
- **栅格系统**：使用Element Plus的`el-row`、`el-col`组件
- **样式混合器**：`frontend/src/styles/mixins.scss` - 响应式媒体查询

### 7.3 设备控制界面响应式要点

- **急停按钮**：在所有屏幕尺寸下始终可见
- **设备状态卡片**：移动端单列、桌面端多列
- **控制面板**：移动端折叠面板、桌面端展开显示
