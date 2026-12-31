# LocalForge — v1.0.6 (Windows x64)

LocalForge is a local-first Windows desktop workbench for **API testing** and **Performance testing** *(with **Security** coming soon)*. It stores everything in a plain folder on your computer—no cloud account required.

**Release artifact**
- **File:** `LocalForge-Setup-1.0.6-x64.exe` (unsigned)
- **Size:** `122,628,515` bytes (~116.95 MB)
- **SHA-256:** `48B89D79BFA0D641A05B96548475096CFF998F1F5F7D94BADFCBE1DB056E76D8`

---

## Features

### API Workbench
- **Request Composer:** Send `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, and `OPTIONS` requests with query parameters, headers, body modes (`raw`, `form-data`, `urlencoded`), and auth (`Bearer`, `Basic`, `API Key`, or `Inherit from parent`).
- **Collections & Environments:** Organize requests in nested folders, import/export Postman v2.0/v2.1 collections (incl. path variables, trailing protocol colons, string headers, GraphQL bodies, item-level `auth` fallback, multipart `form-data` with file attachments up to `512 KiB`, and `disabled: true` flags) and environments, copy as cURL, and use `{{variable}}` placeholders plus dynamic variables (`{{$guid}}`, `{{$timestamp}}`, `{{$isoTimestamp}}`, `{{$randomInt}}`, `{{$randomEmail}}`, etc.) with precedence `Local > Data > Environment > Collection`.
- **Scripting:** Line-numbered editor supporting **JavaScript** (in an isolated Web Worker with `pm.*` APIs, `pm.iterationData`, live `pm.request.headers`/`body`/`auth`, full `pm.sendRequest` response assertions, `CryptoJS` `MD5`/`SHA1`/`SHA256`/`HMAC` + encoders, bounded XXE-safe `xml2Json`, and Draft-07 `jsonSchema` assertions), **Python**, and **Java** with automatic language detection on paste.
- **Collection Runner & Reports:** Run full collections or individual folders with configurable iterations and delays (collection-level pre-request scripts run once per run), rerun any single request in a new tab, and keep offline HTML run reports right under **Reports** (with configurable overall retention).
- **Secret Masking:** Stored secrets are masked in the UI; click the eye icon to reveal or hide the stored value or `{{variable}}` reference.

### Performance Testing
Three modes share one consistent, **Locust-style live Results dashboard**:
- **No code:** Browse collections as a searchable folder tree (`Ctrl+K` focuses search), select/unselect individual APIs or folders, edit requests including structured `urlencoded` fields and multipart `form-data` with file attachments (up to `512 KiB`), inherit auth and collection variables, toggle **Follow HTTP redirects**, run collection & request pre-request scripts (and post-response `test` scripts on single-API **Test**) with `pm.environment`/`pm.collectionVariables` changes persisted back to disk (preserving Postman metadata such as `description` and `type`), set VUs, duration or iterations, think delay, and thresholds, and run directly.
- **Low code (Flow Builder):** Pick only the APIs you need into a step-by-step flow, add grouped **Pre-request** and **Post-response** rules (`Generate`, `Data & Flow`, `Extract`, `Assert`) with dataset file/column dropdowns (including Excel UTF-8 BOM CSVs), quoted JSONPath (`$['key-name'][0].field`), and multi-code status checks (`200,201`). Save flows, run them directly, or export a ready-to-run **Locust `.py`** script with `urlencoded` / `form-data` fidelity, BOM-safe dataset loaders, and literal secrets redacted to environment variables.
- **Custom code (Locust):** Write and run standard Python **Locust** load scripts with Target Host (optional if `host` is set on the `HttpUser` class), Spawn Rate (`-r`), Stop Timeout, Include/Exclude Tags (`--tags`), User Classes, Thresholds, opt-in Env / Collection variables (`os.environ`), dataset loader snippets, and **5 starter templates** (`Sequential`, `Parallel`, `Multi-Host`, `Tagged`, `Dataset`).
- **Unified Results Dashboard:** Live streaming updates with 6 tabs: **Response** (for single-API smoke `Test` checks), **Statistics** (sortable per-endpoint table + `Aggregated` row; percentiles use reservoir sampling above 20,000 samples on the native engine), **Charts** (`RPS / Fail/s`, `Avg / P95 / P99` latency, `Virtual Users` with hover tooltips), **Failures**, **Exceptions** (with expandable tracebacks), and **Logs**. Export offline **HTML** and **JSON** reports anytime.

### Security *(Coming Soon)*
- Dedicated Security workspace slot reserved for a future release.

### Desktop Experience & Local Runtimes
- **Top bar:** Switch between **API**, **Performance**, and **Security**, choose the active environment, switch workspaces, open **Settings**, and monitor live CPU/RAM usage.
- **Accessible & restrained dark UI:** Consistent compact desktop sizing across API and Performance with sticky top `Save`/`Cancel` controls while editing variables, line-numbered code and raw JSON body editors, WCAG AA contrast, full keyboard navigation and dialog `Escape` stacking, safe default focus (`Cancel`) on destructive confirmations, and `prefers-reduced-motion` support.
- **Bottom status bar:** Color-coded status for **Backend**, **JS**, **Python**, **Locust**, and **Java**—click any item to manage it.
- **Per-installation Settings:** Stored privately in your Windows user app-data folder (`settings.json`), separate from shared workspace folders.
- **Hardened & Offline-First:** Runs on a loopback-only local backend with strict Content Security Policy, Electron Fuses, and symlink-safe workspace checks.

---

## Screenshots

### API Workbench
![API Workbench](Images/Main_window.png)

### Collection Runner & Reports
![Collection Runner Execution](Images/execution.png)
![Collection Runner Results](Images/results.png)
![Exported HTML Report](Images/resultsexport.png)

### Performance Testing
![Performance — No code](Images/nocodeperfomance.png)
![Performance — Low code Flow Builder](Images/lowcode.png)
![Performance — Custom code (Locust)](Images/customcode.png)

### Settings & Workspace Layout
![Settings](Images/settings.png)
![Workspace Folder Layout](Images/workspacefolder.png)

---

## Quick Install (Windows)

1. Download `LocalForge-Setup-1.0.6-x64.exe` from this release.
2. *(Recommended)* Verify the SHA-256 checksum below.
3. Run the EXE and follow the NSIS installer wizard. *(Unsigned installer — Windows SmartScreen may show a warning.)*
4. Launch LocalForge and choose a folder for your workspace on first run.

### Verify Download (SHA-256)

1. Open **PowerShell** in the folder containing the downloaded installer.
2. Run:
   ```powershell
   Get-FileHash .\LocalForge-Setup-1.0.6-x64.exe -Algorithm SHA256
   ```
3. Confirm the output hash matches:
   ```text
   48B89D79BFA0D641A05B96548475096CFF998F1F5F7D94BADFCBE1DB056E76D8
   ```

**Uninstall:**
- Open **Windows Settings → Apps → LocalForge → Uninstall**. Your workspace folder and saved data are kept intact.

---

## Workspace Folder Layout

When you initialize a workspace, LocalForge creates a clean, modular folder structure (easy to back up or version-control):

```text
workspace/
├── modules/
│   ├── api/
│   │   ├── collections/     # Collection JSON files (Postman-compatible)
│   │   ├── environments/    # Environment JSON files
│   │   └── reports/         # Saved offline HTML API run reports
│   ├── performance/
│   │   ├── collections/     # Performance or imported Postman collections
│   │   ├── environments/    # Performance environment JSON files
│   │   ├── scripts/         # Python / Locust (.py) scripts
│   │   ├── datasets/        # CSV / JSON data files for Low code & Locust
│   │   └── reports/         # Saved offline HTML Performance reports
│   └── security/            # Reserved (Coming Soon)
├── .localforge/             # Workspace config & metadata
└── .trash/                  # Soft-deletion backups (API & Performance)
```

---

## Quick Start

### 1. API Testing
1. Launch LocalForge and select or create a workspace folder.
2. Click the **Import** icon next to **Collections** or **Environments** in the left sidebar (or copy JSON files into `modules/api/collections/` and `modules/api/environments/` and click **Refresh**).
3. Pick an environment from the top bar (optional), open or create a request, configure `Params`, `Headers`, `Body`, `Auth`, or `Scripts`, and click **Send**.
4. To run multiple requests, open **⋮ → Run Collection** (or run a folder), inspect results, rerun any single request, and view saved HTML reports under **Reports**.

### 2. Performance Testing
1. Switch to **Performance** in the top bar.
2. Import collections, environments, `.py` scripts, or `.csv`/`.json` datasets in the left sidebar.
3. Choose a mode:
   - **No code:** Select APIs or folders in the tree, choose an environment, set VUs / duration / iterations / thresholds, and click **Run test** (or **Run** beside any folder or API).
   - **Low code:** Click **+ Add** on APIs in the left picker to build a clean working flow, add Pre/Post rules (UUID, Dataset value, Extract JSONPath, Assert Status/Latency/Contains), save the flow, run it directly, or click **Generate Locust .py**.
   - **Custom code:** Make sure **Python** and **Locust** show green in the bottom status bar (install them from **Settings → Runtimes** if needed). Create or import a `.py` script (or choose a template from **Load template...**), set Target Host / VUs / Spawn Rate / Tags / Thresholds, and click **Run Locust test**.
4. Review live metrics under **Statistics**, **Charts**, **Failures**, **Exceptions**, and **Logs**, set a **User verdict**, or download offline **HTML** / **JSON** reports.

---

## Settings & Optional Runtimes

Click the **gear icon** in the top bar to open **Settings**:
- **General:** Toggle **Confirm before running requests and tests** (deletes, overwrites, and local Python/Java scripts always confirm), adjust **CPU / RAM & runtime refresh (sec)** (default 300 sec / 5 min), and view workspace layout information.
- **API / Performance:** Set default timeouts, redirect handling, max virtual users, and max saved HTML reports (**overall** per module).
- **Runtimes:** Check detected local runtimes, click **Re-check**, set custom Python/Java executable paths, or approve install/uninstall for:
  - **Python 3.12** *(via `winget`, per-user)*
  - **Locust** *(installed in an isolated LocalForge-managed virtualenv — leaves your global Python untouched)*
  - **Java / Temurin JDK 17** *(via `winget`; may prompt Windows UAC)*
- **Permissions:** Manage approved HTTP/HTTPS origins.

---

## Limitations & Caveats

- **Unsigned installer:** Windows SmartScreen may warn on first run—verify the SHA-256 checksum above before installing.
- **Security module:** Currently **Coming Soon**; dynamic scanning is not yet available.
- **Optional runtimes:** Custom code load tests require **Python 3.9+ and Locust**; Java API scripts require **JDK 11+**.
- **Postman script parity:** `pm.request.body` follows the Postman SDK object model (`.mode`, `.raw`, `.formdata`, `.urlencoded`, `.update()`, `String(pm.request.body)`). `CryptoJS` covers `MD5`, `SHA1`, `SHA256`, `HmacMD5`, `HmacSHA1`, `HmacSHA256`, and `enc.Utf8/Hex/Base64/Latin1` (not AES/SHA512); `xml2Json` ignores DOCTYPE/entity expansion (XXE-safe, max 512 KiB / depth 64); `jsonSchema` validates a Draft-07 subset. `pm.cookies.jar`, `pm.execution.runRequest`, and external `require(...)` libraries are not bundled.
- **Large responses:** Very large responses are bounded after decompression to protect memory.
- **Secrets in exports:** Exported collection and environment files may contain stored secrets—redact them before sharing.

---

## Troubleshooting

- **Blocked by SmartScreen:** Verify the SHA-256 hash above and select **More info → Run anyway** only if it matches.
- **Python / Locust / Java shows `Missing` (red):** Click any status pill in the bottom bar to open **Settings → Runtimes** and install or configure the path.
- **Custom code host error:** Locust `HttpUser` requires a base host—either set **Target Host** to an origin URL (e.g. `https://api.example.com`, no path or credentials) or define `host = ...` on your `HttpUser` class (as in the **Multi-Host** template).
- **Manually copied files don't show up:** Confirm they are inside `modules/api/` or `modules/performance/` and click **Refresh**.
- **Auth / `401` in pre-request script:** Check your environment credentials; LocalForge displays the exact HTTP status and a short preview of non-JSON error responses to help troubleshoot.
- **Cross-origin redirect blocked in Performance:** Turn off **Follow HTTP redirects** in Load settings to inspect the raw `301`/`302` response and `Location` header, or add the target origin under **Settings → Permissions**.

---

## Contact / Support

Open an issue on [GitHub](https://github.com/Koushik-gitcloudAI/LocalForge) with:
- Minimal reproduction steps
- Redacted collection/environment examples
- Screenshots or error messages

Or email: `senapati.koushik.99@gmail.com`
