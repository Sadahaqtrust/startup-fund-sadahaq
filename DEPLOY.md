# startup-fund-sadahaq

Startup fund site

Synced automatically from the live server by `gh_app_sync.py`. This file is regenerated on every sync.

| Field | Value |
|---|---|
| Host | `het` |
| Domains | `startup-fund.sadahaq.org`, `startupfund.sadahaq.org` |
| Last sync | see latest commit date |

## Sources on the server

| Server path | Repo path |
|---|---|
| `/var/www/startup-fund.sadahaq.org` | `/` |

## Services

| Unit | State | WorkingDirectory | ExecStart |
|---|---|---|---|
| `startup-fund-backend.service` | activating | `/root/startup-fund-backend` | `/usr/local/bin/uvicorn main:app --host 127.0.0.1 --port 8118 --workers 2` |

## Environment

Secrets are not in this repo. Required variable names (values live in the server `.env`):

- none found

## Run / deploy from Kiro (web or mobile)

```bash
ssh het
# live code: /var/www/startup-fund.sadahaq.org
systemctl restart startup-fund-backend.service
# re-sync this repo from the live server:
python3 /root/gh-sync/gh_app_sync.py --host het --only startup-fund-sadahaq
```

Not included: .env files, keys, databases, media (audio/video), archives, uploads, node_modules, files over 20 MB. Code changes pushed here are not auto-deployed; copy them to the server path above and restart the unit.
