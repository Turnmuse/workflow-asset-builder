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
| `AGENTS.md` | **Cross-tool AI entry guide** so any new AI client inherits all rules immediately | 🔴 **Do NOT delete** | 🟡 Maintained by AI | ✅ Yes |
| `README.md` / `README_EN.md` | **This user handbook** | 🔴 **Do NOT delete** | 🟢 Notes welcome (structure synced by AI) | ✅ Yes |
| `业务说明书.md` *(or `workflow-spec.md`)* | Business goal, boundaries, I/O rules, step-by-step flow & human gates | 🔴 **Do NOT delete** | 🟢 Edit anytime with AI | ✅ Yes |
| `判断策略.md` *(or `judgment-rules.md`)* | Personal criteria, quality thresholds, edge cases & lessons learned | 🔴 **Do NOT delete** | 🟢 Edit anytime; reusable across projects | ✅ Yes |
| `scripts/` | Local deterministic scripts (fast, zero-token execution) | 🔴 **Do NOT delete** | 🟡 Ask AI to edit | ✅ Yes |
| `样本参考/` *(or `samples/`)* | 1–2 **anonymized** reference sample files | 🟡 Replaceable | 🟢 Strip real PII/secrets first | ✅ Yes |
| `工作区/待处理/` *(or `workspace/input/`)* | Drop raw input files here (AI keeps them read-only) | 🟡 Clear old inputs after confirming outputs | 🟢 Drop files here | ❌ **No** (Privacy guard) |
| `工作区/输出结果/` *(or `workspace/output/`)* | Generated drafts and final deliverables appear here | 🟢 **Safe to clean anytime** | 🟢 Ready to use/edit | ❌ **No** (Privacy guard) |
| `.venv/` | Isolated local runtime for scripts (keeps system Python clean) | 🟡 Leave alone; if broken, AI can rebuild | 🔴 Do not hand-edit | ❌ **No** |

---

## 2. Everyday Plain-Language AI Prompts

### Run the Workflow
> `"I dropped new input files into workspace input. Please process them following the workflow spec and judgment rules, and save results to workspace output."`

### Verify AI Edits & Save Checkpoint
> `"Summarize in plain language what you just added, modified, and removed. Guide me to inspect the red-green Diff, and save a local checkpoint once I confirm."`

### Undo a Bad Change
> `"That edit went off track — show me recent checkpoints and safely roll back to the last working version."`

### Team Collaboration (Zero Git Jargon)
* **Daily team sync**: `"Check if teammates pushed new updates. Sync safely and brief me in plain language on what rules changed."`
* **Share my improvement**: `"Check my edits for accidental private data or large files, then share them with the team once I confirm."`
* **Reviewer audit**: `"Review teammate updates: summarize what changed, any risk to existing rules or safety, and recommend merge or revision before acting."`
* **Conflict mediation**: `"We hit an edit conflict. Do NOT overwrite either side — explain what both people changed and suggest a merge plan for my approval."`
