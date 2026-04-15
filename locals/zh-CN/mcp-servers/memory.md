# Memory MCP 服务器

## 概述

**Memory** 服务器允许 Claude Code **在多个会话之间存储和检索信息**，提供持久化上下文、记住项目细节并维护用户偏好。

---

## 安装

### 1️⃣ 全局安装（推荐）

全局安装 Memory 以实现跨项目持久化：

```bash
claude mcp add memory -s user -- npx -y @modelcontextprotocol/server-memory
```

### 本地安装（特定项目）

用于特定项目的内存存储：

```bash
claude mcp add memory -s local -- npx -y @modelcontextprotocol/server-memory
```

---

## 使用方法

### 2️⃣ 在 Claude Code 中使用 Memory

安装后，Memory 会自动存储和检索来自您会话的上下文。

#### 示例：存储信息

```
"记住当前项目使用 TypeScript"
```

Claude 会存储此信息供将来参考。

#### 示例：检索信息

在同一会话或新会话的后续：

```
"当前项目使用什么编程语言？"
```

Claude 回应：

```
"TypeScript"
```

---

## 功能特性

- **持久化上下文**：信息在会话之间持续存在
- **项目特定笔记**：记住项目细节、约定和偏好
- **用户偏好**：存储个人偏好和工作流习惯
- **无缝集成**：自动与 Claude Code 配合工作
- **跨会话记忆**：从先前对话中回忆信息

---

## 使用场景

- 记住项目特定的编码约定
- 存储常用命令或配置
- 维护有关正在进行任务的上下文
- 跟踪先前会话中做出的决策
- 记住团队偏好和指南

---

## 与其他服务器集成

Memory 与其他 MCP 服务器无缝协作：

- **与 Serena**：将持久化记忆与语义代码理解相结合
- **与 Sequential Thinking**：使用历史项目上下文增强推理能力
- **与 Playwright**：记住浏览器自动化偏好和配置

> **提示：** 全局安装启用跨所有项目共享记忆，而本地安装保持项目记忆分离。

---

## 验证

验证 Memory 已连接：

```bash
claude mcp list
```

预期输出：

```
memory: npx -y @modelcontextprotocol/server-memory - ✓ Connected
```

---

## 最佳实践

- 使用**全局安装**获取跨项目记忆和用户偏好
- 使用**本地安装**获取项目特定的隔离记忆
- 定期测试记忆召回以确保正常运行
- 与 Serena 结合使用以增强项目感知上下文

---

## 故障排除

如果 Memory 连接失败：
1. 验证 Node.js 已安装：`node --version`
2. 检查 `npx` 可用性：`npx --version`
3. 删除并重新安装：
   ```bash
   claude mcp remove memory -s user
   claude mcp add memory -s user -- npx -y @modelcontextprotocol/server-memory
   ```

更多帮助，请参见 [故障排除指南](./README.md#troubleshooting)。
