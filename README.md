# gee-python-ops

A Claude Code / AI agent skill for **Google Earth Engine (GEE) Python API** operations.

Covers the full GEE Python workflow: task submission, batch monitoring, Google Drive download, asset management, and asset upload — all from Python without opening the GEE web console.

---

## What's Inside

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill definition with copy-paste code snippets |
| `references/utils.py` | Importable utility functions |

---

## Features

- **Task submission** — Export images/tables to Asset or Google Drive, batch loops with rate limiting
- **Memory error fix** — `tileScale` parameter for `reduceRegions` / `reduceRegion` out-of-memory failures
- **Task monitoring** — State summary, keyword filtering, error message extraction, cancellation
- **Google Drive download** — Single file and batch download using EE OAuth credentials (no extra auth flow)
- **Asset management** — Check existence, export images/FeatureCollections to Drive
- **Asset upload** — Four methods: earthengine CLI + GCS, Python API + GCS, Google Colab (free), CLI direct

---

## Key Insight: Drive API with EE Credentials

The EE OAuth token already includes the `drive` scope, so you can call the Google Drive API directly without a separate OAuth flow:

```python
from ee import oauth
from google.oauth2.credentials import Credentials
from googleapiclient.discovery import build

# Use ee.oauth.CLIENT_ID / CLIENT_SECRET — NOT hardcoded values
creds = Credentials(
    token=None,
    refresh_token=c['refresh_token'],
    token_uri='https://oauth2.googleapis.com/token',
    client_id=oauth.CLIENT_ID,
    client_secret=oauth.CLIENT_SECRET,
    scopes=c['scopes'],
)
service = build('drive', 'v3', credentials=creds)
```

---

## Requirements

```bash
pip install earthengine-api google-api-python-client google-auth
```

Authenticate once:

```python
import ee
ee.Authenticate()
ee.Initialize(project='your-ee-project')
```

---

## Usage as a Skill

Place this directory in your skills folder (e.g. `~/.agents/skills/gee-python-ops/`) and reference it from your Claude Code or agent setup.

Import utilities directly:

```python
from references.utils import ee_init, task_summary, task_check, asset_exists
from references.utils import get_drive_service, download_drive_files

ee_init('your-ee-project')
tasks = task_summary()
task_check('my_export', tasks)
```

---

## License

MIT
