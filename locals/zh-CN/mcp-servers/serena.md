# Serena MCP 服务器

## 概述

Serena 为 Claude Code 提供**语义代码智能**，支持项目理解、符号级导航和跨多种编程语言的智能编辑。

---

## 安装

### 1️⃣ 全局安装（推荐）

全局安装 Serena 以便在所有项目中使用：

```bash
claude mcp add serena -s user -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server
```

### 本地安装（特定项目）

用于特定项目安装：

```bash
claude mcp add serena -s local -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server
```

### 可选：项目上下文安装

要自动将 Serena 链接到当前项目：

```bash
claude mcp add serena -s user -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server --context ide-assistant --project $(pwd)
```

> **注意：** 使用 `--project $(pwd)` 即使在全局范围内也使其特定于项目。

---

## 使用方法

### 2️⃣ 激活项目

在您的 Claude Code 会话中，将当前目录激活为项目：

```
"Activate the current directory as project using serena"
```

（"使用 serena 将当前目录激活为项目"）

这告诉 Serena 将当前文件夹视为活动项目上下文。

### 3️⃣ 索引项目（可选，推荐）

索引将您的项目预加载到 Serena 中，以实现更快的符号查找和语义代码理解：

```bash
uvx --from git+https://github.com/oraios/serena serena project index
```

#### 何时索引

- 初始项目设置时执行一次
- 在重大代码更改后（新文件、主要重构）
- 当遇到符号查找缓慢时

> **提示：** 索引显着提高搜索速度和上下文感知建议。

---

## 功能特性

- **多语言支持**：支持 15 种以上编程语言
- **符号级导航**：跳转到定义，查找引用
- **智能编辑**：上下文感知代码修改
- **项目理解**：代码库结构的语义分析
- **记忆集成**：与 Memory MCP 结合持久化项目知识

---

## 验证

验证 Serena 已连接：

```bash
claude mcp list
```

预期输出：

```
serena: uvx --from git+https://github.com/oraios/serena serena start-mcp-server - ✓ Connected
```

---

## 前置条件

- **必须安装 uv**：[安装指南](https://docs.astral.sh/uv/getting-started/installation/)
- 检查安装：`uv --version`

---

## 最佳实践

- 使用**全局范围**获得跨项目的通用访问
- 使用**项目上下文**（`--project $(pwd)`）用于专用、特定项目的工作流
- 定期索引项目以获得最佳性能
- 与 Memory MCP 结合使用以增强上下文保留

---

## 故障排除

如果 Serena 连接失败：
1. 验证 `uv` 已安装：`uv --version`
2. 直接测试 Serena：`uvx --from git+https://github.com/oraios/serena serena --help`
3. 检查目录权限
4. 验证项目路径正确（如果使用 `--project`）

更多帮助，请参见 [故障排除指南](./README.md#troubleshooting)。
