# Custom Cursor Skills & Commands

Reusable agent workflows for day-to-day engineering work: Git commits and merge requests, Jira tickets, read-only remote host / PostgreSQL analysis, and Ansible role/playbook create–review loops.

Each top-level `*.md` file (except `README.md`) is one slash-command (for example `commit.md` → `/commit`). Some commands are **routers** with a sibling directory of modules the agent **Reads** at runtime (for example `jira.md` + `jira/{_common,read,create,comment}.md`). Place them as **CLI commands**, **IDE skills**, or both.

---

## What’s in this repo

| Name | File / modules | Purpose |
|------|----------------|---------|
| `commit` | [`commit.md`](commit.md) | Conventional Commits (no emojis) + optional feature branch; ansible protected-branch guard |
| `merge-request` | [`merge-request.md`](merge-request.md) + [`merge-request/`](merge-request/) | Subcommands `create` \| `review` \| `fix` (GitHub PR / GitLab MR) |
| `jira` | [`jira.md`](jira.md) + [`jira/`](jira/) | Subcommands `read` \| `create` \| `comment` (PITOPS Service Desk) |
| `remote-analyze` | [`remote-analyze.md`](remote-analyze.md) + [`remote-analyze/`](remote-analyze/) | Subcommands `host` \| `database` \| `barman` (read-only SSH; collect → challenge → report) |
| `postgres-optimize` | [`postgres-optimize.md`](postgres-optimize.md) + [`postgres-optimize/`](postgres-optimize/) | Read-only PG tuning via `collect` → `analyze` |
| `ansible` | [`ansible.md`](ansible.md) | Create, extend, improve, or review Ansible roles/playbooks |
| *(shared)* | [`lib/ask-user.md`](lib/ask-user.md) | AskUser protocol: `AskQuestion` (Cursor) / `ask_user_question` (Grok Build) |

---

## Place as Cursor CLI commands

CLI slash-commands are discovered from **top-level** Markdown files only:

```text
~/.cursor/commands/<name>.md
~/.cursor/commands/<name>/          # optional modules Read by the router (not slash-commands themselves)
~/.cursor/commands/lib/             # shared protocol modules (AskUser); not a slash-command
```

Invoked as `/<name> …` (for example `/commit`, `/jira read PITOPS-123`, `/merge-request review !42`).

**Important:** When installing by copy or symlink, always include sibling module directories (`jira/`, `merge-request/`, `remote-analyze/`, `postgres-optimize/`) **and** `lib/`. Routers/modules tell the agent to Read those files; without them the workflows are incomplete.

### Clone, then copy

```bash
git clone git@github.com:eoener-tpgroup/custom-cursor-skills.git ~/src/custom-cursor-skills
mkdir -p ~/.cursor/commands
# Top-level command files
cp ~/src/custom-cursor-skills/*.md ~/.cursor/commands/
# Module directories for routers + shared AskUser protocol
cp -a ~/src/custom-cursor-skills/jira \
      ~/src/custom-cursor-skills/merge-request \
      ~/src/custom-cursor-skills/remote-analyze \
      ~/src/custom-cursor-skills/postgres-optimize \
      ~/src/custom-cursor-skills/lib \
      ~/.cursor/commands/
# Optional: keep README out of the commands folder
rm -f ~/.cursor/commands/README.md
# Migration: remove legacy flat commands superseded by routers
rm -f ~/.cursor/commands/jira-{read,create,comment}.md \
      ~/.cursor/commands/merge-request-{review,fix}.md
```

### Clone, then symlink (easy updates via `git pull`)

```bash
git clone git@github.com:eoener-tpgroup/custom-cursor-skills.git ~/src/custom-cursor-skills
mkdir -p ~/.cursor/commands
for f in ~/src/custom-cursor-skills/*.md; do
  [ "$(basename "$f")" = "README.md" ] && continue
  ln -sfn "$f" ~/.cursor/commands/"$(basename "$f")"
done
# Module directories (routers Read paths under ~/.cursor/commands/<name>/)
ln -sfn ~/src/custom-cursor-skills/jira ~/.cursor/commands/jira
ln -sfn ~/src/custom-cursor-skills/merge-request ~/.cursor/commands/merge-request
ln -sfn ~/src/custom-cursor-skills/remote-analyze ~/.cursor/commands/remote-analyze
ln -sfn ~/src/custom-cursor-skills/postgres-optimize ~/.cursor/commands/postgres-optimize
ln -sfn ~/src/custom-cursor-skills/lib ~/.cursor/commands/lib
```

