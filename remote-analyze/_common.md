# Remote Analyze — shared module

Loaded by `/remote-analyze` before every subcommand. Do not run as a standalone command.

## Absolute remote read-only (never override)

**Inspection only on the remote host.** No exception for focus, urgency, user pressure, or “needed to finish the report.” When in doubt on a remote command → **skip** and list under **Commands skipped**.

### Allowed (remote)

- Files: `cat`, `head`, `tail` (non-interactive)
- State: `systemctl status|is-active|is-enabled` (never start/stop/restart/reload/enable/disable/mask)
- Inventory: `df`, `df -i`, `free`, `uptime`, `uname`, `hostname`, `ls`, `find` (no `-delete` / write `-exec`), `ss`, `ip`, `lsblk`, `mount`, `findmnt`, `ps`, `vmstat`, `iostat`, `pidstat`, `journalctl` (read-only, capped), `sysctl` (read)
- PostgreSQL: `psql` **SELECT-only** / `\l` `\du` `\dx` that do not modify; `sudo -u <pg_user> psql …` only when still SELECT-only
- Barman: `barman check|status|list-server|list-backup|show-backup|show-servers|diagnose|list-wal|list-files` only

### Forbidden (remote — never)

- Writes: `rm`/`mv`/`cp`/`touch`/`chmod`/`chown`/`mkdir`, redirects `>`/`>>`, `tee`, `sed -i`, editors
- Packages: `apt`/`yum`/`dnf`/`pip install`
- PostgreSQL side effects: DML/DDL, `VACUUM`, `ANALYZE`, `REINDEX`, `CHECKPOINT`, `CLUSTER`, `REFRESH MATERIALIZED VIEW`, `pg_reload_conf()`, `pg_rotate_logfile()`, `pg_terminate_backend()`, `pg_cancel_backend()`
- Barman writes: `backup`, `recover`, `delete`, `switch-wal`, `cron`, `rebuild-xlogdb`, `put-wal`
- Changing `~/.ssh/config` or remote files to “fix” connectivity

## Analysis loop

Execute all passes in this chat (parent agent). Parallel SSH checks are fine for independent **read-only** collect slices. Challenge is sequential.

```text
Validate → SSH check
       → Collect (type module; keep notes in-session) → Challenge (≤ 2)
       → Report → optional deeper-dive AskQuestion (remote still read-only)
```

| Exit | Behavior |
|------|----------|
| No Critical/Major without evidence | Stop challenge loops; Report |
| Max challenge loops = **2** | Stop; list unresolved disputes in Report |
| User cancels / abort | Stop; no further remote commands |

**Challenge loop:** Re-read collect notes; drop claims without command/SQL evidence; may run **one** additional read-only collect pass per loop. Never “fix” the host.

### Focus depth (optional lenses)

Deepen collect when focus matches; still absolute remote read-only:

| Signal | Extra depth |
|--------|-------------|
| Network / ports / LB / firewall / SSH path | Listeners, path, connectivity signals |
| SEV / outage / paging language | Severity framing for Critical findings |
| Secrets exposure in logs | Redact; note exposure without printing secrets |
| `database` + perf / slow queries | Query/cache/bloat signals (or hand off to `/postgres-optimize`) |
| `database` / `barman` | Cluster/backup reliability context |

## Shared Phase 0–1 (every subcommand)

### Phase 0: Validate arguments

1. Parse after `/remote-analyze`: subcommand (token 1), FQDN (token 2), focus (rest, optional)
2. Subcommand ∈ `{host, database, barman}` (lowercase)
3. FQDN: ≥1 dot, no spaces, hostname-safe chars; prefer lowercase
4. Invalid/missing → AskQuestion or abort (router message)

### Phase 1: SSH connectivity (read-only)

```bash
ssh -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=accept-new "<fqdn>" 'hostname -f && echo OK'
```

On failure: report unreachable / auth / host key — **do not** mutate SSH config. Note `whoami`/`id` if connected; sudo only for read-only inspection later.

## Analysis principles

1. Evidence-based — cite command/SQL output; mark assumptions
2. Focus-aware — deepen focus early; keep standard checklist unless user limited scope
3. Summarize — no megabyte dumps
4. Environment-aware — `/srv/<service>/`, `tp_db`, Barman paths when detected
5. Fail gracefully — partial OK; list gaps
6. Redact secrets

## Error handling

| Problem | Action |
|---------|--------|
| Bad args | AskQuestion or abort |
| SSH fail | Report; stop collect |
| Permission denied | Skip check; continue |
| PG/Barman auth/missing | OS/file fallback; note gap |
