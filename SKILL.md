---
name: dblp-cli
description: Local DBLP helper without MCP; use to search DBLP, fuzzy title/author queries, venue lookup, BibTeX collection/export, and stats via the bundled CLI script instead of running an MCP server.
---

# 使用说明

- 适用场景：需要查询 DBLP、模糊标题/作者检索、获取 venue 信息、收集 BibTeX 并导出 `.bib`，且不想启用 MCP 服务器。
- 入口脚本：`scripts/dblp_cli.py`（已可执行）。依赖 `requests`；运行时需要网络访问 `https://dblp.org/`。
- 状态存储：BibTeX 收集状态保存在 `~/.codex/dblp-skill/state.json`，`export-bibtex` 后会清空。

## 常用命令

```bash
# 布尔检索
scripts/dblp_cli.py search --query "transformer and retrieval" --max-results 5 --year-from 2018 --venue-filter iclr

# 模糊标题
scripts/dblp_cli.py fuzzy --title "attention is all you need" --similarity-threshold 0.6 --max-results 5 --include-bibtex

# 作者检索（模糊匹配）
scripts/dblp_cli.py author --name "Geoffrey Hinton" --similarity-threshold 0.7 --max-results 10

# venue 信息
scripts/dblp_cli.py venue --name ICLR

# 统计（从 JSON 输入）
scripts/dblp_cli.py stats --input results.json   # 或 --input -

# BibTeX 收集与导出
scripts/dblp_cli.py add-bibtex --dblp-key conf/nips/VaswaniSPUJGKP17 --citation-key Vaswani2017
scripts/dblp_cli.py export-bibtex --path /tmp/refs.bib
```

## 参数要点

- `search` 支持 `--year-from/--year-to` 与 `--venue-filter`，`--include-bibtex` 可直接返回 BibTeX。
- `fuzzy`/`author` 的 `--similarity-threshold` 取值 0–1，越高越严格。
- `stats` 需要一个包含 `title/authors/venue/year` 等字段的数组；支持从 stdin 读取（`--input -`）。
- `add-bibtex` 会自动去掉 `.bib` 后缀或 `dblp.org/rec/` 前缀，再用自定义 `citation-key` 覆盖；重复 key 会覆盖旧值。
- `export-bibtex` 自动补 `.bib` 后缀并创建父目录，导出后清空收集状态。

## 使用建议

- 先用 `search` 或 `fuzzy` 获得 `dblp_key`，立即用 `add-bibtex` 写入缓冲，最后一次性 `export-bibtex`。
- 查询可加作者/年份提升命中率，例如 `--query "attention vaswani 2017"`。
- DBLP 可能有速率限制，保持合理的请求频率。