### Use the clone as `~/.cursor/commands`

Only if you want this repo itself to *be* your commands directory:

```bash
# Backup any existing commands first, then:
git clone git@github.com:eoener-tpgroup/custom-cursor-skills.git ~/.cursor/commands
```

Reload Cursor / the CLI after installing so new commands appear.

---

## Place as Cursor IDE skills

IDE skills live as a directory per skill with a required `SKILL.md`:

| Scope | Path |
|-------|------|
| Personal (all projects) | `~/.cursor/skills/<name>/SKILL.md` |
| Project (shared in a repo) | `<project>/.cursor/skills/<name>/SKILL.md` |

Do **not** install into `~/.cursor/skills-cursor/` — that path is reserved for Cursor’s built-in skills.

### Personal skills from this repo

Each top-level command file becomes one skill folder (`SKILL.md`). For routers, also copy the sibling module directory next to `SKILL.md` (or keep modules under `~/.cursor/commands/<name>/` and ensure the skill text still points the agent at those paths):

```bash
git clone git@github.com:eoener-tpgroup/custom-cursor-skills.git ~/src/custom-cursor-skills
mkdir -p ~/.cursor/skills

for f in ~/src/custom-cursor-skills/*.md; do
  name="$(basename "$f" .md)"
  [ "$name" = "README" ] && continue
  mkdir -p ~/.cursor/skills/"$name"
  cp "$f" ~/.cursor/skills/"$name"/SKILL.md
  # Router modules (if present): keep next to SKILL.md under the same name
  if [ -d ~/src/custom-cursor-skills/"$name" ]; then
    cp -a ~/src/custom-cursor-skills/"$name"/. ~/.cursor/skills/"$name"/
  fi
done
# Shared AskUser protocol (skills resolve …/skills/lib/ask-user.md)
mkdir -p ~/.cursor/skills/lib
cp ~/src/custom-cursor-skills/lib/ask-user.md ~/.cursor/skills/lib/ask-user.md
```

**Note:** Routers resolve modules relative to the command file: same-directory `_common.md` / `<subcommand>.md` (this skills layout), else sibling `jira/` or `merge-request/` (CLI commands layout). AskUser lives in shared `lib/ask-user.md`. Both installs work after the copy above.

### Project skills (team / repo-local)

From a project root:

```bash
REPO=~/src/custom-cursor-skills   # path to your clone of this repo
mkdir -p .cursor/skills

for f in "$REPO"/*.md; do
  name="$(basename "$f" .md)"
  [ "$name" = "README" ] && continue
  mkdir -p .cursor/skills/"$name"
  cp "$f" .cursor/skills/"$name"/SKILL.md
  if [ -d "$REPO/$name" ]; then
    cp -a "$REPO/$name"/. .cursor/skills/"$name"/
  fi
done
mkdir -p .cursor/skills/lib
cp "$REPO/lib/ask-user.md" .cursor/skills/lib/ask-user.md
```

Commit `.cursor/skills/` with the project if the whole team should get them.

### Using skills in the IDE

After placement, invoke by name in Agent chat, or with the same slash form as the CLI:

```text
/commit
/merge-request review !42 focus on auth
/jira read PITOPS-144486
/remote-analyze database db01.example.com replication lag

Use the commit skill for these changes
Follow merge-request review on MR !42, focus on auth
Run remote-analyze as a skill: database db01.example.com replication lag
```

---

## CLI vs IDE (same content, different location)

