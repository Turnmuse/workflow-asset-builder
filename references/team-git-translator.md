# Plain-Language Solo Checkpoints & Team Git Translator

**Golden Rule**: Non-technical office users must **NEVER** have to learn Git commands (`git pull`, `rebase`, `stash`, `HEAD`, `checkout`) or resolve raw `<<<<<<<` conflict markers. You act as the silent Git operator underneath and the plain-language translator on top.

---

## Tier A: Solo Local Checkpoints (No Account or Network Required)

Even a solo user needs "save points" before letting AI edit rules or scripts.

1. **Initialize Local Save Points**:
   - Verify `git` is installed (`git --version`). If missing, inform the user in plain language and explain how to enable it later (or keep manual dated backups if they prefer not to install Git).
   - Ensure `.gitignore` (from `../resources/template-gitignore.txt`) is in place **BEFORE** `git init` + `git add` so `.venv/`, `.env`, and `工作区/` real data are never tracked!
   - Configure local repo `user.name` / `user.email` if unset globally so commits never fail with *"Author identity unknown"* (ask user for a display name/nickname if needed, set `--local` only).
2. **Save a Checkpoint ("存个档")**:
   - Run pre-commit privacy/size scan (never commit `.env`, huge binaries, or `工作区/` real data).
   - Stage changes and commit with a clear Chinese/plain-language business message (e.g., `优化判断策略：增加异常订单过滤阈值`).
   - Report what was saved in 1–2 sentences.
3. **Safe Rollback ("退回上一版")**:
   - **Dirty-state safety check**: Before rolling back, inspect `git status`. If there are unsaved changes the user might still want, ask whether to back them up first or discard them.
   - Show the user the last 3–5 checkpoints in plain language (date + what changed) and confirm which checkpoint to restore before reverting.

---

## Tier B: Team Collaboration (5 High-Frequency Workflows)

### Workflow 1: 每日开工同步 + 变更简报 (Daily Sync & Plain-Language Briefing)
*Trigger*: `"帮我看看团队有没有最新改动"` / `"同步一下同事的最新版本"` / `"今天开工前帮我对齐一下"`
1. **Dirty Working Tree Protection (Mandatory First Step)**:
   - Run `git status --porcelain` **before** pulling.
   - If local uncommitted edits exist in rules/scripts, **do NOT blindly run `git pull`** (it will error out or tangle changes). Tell the user what they edited locally and ask:
     - Option A: Save local edits as a checkpoint first, then sync with the team.
     - Option B: Temporarily tuck local edits aside (`git stash`), pull team updates, then restore local edits (handling any overlap carefully via Workflow 4).
2. **Fetch & Inspect Delta**:
   - Fetch remote updates and inspect incoming commits/diffs (`git log HEAD..@{u}` and `git diff --stat HEAD..@{u}` / relevant content diffs) before or right after fast-forward pull.
3. **Output Plain-Language Briefing**:
   - Who updated what, when.
   - Which business rules (`业务说明书.md` / `判断策略.md`) or scripts (`scripts/`) changed.
   - **What the user needs to watch out for when working today** (e.g., *"小王把异常金额阈值从 500 改成了 300，今天跑表时结果会更严格"*).

---

### Workflow 2: 分享自己的优化 (Pre-Share Safety Scan + Push)
*Trigger*: `"把我刚改好的规则上传给团队"` / `"同步我的优化给大家"`
1. **Pre-Push Safety Scan (Mandatory)**:
   - Check `git status` and staged diff for:
     - Secrets/credentials (`.env`, API keys, tokens, passwords),
     - Real customer/company data accidentally placed outside `工作区/`,
     - `.venv/` or oversized files (`> 5 MB`),
     - Unintended large deletions in `业务说明书.md` / `判断策略.md`.
   - If anything risky appears, **STOP** and resolve with the user first.
2. **Preview & Confirm**:
   - Summarize in plain language what changes will be shared with the team.
   - After user confirms, commit (with a clear business message) and push. If remote rejects because teammates pushed newer changes first, smoothly transition to **Workflow 1 + Workflow 4** — never run `git push --force`.

---

### Workflow 3: 管理者 / 老带新审查闭环 (Review Before Merging)
*Trigger*: `"帮我查一下最近谁提交了改动，审查一下有没有问题"`
1. **Inspect Incoming Changes** (from teammate branch, PR, or unmerged remote commits):
   - Read the actual diff of rules, scripts, and `.gitignore` / dependencies.
2. **Deliver a 4-Point Plain-Language Audit Report**:
   - **改动内容**：他具体改了哪些业务规矩或脚本？
   - **业务价值与破坏风险**：这些改动合理吗？有没有不小心删掉或冲突原有的核心标准？
   - **脚本安全与隐私体检**：有没有危险文件操作（删原件、改系统环境）、硬编码路径、泄露真实数据或密钥？
   - **审查建议**：明确给出 `建议合并` / `建议退回修改` / `需要当面确认` 及理由。
3. **Human Visual Check + Decision Gate**:
   - Invite the reviewer to optionally glance at the red-green Diff in VS Code / Cursor / Trae.
   - **Wait for explicit decision**:
     - If approved ("没问题，合并吧") → merge cleanly, update `README.md` if structure changed, and confirm completion.
     - If rejected ("有问题，别合并") → do **not** merge; automatically draft a polite, specific revision message the reviewer can copy-paste directly to the teammate.

---

### Workflow 4: 多人修改冲突调解员 (Conflict Mediation — Never Dictate Overwrites)
*Trigger*: Merge/pull reports a conflict, or user says `"好像提示冲突了"`
1. **STOP immediately**: Never silently run `--ours` / `--theirs` or overwrite either colleague's work.
2. **Inspect & Translate Both Sides**:
   - Read the conflicting files and clearly explain to the user in plain language:
     - **为什么会冲突**：哪份文件、哪一段规则被两个人同时改了。
     - **A 的改法**：保留了什么 / 改成了什么意图。
     - **B 的改法**：保留了什么 / 改成了什么意图。
3. **Propose Business-Aligned Resolution**:
   - Combine with `业务说明书.md` goals and propose 1–3 clear choices (e.g., *"建议把两人的条件合并：既保留张三的新阈值，又保留李四加的空值保护"*).
4. **Apply After Approval & Verify Cleanliness**:
   - Apply the user's chosen resolution.
   - **Mandatory check**: Scan resolved files to verify zero leftover `<<<<<<<`, `=======`, or `>>>>>>>` conflict markers remain before completing the merge/checkpoint.

---

### Workflow 5: 无法访问 GitHub 时的团队协作适配 (Non-GitHub & No-Git Fallbacks)
Never assume the team uses or can reach GitHub:
- **Alternative Git hosts**: Work identically with **Gitee（码云）**, **公司内网 GitLab**, **Gitea**, or **局域网共享裸仓库**. If GitHub times out, inform the user clearly and ask if they use an internal Git server or Gitee.
- **Zero-Git-Server Fallback (WeChat / 网盘 / 共享文件夹交接)**:
  - If the team truly has no Git server at all, help the user package a clean shareable zip (strictly excluding `.venv/`, `.git/`, and `工作区/` real data!) and append a dated entry to `CHANGELOG.md` inside the project so teammates still know what changed and why.
