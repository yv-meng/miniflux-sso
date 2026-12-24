# Miniflux RSS Hub (miniflux-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Miniflux.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream Miniflux
  `/healthcheck` endpoint (default `http://127.0.0.1:8080`).
- **Webhook bridge**: `POST /v2/proxy/miniflux-sso/api/webhook` normalizes Miniflux event payloads
  (`type`/`action` or `event` strings; `entry`/`feed`/`user`/`data` blocks or flat fields):
  - entries: `entry-created`/`entry-updated`/`entry-starred`/`entry-read` (low), `entry-deleted`/`entry-event` (medium)
  - feeds: `feed-created`/`feed-updated` (low), `feed-failed`/`feed-deleted` (high), `feed-event` (medium)
  - users / auth: `user-created`/`user-updated` (medium), `user-deleted`/`login-failed`/`password-changed` (high),
    `login-success` (low)
  - categories / integrations / API keys: `category-*`, `integration-*`, `api-key-*`
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=miniflux-sso --name="Miniflux RSS Hub" \
  --adapter=miniflux --upstream=http://127.0.0.1:8080 \
  --repo=https://github.com/yv-meng/miniflux-sso --version=1.0.0
python3 test_deb_local.py miniflux-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/miniflux-sso.sock` | TOS platform proxy |
| `/usr/local/miniflux-sso/data`, `logs` | config + audit logs |
| system user/group `miniflux-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
