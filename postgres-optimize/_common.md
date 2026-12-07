# PostgreSQL Optimize — shared module

Loaded by `/postgres-optimize` before collect/analyze. Do not run as a standalone command.

## Absolute remote read-only (never override)

**Inspection + advisory recommendations only on the remote host.** Never apply settings, reload, restart, VACUUM/ANALYZE/REINDEX, or terminate backends — not even to “complete” the run.

When in doubt on a remote command → **skip**; list under **Commands skipped**.

### Allowed (remote)

- Files: `cat`, `head`, `tail` (non-interactive)
- State: `systemctl status|is-active|is-enabled` only
- Inventory: `df`, `df -i`, `free`, `uptime`, `uname`, `hostname`, `ls`, `find` (no delete/write exec), `ss`, `ip`, `lsblk`, `mount`, `findmnt`, `ps`, `vmstat`, `iostat`, `pidstat`, `sysctl` (read), `journalctl` (capped)
- PostgreSQL: SELECT-only / `\l` `\du` `\dx` non-mutating; read `postgresql.conf`, `postgresql.auto.conf`, `pg_hba.conf` via `cat`; `sudo -u <pg_user> psql …` only when SELECT-only
- WAL size: `du -sh` on pg_wal path (read)

### Forbidden (remote — never)

- Writes / redirects / `tee` / `sed -i` / editors / package installs
- `systemctl start|stop|restart|reload|enable|disable|mask`
- DML/DDL; `VACUUM`, `ANALYZE`, `REINDEX`, `CHECKPOINT`, `CLUSTER`, `REFRESH MATERIALIZED VIEW`
- `pg_reload_conf()`, `pg_rotate_logfile()`, `pg_terminate_backend()`, `pg_cancel_backend()`
- Write benchmarks: `pgbench` (writes), `fio` write tests, stress tools
- Mutating `~/.ssh/config` or remote files

## Analysis loop

Execute all passes in this chat (parent agent). Parallel SSH is fine for independent **read-only** collect. Challenge is sequential.

```text
Validate → SSH
       → Collect (keep notes in-session) → Classify + draft recs
       → Challenge loop (≤ 3) → Final report
       → optional deeper-dive AskQuestion (remote still read-only)
```

| Exit | Behavior |
|------|----------|
| No High-priority rec without evidence; evidence gate OK | Finalize report |
| Max challenge loops = **3** | Stop; mark disputed recs as unverified |
| User cancel | Stop; no further remote commands |

**Challenge:** Every 🔴 High recommendation needs cited metrics + host context. May trigger **one** extra read-only collect per loop. Never mutate the database to “prove” a tip.

### Focus depth (optional lenses)

| Signal | Extra depth |
|--------|-------------|
| Network / replication path | Connectivity / lag path signals |
| Outage / SEV language | Severity framing for Critical findings |

## Shared Phase 0–1

### Phase 0: Validate

1. FQDN = first token after `/postgres-optimize`; focus = rest (optional)
2. FQDN: ≥1 dot, no spaces; prefer lowercase
3. Invalid/missing → AskQuestion or abort (router message)

### Phase 1: SSH check

```bash
ssh -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=accept-new "<fqdn>" 'hostname -f && echo OK'
```

On failure: report; do not mutate SSH config. Then **Read** `collect.md`.

## Principles

1. Evidence-based, workload-driven, version-aware
2. Host RAM/CPU/disk + `pg_settings` together — no generic boilerplate
3. Summarize; redact secrets
4. Recommendations advisory — user applies outside this command
5. Fail gracefully; list skipped checks

## Error handling

| Problem | Action |
|---------|--------|
| Bad FQDN | AskQuestion or abort |
| SSH fail | Report; stop |
| PG auth fail | OS + file discovery; note gap |
| No `pg_stat_statements` | Use database/table stats; note limit |
| Stats recently reset | Warn ratios may be misleading |
| Standby | Tune for recovery/read; note primary may differ |
