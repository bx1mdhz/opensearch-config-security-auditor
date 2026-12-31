# OpenSearch Config Security Auditor

Offline OpenSearch config auditor: security plugin, TLS, Dashboards exposure, snapshots, audit logs, limits and cluster hardening.

By **KADIM Mohamed**. Defensive/offline only: it analyses text you provide
from your own systems, never connects to any server, needs no credentials,
redacts secret-looking values, and never stores the raw input.

![KADIM Mohamed](static/signature.svg)

## Run the web UI (port 3131)

```bash
pip install -r requirements.txt
python app.py          # http://127.0.0.1:3131
```

## CLI

```bash
python cli.py --demo good
python cli.py --demo bad
python cli.py --demo mixed
python cli.py --file my-config.txt --out report.md
python cli.py --text "opensearch_port_publicly_exposed = true" --no-save
python cli.py --list
```

## Tests

```bash
pip install -r requirements-dev.txt
python -m pytest -q
```

## Checks (40)

- [critical] OpenSearch port 9200/9300 is publicly exposed (network)
- [critical] Authentication is disabled (auth)
- [critical] Anonymous access is allowed (auth)
- [critical] Default/example credentials are still in use (auth)
- [high] Admin account is shared by many people (auth)
- [high] Least-privilege roles are not configured (auth)
- [medium] Read-only and write users are not separated (auth)
- [medium] No password policy is enforced (auth)
- [high] TLS is disabled for client connections (tls)
- [high] Old TLS minimum version allowed (tls)
- [high] TLS certificate verification is disabled (tls)
- [medium] Mutual TLS / client certificates are not required (tls)
- [high] OpenSearch binds 0.0.0.0 (all interfaces) (network)
- [medium] No firewall allowlist in front of the service (network)
- [critical] Admin/management interface is publicly exposed (network)
- [high] Replication/cluster traffic is not encrypted (replication)
- [critical] Replication/cluster traffic is not authenticated (replication)
- [high] Data is not encrypted at rest (storage)
- [medium] No backup schedule is defined (backup)
- [high] Backups are not encrypted (backup)
- [medium] Backup restore has not been tested recently (backup)
- [high] Data directory is world-writable (777) (storage)
- [high] Config file is world-writable (777) (operations)
- [high] Plaintext passwords are stored in config (auth)
- [high] Audit logging is off (logging)
- [medium] Failed logins are not logged (logging)
- [low] Logs are plain text, not JSON (logging)
- [medium] Log rotation is not configured (logging)
- [medium] Debug mode is enabled in production (logging)
- [high] OpenSearch runs as root (operations)
- [low] OpenSearch version is over 180 days old (operations)
- [low] Config changes are not tested before reload (operations)
- [medium] No alerting on auth failures / errors (monitoring)
- [medium] No maximum connections limit is set (limits)
- [medium] No query/request timeout is set (limits)
- [medium] No CPU/memory resource limits per user (limits)
- [low] Slow query logging is off (monitoring)
- [high] Metrics endpoint is publicly exposed (monitoring)
- [high] Secrets are plaintext in environment variables (auth)
- [high] Service is not network-segmented from apps (network)

## License

MIT — see LICENSE.
