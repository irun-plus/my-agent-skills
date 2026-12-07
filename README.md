<div align="center">

# my-agent-skills

**两个实用的单文件 Agent Skill —— 纯 Markdown，放进仓库即可开源分享**

![license](https://img.shields.io/badge/license-MIT-orange)
![format](https://img.shields.io/badge/format-SKILL.md-blue)
![status](https://img.shields.io/badge/status-ready-success)

</div>

---

## 这是什么 / What is this

仓库里收录了两个按通用 **Agent Skills (`SKILL.md`) 规范**编写的单文件技能。它们没有复杂的插件框架——就是一个文件夹加一个 `SKILL.md`，放进支持该标准的 AI Agent 工具即可复用，也能直接开源分享。

Two single-file Agent Skills written to the common **`SKILL.md`** spec. No plugin framework needed — just a folder with a `SKILL.md`, reusable by any AI Agent tool that supports the standard.

| Skill | 解决什么 / What it solves |
|-------|---------------------------|
| [`safe-word-delivery`](skills/safe-word-delivery/SKILL.md) | Word 长文档生成超时、催交卡死、擅自查云盘报错 / Word timeouts, batch-diagramming waste, unrequested Drive lookups |
| [`repo-archive-reader`](skills/repo-archive-reader/SKILL.md) | 大压缩包上传超限打不开、代码仓库审查无章法 / Oversized `.zip` ingestion failures, unstructured repo audits |

## 目录结构 / Structure

```text
my-agent-skills/
├── README.md
├── LICENSE
└── skills/
    ├── safe-word-delivery/
    │   └── SKILL.md
    └── repo-archive-reader/
        └── SKILL.md
```

## 每个 Skill 的结构 / Anatomy

`SKILL.md` 分两段：

1. **YAML Frontmatter**（顶部）：`name` + `description`。AI 平时只读这段，所以 `description` 写清触发场景和关键词，防止漏触发/乱触发。
2. **Markdown 正文**（触发后才加载）：`Summary → When to Use → Steps → Gotchas` 四段，写清每一步"为什么这么做"，并提前封死常见报错与越权行为。

这样既省上下文 Token，又能把幻觉和踩坑点前置拦截。

## 安装 / Install

把 `skills/` 下对应的技能文件夹整个复制到你的 Agent 工具目录：

- WorkBuddy：`~/.workbuddy/skills/`（Windows：`C:\Users\你的用户名\.workbuddy\skills\`）
- 其他支持 `SKILL.md` 的工具：参照其技能目录约定

Copy the skill folder into your Agent tool's skills directory (e.g. `~/.workbuddy/skills/`).

## 触发例句 / Example prompts

**safe-word-delivery**
- "把这份报告扩写到 30 页，生成 Word"
- "急事，立马给我 word 文档"
- "我上次那个 word 呢"（文件未上传时，Skill 会先要文件而不是乱查云盘）

**repo-archive-reader**
- "帮我看看这个 zip 仓库的架构"
- "这个压缩包打不开，怎么办"
- "审查一下这个项目的依赖和环境要求"

## 许可 / License

MIT —— 自由使用、修改、分享。
