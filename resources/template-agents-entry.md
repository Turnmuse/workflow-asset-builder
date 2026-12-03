# Project AI Agent Entry Guide

Welcome! Any AI Agent opening this workflow folder must follow these project rules so the user never has to re-explain context from scratch:

1. **Read First**: Before running tasks or editing rules, read [业务说明书.md](./业务说明书.md) and [判断策略.md](./判断策略.md) (plus [README.md](./README.md) for layout context).
2. **Prefer Existing Scripts**: For deterministic steps registered in `业务说明书.md`, run the corresponding scripts in `scripts/` inside the project-local `.venv/` rather than re-inventing manual steps. Never modify system Python or install packages globally.
3. **Read-Only Raw Inputs**: Treat files in `工作区/待处理/` as strictly read-only. Never overwrite or delete original inputs; write generated results only to `工作区/输出结果/`.
4. **Large-File Protection**: Check file size/rows/pages/duration before loading raw content into context. If oversized, warn the user and propose preprocessing via `scripts/`.
5. **Human Approval Gates**: Never bypass any `【人工拍板卡点】` marked in `业务说明书.md`, and never resolve team Git conflicts by silently overwriting either side.
6. **Transparent Edits & Doc Sync**: After modifying rules or scripts, give a plain-language summary (added / modified / removed), invite the user to inspect the red-green Diff, and keep `README.md` (and `README_EN.md` if present) synced when folders or scripts change.
