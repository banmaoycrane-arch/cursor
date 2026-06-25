# MCP 工具配置

MCP（Model Context Protocol）让 Cursor 能连接外部工具，例如 GitHub、数据库、文档等。

## 文件说明

| 文件 | 作用 |
|------|------|
| `mcp.example.json` | 配置格式示例，不含真实密钥 |
| `mcp.json` | 你的真实配置（如含密钥，建议加入 `.gitignore`） |

## 如何使用

### 备份配置

1. 找到你电脑上的 MCP 配置文件：
   - **全局配置**：`~/.cursor/mcp.json`（Mac/Linux）或 `%USERPROFILE%\.cursor\mcp.json`（Windows）
   - **项目配置**：项目根目录下的 `.cursor/mcp.json`
2. 复制内容到本目录的 `mcp.json`（去掉 API Key 等敏感信息后再提交）

### 恢复到新电脑

1. 把 `mcp.json` 复制到 `~/.cursor/mcp.json`
2. 重启 Cursor，MCP 工具即可生效

## 安全提醒

- **不要把 API Key、Token 提交到公开仓库**
- 敏感信息用环境变量或 Cursor 的 Secrets 功能管理
- 公开仓库只提交 `mcp.example.json` 这类示例文件
