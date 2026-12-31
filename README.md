# LocalForge 1.0.6 (Windows x64)

LocalForge is a Windows desktop tool for API testing and performance testing, with a Security module planned for a future release. It runs offline and stores all collections, environments, scripts, and reports in a normal folder on your PC. No account or cloud sync is required.

## Download

- **Installer:** `LocalForge-Setup-1.0.6-x64.exe` (Windows x64, unsigned)
- **Links:** [Releases](https://github.com/Koushik-gitcloudAI/LocalForge/releases) | [Tags](https://github.com/Koushik-gitcloudAI/LocalForge/tags)
- **Size:** `122,628,515` bytes (~116.95 MB)
- **SHA-256:** `48B89D79BFA0D641A05B96548475096CFF998F1F5F7D94BADFCBE1DB056E76D8`

## Features

### API Testing
- **Request Builder:** Supports `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, and `OPTIONS` with query params, headers, auth (`Bearer`, `Basic`, `API Key`, or inherited from parent), and bodies (`raw`, `form-data` with file uploads up to 512 KiB, `urlencoded`, and GraphQL).
- **Collections & Environments:** Organize requests in nested folders, import and export Postman v2.0/v2.1 collections and environments, copy requests as cURL, and use `{{variable}}` placeholders or dynamic variables (`{{$guid}}`, `{{$timestamp}}`, `{{$randomEmail}}`, etc.) with precedence `Local > Data > Environment > Collection`.
- **Scripts:** Write pre-request and test scripts in JavaScript (isolated Web Worker with `pm.*`, `CryptoJS`, XXE-safe `xml2Json`, and Draft-07 `jsonSchema`), Python, or Java. Language is detected automatically when pasting code.
- **Collection Runner & Reports:** Run full collections or specific folders with custom iterations and delays, rerun any request in a new tab, and save offline HTML reports locally.
- **Secret Masking:** Passwords, tokens, and keys are masked in the UI. Use the eye icon to show or hide values.

### Performance Testing
All three modes share a single live results dashboard:
- **No code:** Search your collection tree (`Ctrl+K`), check the APIs or folders you want to test, set virtual users, duration or iterations, think delay, and thresholds, then run directly.
- **Low code (Flow Builder):** Pick APIs into a step-by-step flow and add pre-request or post-response rules (generate values, read CSV/JSON datasets, extract JSONPath, assert status codes or latency). Run the flow directly or export it as a Python Locust `.py` script with literal secrets redacted to environment variables.
- **Custom code (Locust):** Write and run Python Locust scripts with Target Host, Spawn Rate (`-r`), Stop Timeout, Tags (`--tags`), User Classes, Thresholds, environment variables (`os.environ`), and 5 starter templates (`Sequential`, `Parallel`, `Multi-Host`, `Tagged`, `Dataset`).
- **Results Dashboard:** Live updates across 6 tabs (Response, Statistics, Charts, Failures, Exceptions, and Logs) with offline HTML and JSON report exports.

### Security (Coming Soon)
- Reserved tab for a future release.

### Desktop & Runtimes
- **Top bar:** Switch between API, Performance, and Security, change the active environment or workspace, open Settings, and view live CPU/RAM usage.
- **Bottom bar:** Shows status for Backend, JS, Python, Locust, and Java. Click any item to install or configure it.
- **Local & Private:** Uses a loopback-only local backend, strict CSP, Electron Fuses, symlink-safe workspace checks, and per-user app settings (`settings.json`) kept outside your workspace folder.

## Screenshots

### API Workbench
![API Workbench](Images/Main_window.png)

### Collection Runner & Reports
![Collection Runner Execution](Images/execution.png)
![Collection Runner Results](Images/results.png)
![Exported HTML Report](Images/resultsexport.png)

### Performance Testing
![Performance - No code](Images/nocodeperfomance.png)
![Performance - Low code Flow Builder](Images/lowcode.png)
![Performance - Custom code (Locust)](Images/customcode.png)

### Settings & Workspace
![Settings](Images/settings.png)
![Workspace Folder Layout](Images/workspacefolder.png)

## Installation (Windows)

1. Download `LocalForge-Setup-1.0.6-x64.exe` from the [Releases](https://github.com/Koushik-gitcloudAI/LocalForge/releases) page.
2. Verify the SHA-256 hash below (recommended).
3. Run the installer and follow the setup steps. Because the installer is unsigned, Windows SmartScreen may show a warning. If the hash matches, click **More info -> Run anyway**.
4. Launch LocalForge and pick a folder for your workspace.

### Verify SHA-256

Run this in PowerShell inside the folder where you downloaded the installer:

```powershell
Get-FileHash .\LocalForge-Setup-1.0.6-x64.exe -Algorithm SHA256
```

Expected output:

```text
48B89D79BFA0D641A05B96548475096CFF998F1F5F7D94BADFCBE1DB056E76D8
```

### Uninstall

Open **Windows Settings -> Apps -> LocalForge -> Uninstall**. Your workspace folder and saved files are not deleted.

## Quick Start

### API Testing
1. Open LocalForge and choose or create a workspace folder.
2. Click the **Import** icon next to **Collections** or **Environments** in the left sidebar (or copy JSON files into `modules/api/` and click **Refresh**).
3. Pick an environment from the top bar if needed, open a request, and click **Send**.
4. To run multiple requests, open **⋮ -> Run Collection** (or run a folder) and check saved HTML reports under **Reports**.

### Performance Testing
1. Switch to **Performance** in the top bar.
2. Import collections, environments, `.py` scripts, or `.csv`/`.json` datasets in the left sidebar.
3. Choose a mode:
   - **No code:** Select APIs or folders, set virtual users and duration, and click **Run test**.
   - **Low code:** Click **+ Add** on APIs to build a flow, add rules or assertions, and run it or click **Generate Locust .py**.
   - **Custom code:** Make sure Python and Locust are green in the bottom bar (install them from **Settings -> Runtimes** if missing), load a template or write a script, and click **Run Locust test**.
4. View live metrics in the Results panel and export HTML or JSON reports when done.

## Workspace Layout

```text
workspace/
├── modules/
│   ├── api/
│   │   ├── collections/     # Postman-compatible collection JSON files
│   │   ├── environments/    # Environment JSON files
│   │   └── reports/         # Saved offline HTML API reports
│   ├── performance/
│   │   ├── collections/     # Performance collections
│   │   ├── environments/    # Performance environments
│   │   ├── scripts/         # Python / Locust (.py) scripts
│   │   ├── datasets/        # CSV / JSON data files
│   │   └── reports/         # Saved offline HTML performance reports
│   └── security/            # Reserved (Coming Soon)
├── .localforge/             # Workspace config & metadata
└── .trash/                  # Soft-deleted items
```

## Settings & Optional Runtimes

Click the gear icon in the top bar to open **Settings**:
- **General:** Toggle confirmation prompts before running tests and set the CPU/RAM refresh interval (default 300 sec).
- **API / Performance:** Set default timeouts, redirect handling, max virtual users, and max saved HTML reports per module.
- **Runtimes:** Check detected runtimes, set custom paths, or install/uninstall:
  - **Python 3.12** (per-user via `winget`)
  - **Locust** (installed in an isolated virtualenv managed by LocalForge)
  - **Java / Temurin JDK 17** (via `winget`, may prompt UAC)
- **Permissions:** Manage allowed HTTP/HTTPS origins.

## Notes & Troubleshooting

- **Optional runtimes:** Custom code load tests need Python 3.9+ and Locust. Java API scripts need JDK 11+.
- **Red status pill (Python / Locust / Java missing):** Click the pill in the bottom bar to open **Settings -> Runtimes** and install or set the path.
- **Files copied manually do not appear:** Check that they are inside `modules/api/` or `modules/performance/` and click **Refresh**.
- **Custom code host error:** Set **Target Host** to a base origin URL (such as `https://api.example.com`) or set `host = ...` on your `HttpUser` class.
- **Cross-origin redirect blocked in Performance:** Turn off **Follow HTTP redirects** in Load settings to inspect the raw `301`/`302` response, or allow the target origin under **Settings -> Permissions**.
- **Exporting files:** Exported collections and environments may contain stored secrets. Remove sensitive values before sharing them.

## Support

Report bugs or request features by opening an issue on [GitHub](https://github.com/Koushik-gitcloudAI/LocalForge) with reproduction steps, screenshots, and redacted examples, or email `senapati.koushik.99@gmail.com`.
