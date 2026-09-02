# Known limitations

Honest list of what v1 does not do. Useful when reading the rest of the wiki so unused schema or 501s are not mistaken for bugs.

## Product

- **Single account.** `users` can hold more than one row; there is no create/list/delete API and no roles.
- **Saved connections are global.** No per-connection ACL, no per-user connections.
- **JWTs are not revocable.** A stolen or old session token works until `exp` (12h), including after a password change on another device.
- **WebAuthn ceremonies are in memory.** Multi-process / multi-replica backends need sticky routing for the two-call register/login/step-up flow.
- **Row editor needs a primary key.** Relations without one are read-only. Only Postgres is editable; MySQL, SQLite, SQL Server are browse + SQL.
- **`saved_queries` has no API and no UI.** The SQL console snippet rail is hardcoded.
- **No `pg_restore`**, no backup retention, no schedule. Dumps are files in `AGENT_BACKUP_DIR`.
- **No streaming** of large result sets; everything is materialized, then capped at `PG_MAX_ROWS`.
- **Read-only mode is a regex** over the statement text, not `default_transaction_read_only`. Use a read-only DB role for a hard guarantee.
- **Database create/drop and activity** always target the local install, even if the switcher is on a remote connection.
- **Discovery does not create connections.** Seeing MySQL on 3306 is informational.
- **In-app auto-update** is PM2 + Docker only. `scripts/deploy.sh` / git checkouts get a banner and copy-paste notes.
- **Docker service control is off.** The agent cannot `systemctl` the host from a container.
- **No rollback UI** after an update.
- **Windows** is PM2-zip only; no systemd story.

## Security / ops

- CORS is a single origin, not a list (WebAuthn origins *are* a list).
- `NEXT_PUBLIC_API_URL` is compile-time. Wrong value = rebuild.
- Rotating `PG_SECRET_KEY` orphans saved connections.
- Bug reports from official builds create public GitHub Issues on this repo (title/description as typed).

## Schema that exists for later

| Thing | Status |
| --- | --- |
| `users.display_name` | unused |
| `saved_queries` | unused |
| Multi-user FKs on queries | unused |

That is the end of the reading path. For day-to-day lookup, jump to [[API-Directory]] or [[Configuration]].
