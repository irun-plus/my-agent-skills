---
name: safe-word-delivery
description: Reliable Word (.docx) creation, expansion, formatting, and urgent delivery workflow that prevents timeouts, upfront batch diagramming, and unrequested Google Drive/Gmail lookups. Use whenever the user asks to create, expand, revise, format, or urgently deliver a Word document (.docx), technical report, proposal, or long document (such as 扩写, 扩充页数, 生成Word, 改格式, 立马给我, 我的word呢), or references a file not uploaded in the current conversation.
---

# safe-word-delivery

## Summary

确保所有 Word (.docx) 生成、扩写、改格式与紧急交付任务都能稳定、快速输出可下载实体文件，彻底避免因跨窗口擅自搜索 Google Drive 报错、前置批量画图耗尽配额或单次长脚本超时导致的卡死。

## When to Use

- 用户要求生成、扩写、改格式或修订 Word (.docx) 文档，尤其是超过 10 页或要求扩充到 20-40 页的长文档。
- 用户明确表示时间紧急、催促交付文件（如“急事”“立马给我”“我的 word 呢”）。
- 用户在当前对话中提及了某个原文件或历史交付物，但该文件并未上传到当前窗口。

## Steps

### 1. 先检查文件是否在当前窗口（严禁擅自调云盘）

不同对话窗口相互隔离，且用户未开启 Google Workspace 联动设置。自动调用云盘会直接触发权限报错并打断流程。

- 开始执行前，先确认原文件或所需资料是否已在当前对话中提供。
- 如果缺少原文件，绝对不要自动搜索或调用 Google Drive、Gmail 等 Workspace 工具。
- 第一时间直接告知用户当前窗口缺少原文件，请用户直接上传文件或粘贴核心内容。

### 2. 长文档强制分批写入，每轮必出实体 .docx

试图在单个脚本内一次性写完二三十页正文并排版，极易击穿单次代码执行时间与输出上限，导致界面无限转圈卡死。

- 当目标文档超过 10 页（如扩写至 20-40 页）时，严禁单次脚本硬撑写完。
- 主动将任务拆分为 2-3 轮顺序执行：第一轮先完成前半部分正文与结构化表格，立刻打包输出可下载的 `v1.docx`；后续轮次直接在上一版 `.docx` 基础上追加后半部分并输出 `v2.docx` / 终版。
- 每一轮执行都必须控制在短时间内完成，并交付真实可下载的 `.docx` 文件，确保用户随时手里有保底版本。

### 3. 正文与画图严格解耦（严禁前置批量画图）

在写正文之前先用代码批量绘制多张工程图或统计图，会迅速耗光执行配额，导致根本走不到打包 Word 的步骤。

- 默认不主动批量画图，优先用扎实的正文和结构化表格满足页数与交付要求。
- 仅在用户明确要求配图时才绘制，且必须放在正文 `.docx` 定稿交付之后的独立轮次中执行。
- 独立补图轮次中，单次最多绘制并嵌入 1-2 张图，避免渲染超时。

### 4. 急单与催交时的快速兜底响应

用户催促文件时，若重新从头起草超长技术规范脚本，只会再次陷入超时死循环。

- 遇到紧急截止时间或用户催交文件时，优先保证快速交付：先将当前已完成或可快速生成的正文与表格直接打包为干净、无修订痕迹（除非明确要求开启修订）的 `.docx` 文件输出。
- 拿到保底文件后，再与用户确认是否继续追加章节或补充图表。

## Gotchas

- 不要假设新对话窗口能访问旧对话中的附件，先核对当前窗口上下文再行动。
- 不要在一次代码执行中同时堆砌“长文扩写 + 批量画图 + 复杂排版”，拆步执行比赌单次成功快得多，也稳得多。
- 避免在 Word 正文中遗留未核实的占位提示语；如需提醒缺失信息，在回复中简要列出或按要求使用批注处理。