| | Cursor CLI **commands** | Cursor IDE **skills** |
|--|-------------------------|------------------------|
| Location | `~/.cursor/commands/<name>.md` (+ optional `<name>/` modules + `lib/`) | `~/.cursor/skills/<name>/SKILL.md` or `.cursor/skills/<name>/SKILL.md` (+ shared `lib/`) |
| Layout | One top-level `.md` (+ optional module dir + `lib/ask-user.md`) | One folder + `SKILL.md` (+ optional module files + shared `lib/`) |
| Invoke | `/commit`, `/jira read …`, `/merge-request create …` | Slash commands in Agent chat (`/commit …`) or ask by skill name |
| Same file? | Yes — copy or symlink the repo `.md` as the command file or as `SKILL.md` | Yes |

You can install **both**: keep CLI copies under `~/.cursor/commands/` and skill copies under `~/.cursor/skills/`.

---

## Prerequisites (by family)

| Area | Needs |
|------|--------|
| Git / MR workflows | Local git repo; `gh` (GitHub) and/or `glab` / GitLab MCP (GitLab) |
| Jira workflows | Jira MCP **or** `JIRA_URL` + `JIRA_TOKEN` in `~/.cursor/.env` |
| Remote / Postgres workflows | Working SSH access to the target host (keys / agent) |
| Ansible workflows | Local Ansible content in the workspace; optional `ansible-lint` / `yamllint` / `ansible-playbook` |

---

## Shared guidelines (all commands)

These rules appear across the command definitions and should be treated as hard constraints:

1. **User-facing output is English** — status, reports, drafts, and questions — even if the user writes in another language.
2. **Ask before mutating** — commits, pushes, MR/PR creation, Jira writes, and applying review fixes require an explicit confirmation via **AskUser** ([`lib/ask-user.md`](lib/ask-user.md): Cursor `AskQuestion` or Grok Build `ask_user_question`; chat numbered options only if neither tool exists) with a visible draft/plan.
3. **Do not guess required IDs** — missing MR IDs, ticket keys, FQDNs, or system types → ask or abort with the documented usage message.
4. **No secrets** — never print tokens, commit credentials, or put passwords/API keys into tickets or MR comments.
5. **Platform-correct markup** — GitHub GFM vs GitLab Markdown for MR/PR text; **Jira Wiki Markup** for Jira create/comment — never Markdown/GFM/ADF as the authoring dialect for those commands. For `/merge-request create|review|fix`, the forge comes from the **origin URL** (not from which CLI happens to be installed).
6. **Git safety** — no `git config` changes, no force-push to `main`/`master`, no skipping hooks, no destructive git without an explicit user request.
7. **Remote analysis is read-only** — `/remote-analyze` and `/postgres-optimize` must never write, restart services, run DDL/DML, or reload Postgres on the remote host.
8. **Parent executes all phases** — no dependency on external rule personas under `~/.cursor/rules/`. Multi-pass quality (collect/challenge, review/security, fix loops) stays as named phases inside each command.
9. **Router modules** — `/jira`, `/merge-request`, and `/remote-analyze` require a subcommand; `/postgres-optimize` loads `_common` → `collect` → `analyze` sequentially. Do not invent missing modules.

---

## Command reference

### `/commit`

Creates a Conventional Commits commit. On the default branch it can create a feature branch first. For `pitops/ansible` it never commits on `main` / `master` / `development` / `integration` / `acceptance` / `production` — feature branches are created from `development`.

| | |
|--|--|
| **Can do** | Inspect status/diff/log; plan files to stage; draft Conventional Commit message; create `type/short-description` branch; stage and commit after confirmation |
| **Cannot do** | Commit without confirmation; amend unless user-rule conditions are met; skip hooks; commit secrets (`.env`, credentials, tokens); invent a message when diff + context are insufficient; put emojis/Gitmoji in commit messages; commit on protected ansible branches (even if the user asks) |
| **Guidelines** | Prefer one logical change per commit; subject imperative, ≤72 chars, no emojis; body explains *why*; issue refs in footer; Conventional Commits mandatory; AskUser before commit; ansible: AskUser when on main/master/integration/acceptance/production |

**Usage examples**

```text
/commit
/commit fix(api): handle null response in webhook retry
/commit only stage auth files, type fix scope auth
/commit refs PROJ-789 — branch fix/webhook-race
```

---

### `/merge-request`

