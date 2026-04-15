# MCP 服务器文档

## 概述

本目录包含增强 Claude Code 能力的四个核心模型上下文协议（Model Context Protocol, MCP）服务器的综合文档。

---

## 可用服务器

| 服务器 | 用途 | 主要功能 | 文档 |
|--------|---------|--------------|---------------|
| **Serena** | 语义代码智能 | • 多语言支持（15+）<br>• 符号级导航<br>• 项目索引<br>• 上下文感知编辑 | [serena.md](./serena.md) |
| **Sequential Thinking** | 高级推理 | • 问题分解<br>• 多步骤规划<br>• 结构化分析<br>• 决策支持 | [sequential-thinking.md](./sequential-thinking.md) |
| **Memory** | 持久化上下文 | • 跨会话记忆<br>• 项目偏好设置<br>• 历史上下文<br>• 知识保留 | [memory.md](./memory.md) |
| **Playwright** | 浏览器自动化 | • 网页抓取<br>• 自动化测试<br>• 截图捕获<br>• 设备模拟 | [playwright.md](./playwright.md) |

---

## 服务器对比

### 按使用场景

#### 代码开发
- **Serena**：深度代码库理解和导航
- **Sequential Thinking**：规划复杂实现
- **Memory**：记住项目模式和偏好设置

#### Web 自动化
- **Playwright**：浏览器控制和测试
- **Memory**：存储认证和工作流偏好

#### 研究与分析
- **Serena**：分析代码结构和依赖关系
- **Sequential Thinking**：分解复杂问题
- **Playwright**：收集网页数据

---

## 服务器协同效应

### 强大组合

**1. Serena + Sequential Thinking**
```
使用场景：复杂重构项目
- Sequential Thinking 分解方法
- Serena 智能导航和修改代码
```

**2. Memory + 所有服务器**
```
使用场景：增强上下文感知
- Memory 存储项目约定
- 其他服务器利用这些知识
```

**3. Playwright + Memory**
```
使用场景：自动化测试工作流
- Playwright 执行浏览器自动化
- Memory 记住测试模式和凭据
```

**4. 四者结合**
```
使用场景：全栈开发
- Serena 提供后端代码智能
- Playwright 用于前端测试
- Sequential Thinking 负责规划
- Memory 保存项目知识
```

---

## 入门指南

### 前置条件

在安装 MCP 服务器之前，请确保已安装以下工具：

