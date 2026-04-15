# Playwright MCP 服务器

## 概述

**Playwright** 服务器为 Claude Code 提供**浏览器自动化能力**，支持网页交互、抓取、测试和基于结构化可访问性的导航。

---

## 安装

### 1️⃣ 基础安装

#### 全局安装（推荐）

```bash
claude mcp add playwright -s user -- npx -y @playwright/mcp@latest
```

#### 本地安装（特定项目）

```bash
claude mcp add playwright -s local -- npx -y @playwright/mcp@latest
```

---

## 高级配置

### 2️⃣ 配置选项

#### 指定浏览器类型

```bash
claude mcp add playwright -s user -- npx -y @playwright/mcp@latest --browser chrome
```

可用浏览器：`chrome`、`firefox`、`webkit`、`msedge`

#### 启用无头模式

```bash
claude mcp add playwright -s user -- npx -y @playwright/mcp@latest --headless
```

> **注意：** 无头模式在没有可见窗口的情况下运行浏览器。

#### 阻止特定来源

```bash
claude mcp add playwright -s user -- npx -y @playwright/mcp@latest --blocked-origins "https://ads.example.com;https://tracking.example.com"
```

使用分号 (`;`) 分隔多个来源。

#### 模拟特定设备

```bash
claude mcp add playwright -s user -- npx -y @playwright/mcp@latest --device "iPhone 15"
```

---

## 配置文件

### 3️⃣ 使用 JSON 配置

对于复杂设置，使用配置文件：

#### 创建 `playwright-mcp-config.json`

```json
{
  "browser": {
    "browserName": "chromium",
    "isolated": true,
    "launchOptions": {
      "headless": false,
      "channel": "chrome"
    }
  }
}
```

#### 使用配置安装

```bash
claude mcp add playwright -s user -- npx -y @playwright/mcp@latest --config /path/to/playwright-mcp-config.json
```

---

## 使用方法

### 4️⃣ 在 Claude Code 中使用 Playwright

#### 打开浏览器

在 Claude 会话中：

```
"Use playwright mcp to open a browser to example.com"
```

**行为：**
- Playwright 默认使用**可访问性树**（快速、轻量）
- Claude 可以控制可见的浏览器窗口
- **手动认证**：通过浏览器登录；Cookie 在会话中持续存在

#### 查看可用工具

在 Claude 中输入：

```
/mcp
```

然后选择 **playwright** 查看可用工具：

| 工具                      | 描述            |     |
| ----------------------- | ------------- | --- |
| `playwright_navigate`   | 导航到 URL       |     |
| `playwright_screenshot` | 捕获截图          |     |
| `playwright_click`      | 点击元素          |     |
| `playwright_fill`       | 填充表单字段        |     |
| `playwright_evaluate`   | 执行 JavaScript |     |
| `playwright_scroll`     | 滚动页面内容        |     |
| `playwright_select`     | 选择下拉选项        |     |

---

## 功能特性

- **可访问性优先导航**：使用可访问性树进行快速、结构化交互
- **浏览器自动化**：自动化点击、表单填充和导航
- **网页抓取**：以编程方式从网站提取数据
- **截图捕获**：为文档或调试拍摄截图
- **JavaScript 执行**：在浏览器上下文中运行自定义脚本
- **设备模拟**：在不同设备和屏幕尺寸上测试
- **来源阻止**：阻止广告、追踪器或不需要的域

---

## 验证

验证 Playwright 已连接：

```bash
claude mcp list
```

预期输出：

```
playwright: npx -y @playwright/mcp@latest - ✓ Connected
```

---

## 最佳实践

- 使用**全局安装**在跨项目中获得一致访问
- 为无 GUI 的自动化测试启用**无头模式**
- 使用**设备模拟**进行响应式测试
- 阻止**追踪域**以加快页面加载
- 通过 **JSON 文件**配置用于复杂、可复用的设置

---

## 使用场景

- 自动化网页抓取进行数据收集
- Web 应用程序的跨浏览器测试
- 为文档生成截图
- 测试工作流的表单自动化
- 使用可访问性树进行可访问性测试
- 用于研究或分析的网页数据提取

---

## 故障排除

如果 Playwright 连接失败：

1. **验证 Node.js 安装：**
   ```bash
   node --version
   npx --version
   ```

2. **直接测试 Playwright：**
   ```bash
   npx @playwright/mcp@latest --help
   ```

3. **安装缺失的浏览器二进制文件：**
   ```bash
   npx playwright install chromium
   ```

4. **检查端口冲突**或防火墙问题

5. **在 Windows 上**，确保已安装 Google Chrome

6. **验证无头设置**：如果浏览器不可见，确保未设置 `--headless`

更多帮助，请参见 [故障排除指南](./README.md#troubleshooting)。
