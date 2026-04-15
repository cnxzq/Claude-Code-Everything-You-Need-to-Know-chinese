# Sequential Thinking MCP 服务器

## 概述

**Sequential Thinking** 服务器帮助 Claude Code **将复杂问题分解为可管理的步骤**，改进推理和多步骤任务执行。

---

## 安装

### 1️⃣ 全局安装（推荐）

全局安装 Sequential Thinking 以便在所有项目中使用：

```bash
claude mcp add sequential-thinking -s user -- npx -y @modelcontextprotocol/server-sequential-thinking
```

### 本地安装（特定项目）

用于特定项目安装：

```bash
claude mcp add sequential-thinking -s local -- npx -y @modelcontextprotocol/server-sequential-thinking
```

---

## 使用方法

### 2️⃣ 在 Claude Code 中使用 Sequential Thinking

安装后，Sequential Thinking 会自动集成到 Claude 会话中。当您请求逐步推理或任务分解时它会激活。

#### 使用示例

```
"将构建 REST API 的任务分解为连续步骤"
```

Claude 将响应结构化、逐步的指令，利用 Sequential Thinking 进行有条理的问题解决。

---

## 功能特性

- **复杂问题分解**：将大型任务分解为可管理的步骤
- **结构化推理**：提供逻辑、连续的思考过程
- **规划协助**：帮助组织多步骤工作流
- **自动集成**：无需手动激活即可无缝工作

---

## 验证

验证 Sequential Thinking 已连接：

```bash
claude mcp list
```

预期输出：

```
sequential-thinking: npx -y @modelcontextprotocol/server-sequential-thinking - ✓ Connected
```

---

## 最佳实践

- **用于规划**：非常适合任务分解和项目规划
- **复杂工作流**：最适合多步推理任务
- **全局安装**：推荐用于跨项目的一致可用性
- **无需配置**：安装后开箱即用

---

## 使用场景

- 将大型功能分解为实现步骤
- 规划架构更改
- 系统性调试复杂问题
- 创建结构化文档大纲
- 组织多阶段部署

---

## 故障排除

如果 Sequential Thinking 连接失败：
1. 验证 Node.js 已安装：`node --version`
2. 检查 `npx` 可用性：`npx --version`
3. 删除并重新安装：
   ```bash
   claude mcp remove sequential-thinking -s user
   claude mcp add sequential-thinking -s user -- npx -y @modelcontextprotocol/server-sequential-thinking
   ```

更多帮助，请参见 [故障排除指南](./README.md#troubleshooting)。
