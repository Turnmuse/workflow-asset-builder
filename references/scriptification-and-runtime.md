# Scriptification & Zero-Pollution Runtime Isolation Protocol

Core principle: **Rules belong in Markdown (`业务说明书.md` / `判断策略.md`), deterministic mechanics belong in local scripts (`scripts/`).** Never make an AI re-invent the same file conversion, table merge, or compression logic on every run.

---

## 1. Decision Matrix: Local Script vs. AI Judgment

| Task Characteristic | Put in `scripts/` (Local Code) | Keep for AI (`业务说明书.md` / `判断策略.md`) |
| :--- | :--- | :--- |
| File batch renaming, folder sorting, format conversion (`.xlsx` ↔ `.csv`, `.docx` → `.md`) | **Yes** (100% deterministic, zero token cost) | No |
| Large table filtering, deduplication, VLOOKUP-style joins, numeric aggregation | **Yes** (accurate, handles 100k+ rows cleanly) | Only read the compact summary output |
| PDF splitting/merging, page counting, text extraction | **Yes** | Summarize/analyze extracted chunks |
| Image resizing/compression, video/audio trimming & transcoding | **Yes** | Inspect keyframes/transcripts only |
| Scraping fixed-structure pages or calling stable local/HTTP APIs | **Yes** | Handle unexpected layout changes or interpret content |
| Semantic classification, tone rewriting, anomaly explanation, qualitative synthesis | No | **Yes** (AI's true strength) |

### Recommended Hybrid Cost-Saving Pattern
Design workflows as a 3-stage pipeline whenever data is bulky:
1. **`scripts/` Preprocess**: Clean, filter, compress, or compute summary stats locally → outputs a compact intermediate summary.
2. **AI Analyze & Judge**: AI reads only the compact summary + `判断策略.md` → produces structured decisions or draft prose.
3. **`scripts/` Render**: Script writes the final formatted Excel/Word/HTML report into `工作区/输出结果/` (never overwriting raw inputs).

---

## 2. Runtime & Environment Safety Red Lines (Python Primary)

Many office beginners have zero development setup — or have an old system Python that OS utilities or other apps depend on. **Breaking their machine is unacceptable.**

### Absolute Prohibitions
- **NEVER** uninstall, overwrite, or modify system Python (`/usr/bin/python3`, system `PATH` shims, etc.).
- **NEVER** run global `pip install ...` (or `pip3 install --break-system-packages`) outside an isolated project `.venv/`.
- **NEVER** create `.venv/` inside a low-space Windows `C:` drive or macOS iCloud-synced folder without checking [boundary-and-triage.md](./boundary-and-triage.md) first.

### Detection & Reuse Priority Order

Run a lightweight, read-only probe before proposing any installation:
1. **Project-local `.venv/` exists?** → Reuse it directly.
2. **Safe environment/version manager installed (`uv`, `pyenv`, `conda`, `mise`)?** → Prefer `uv` (fast, manages isolated Python versions + `.venv/` without touching system Python).
3. **Acceptable system Python (`>= 3.9` with `venv` module) exists?** → Use it **strictly** to create a project-local `.venv/` (`python -m venv .venv`), then install packages only inside `.venv/`.

### Explicit Consent Gate Before Installing Anything

If **any** of the following is true:
- No Python is installed, or installed Python is too old (`< 3.9`) / lacks `venv` (`python3-venv` missing on Linux),
- An environment manager (`uv`) needs to be installed, or
- Scripts require heavy external binaries/packages (e.g., `ffmpeg`, Playwright browser downloads, OCR models, large data libraries),

**STOP and ask the user in plain language BEFORE running any installer.** Your approval request MUST state all 5 items:
1. **What** will be installed (e.g., "`uv` Python 环境管家 + 项目独立的表格处理组件").
2. **Why** it is needed (what capability or token savings it unlocks).
3. **Where & how isolated** it will be (e.g., "只装在这个项目文件夹的 `.venv/` 里，绝对不会动你电脑原本的系统环境").
4. **Estimated disk footprint & drive check** (plus Windows `C:` drive check if applicable!).
5. **How to remove cleanly** later (e.g., "以后不需要了，直接删掉项目里的 `.venv` 文件夹就能清理干净").

Proceed **only** after the user gives explicit approval.

---

## 3. Portability & Team Reproducibility Hygiene

Every script created in `scripts/` must work on a teammate's computer (Windows or macOS) without manual path surgery:

1. **ASCII Script Paths**: Keep script filenames and `scripts/` folder ASCII-only (`process_sales.py`, not `处理销售表.py`) to avoid Windows/shell encoding glitches.
2. **Relative Paths Only**: Resolve paths relative to `Path(__file__).resolve().parent.parent` (the project root). **Never** hardcode `C:\Users\Alice\...` or `/Users/edwin/...`.
3. **Explicit UTF-8 Encoding**: Always specify `encoding="utf-8"` (or `utf-8-sig` for CSVs opened in Windows Excel) when reading/writing text/CSV files.
4. **Read-Only Inputs, Timestamped/Separate Outputs**: Read from `工作区/待处理/` and write to `工作区/输出结果/`. Never overwrite input files in place.
5. **Dependency Manifest**: Maintain `scripts/requirements.txt` (pinned or minimum-safe versions) so any teammate's AI Agent can recreate `.venv/` in one step.
6. **Document Every Script**: Add a short header docstring to each script and register its plain-language purpose & command in `业务说明书.md` and `README.md` (see [inspection-and-maintenance.md](./inspection-and-maintenance.md)).
