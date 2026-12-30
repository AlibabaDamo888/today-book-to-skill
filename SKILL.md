---
name: book-to-skill
description: "把一本书/一份文档（PDF、EPUB、DOCX、Markdown、TXT、HTML 等）拆成一个可用的技能：自动抽目录与正文→按章提炼→生成带适用场景的 SKILL.md 与参考资料，把书变成能随时查的方法。用户说「把这本书做成技能」时用。"
metadata:
  version: "today.1"
  today:
    category: reading
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# book-to-skill（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「把这本书变成技能」「读完想留下来能查的东西」
- **用**：把公司手册/长文档变成可用的操作指南
- **不用**：只要读书笔记（用拆书类技能）
- **不用**：扫描版 PDF 没有文字层（先 OCR）
- **不用**：整本受版权书公开发布（只供自己用）

## 怎么做

1. 把文件放进一个目录（或给路径）。先检查：`cd scripts && python3 -m book_to_skill --check`（看抽词器）与 `python3 scripts/extract.py --help`。
2. 抽文并按目录切章；逐章提炼「是什么、怎么做、什么时候用、易错点」。
3. 输出到该书的技能目录（SKILL.md + references）；自己核对一遍章节有没有漏。
4. 装到 `~/.today/skills/user/<书名>/` 即可日常调用。

## 规则

- 只做个人使用；不把整本书公开发布。
- 章节缺失要标出来，不补写。
- 放不回原文的话要能翻到原章节。
