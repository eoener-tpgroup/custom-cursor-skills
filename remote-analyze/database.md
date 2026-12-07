# Remote Analyze — subcommand: database

Loaded by `/remote-analyze database …` after `remote-analyze/_common.md`. Do not run as a standalone command.

**Invocation:** `/remote-analyze database <fqdn> [focus]`

Shared safety, Phase 0–1: see `_common.md`. For tuning recommendations use `/postgres-optimize`.

## Arguments

| # | Argument | Required | Description |
|---|----------|----------|-------------|
| 1 | **FQDN** | yes | PostgreSQL host |
| 2 | **Focus** | no | e.g. `replication lag and long-running queries` |

```
✅ /remote-analyze database db01.example.com
✅ /remote-analyze database db01.example.com replication lag and long-running queries
```

## Pass map

| Pass | Lens | Output notes |
|------|------|--------------|
| Collect OS | Host reliability | mounts, PG processes, units, disk on data/WAL |
| Collect PG | Database reliability | cluster role, replication, WAL/archiver, connections, locks |
| Optional | Tuning signals | perf signals if focus is slow queries / cache / bloat |
| Challenge | Evidence gate | Drop unevidenced claims |
| Optional | Incident framing | SEV if replication/archiver Critical |

## Workflow (after Phase 0–1)

### Phase 2: Discover layout + connect (read-only)

- Processes: `ps aux | grep -E '[p]ostgres|[p]g_'`
- Units: `systemctl status 'postgresql*' --no-pager`
- Paths: `/srv/*/`, `/etc/postgresql/`, `/var/lib/postgresql/`; `tp_db` → socket `/srv/<service>/`, user ≈ service name
- Version: `psql --version` or `SELECT version();`

Prefer:

```bash
sudo -u <pg_service_user> psql -h /srv/<service_name> -U <pg_service_user> -d postgres -Atqc "SELECT version();"
```

No passwords in commands — peer/unix only. Auth fail → OS/file discovery only.

### Phase 3: Collect PostgreSQL (SELECT-only)

Summarize; do not dump raw megabytes. Cap activity/log tails.

| Category | Sources |
|----------|---------|
| Cluster | `version()`, `pg_is_in_recovery()`, `pg_control_system()` |
| Settings | `max_connections`, `shared_buffers`, `work_mem`, `wal_level`, `archive_mode`, `max_wal_senders`, `hot_standby` |
| Databases | sizes, encoding, conn limits |
| Connections | `pg_stat_activity` by state; >5 min; `idle in transaction` |
| Replication | `pg_stat_replication`, slots |
| WAL / archive | `pg_stat_archiver`, WAL dir size, LSN vs replay on standby |
| Perf signals | `pg_stat_database`, bgwriter/checkpointer, temp files, deadlocks |
| Maintenance hints | `pg_stat_user_tables` last vacuum/analyze; catalog bloat estimates only |
| Extensions / roles / tablespaces | installed exts; roles **without** password hashes; tablespace locations |
| Locks | blocking summary `pg_locks` + activity |

### Phase 4: OS database context

Data/WAL `df -h`; `systemctl is-active`; `journalctl -u <pg_unit> --no-pager -n 100` or PG log tail (read-only).

**Focus:** e.g. replication → lag/slots/recovery first with extra depth; keep checklist unless scope limited.

Keep collect notes in-session (OS + PG passes). Remote stays read-only.

### Phase 5: Challenge loop (≤ 2)

Same as `_common`: no unevidenced Critical/Warning; optional one read-only recollect per loop.

### Phase 6: Report

```markdown
# Remote Analysis: database @ <fqdn>

## Executive Summary
…

**Overall status:** ✅ Healthy / ⚠️ Warnings / ❌ Critical issues

## Target
| Field | Value |
|-------|-------|
| System type | database |
| FQDN | … |
| Focus / context | … or — |
| SSH user | … |
| PostgreSQL version | … |
| Cluster role | Primary / Standby |
| Analysis time | … (UTC) |

## Findings
### ✅ Healthy
### ⚠️ Warnings
### ❌ Critical

## Detailed observations
### Cluster & configuration
### Connections & locks
### Replication & WAL
### Performance / maintenance signals

## Focus investigation
## Commands skipped
## Recommended next steps
```

Advisory only on the remote host. Point to `/postgres-optimize <fqdn>` when tuning is the next step.

### Phase 7: Optional deeper dive

Ask unless focus fully covered. Options: replication, connections/locks, WAL/archive, vacuum/bloat, logs, **No — done**. Still read-only.
