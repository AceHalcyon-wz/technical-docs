# 视觉设计规范

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#前端开发 #UI/UX设计 #视觉设计 #色彩体系 #字体规范
- 关联模块：[UI/UX设计规范](./README.md)、[前端组件库](../08-frontend-components)、[样式系统](../08-frontend-components/03-style-guide.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 一、色彩体系

### 1.1 主色系

**品牌主色**

CAUC-SEP项目使用Element Plus默认主色系，确保与组件库风格一致。

```scss
// 主色系定义
:root {
  // 主色
  --el-color-primary: #409eff;
  --el-color-primary-light-3: #79bbff;
  --el-color-primary-light-5: #a0cfff;
  --el-color-primary-light-7: #c6e2ff;
  --el-color-primary-light-8: #d9ecff;
  --el-color-primary-light-9: #ecf5ff;
  --el-color-primary-dark-2: #337ecc;
}
```

**主色应用场景**

| 应用场景 | 使用色值 | 示例 |
|---------|---------|------|
| 主要按钮 | `--el-color-primary` | 启动、确认、保存按钮 |
| 链接文本 | `--el-color-primary` | 超链接、导航链接 |
| 选中状态 | `--el-color-primary` | Tab选中、菜单选中 |
| 聚焦状态 | `--el-color-primary-light-7` | 输入框聚焦边框 |
| 悬停状态 | `--el-color-primary-light-3` | 按钮悬停背景 |

```vue
<!-- ✅ 正确：主色应用 -->
<template>
  <div class="primary-color-usage">
    <!-- 主要按钮 -->
    <el-button type="primary">启动设备</el-button>
    
    <!-- 链接文本 -->
    <el-link type="primary">查看详情</el-link>
    
    <!-- 选中状态 -->
    <el-tabs v-model="activeTab">
      <el-tab-pane label="控制面板" name="control" />
    </el-tabs>
  </div>
</template>
```

### 1.2 辅色系

**功能色**

```scss
// 功能色定义
:root {
  // 成功色
  --el-color-success: #67c23a;
  --el-color-success-light-3: #95d475;
  --el-color-success-light-5: #b3e19d;
  --el-color-success-light-7: #d1edc4;
  --el-color-success-light-8: #e1f3d8;
  --el-color-success-light-9: #f0f9eb;
  --el-color-success-dark-2: #529b2e;
  
  // 警告色
  --el-color-warning: #e6a23c;
  --el-color-warning-light-3: #eebe77;
  --el-color-warning-light-5: #f3d19e;
  --el-color-warning-light-7: #f8e3c5;
  --el-color-warning-light-8: #faecd8;
  --el-color-warning-light-9: #fdf6ec;
  --el-color-warning-dark-2: #b88230;
  
  // 危险色
  --el-color-danger: #f56c6c;
  --el-color-danger-light-3: #f89898;
  --el-color-danger-light-5: #fab6b6;
  --el-color-danger-light-7: #fcd3d3;
  --el-color-danger-light-8: #fde2e2;
  --el-color-danger-light-9: #fef0f0;
  --el-color-danger-dark-2: #c45656;
  
  // 信息色
  --el-color-info: #909399;
  --el-color-info-light-3: #b1b3b8;
  --el-color-info-light-5: #c8c9cc;
  --el-color-info-light-7: #dedfe0;
  --el-color-info-light-8: #e9e9eb;
  --el-color-info-light-9: #f4f4f5;
  --el-color-info-dark-2: #73767a;
}
```

**功能色应用场景**

| 功能色 | 应用场景 | 示例 |
|--------|---------|------|
| 成功色 | 成功提示、设备已连接、操作完成 | 连接成功、保存成功 |
| 警告色 | 警告提示、设备报警、参数异常 | 温度过高、位置超限 |
| 危险色 | 错误提示、急停按钮、删除操作 | 设备故障、删除确认 |
| 信息色 | 信息提示、设备未连接、默认状态 | 操作说明、未连接 |

```vue
<!-- ✅ 正确：功能色应用 -->
<template>
  <div class="functional-color-usage">
    <!-- 成功状态 -->
    <el-tag type="success">设备已连接</el-tag>
    
    <!-- 警告状态 -->
    <el-tag type="warning">温度过高</el-tag>
    
    <!-- 危险状态 -->
    <el-button type="danger">紧急停止</el-button>
    
    <!-- 信息状态 -->
    <el-tag type="info">设备未连接</el-tag>
  </div>
</template>
```

### 1.3 语义色

**设备状态语义色**

```scss
// 设备状态语义色
:root {
  // 连接状态
  --device-status-connected: #67c23a;      // 已连接 - 绿色
  --device-status-connecting: #e6a23c;     // 连接中 - 橙色
  --device-status-disconnected: #909399;   // 未连接 - 灰色
  --device-status-error: #f56c6c;          // 连接错误 - 红色
  
  // 运动状态
  --device-motion-idle: #909399;           // 空闲 - 灰色
  --device-motion-moving: #409eff;         // 运动中 - 蓝色
  --device-motion-stopped: #67c23a;        // 已停止 - 绿色
  --device-motion-alarm: #f56c6c;          // 报警 - 红色
  
  // 温度状态
  --temperature-normal: #67c23a;           // 正常 - 绿色
  --temperature-warning: #e6a23c;          // 警告 - 橙色
  --temperature-critical: #f56c6c;         // 危险 - 红色
}
```

**语义色应用示例**

```vue
<!-- ✅ 正确：语义色应用 -->
<template>
  <div class="semantic-color-usage">
    <!-- 设备连接状态 -->
    <div class="device-status">
      <div
        class="status-indicator"
        :style="{ backgroundColor: statusColor }"
      />
      <span>{{ statusText }}</span>
    </div>
    
    <!-- 温度状态 -->
    <div class="temperature-status">
      <el-progress
        :percentage="temperaturePercentage"
        :color="temperatureColor"
      />
      <span>{{ temperature }}°C</span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';

const statusColor = computed(() => {
  switch (deviceStatus.value) {
    case 'connected':
      return 'var(--device-status-connected)';
    case 'connecting':
      return 'var(--device-status-connecting)';
    case 'disconnected':
      return 'var(--device-status-disconnected)';
    case 'error':
      return 'var(--device-status-error)';
    default:
      return 'var(--device-status-disconnected)';
  }
});

const temperatureColor = computed(() => {
  if (temperature.value < 50) {
    return 'var(--temperature-normal)';
  } else if (temperature.value < 80) {
    return 'var(--temperature-warning)';
  } else {
    return 'var(--temperature-critical)';
  }
});
</script>
```

### 1.4 中性色

**文本与背景色**

```scss
// 中性色定义
:root {
  // 文本色
  --el-text-color-primary: #303133;        // 主要文本
  --el-text-color-regular: #606266;        // 常规文本
  --el-text-color-secondary: #909399;      // 次要文本
  --el-text-color-placeholder: #a8abb2;    // 占位文本
  --el-text-color-disabled: #c0c4cc;       // 禁用文本
  
  // 边框色
  --el-border-color: #dcdfe6;              // 一级边框
  --el-border-color-light: #e4e7ed;        // 二级边框
  --el-border-color-lighter: #ebeef5;      // 三级边框
  --el-border-color-extra-light: #f2f6fc;  // 四级边框
  --el-border-color-dark: #d4d7de;         // 深色边框
  
  // 背景色
  --el-fill-color: #f0f2f5;                // 填充色
  --el-fill-color-light: #f5f7fa;          // 浅填充色
  --el-fill-color-lighter: #fafafa;        // 更浅填充色
  --el-fill-color-extra-light: #fafcff;    // 超浅填充色
  --el-fill-color-dark: #ebedf0;           // 深填充色
  --el-fill-color-blank: #ffffff;          // 空白背景
  
  // 背景色（页面级）
  --color-bg-page: #f5f7fa;                // 页面背景
  --color-bg-card: #ffffff;                // 卡片背景
  --color-bg-modal: #ffffff;               // 弹窗背景
}
```

**中性色应用示例**

```vue
<!-- ✅ 正确：中性色应用 -->
<template>
  <div class="neutral-color-usage">
    <!-- 文本层级 -->
    <h1 class="title">设备控制面板</h1>
    <p class="description">步进电机控制界面</p>
    <span class="hint">请先连接设备</span>
    
    <!-- 边框层级 -->
    <div class="card-border">一级边框</div>
    <div class="card-divider">二级边框</div>
    
    <!-- 背景层级 -->
    <div class="page-background">页面背景</div>
    <div class="card-background">卡片背景</div>
  </div>
</template>

<style scoped lang="scss">
.title {
  color: var(--el-text-color-primary);
  font-size: 24px;
  font-weight: 600;
}

.description {
  color: var(--el-text-color-regular);
  font-size: 14px;
}

.hint {
  color: var(--el-text-color-secondary);
  font-size: 12px;
}

.card-border {
  border: 1px solid var(--el-border-color);
}

.card-divider {
  border-bottom: 1px solid var(--el-border-color-light);
}

.page-background {
  background-color: var(--color-bg-page);
}

.card-background {
  background-color: var(--color-bg-card);
}
</style>
```

---

## 二、字体规范

### 2.1 字体族

**主字体族定义**

```scss
// 字体族定义
:root {
  // 主字体族（中文优先）
  --el-font-family: 'Helvetica Neue', Helvetica, 'PingFang SC',
    'Hiragino Sans GB', 'Microsoft YaHei', '微软雅黑', Arial,
    sans-serif;
  
  // 等宽字体族（代码、数据）
  --el-font-family-monospace: 'SF Mono', 'Monaco', 'Inconsolata',
    'Fira Mono', 'Droid Sans Mono', 'Source Code Pro', monospace;
}
```

**字体族应用示例**

```vue
<!-- ✅ 正确：字体族应用 -->
<template>
  <div class="font-family-usage">
    <!-- 常规文本：使用主字体族 -->
    <p class="regular-text">设备控制面板</p>
    
    <!-- 代码/数据：使用等宽字体族 -->
    <code class="code-text">console.log('Hello')</code>
    <span class="data-text">12345</span>
  </div>
</template>

<style scoped lang="scss">
.regular-text {
  font-family: var(--el-font-family);
}

.code-text,
.data-text {
  font-family: var(--el-font-family-monospace);
}
</style>
```

### 2.2 字号规范

**字号体系**

```scss
// 字号定义
:root {
  --el-font-size-extra-large: 20px;    // 超大字号
  --el-font-size-large: 18px;          // 大字号
  --el-font-size-medium: 16px;         // 中字号
  --el-font-size-base: 14px;           // 基础字号
  --el-font-size-small: 13px;          // 小字号
  --el-font-size-extra-small: 12px;    // 超小字号
}
```

**字号应用场景**

| 字号 | 应用场景 | 示例 |
|------|---------|------|
| `extra-large` | 页面标题 | 设备控制面板 |
| `large` | 卡片标题、弹窗标题 | 步进电机控制 |
| `medium` | 小标题、重要文本 | 运动控制 |
| `base` | 正文文本、表单标签 | 目标位置 |
| `small` | 辅助文本、提示文本 | 请输入目标位置 |
| `extra-small` | 标签、徽章、时间戳 | 2026-03-28 |

```vue
<!-- ✅ 正确：字号应用 -->
<template>
  <div class="font-size-usage">
    <!-- 页面标题 -->
    <h1 class="page-title">设备控制面板</h1>
    
    <!-- 卡片标题 -->
    <h2 class="card-title">步进电机控制</h2>
    
    <!-- 小标题 -->
    <h3 class="section-title">运动控制</h3>
    
    <!-- 正文文本 -->
    <p class="body-text">请输入目标位置</p>
    
    <!-- 辅助文本 -->
    <span class="hint-text">范围：0-50000脉冲</span>
    
    <!-- 标签文本 -->
    <el-tag size="small">已连接</el-tag>
  </div>
</template>

<style scoped lang="scss">
.page-title {
  font-size: var(--el-font-size-extra-large);
  font-weight: 600;
}

.card-title {
  font-size: var(--el-font-size-large);
  font-weight: 600;
}

.section-title {
  font-size: var(--el-font-size-medium);
  font-weight: 500;
}

.body-text {
  font-size: var(--el-font-size-base);
}

.hint-text {
  font-size: var(--el-font-size-small);
  color: var(--el-text-color-secondary);
}
</style>
```

### 2.3 行高规范

**行高体系**

```scss
// 行高定义
:root {
  --el-line-height-base: 1.5;           // 基础行高
  --el-line-height-large: 1.8;          // 大行高（长文本）
  --el-line-height-small: 1.2;          // 小行高（标题）
  --el-line-height-extra-small: 1.0;    // 超小行高（紧凑布局）
}
```

**行高应用场景**

| 行高 | 应用场景 | 示例 |
|------|---------|------|
| `base` | 正文文本、表单标签 | 段落文本 |
| `large` | 长文本、说明文档 | 帮助文档 |
| `small` | 标题、按钮文本 | 页面标题 |
| `extra-small` | 紧凑布局、表格单元格 | 数据表格 |

```vue
<!-- ✅ 正确：行高应用 -->
<template>
  <div class="line-height-usage">
    <!-- 正文文本 -->
    <p class="body-text">
      步进电机控制模块提供精确的位置控制能力，
      支持绝对定位、相对定位、JOG点动等多种运动模式。
    </p>
    
    <!-- 标题文本 -->
    <h1 class="title-text">设备控制面板</h1>
    
    <!-- 表格单元格 -->
    <el-table :data="tableData">
      <el-table-column prop="name" label="设备名称" />
      <el-table-column prop="status" label="状态" />
    </el-table>
  </div>
</template>

<style scoped lang="scss">
.body-text {
  font-size: var(--el-font-size-base);
  line-height: var(--el-line-height-large);
}

.title-text {
  font-size: var(--el-font-size-extra-large);
  line-height: var(--el-line-height-small);
}

:deep(.el-table td) {
  line-height: var(--el-line-height-extra-small);
}
</style>
```

### 2.4 字重规范

**字重体系**

```scss
// 字重定义
:root {
  --el-font-weight-primary: 600;        // 主要字重（标题）
  --el-font-weight-regular: 500;        // 常规字重（小标题）
  --el-font-weight-secondary: 400;      // 次要字重（正文）
}
```

**字重应用场景**

| 字重 | 应用场景 | 示例 |
|------|---------|------|
| `primary` | 页面标题、卡片标题 | 设备控制面板 |
| `regular` | 小标题、重要文本 | 运动控制 |
| `secondary` | 正文文本、辅助文本 | 请输入目标位置 |

```vue
<!-- ✅ 正确：字重应用 -->
<template>
  <div class="font-weight-usage">
    <!-- 页面标题 -->
    <h1 class="page-title">设备控制面板</h1>
    
    <!-- 小标题 -->
    <h3 class="section-title">运动控制</h3>
    
    <!-- 正文文本 -->
    <p class="body-text">请输入目标位置</p>
  </div>
</template>

<style scoped lang="scss">
.page-title {
  font-size: var(--el-font-size-extra-large);
  font-weight: var(--el-font-weight-primary);
}

.section-title {
  font-size: var(--el-font-size-medium);
  font-weight: var(--el-font-weight-regular);
}

.body-text {
  font-size: var(--el-font-size-base);
  font-weight: var(--el-font-weight-secondary);
}
</style>
```

---

## 三、间距规范

### 3.1 基础间距单位

**间距体系**

```scss
// 基础间距单位：4px
$spacing-unit: 4px;

// 间距比例定义
:root {
  --spacing-xs: 4px;      // 1 unit
  --spacing-sm: 8px;      // 2 units
  --spacing-md: 12px;     // 3 units
  --spacing-lg: 16px;     // 4 units
  --spacing-xl: 20px;     // 5 units
  --spacing-2xl: 24px;    // 6 units
  --spacing-3xl: 32px;    // 8 units
  --spacing-4xl: 40px;    // 10 units
}
```

### 3.2 间距应用场景

**组件内间距**

| 间距 | 应用场景 | 示例 |
|------|---------|------|
| `xs` | 图标与文本间距、紧凑元素间距 | 图标+文本 |
| `sm` | 按钮内边距、表单项间距 | 按钮内边距 |
| `md` | 卡片内边距、表单组间距 | 卡片内边距 |
| `lg` | 页面内边距、模块间距 | 页面内边距 |
| `xl` | 大模块间距、章节间距 | 章节间距 |

```vue
<!-- ✅ 正确：组件内间距应用 -->
<template>
  <div class="spacing-usage">
    <!-- 页面内边距 -->
    <div class="page-container">
      <!-- 卡片内边距 -->
      <div class="card">
        <!-- 表单项间距 -->
        <el-form>
          <el-form-item label="目标位置">
            <el-input-number v-model="targetPosition" />
          </el-form-item>
        </el-form>
        
        <!-- 按钮内边距 -->
        <div class="button-group">
          <el-button type="primary">确认</el-button>
          <el-button>取消</el-button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.page-container {
  padding: var(--spacing-lg);
}

.card {
  padding: var(--spacing-md);
  background-color: var(--color-bg-card);
  border-radius: 4px;
}

.button-group {
  display: flex;
  gap: var(--spacing-sm);
}
</style>
```

**组件外间距**

| 间距 | 应用场景 | 示例 |
|------|---------|------|
| `sm` | 同类元素间距 | 按钮组间距 |
| `md` | 相关元素间距 | 表单项间距 |
| `lg` | 独立元素间距 | 卡片间距 |
| `xl` | 模块间距 | 功能模块间距 |
| `2xl` | 章节间距 | 页面章节间距 |

```vue
<!-- ✅ 正确：组件外间距应用 -->
<template>
  <div class="layout-spacing">
    <!-- 页面标题 -->
    <h1 class="page-title">设备控制面板</h1>
    
    <!-- 设备状态卡片 -->
    <div class="status-card">
      <!-- 卡片内容 -->
    </div>
    
    <!-- 控制面板 -->
    <div class="control-panel">
      <!-- 控制内容 -->
    </div>
  </div>
</template>

<style scoped lang="scss">
.layout-spacing {
  padding: var(--spacing-lg);
}

.page-title {
  margin-bottom: var(--spacing-xl);
}

.status-card {
  margin-bottom: var(--spacing-lg);
}

.control-panel {
  margin-bottom: var(--spacing-xl);
}
</style>
```

### 3.3 CAUC-SEP项目专属间距标准

**设备控制界面间距标准**

```scss
// 设备控制界面专属间距
:root {
  // 设备状态卡片间距
  --device-card-padding: 16px;
  --device-card-gap: 16px;
  
  // 控制按钮间距
  --control-button-gap: 12px;
  
  // 表单控件间距
  --form-item-gap: 16px;
  
  // 实时数据显示间距
  --realtime-data-gap: 8px;
  
  // 急停按钮区域间距
  --emergency-stop-padding: 16px;
}
```

**设备控制界面间距示例**

```vue
<!-- ✅ 正确：设备控制界面间距应用 -->
<template>
  <div class="device-control-panel">
    <!-- 设备状态卡片 -->
    <div class="device-status-card">
      <div class="status-item">
        <span class="label">连接状态</span>
        <el-tag type="success">已连接</el-tag>
      </div>
      <div class="status-item">
        <span class="label">当前位置</span>
        <span class="value">12345</span>
        <span class="unit">脉冲</span>
      </div>
    </div>
    
    <!-- 控制按钮区域 -->
    <div class="control-buttons">
      <el-button type="primary">启动</el-button>
      <el-button type="danger">停止</el-button>
    </div>
  </div>
</template>

<style scoped lang="scss">
.device-control-panel {
  padding: var(--spacing-lg);
}

.device-status-card {
  padding: var(--device-card-padding);
  margin-bottom: var(--device-card-gap);
  background-color: var(--color-bg-card);
  border-radius: 4px;
}

.status-item {
  display: flex;
  align-items: center;
  gap: var(--realtime-data-gap);
  margin-bottom: var(--spacing-sm);
  
  &:last-child {
    margin-bottom: 0;
  }
}

.control-buttons {
  display: flex;
  gap: var(--control-button-gap);
}
</style>
```

---

## 四、图标规范

### 4.1 图标尺寸规范

**图标尺寸体系**

```scss
// 图标尺寸定义
:root {
  --el-icon-size: 16px;              // 默认图标尺寸
  --el-icon-size-small: 12px;        // 小图标尺寸
  --el-icon-size-large: 20px;        // 大图标尺寸
  --el-icon-size-extra-large: 24px;  // 超大图标尺寸
}
```

**图标尺寸应用场景**

| 尺寸 | 应用场景 | 示例 |
|------|---------|------|
| `small` | 表格操作图标、标签图标 | 编辑、删除图标 |
| `default` | 按钮图标、菜单图标 | 保存、设置图标 |
| `large` | 页面图标、功能图标 | 设备控制图标 |
| `extra-large` | 强调图标、空状态图标 | 急停图标 |

```vue
<!-- ✅ 正确：图标尺寸应用 -->
<template>
  <div class="icon-size-usage">
    <!-- 表格操作图标 -->
    <el-button size="small" :icon="Edit" circle />
    
    <!-- 按钮图标 -->
    <el-button type="primary" :icon="Check">确认</el-button>
    
    <!-- 页面图标 -->
    <el-icon :size="24"><Setting /></el-icon>
    
    <!-- 强调图标 -->
    <el-icon :size="32" color="#f56c6c"><Warning /></el-icon>
  </div>
</template>

<script setup lang="ts">
import { Edit, Check, Setting, Warning } from '@element-plus/icons-vue';
</script>
```

### 4.2 图标风格规范

**图标风格统一**

CAUC-SEP项目统一使用Element Plus图标库，确保图标风格一致。

```vue
<!-- ✅ 正确：使用Element Plus图标库 -->
<template>
  <div class="icon-style-usage">
    <el-icon><Connection /></el-icon>
    <el-icon><Setting /></el-icon>
    <el-icon><VideoPlay /></el-icon>
  </div>
</template>

<script setup lang="ts">
import { Connection, Setting, VideoPlay } from '@element-plus/icons-vue';
</script>

<!-- ❌ 错误：混用不同图标库 -->
<template>
  <div class="icon-style-usage">
    <el-icon><Connection /></el-icon>
    <i class="fa fa-cog"></i>
    <span class="iconfont icon-play"></span>
  </div>
</template>
```

### 4.3 图标命名规范

**图标命名格式**

图标命名遵循 `功能-对象-状态` 格式，确保语义清晰。

```typescript
// ✅ 正确：规范的图标命名
const ICONS = {
  // 设备控制图标
  'device-connect': 'Connection',
  'device-disconnect': 'TurnOff',
  'device-start': 'VideoPlay',
  'device-stop': 'VideoPause',
  'device-reset': 'RefreshRight',
  
  // 状态图标
  'status-success': 'CircleCheck',
  'status-warning': 'Warning',
  'status-error': 'CircleClose',
  'status-info': 'InfoFilled',
  
  // 操作图标
  'action-edit': 'Edit',
  'action-delete': 'Delete',
  'action-save': 'DocumentChecked',
  'action-cancel': 'Close',
  
  // 导航图标
  'nav-home': 'HomeFilled',
  'nav-settings': 'Setting',
  'nav-help': 'QuestionFilled',
} as const;

// ❌ 错误：不规范的图标命名
const ICONS = {
  'icon1': 'Connection',      // 无语义
  'btn-icon': 'VideoPlay',    // 不明确
  'my-icon': 'Edit',          // 个人化命名
};
```

**图标命名应用示例**

```vue
<!-- ✅ 正确：图标命名应用 -->
<template>
  <div class="icon-naming-usage">
    <!-- 设备控制按钮 -->
    <el-button :icon="Connection">连接设备</el-button>
    <el-button :icon="VideoPlay">启动设备</el-button>
    
    <!-- 状态指示 -->
    <el-icon :color="statusColor">
      <component :is="statusIcon" />
    </el-icon>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import {
  Connection,
  VideoPlay,
  CircleCheck,
  Warning,
  CircleClose,
} from '@element-plus/icons-vue';

const statusIcon = computed(() => {
  switch (deviceStatus.value) {
    case 'connected':
      return CircleCheck;
    case 'warning':
      return Warning;
    case 'error':
      return CircleClose;
    default:
      return CircleCheck;
  }
});
</script>
```

---

## 五、视觉设计检查清单

### 5.1 色彩体系检查

- [ ] 所有颜色使用CSS变量，无硬编码颜色值
- [ ] 主色应用场景符合规范
- [ ] 功能色应用场景符合语义
- [ ] 设备状态使用统一的语义色
- [ ] 文本色层级清晰
- [ ] 边框色层级清晰
- [ ] 背景色层级清晰
- [ ] 颜色对比度符合WCAG 2.2标准（至少4.5:1）

### 5.2 字体规范检查

- [ ] 使用项目定义的字体族
- [ ] 字号应用场景符合规范
- [ ] 行高应用场景符合规范
- [ ] 字重应用场景符合规范
- [ ] 代码和数据使用等宽字体
- [ ] 字体层级清晰，易于阅读

### 5.3 间距规范检查

- [ ] 使用项目定义的间距变量
- [ ] 组件内间距符合规范
- [ ] 组件外间距符合规范
- [ ] 设备控制界面间距符合专属标准
- [ ] 间距比例协调，视觉平衡

### 5.4 图标规范检查

- [ ] 统一使用Element Plus图标库
- [ ] 图标尺寸应用场景符合规范
- [ ] 图标风格统一
- [ ] 图标命名遵循 `功能-对象-状态` 格式
- [ ] 图标语义清晰，易于理解
- [ ] 图标与文本对齐方式正确

---

## 六、关联上下文

### 6.1 关联技术文档

- **设计原则**：[design-principles.md](./design-principles.md) - 一致性、可用性原则
- **组件设计规范**：[component-design.md](./component-design.md) - 组件样式规范
- **响应式设计规范**：[responsive-design.md](./responsive-design.md) - 字体适配、布局适配

### 6.2 关联代码模块

- **全局样式**：`frontend/src/styles/variables.scss` - CSS变量定义
- **主题配置**：`frontend/src/styles/theme.scss` - 主题色彩配置
- **组件样式**：`frontend/src/components/**/*.vue` - 组件样式实现

### 6.3 设计工具与资源

- **Element Plus设计系统**：https://element-plus.org/
- **Material Design色彩工具**：https://material.io/resources/color/
- **WCAG对比度检测**：https://webaim.org/resources/contrastchecker/
