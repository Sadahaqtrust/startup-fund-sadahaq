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

## CI/CD (Kiro web / Kiro mobile)

1. Edit in Kiro web or Kiro mobile (or any git client). Work on a branch and open a pull request, or commit to `main`.
2. **CI** (`.github/workflows/ci.yml`) checks the changed files: JSON parses, Python compiles, JavaScript parses.
3. **CD**: every 2 minutes the deploy agent on `het` checks `main`. When CI has passed it applies your change to the live files, restarts `startup-fund-backend.service` and checks the site.
4. On any failure it rolls back to the previous files. The result shows on the commit as the **deploy/het** status.

Only the lines you change are deployed. Lines shown as `REDACTED` keep their real values on the server; do not edit those lines.
Changes made directly on the server are pushed back here by the daily sync (03:30 IST).

Manual commands on the server:

```bash
ssh het
python3 /root/gh-sync/gh_deploy.py --host het --only startup-fund-sadahaq     # deploy main now
python3 /root/gh-sync/gh_app_sync.py --host het --only startup-fund-sadahaq   # push live server changes to GitHub
```

Not included in the repo: .env files, keys, databases, media (audio/video), archives, uploads, node_modules, files over 20 MB.
