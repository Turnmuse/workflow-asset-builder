# {{PROJECT_NAME}}

> **Summary:** {{One sentence explaining what this workflow project automates, for whom, and what it produces.}}
>
> * **Owner / Maintainer**: {{Name or Team}}
> * **Last Updated**: {{YYYY-MM-DD}}

---

## 1. Folder Map & Delete/Edit Safety Guide

Check this table before deleting or moving anything inside the project:

| File / Folder | Purpose | Safe to Delete? | Manual Editing | Synced with Team? |
| :--- | :--- | :--- | :--- | :--- |
| `AGENTS.md` | **Cross-tool AI entry guide** (structure map, ≤20 hard rules, must-read index, smart Git reminders) | 🔴 **Do NOT delete** | 🟡 Maintained by AI | ✅ Yes |
| `llms.txt` | **Global Agent index** (`path \| summary \| when to read`) so AI never misses a rule | 🔴 **Do NOT delete** | 🟡 Synced by AI | ✅ Yes |
| `README.md` / `README_EN.md` | **This user handbook** | 🔴 **Do NOT delete** | 🟢 Notes welcome | ✅ Yes |
| `docs/INDEX.md` | **Documentation index** (title, scope, priority, last updated) | 🔴 **Do NOT delete** | 🟡 Synced by AI | ✅ Yes |
| `docs/rules/` | **Hard rules & judgment criteria** (authoritative when rules conflict) | 🔴 **Do NOT delete** | 🟢 Edit anytime with AI | ✅ Yes |
| `docs/guides/` | **Step-by-step workflow playbooks** & human approval gates | 🔴 **Do NOT delete** | 🟢 Edit anytime with AI | ✅ Yes |
| `docs/decisions/` | **Decision records (ADRs)** explaining *why* choices were made | 🟡 Optional | 🟢 Add as needed | ✅ Yes |
| `.agents/memory.md` | **Long-term memory**: preferences, pitfalls, rejected ideas & deprecated rules | 🔴 **Do NOT delete** | 🟢 Append anytime | ✅ Yes |
| `scripts/` | Local deterministic scripts (includes `git_guard.py` sync helper) | 🔴 **Do NOT delete** | 🟡 Ask AI to edit | ✅ Yes |
| `样本参考/` *(or `samples/`)* | 1–2 **anonymized** reference sample files | 🟡 Replaceable | 🟢 Strip real PII/secrets first | ✅ Yes |
| `工作区/待处理/` *(or `workspace/input/`)* | Drop raw input files here (AI keeps them read-only) | 🟡 Clear old inputs after confirming outputs | 🟢 Drop files here | ❌ **No** (Privacy guard) |
| `工作区/输出结果/` *(or `workspace/output/`)* | Generated drafts and final deliverables appear here | 🟢 **Safe to clean anytime** | 🟢 Ready to use/edit | ❌ **No** (Privacy guard) |
| `.venv/` | Isolated local runtime for scripts (keeps system Python clean) | 🟡 Leave alone; if broken, AI can rebuild | 🔴 Do not hand-edit | ❌ **No** |

---

## 2. Everyday Plain-Language AI Prompts

### Run the Workflow
> `"I dropped new input files into workspace input. Please check llms.txt and the docs/ rules & guides, process them, and save results to workspace output."`

### Verify AI Edits & Save Checkpoint
> `"Summarize in plain language what you just added, modified, and removed (log any deprecated rules in .agents/memory.md). Guide me to inspect the red-green Diff, and save a local checkpoint once I confirm."`

### Single-File Recovery by Commit ID
> `"From commit <COMMIT_ID>, restore only <FILENAME> and leave all other files untouched."`

### Team Collaboration (Zero Git Jargon)
* **Daily team sync**: `"Check if teammates pushed new updates. Pre-check conflicts, sync safely, and brief me in plain language on what rules changed."`
* **Share my improvement**: `"Check my edits for accidental private data or large files, then share them with the team once I confirm."`
* **Reviewer audit**: `"Review teammate updates: summarize what changed, any risk to existing rules or safety, show a red-green Diff, and recommend merge or revision before acting."`
* **Conflict mediation**: `"We hit an edit conflict. Do NOT overwrite either side — explain what both people changed and suggest a merge plan for my approval."`
