# 技能（Skills）

技能是 Cursor 的「固定操作流程」——当你说某句话时，AI 会按预定步骤执行。

## 目录结构

每个技能是一个文件夹，里面必须有 `SKILL.md`：

```
skills/
└── write-readme/
    └── SKILL.md
```

## 如何添加技能

1. 在本目录下新建文件夹，例如 `skills/my-skill/`
2. 创建 `SKILL.md`，写明：
   - 什么时候触发这个技能
   - 要按什么步骤执行
   - 输出格式要求
3. 提交到 GitHub

## 如何在 Cursor 里使用

技能需要放到 Cursor 能识别的位置：

| 范围 | 路径 |
|------|------|
| 全局（所有项目） | `~/.cursor/skills/` |
| 仅当前项目 | 项目根目录 `.cursor/skills/` |

**推荐做法**：在本仓库写好技能，需要时复制到 `~/.cursor/skills/` 或具体项目的 `.cursor/skills/`。

## 示例

本仓库暂未内置技能。你可以在 Cursor 里创建一个技能后，把 `SKILL.md` 备份到这里。
