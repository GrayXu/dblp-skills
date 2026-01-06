# DBLP Skill (no MCP server)

Single-skill repo for DBLP search, fuzzy title/author lookup, venue info, statistics, and BibTeX collection/export. Current version: 0.1.0.

## Layout

- `SKILL.md` — skill metadata & usage notes.
- `scripts/dblp_cli.py` — CLI entry point (executable).
- `refs.bib` — sample export (ignored by git).

## Install (Codex)

1. Clone: `git clone <this-repo> ~/dblp-skills`
2. Link/复制到 Codex skills 目录：`mkdir -p ~/.codex/skills && ln -s ~/dblp-skills ~/.codex/skills/dblp-cli`
3. 重启 Codex 会话，技能名 `dblp-cli`。

## Dependencies & Network

- Python 3.11+；`requests`。旧系统 pyopenssl 兼容问题已在脚本内处理。
- 需要访问 `https://dblp.org/`。

## Quickstart / 自测

```bash
./scripts/dblp_cli.py search --query "transformer and retrieval" --max-results 5
./scripts/dblp_cli.py add-bibtex --dblp-key conf/nips/VaswaniSPUJGKP17 --citation-key Vaswani2017
./scripts/dblp_cli.py export-bibtex --path /tmp/refs.bib
```
冒烟测试：
```bash
./scripts/dblp_cli.py search --query "test" --max-results 1
./scripts/dblp_cli.py add-bibtex --dblp-key conf/nips/VaswaniSPUJGKP17 --citation-key Vaswani2017
./scripts/dblp_cli.py export-bibtex --path /tmp/refs.bib
```
预期：第一条返回 JSON；导出生成 `/tmp/refs.bib` 并清空缓冲。

## State / Cache

BibTeX 缓存：`~/.codex/dblp-skill/state.json`，`export-bibtex` 后清空。删除该文件可重置。

## Packaging (optional)

可用 Codex 提供的 `package_skill.py` 打包：`python /path/to/scripts/package_skill.py ~/dblp-skills`，生成 `.skill` 后按 Codex 指引安装。
