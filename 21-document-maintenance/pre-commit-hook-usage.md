# Pre-commit文档检查钩子使用说明

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#Git钩子 #文档质量 #自动化检查
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 1. 功能概述

Pre-commit钩子会在每次Git提交前自动检查暂存的Markdown文件，确保文档符合CAUC-SEP项目的元数据标准。

### 1.1 检查项

钩子会检查以下元数据字段：

| 字段 | 检查规则 | 说明 |
|------|---------|------|
| **版本号** | 匹配`版本号`、`Version`、`文档版本` | 文档版本号，格式：vX.Y.Z |
| **最后更新** | 匹配`最后更新`、`Last Updated`、`更新日期` | 文档最后更新日期 |
| **检索标签** | 匹配`检索标签`、`Tags`、`标签` | 用于RAG检索的标签 |
| **文档标题** | 检查第一个`#`标题 | 文档必须有标题 |

### 1.2 运行模式

- **警告模式**：检查结果仅作为提示，不阻塞提交流程
- **自动触发**：每次`git commit`前自动运行
- **仅检查暂存文件**：只检查`git add`后的文件

---

## 2. 使用方法

### 2.1 自动触发

钩子已配置在`.git/hooks/pre-commit`，每次提交时自动运行：

```bash
# 添加Markdown文件到暂存区
git add docs/technical-docs/your-document.md

# 提交时自动触发检查
git commit -m "docs: 更新文档"
```

### 2.2 手动测试

可以手动运行钩子进行测试：

```bash
# 使用Git Bash运行
bash .git/hooks/pre-commit

# 或使用PowerShell运行（需要先暂存文件）
powershell -ExecutionPolicy Bypass -File .git/hooks/pre-commit.ps1
```

---

## 3. 输出示例

### 3.1 检查通过

```
========================================
  CAUC-SEP Document Quality Check
========================================

Checked 1 document file(s)
All document metadata checks passed

========================================
```

### 3.2 发现问题

```
========================================
  CAUC-SEP Document Quality Check
========================================

  File: docs/technical-docs/your-document.md
    Warning: Missing fields: Version Last-Updated Tags
    Warning: Missing document title

Suggestions:
  1. Add missing metadata fields at the top of the document
  2. Reference format:
     ---
     Version: v1.0.0
     Last Updated: 2026-03-28
     Tags: [Document Type, Module Name]
     ---

Note: This check is in warning mode and does not block commits

========================================
```

---

## 4. 文档元数据标准格式

符合CAUC-SEP项目标准的文档格式：

```markdown
# 文档标题

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#一级分类 #二级分类 #核心关键词
- 关联模块：[相关文档1]、[相关文档2]
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 1. 概述

[文档内容]
```

---

## 5. 注意事项

### 5.1 钩子文件位置

- **Shell脚本版本**：`.git/hooks/pre-commit`（推荐）
- **PowerShell版本**：`.git/hooks/pre-commit.ps1`（备用）

### 5.2 兼容性

- **Windows环境**：通过Git Bash运行Shell脚本
- **Linux/macOS环境**：直接运行Shell脚本
- **PowerShell环境**：可使用PowerShell版本

### 5.3 警告模式说明

当前钩子配置为警告模式，不会阻止提交。如果需要强制模式，可修改脚本最后一行：

```bash
# 警告模式（当前配置）
exit 0

# 强制模式（阻塞提交）
exit 1
```

---

## 6. 故障排除

### 6.1 钩子未运行

**问题**：提交时钩子未执行

**解决方案**：
1. 检查钩子文件是否有执行权限
2. 确认文件名为`pre-commit`（无扩展名）
3. 确认文件位于`.git/hooks/`目录

### 6.2 中文乱码

**问题**：输出中文乱码

**解决方案**：
1. 确保终端支持UTF-8编码
2. 使用Git Bash运行钩子
3. 避免在PowerShell中直接运行Shell脚本

### 6.3 钩子执行错误

**问题**：钩子执行时报错

**解决方案**：
1. 检查Git是否正确安装
2. 确认`grep`命令可用（Git Bash自带）
3. 查看错误日志定位问题

---

## 7. 扩展配置

### 7.1 自定义检查规则

可在脚本中修改检查规则：

```bash
# 检查Version字段
if ! grep -qE "版本号|Version|文档版本" "$FILE"; then
    MISSING_FIELDS="$MISSING_FIELDS Version"
fi
```

### 7.2 添加新检查项

在脚本中添加新的检查逻辑：

```bash
# 检查作者字段
if ! grep -qE "作者|Author" "$FILE"; then
    MISSING_FIELDS="$MISSING_FIELDS Author"
fi
```

---

## 关联上下文

→ 关联：[元数据标准模板](./metadata-standard-template.md) - 文档元数据标准格式
→ 关联：[文档质量门禁](./document-quality-gates.md) - 文档质量检查规则
→ 关联：[文档更新流程](./document-update-process.md) - 文档更新规范

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本 |