Router with required subcommand. Modules: [`merge-request/_common.md`](merge-request/_common.md), [`create.md`](merge-request/create.md), [`review.md`](merge-request/review.md), [`fix.md`](merge-request/fix.md).

| Subcommand | Purpose |
|------------|---------|
| `create` | Push branch and create GitHub PR / GitLab MR |
| `review` | Intensive structured code review (incl. existing threads) |
| `fix` | Apply actionable review feedback locally |

| | |
|--|--|
| **Can do** | `create`: detect forge from origin URL; draft title + Summary / Changes / Test plan; push + create via `gh`/`glab`/MCP. `review`: resolve MR ID; multi-pass review; English report; optional inline comments + GitHub `suggestion` fences. `fix`: triage threads; apply minimal fixes after confirmation; optional commit/push/reply (+ resolve GitHub threads for ✅ Fixed) |
| **Cannot do** | Run without a valid subcommand; push/create/fix without confirmation; force-push; invent fake test steps; use Jira markup in MR/PR bodies; auto-post reviews (only on explicit request); invent an MR ID |
| **Guidelines** | Subcommand required (**AskUser** or abort). Always **Read** `_common` + subcommand module. Origin URL decides the forge. Title plain text; body platform Markdown. Minimal diffs for `fix`; deepen security on `review` when Focus says so. |

**Usage examples**

```text
/merge-request create
/merge-request create feat(auth): add JWT refresh — target develop
/merge-request review !42 focus on SQL injection and auth bypass
/merge-request fix 42 only fix null-check comments, skip architecture feedback
```

---

### `/jira`

Router with required subcommand. Modules: [`jira/_common.md`](jira/_common.md), [`read.md`](jira/read.md), [`create.md`](jira/create.md), [`comment.md`](jira/comment.md).

| Subcommand | Purpose |
|------------|---------|
| `read` | Load and summarize a ticket |
| `create` | Create a PITOPS Service Desk ticket |
| `comment` | Post a comment on an existing ticket |

| | |
|--|--|
| **Can do** | `read`: validate key; fetch via MCP/REST; structured summary. `create`: draft from prompt/chat; collect required fields; create after confirmation. `comment`: draft from prompt/chat; verify ticket; post after confirmation |
| **Cannot do** | Run without a valid subcommand; invent ticket keys; create/comment without confirmation; put secrets in tickets; use Markdown/GFM instead of Wiki Markup for writes |
| **Guidelines** | Subcommand required. Always **Read** `_common` + subcommand module. Ticket content English; writes always **Jira Wiki Markup**. |

**Usage examples**

```text
/jira read PITOPS-144486
/jira create db01.pd.example.com filesystem usage above 90% on /srv — productive Transporeon storage
/jira comment PITOPS-144486 Investigation complete, FS check passed
```

---

### `/remote-analyze`

Router with required subcommand. Modules: [`remote-analyze/_common.md`](remote-analyze/_common.md), [`host.md`](remote-analyze/host.md), [`database.md`](remote-analyze/database.md), [`barman.md`](remote-analyze/barman.md).

| Subcommand | Purpose |
|------------|---------|
| `host` | General host health |
| `database` | PostgreSQL health / config overview |
| `barman` | Barman backup server health |

| | |
|--|--|
| **Can do** | Subcommand + FQDN (+ optional focus); collect → challenge (≤ 2) → report |
| **Cannot do** | Write remote files, restart services, DDL/DML, Barman backup/`cron`, change `~/.ssh/config` |
| **Guidelines** | Subcommand required. Always **Read** `_common` + type module. Absolute remote read-only. Evidence gate: every Warning/Critical cites command/SQL output. |

**Usage examples**

```text
/remote-analyze host db01.example.com
/remote-analyze database db01.example.com
/remote-analyze barman barman01.example.com
/remote-analyze database db01.example.com replication lag and long-running queries
/remote-analyze barman barman01.example.com WAL gaps for dbreporting since yesterday
/remote-analyze host app01.example.com high load and OOM in logs since 06:00
```

---

### `/postgres-optimize`