| 工具 | 需求方 | 安装 |
|------|-------------|--------------|
| **Node.js & npx** | Sequential Thinking, Memory, Playwright | [nodejs.org](https://nodejs.org/) |
| **uv & uvx** | Serena | [安装 uv](https://docs.astral.sh/uv/getting-started/installation/) |
| **Claude Code CLI** | 所有服务器 | [Claude 文档](https://docs.claude.com/en/docs/claude-code) |

#### 验证前置条件

运行以下命令检查安装：

```bash
node --version
npx --version
uv --version
uvx --version
claude --version
```

> **注意：** 所有命令都应返回版本号。如果任何命令失败，请安装缺失的前置条件。

---

## MCP 注册表与生态系统（2026）

### 官方 MCP 注册表

**[MCP 注册表](https://registry.modelcontextprotocol.io/)** 现已上线（2025 年 9 月推出），提供用于发现 MCP 服务器的集中目录。

**功能：**
- 🔍 浏览数百个官方和社区服务器
- 📦 一键安装说明
- 📚 每个服务器的综合文档
- ✅ 质量验证列表
- 🔐 支持公共和私有子注册表

**发现新服务器：**
1. 访问 https://registry.modelcontextprotocol.io/
2. 按类别搜索（代码、数据库、浏览器、AI 等）
3. 复制 Claude Code CLI 的安装命令
4. 使用 `claude mcp add` 安装

**热门服务器类别：**
- **代码智能**：Serena、GitHub、GitLab 集成
- **数据库**：PostgreSQL、SQLite、MongoDB 服务器
- **浏览器自动化**：Playwright、Puppeteer
- **AI 与机器学习**：Sequential Thinking、Memory、各种 AI 工具集成
- **API 与服务**：REST 客户端、GraphQL、认证服务器

### 最新 MCP 协议特性（2026）

**新功能：**
- **MCP 应用**：来自服务器的交互式 UI 组件
- **OAuth 支持**：内置客户端凭据认证
- **异步操作**：非阻塞服务器操作
- **服务器发现**：`.well-known` URL 自动发现
- **性能改进**：无状态架构，更好的扩展性

### Agentic AI 基金会

MCP 现在由 **Agentic AI Foundation**（Linux 基金会）维护，确保：
- 开放治理和社区驱动开发
- 供应商中立标准化
- 长期可持续性

---

### 安装

MCP 服务器可以按两种范围安装：
- **全局（`-s user`）**：在所有项目中可用（推荐日常使用）
- **本地（`-s local`）**：特定项目安装（对测试很有用）

#### 全局安装（推荐）

全局安装服务器以在所有项目中使用：

```bash
# Serena - 语义代码智能
claude mcp add serena -s user -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server

# Sequential Thinking - 逐步推理
claude mcp add sequential-thinking -s user -- npx -y @modelcontextprotocol/server-sequential-thinking

# Memory - 跨会话持久化上下文
claude mcp add memory -s user -- npx -y @modelcontextprotocol/server-memory

# Playwright - 浏览器自动化
claude mcp add playwright -s user -- npx -y @playwright/mcp@latest
```

#### 本地安装（特定项目）

仅为特定项目安装服务器：

```bash
# Serena
claude mcp add serena -s local -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server

# Sequential Thinking
claude mcp add sequential-thinking -s local -- npx -y @modelcontextprotocol/server-sequential-thinking

# Memory
claude mcp add memory -s local -- npx -y @modelcontextprotocol/server-memory

# Playwright
claude mcp add playwright -s local -- npx -y @playwright/mcp@latest
```

#### 验证安装

安装 MCP 服务器后，验证它们已连接：

```bash
claude mcp list
```

**预期输出：**

```
Checking MCP server health...
sequential-thinking: ✓ Connected
serena: ✓ Connected
memory: ✓ Connected
playwright: ✓ Connected
```

> **提示：** 如果服务器显示断开连接，请尝试删除并重新安装，或参见 [故障排除部分](#troubleshooting)。

### 服务器特定文档

- **[Serena](./serena.md)** - 适用于代码密集型项目
- **[Sequential Thinking](./sequential-thinking.md)** - 适用于复杂问题解决
- **[Memory](./memory.md)** - 适用于持久化项目知识
- **[Playwright](./playwright.md)** - 适用于 Web 自动化需求

---

## 安装范围

### 全局（`-s user`）
- 在所有项目中可用
- 推荐日常使用
- 一次安装，全域访问

### 本地（`-s local`）
- 特定项目配置
- 对测试很有用
- 与其他项目隔离

---

## 故障排除

MCP 服务器安装或连接遇到问题？本节涵盖常见问题及其解决方案。

### 一般故障排除

#### 1️⃣ 服务器显示"连接失败"

**步骤 1：验证前置条件**

```bash
node --version
npx --version
uv --version
uvx --version
```

所有命令都应返回版本号。安装任何缺失的前置条件。

**步骤 2：删除并重新安装服务器**

```bash
claude mcp remove <server-name> -s user
claude mcp add <server-name> -s user -- <command>
```

**步骤 3：检查配置文件**

检查 `~/.claude.json`（macOS/Linux）或 `%USERPROFILE%\.claude.json`（Windows）是否有语法错误。

**步骤 4：重启 Claude Code**

```bash
claude
```

#### 2️⃣ "Command not found" 错误

| 错误 | 解决方案 |
|-------|----------|
| `npx not found` | 从 [nodejs.org](https://nodejs.org/) 安装 Node.js |
| `uvx not found` | 从 [docs.astral.sh](https://docs.astral.sh/uv/getting-started/installation/) 安装 uv |
| `claude not found` | 从 [docs.claude.com](https://docs.claude.com/en/docs/claude-code) 安装 Claude Code CLI |

---

### Serena 特定问题

#### 3️⃣ Serena 连接失败

**验证 uv 安装**

```bash
uv --version
uvx --version
```

**直接测试 Serena**

```bash
uvx --from git+https://github.com/oraios/serena serena --help
```

**常见问题**

| 问题 | 解决方案 |
|-------|----------|
| 目录权限错误 | 检查读写权限，特别是在 Windows/WSL 上 |
| 项目路径不正确 | 验证 `--project` 路径是绝对路径且存在 |
| 索引失败 | 确保项目包含有效的源文件 |

**重新安装 Serena**

```bash
claude mcp remove serena -s user
claude mcp add serena -s user -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server
```

---

### Playwright 特定问题

#### 4️⃣ Playwright 连接失败

**验证 Node.js**

```bash
node --version
npx --version
```

**直接测试 Playwright**

```bash
npx @playwright/mcp@latest --help
```

**安装缺失的浏览器二进制文件**

```bash
npx playwright install chromium
npx playwright install firefox
npx playwright install webkit
```

**常见问题**

| 问题 | 解决方案 |
|-------|----------|
| 端口冲突 | 检查是否有其他进程正在使用该端口 |
| 浏览器不可见 | 删除 `--headless` 标志或检查显示设置 |
| Chrome 未安装（Windows）| 手动安装 Google Chrome |
| 超时错误 | 在配置中增加超时时间或检查网络 |

**重新安装 Playwright**

```bash
claude mcp remove playwright -s user
claude mcp add playwright -s user -- npx -y @playwright/mcp@latest
```

---

### Sequential Thinking 与 Memory 问题

#### 5️⃣ Sequential Thinking / Memory 失败

两个服务器都需要 Node.js 和 `npx`。如果它们连接失败：

**验证前置条件**

```bash
node --version
npx --version
```

**直接测试服务器**

```bash
# Sequential Thinking
npx -y @modelcontextprotocol/server-sequential-thinking --help

# Memory
npx -y @modelcontextprotocol/server-memory --help
```

**重新安装服务器**

```bash
# Sequential Thinking
claude mcp remove sequential-thinking -s user
claude mcp add sequential-thinking -s user -- npx -y @modelcontextprotocol/server-sequential-thinking

# Memory
claude mcp remove memory -s user
claude mcp add memory -s user -- npx -y @modelcontextprotocol/server-memory
```

---

### 完全重新安装

#### 6️⃣ 完整服务器重新安装

如果服务器反复失败，执行完整重新安装：

```bash
# 从两个范围移除
claude mcp remove <server-name> -s local
claude mcp remove <server-name> -s user

# 重新全局安装
claude mcp add <server-name> -s user -- <command>
```

---

### 验证

#### 7️⃣ 验证所有服务器

故障排除后，始终验证服务器状态：

```bash
claude mcp list
```

预期输出：

```
Checking MCP server health...
sequential-thinking: ✓ Connected
serena: ✓ Connected
memory: ✓ Connected
playwright: ✓ Connected
```

---

### 重要提示

- **重启 Claude Code** 配置更改后
- **每个服务器优先选择一个范围**：组合全局和本地安装可能导致冲突
- **查看日志** 在 `~/.claude/logs/` 获取详细错误消息
- **定期更新**：对 npm 包使用 `@latest` 获取最新版本

---

### 仍然遇到问题？

如果问题仍然存在：
1. 检查 [Claude Code GitHub Issues](https://github.com/anthropics/claude-code/issues)
2. 查阅服务器特定文档（链接见下文）
3. 确保所有前置条件都正确安装
4. 尝试重新安装 Claude Code CLI 本身

---

## 附加资源

- [主 README](../README.md) - 完整 Claude Code 指南
