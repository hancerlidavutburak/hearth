# Backup map

What lives where. If the laptop dies, this page says how to get everything back.

| Local path | Kind | Backed up to | Status |
|---|---|---|---|
| `/` (Hearth core) | git | private repository `<you>/hearth-private` | |
| `projects/<app>/` | git | private repository | |

## Disaster recovery
1. Clone the Hearth core repository.
2. Clone each project repository into `projects/` (see the table).
3. Restore secrets from the password manager into the `.env` files listed in `vault-index.md`.
4. Run `scripts/install-agents` so every AI tool on the machine points at Hearth again.
