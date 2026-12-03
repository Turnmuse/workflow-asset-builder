# Project Setup & Long-Chat Capture Protocol

Use this playbook when creating a new portable workflow project from scratch (**Mode A**) or rescuing/structuring hard-won rules from an ongoing long conversation (**Mode B**).

---

## Mode A: Greenfield Project Setup (从零新建项目)

### Step 1: Boundary & Disk Pre-Flight
Read and apply [boundary-and-triage.md](./boundary-and-triage.md) first:
1. Check if the task fits automation or needs splitting (Signal A / Signal B).
2. Classify risk level (🟢 / 🟡 / 🔴).
3. Check the proposed storage location (especially Windows `C:` drive space & Desktop/iCloud traps).

### Step 2: Lightweight Guided Intake (Max 1–2 Short Rounds)
Ask only what is missing, using plain business language with concrete examples:
1. **Goal & Trigger**: What triggers this task (e.g., "every Friday when sales sheets arrive") and what does "done" look like?
2. **Inputs & Outputs**: What files/formats go in, roughly how big are they, and what output format is expected?
3. **Personal Judgment Rules**: What counts as "good / abnormal / needs attention"? (Mention this goes into `判断策略.md` so it stays reusable.)
4. **Usage Scope & Language**: Solo use or shared with teammates? Chinese project docs (default) or bilingual (`README.md` + `README_EN.md`)?

### Step 3: Present 《项目落盘蓝图》 & Wait for Approval
**Do NOT create files yet.** Present a crisp blueprint covering:
- **Target path** (confirming safe drive/location)
- **Folder & file map** (semantic names — never arbitrary numeric prefixes!)
- **Division of labor**: which steps belong in `scripts/` (deterministic) vs. AI (`业务说明书.md` / `判断策略.md`) vs. `【人工拍板卡点】` (Yellow-light human checks)
- **Whether any local runtime/script is needed** (only preview; actual installation still obeys [scriptification-and-runtime.md](./scriptification-and-runtime.md))

Wait for user confirmation ("可以，按这个建" or adjustments).

### Step 4: Scaffold Using `resources/` Templates
Load templates from `../resources/` and adapt them cleanly to the user's specific workflow:
1. `AGENTS.md` ← [../resources/template-agents-entry.md](../resources/template-agents-entry.md)
2. `README.md` ← [../resources/template-readme-zh.md](../resources/template-readme-zh.md) (and `README_EN.md` ← [../resources/template-readme-en.md](../resources/template-readme-en.md) if bilingual requested, or `README.md` in English if user works strictly in English)
3. `业务说明书.md` ← [../resources/template-business-spec.md](../resources/template-business-spec.md)
4. `判断策略.md` ← [../resources/template-judgment-rules.md](../resources/template-judgment-rules.md)
5. `.gitignore` ← [../resources/template-gitignore.txt](../resources/template-gitignore.txt)
6. Create folders: `scripts/`, `样本参考/`, `工作区/待处理/.gitkeep`, `工作区/输出结果/.gitkeep` (use clean English equivalents such as `samples/`, `workspace/input/`, `workspace/output/` if the project is English-only).

*Path hygiene note*: Keep `scripts/` and `.venv/` strictly ASCII so Python/Windows tooling never fails on non-ASCII paths.

### Step 5: Initial Local Checkpoint & Quick Tour
1. Check if `git` is available locally. If yes, initialize a local repo (`git init`) and create the first local snapshot (`首次存档：初始化项目结构与业务规范`) following [team-git-translator.md](./team-git-translator.md) — **no remote account required**. If `git` is not installed, do not block setup; note that local snapshots can be enabled later if desired.
2. Give the user a 3-line quick tour:
   - Put raw files in `工作区/待处理/`
   - Check results in `工作区/输出结果/`
   - Open `README.md` anytime for copy-pasteable AI prompts and the "safe to delete vs. do not delete" table.

---

## Mode B: Retroactive Capture from Long Conversations (长对话经验抢救落盘)

**Critical Reality Check**: In long sessions, AI context windows compress or drop earlier turns. Early formatting rules, exception handling, or user corrections may have been silently lost or summarized away. **Never** pretend to remember everything and write directly to disk.

### Step 1: Context & Workspace Audit
1. Scan all currently visible conversation turns for goals, constraints, corrections, edge cases, and rejected approaches.
2. Inspect the current workspace directory (if any scripts, sample outputs, or notes already exist on disk) so disk reality supplements compressed chat memory.
3. Explicitly classify every recovered detail into:
   - **Confirmed**: directly observed in visible chat or on-disk files.
   - **Suspected Gap / Ambiguous**: places where rules appear to jump, reference earlier unspecified formats, or look truncated by context compression.

### Step 2: Output 《经验提炼确认单》 (Strict Confirmation Gate)
**STOP before writing any project files.** Present a structured confirmation sheet:

1. **核心目标与适用边界** (including Risk Traffic Light classification)
2. **梳理出的操作步骤** (clearly tagging: `[本地脚本候选]` / `[AI 判断]` / `[需人工拍板]`)
3. **提炼出的个人判断标准与避坑规则** (proposed content for `判断策略.md`)
4. **⚠️ 疑似因长对话压缩而遗漏或模糊的细节** (list concrete questions for the user to verify or fill back in — e.g., *"Earlier we mentioned filtering abnormal orders, but the exact threshold isn't visible anymore — what threshold should we lock in?"*)
5. **建议落盘位置与项目结构** (run Windows C-drive / disk check per [boundary-and-triage.md](./boundary-and-triage.md))

### Step 3: Refine, Scaffold & Hand Off
1. Incorporate the user's corrections and missing details.
2. Scaffold (or safely update) the standard project files from `resources/`.
3. If repetitive deterministic steps were identified and user approves, hand off script extraction and `.venv/` setup to [scriptification-and-runtime.md](./scriptification-and-runtime.md).
4. Run change verification ([inspection-and-maintenance.md](./inspection-and-maintenance.md)) and create the initial local Git checkpoint.