Sequential modules (no subcommand): [`postgres-optimize/_common.md`](postgres-optimize/_common.md) → [`collect.md`](postgres-optimize/collect.md) → [`analyze.md`](postgres-optimize/analyze.md).

| | |
|--|--|
| **Can do** | FQDN (+ optional focus); collect → classify → recommend → challenge (≤ 3) → report |
| **Cannot do** | Apply config, VACUUM/ANALYZE/REINDEX, terminate backends, reload Postgres, write benchmarks |
| **Guidelines** | Load modules in order. Recommendations cite metrics; version-aware; host + `pg_settings`. Absolute remote read-only. |

**Usage examples**

```text
/postgres-optimize db01.example.com
/postgres-optimize db01.example.com OLTP write-heavy, WAL disk pressure
/postgres-optimize db01.example.com focus on shared_buffers and checkpoint tuning
```

---

### `/ansible`

Creates, extends, improves, or reviews Ansible roles, playbooks, and related inventory/config. Modes: `create`, `extend`, `improve`, `review`.

| | |
|--|--|
| **Can do** | Discover repo layout, conventions, and optional `pitops/ansible` context; **all user-facing output in English** (status, plans, reports, errors, questions) including an English plan with **AskUser** before writes (mutating modes); implement or extend roles/playbooks with minimal scope; multi-pass review + security; fix loop (≤ **4**) for Critical/Major; local `yamllint` / `ansible-lint` / `ansible-playbook --syntax-check` when available; structured report with verification and follow-ups |
| **Cannot do** | Commit, push, or open MR/PR (use `/commit`, `/merge-request create`); deploy or run plays against live inventory without an explicit post-report request; embed secrets (Vault/ref names OK); apply writes without confirmation in `create` / `extend` / `improve`; invent lint or syntax-check results |
| **Guidelines** | **English only** for all user-facing output; target required for `extend`, `improve`, and `review`; `review` is findings-only; max **4** fix loops; warn on protected branches in `pitops/ansible` and defer commits to `/commit`. Inline quality lenses (minimal change, review, security; optional focus lenses). AskUser before writes. |

**Usage examples**

```text
/ansible create role nginx — Rocky 9, TLS behind HAProxy
/ansible extend roles/postgresql add WAL archiving to Barman
/ansible improve playbooks/site.yml idempotency and handlers
/ansible review roles/tp_db focus secrets and privilege escalation
```

---

## Typical workflows

```text
# Local change → review → ship
/commit feat(api): add retry jitter to webhook client
/merge-request create target develop
/merge-request review
/merge-request fix only fix critical and major inline comments

# Ops investigation → ticket trail (remote read-only)
/remote-analyze database db01.example.com replication lag
/postgres-optimize db01.example.com checkpoint pressure
/jira create disk alert investigation on db01 — productive, storage
/jira comment PITOPS-123456 Posted analysis summary and recommended next steps
/jira read PITOPS-123456

# Ansible role work
/ansible create role nginx — Rocky 9, TLS behind HAProxy
/ansible improve roles/nginx idempotency and handlers
/ansible review roles/nginx focus secrets
/commit feat(nginx): add TLS termination role
/merge-request create
```

---

## Contributing

1. Keep workflow bodies actionable and concise; prefer tables and checklists.
2. Preserve confirmation gates for any write (git, Jira, MR comments, code fixes).
3. Keep remote workflows strictly read-only.
4. Document new args with usage ✅/❌ examples in the workflow file **and** update this README.
5. Do not commit `~/.cursor/.env`, tokens, or host-specific secrets.
6. For routers (`jira`, `merge-request`, `remote-analyze`) and sequential loaders (`postgres-optimize`): keep the top-level file thin; put shared rules in `_common.md` and phases in named modules; never register module `.md` files as top-level slash-commands.
7. Preserve absolute remote read-only on ops analysis commands — never add a remote write path “just to finish” a run.
8. Do **not** reintroduce dependencies on `~/.cursor/rules` personas or a Task-dispatch multi-agent `lib/` — keep multi-pass quality as inline phases/lenses. Shared **`lib/ask-user.md`** (AskUser protocol) is allowed and required for confirmation gates.
