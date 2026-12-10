[中文](./README.md) | English

# Workflow Asset Builder (Beginner-Friendly Agent Workflow Assetization & Collaboration Skill)

> **Turn hard-won AI chat workflows into portable, token-efficient, privacy-safe, and team-shareable local project folders — without learning Git, terminal commands, or Python environment setup.**

---

## 1. Problems Solved

Non-technical office users of desktop AI Agents (WorkBuddy, Cursor, Trae, Claude Code, Antigravity, etc.) routinely hit two walls:

1. **Knowledge is trapped when switching tools ("经验带不走")**: Moving to a new AI tool or opening a fresh chat wipes out all business context, formatting standards, and edge-case rules — forcing you to re-teach everything from scratch.
2. **Workflows cannot be handed off to teammates ("经验传不开")**: A working flow lives inside one person's chat history. Colleagues or new hires can only reproduce it via long text messages, verbal walkthroughs, and manual copy-pasting.

**`workflow-asset-builder` is an executable protocol designed for AI Agents.** Once installed, your AI Agent structures any repeatable workflow into a clean, self-contained local folder with plain-language documentation, isolated deterministic scripts, and zero-jargon version control.

---

## 2. Key Capabilities & Built-in Safety Guardrails

* **🎯 Task Triage & Risk Traffic Light**: Evaluates whether a workflow fits automation, breaks oversized tasks down, and enforces human approval checkpoints for yellow/red-light tasks (e.g., external communications or irreversible edits).
* **🧠 Long-Chat Recovery Audit**: Before saving rules from a long conversation, the Agent audits for details lost to context compression and presents a structured confirmation sheet first.
* **🧩 Anti-Amnesia Context Architecture & Existing-Project Retrofit**: New projects follow industry-standard `AGENTS.md` (lean resident rules) + `llms.txt` / `docs/INDEX.md` (index navigation) + YAML `frontmatter` + `.agents/memory.md` (pitfalls & deprecated rules). For **existing projects**, performs an 8-dimension diagnosis and non-destructive retrofit without breaking fixed folder paths.
* **⚡ Rules vs. Scripts Separation**: Moves deterministic, repetitive tasks (web/app automation, Excel/CSV cleaning and merging, format conversion, resource compression/slicing, automated rule validation) into `scripts/` for zero latency and huge token savings.
* **🛡️ Built-in Safety Guardrails**:
  * **System Drive Space Protection**: Checks disk space before creating projects or runtimes so your system drive stays clean and unaffected.
  * **Zero-Pollution Runtime Isolation**: Never overwrites or modifies your computer's existing software environment.
  * **Large-File Interception**: Intercepts oversized resources, warns about token usage, and recommends safer handling first.
  * **Read-Only Originals & Privacy Protection**: Keeps raw inputs untouched in `工作区/待处理/`, isolates real business data & secrets via `.gitignore`, and helps anonymize sample files.
  * **Plain-Language Edit Audits & Visual Diff Guidance**: Summarizes every edit (added / modified / removed), guides you to inspect red-green Diffs in VS Code / Cursor / Trae, and keeps one-sentence rollback checkpoints.
* **🤝 Zero-Jargon Team Collaboration**: Save local checkpoints, pull teammate updates with plain-language briefings, run pre-share privacy checks, review colleague changes before merging, and mediate edit conflicts — all in everyday language (works with GitHub, Gitee, internal GitLab, or offline zip handoffs).

---

## 3. Installation (Tell Your AI Agent What to Do)

**You do not need to hunt for hidden system folders yourself.** Pick the method that matches your network access (online supports both GitHub and the Gitee mirror) and paste the prompt below into your AI Agent.

### Method 1: Local File Installation (Offline / File-Transfer)

Use this when you received the `workflow-asset-builder` folder or `.zip` archive.

