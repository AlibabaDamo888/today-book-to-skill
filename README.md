# today-book-to-skill

```yaml
skill: book-to-skill
repo: https://github.com/AlibabaDamo888/today-book-to-skill
for: Today (todayai.cn) local skill
category: reading
what: "把一本书/一份文档（PDF、EPUB、DOCX、Markdown、TXT、HTML 等）拆成一个可用的技能：自动抽目录与正文→按章提炼→生成带适用场景的 SKILL.md 与参考资料，把书变成能随时查的方法。"
use_when:
  - "「把这本书变成技能」「读完想留下来能查的东西」"
  - "把公司手册/长文档变成可用的操作指南"
not_for:
  - "只要读书笔记（用拆书类技能）"
  - "扫描版 PDF 没有文字层（先 OCR）"
  - "整本受版权书公开发布（只供自己用）"
triggers:
  - "把这本书做成技能"
  - "把 PDF 变成技能"
  - "这本书蒸馏一下"
skill_path: ~/.today/skills/user/book-to-skill/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-book-to-skill.git ~/.today/skills/user/book-to-skill
commands:
  - "读 references/upstream-skill.md 的完整流程（virgiliojr94/book-to-skill）"
input: "一个文档（PDF/EPUB/DOCX/HTML/MD/TXT 等）"
output: "一个可用的技能目录（SKILL.md + references/）"
runtime: "Python 3.9+（book_to_skill 包 + scripts/extract.py）；本机 python3 可用；PDF/EPUB 解析可选依赖见上游 pyproject"
upstream: https://github.com/virgiliojr94/book-to-skill
upstream_stars: "41,160"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill)（2026-12-28：41,160 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-book-to-skill.git ~/.today/skills/user/book-to-skill
```

说「把 /path/to/book.pdf 做成技能」。

## 实测（2026-12-28，Today Linux 沙箱）

`cd scripts && python3 -m book_to_skill --help` 与 `python3 scripts/extract.py --help` 实测可用；`--check` 可查已装解析器；未跑过整套转换（需一本书和可选解析库）。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/extract.py
scripts/book_to_skill/__init__.py
scripts/book_to_skill/__main__.py
scripts/book_to_skill/cli.py
scripts/book_to_skill/config.py
scripts/book_to_skill/dependencies.py
scripts/book_to_skill/exceptions.py
scripts/book_to_skill/pdf_inspector_integration.py
scripts/book_to_skill/sanitize.py
scripts/book_to_skill/utils.py
scripts/book_to_skill/parsers/__init__.py
scripts/book_to_skill/parsers/calibre.py
scripts/book_to_skill/parsers/docx.py
scripts/book_to_skill/parsers/epub.py
scripts/book_to_skill/parsers/html.py
scripts/book_to_skill/parsers/pdf.py
scripts/book_to_skill/parsers/rtf.py
scripts/book_to_skill/parsers/text.py
scripts/book_to_skill/remote/__init__.py
scripts/book_to_skill/remote/checkpoint.py
scripts/book_to_skill/remote/coverage.py
scripts/book_to_skill/remote/discovery.py
scripts/book_to_skill/remote/policy.py
scripts/book_to_skill/remote/provenance.py
scripts/book_to_skill/remote/reader.py
scripts/references/search-and-read.md
```

## 致谢

- 上游：[virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill)

## 许可证

MIT，见 `LICENSE`。
