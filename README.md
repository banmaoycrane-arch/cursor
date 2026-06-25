# cursor — 我的 Cursor 配置库

这是我在 GitHub 上的 **Cursor 编辑器个人配置备份库**。

把常用的 AI 规则、技能、工具配置放在这里，可以：

- 在多台电脑之间**同步**同一套设置
- **备份**配置，换电脑或重装后不丢失
- 随时查看自己给 AI 定了哪些「规矩」

> 仓库地址：[github.com/banmaoycrane-arch/cursor](https://github.com/banmaoycrane-arch/cursor)

---

## 这个仓库里有什么？

```
cursor/
├── .cursor/
│   └── rules/              # 项目规则（AI 在这个项目里怎么干活）
│       └── general.mdc     # 示例：通用开发约定
├── user-rules/
│   └── user-rules.md       # 用户规则备份（全局，所有项目生效）
├── skills/
│   └── README.md           # 技能说明与存放指引
├── mcp/
│   ├── README.md           # MCP 工具配置说明
│   └── mcp.example.json    # MCP 配置示例（无真实密钥）
├── .gitignore              # 防止误提交敏感文件
├── LICENSE
└── README.md               # 本文件
```

---

## 三种配置，分别是什么？

Cursor 里和 AI 相关的设置分三层，容易搞混，用一张表说明：

| 类型 | 存在哪里 | 作用范围 | 本仓库对应目录 |
|------|----------|----------|----------------|
| **用户规则** User Rules | Cursor 设置里 | 所有项目都生效 | `user-rules/` |
| **项目规则** Project Rules | 项目里的 `.cursor/rules/` | 只在这个项目生效 | `.cursor/rules/` |
| **技能** Skills | `~/.cursor/skills/` 或项目内 | 固定流程，说一句话就按步骤做 | `skills/` |
| **MCP 工具** | `~/.cursor/mcp.json` | 连接 GitHub、数据库等外部服务 | `mcp/` |

---

## 怎么用？（新电脑 / 第一次设置）

### 第一步：下载这个仓库

```bash
git clone https://github.com/banmaoycrane-arch/cursor.git
cd cursor
```

### 第二步：恢复用户规则

1. 打开 `user-rules/user-rules.md`
2. 把内容复制到 Cursor → **Settings** → **Rules, Skills, Subagents** → **User Rules**
3. 保存

### 第三步：恢复 MCP 工具（如有）

1. 参考 `mcp/README.md`
2. 把配置复制到 `~/.cursor/mcp.json`
3. 重启 Cursor

### 第四步：恢复技能（如有）

1. 把 `skills/` 里的技能文件夹复制到 `~/.cursor/skills/`
2. 或在具体项目里复制到 `.cursor/skills/`

### 第五步：在具体项目里使用项目规则

把 `.cursor/rules/` 里的规则文件复制到你正在开发的项目根目录下的 `.cursor/rules/`，Cursor 会自动读取。

---

## 怎么备份？（改完配置之后）

| 你改了什么 | 怎么做 |
|------------|--------|
| User Rules | 复制 Cursor 里的内容 → 粘贴到 `user-rules/user-rules.md` → 提交 Git |
| 项目规则 | 直接在本仓库 `.cursor/rules/` 里编辑 → 提交 Git |
| 技能 | 把 `SKILL.md` 放到 `skills/某技能名/` → 提交 Git |
| MCP 配置 | 参考 `mcp/README.md`，**去掉密钥后**再提交 |

提交命令：

```bash
git add .
git commit -m "更新 Cursor 配置"
git push
```

---

## 关于「改 remote 地址」（可选）

### 这句话是什么意思？

你的仓库以前在 GitHub 上叫 **tudou**，后来改名为 **cursor**。

- **GitHub 网页上**：已经是 `cursor` 了
- **你电脑上的 Git**：可能还记着旧名字 `tudou`（旧网址）

「改 remote」= 告诉你电脑上的 Git：**以后请连新地址 `cursor`，别再用旧名字 `tudou`**。

### 需要改吗？

| 情况 | 要不要改 |
|------|----------|
| 能正常 `git push` / `git pull` | 不改也行（GitHub 会自动跳转） |
| 想避免以后混淆 | **建议改一下** |

### 怎么改？（复制粘贴即可）

```bash
git remote set-url origin https://github.com/banmaoycrane-arch/cursor.git
```

改完后可以用下面命令确认：

```bash
git remote -v
```

应该看到 `banmaoycrane-arch/cursor`，而不是 `tudou`。

---

## 和股票项目的关系

| 仓库 | 用途 | 要不要合并 |
|------|------|------------|
| **cursor**（本仓库） | Cursor 编辑器配置 | — |
| **daily_stock_analysis** | 股票智能分析程序 | **不要合并**，各管各的 |

股票项目如果需要专属规则，在它的仓库里单独放 `.cursor/rules/` 即可，不必和本配置库混在一起。

---

## 安全提醒

- 不要把 API Key、Token、密码提交到公开仓库
- `mcp/mcp.json` 已在 `.gitignore` 里，含密钥的文件不会被误提交
- 只提交 `mcp.example.json` 这类示例文件

---

## 更新记录

| 日期 | 内容 |
|------|------|
| 2026-06-05 | 搭建目录结构，编写使用说明 |