1. **Place the folder/archive somewhere easy to find** (on Windows, prefer a non-system drive such as `D:\Skills\` rather than leaving large folders on the C: Desktop).
2. **Open your AI Agent**, drag the folder or archive into the chat (or paste its path), and send this prompt:

> **📋 Copy-paste prompt for offline installation:**
> ```text
> Please install this local Agent Skill for me (see attached folder/archive or path above):
> 1. If I provided an archive (.zip, etc.), extract it cleanly first; if it is already a folder, use it directly.
> 2. Detect the standard user-level global Skills directory for your current client (or the workspace standard Skills directory if global skills are not supported), and copy the complete `workflow-asset-builder` directory there without overwriting or deleting any existing skills.
> 3. Verify that `SKILL.md`, `references/`, and `resources/` are intact and readable.
> 4. Report back in plain language where it was installed and how I can trigger it later. (If installing on a low-space Windows C: drive, warn me as well.)
> ```

> **💡 Fallback (if your AI client does not support automatic Skill discovery):**
> No installation needed! Keep `workflow-asset-builder` in any folder and tell your AI whenever needed:
> `Please read <your-path>/workflow-asset-builder/SKILL.md first, then follow its workflow and safety rules to help me with: ...`

---

### Method 2: Online Installation (GitHub / Gitee Mirror)

Use this when your machine can reach GitHub or Gitee:
* **GitHub Repository**: `https://github.com/Turnmuse/workflow-asset-builder.git`
* **Gitee Mirror (Mainland China)**: `https://gitee.com/Turnmuse/workflow-asset-builder.git`

1. Open your AI Agent and send this prompt directly:

> **📋 Copy-paste prompt for online installation:**
> ```text
> Please install the `workflow-asset-builder` skill from these official repositories:
> - GitHub: https://github.com/Turnmuse/workflow-asset-builder.git
> - Gitee mirror: https://gitee.com/Turnmuse/workflow-asset-builder.git
>
> Please follow these steps:
> 1. Try installing from GitHub (`https://github.com/Turnmuse/workflow-asset-builder.git`) first. If GitHub times out or is unreachable, automatically fall back to the Gitee mirror (`https://gitee.com/Turnmuse/workflow-asset-builder.git`). If both are unreachable, stop retrying immediately and tell me to switch to Method 1 (offline folder/zip installation).
> 2. Keep only the complete `workflow-asset-builder` directory (`SKILL.md`, `references/`, `resources/`, `LICENSE`) and install it into your client's standard global Skills directory without overwriting or deleting any existing skills.
> 3. Verify `SKILL.md` and internal file links are valid, then tell me in plain language where it was installed and how to use it.
> ```

---

### Common Client Skills Directories (Hint for the Installing Agent)

*(Always prefer the official path of the active client; common locations include:)*
* **Antigravity**: `~/.gemini/config/skills/` (global) or `.agents/skills/` (workspace)
* **Claude Code**: `~/.claude/skills/` (global) or `.claude/skills/` (workspace)
* **Cursor**: `~/.cursor/skills/` (global) or `.cursor/skills/` (workspace)
* **Cross-client standard**: `~/.agents/skills/` or `<workspace>/.agents/skills/`

---

## 4. Quick-Start Prompts (Speak Naturally)

* **Audit & optimize an existing project where AI ignores rules**:
  `"I built this project casually before and AI keeps missing my rules. Use workflow-asset-builder to run a full diagnosis without moving my existing folders, and give me a non-destructive retrofit plan first."`
* **Build a new workflow project**:
  `"Help me turn my weekly sales Excel cleanup and summary workflow into a portable Agent project following workflow-asset-builder."`
* **Capture experience from a long chat**:
  `"Let's save the rules and scripts we just figured out in this long chat into a standalone workflow project. Audit what might be missing and show me a confirmation sheet first."`
* **Speed up & cut token cost with scripts**:
  `"Reading huge PDFs/spreadsheets directly is too slow and expensive. Check which steps can become local scripts with a safe isolated environment."`
* **Daily team sync briefing**:
  `"Check if teammates pushed any updates. Safely sync them to my machine and brief me in plain language on what rules changed."`
* **Resolve edit conflicts safely**:
  `"It says there's an edit conflict. Do NOT overwrite anything automatically — explain what both sides changed and suggest a merge plan for me to approve."`

---

## 5. About the Author

* **Author**: Li Wuyou (李无忧)
* **Douyin (抖音)**: `li.wu.you`
* **WeChat (微信)**: `lee_kitstar`

Sharing practical insights on **product, technology, and hands-on AI workflows** — feel free to follow! If you have any **AI-related needs or custom workflow projects**, reach out anytime. You can also share real challenges you run into at work — the author regularly turns them into dedicated video walkthroughs.

---

## 6. License (BSL 1.1)

This project is licensed under the **Business Source License 1.1 (BSL 1.1)** (see [LICENSE](./LICENSE) for full terms):

* **✅ Free Permitted Use**: Personal learning, individual daily office productivity, non-commercial research, and non-commercial internal team workflow building.
* **🚫 Commercial Use Prohibited Without Written Authorization**: Without prior written commercial authorization from **Turnmuse**, you may NOT resell, redistribute for a fee, bundle this Licensed Work (in original or modified form) into paid courses, paid communities, paid template packs, commercial SaaS, or paid Agent platforms, or misrepresent authorship. Contact the author for commercial licensing.
