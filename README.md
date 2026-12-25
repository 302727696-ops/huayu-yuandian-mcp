# 华宇元典 MCP（Huayu Yuandian MCP）Antigravity 插件

面向 Antigravity 的 **华宇元典开放平台（OpenYuanDian）** MCP 与 Skill 插件包，开箱接入中国权威法律法规、司法案例文书检索与企业涉诉尽调能力。

## 功能概览

- **法律法规与司法解释检索**：支持语义检索、关键词检索与法条原文及效力核验。
- **司法案例与类案研究**：支持按案由、争议焦点、审级与年份检索裁判文书。
- **企业工商与涉诉尽调**：支持企业基础信息、涉诉统计与法律风险排查。
- **内置法律检索 Skill**：提供标准的工具发现、引用核验与尽调输出工作流，避免编造法条或案号。

## 目录结构

```text
huayu-yuandian-mcp/
├── plugin.json                        # Antigravity 插件清单
├── mcp_config.json                    # 华宇元典 MCP 服务配置（默认远程 Streamable HTTP）
├── assets/
│   └── logo.svg                       # 插件图标
└── skills/
    └── huayu-yuandian-mcp/
        └── SKILL.md                   # 华宇元典法律检索与尽调 Skill
```

## 快速安装与配置

### 1. 获取 API Key

前往 [华宇元典开放平台](https://open.chineselaw.com/) 注册或登录账号，在控制台申请专属的 `API Key`。

### 2. 安装到 Antigravity

将本仓库克隆或复制到 Antigravity 插件目录，例如：

- **默认全局目录（Windows）**：`%USERPROFILE%\.gemini\config\plugins\huayu-yuandian-mcp`
- **默认全局目录（macOS / Linux）**：`~/.gemini/config/plugins/huayu-yuandian-mcp`
- **自定义目录（如 D 盘）**：放到 `D:\antigravity-plugins\huayu-yuandian-mcp`，并在 `~/.gemini/config/plugins.json` 中注册 `D:/antigravity-plugins`

### 3. 填写 API Key 并启用插件

打开 Antigravity 的 **Plugins / Customizations** 页面，找到 **华宇元典 MCP**，在配置表单中填入 `YUANDIAN_API_KEY` 并启用插件即可使用。

> 默认采用远程 Streamable HTTP 方式连接 `https://open.chineselaw.com/mcp`，无需在本地安装 Node.js。

## 可选：切换为本地 Stdio 模式（Node.js 20+）

如果希望通过官方 npm 包在本地运行 Stdio 模式（适合长耗时查询或绕过远程流式超时），在确保已安装 **Node.js 20+** 后，可将 `mcp_config.json` 修改为：

```json
{
  "mcpServers": {
    "huayu-yuandian-mcp": {
      "command": "npx",
      "args": ["-y", "yuandian-mcp-server"],
      "env": {
        "YUANDIAN_API_KEY": "${YUANDIAN_API_KEY}"
      },
      "variables": [
        {
          "name": "YUANDIAN_API_KEY",
          "title": "华宇元典 API Key",
          "description": "在华宇元典开放平台 (https://open.chineselaw.com/) 注册并申请的 API Key。"
        }
      ]
    }
  }
}
```

## 相关参考

- [华宇元典开放平台](https://open.chineselaw.com/)
- [官方 MCP Server 仓库 (`yuandian-ailaw/yuandian-mcp-server`)](https://github.com/yuandian-ailaw/yuandian-mcp-server)
- [中国法律智能体适配框架 (`yuandian-ailaw/Agent-for-legal-cn`)](https://github.com/yuandian-ailaw/Agent-for-legal-cn)
