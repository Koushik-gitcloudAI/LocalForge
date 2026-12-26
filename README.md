# LocalForge — v1.0.5 (Windows x64)

LocalForge is a Windows-first API workbench for building, sending, and running HTTP requests and collections.

**Download (v1.0.5)**
- **[Download `LocalForge-Setup-1.0.5-x64.exe`](https://github.com/Koushik-gitcloudAI/LocalForge/releases/download/1.0.5/LocalForge-Setup-1.0.5-x64.exe)** *(Windows x64, unsigned, 117 MB)*
- **SHA-256:** `03272BE81293DFC5A275D75737DEA3E37D4214376BB3ABFBCEF40960AF34FB69`
- **All Releases:** [View on GitHub Releases](https://github.com/Koushik-gitcloudAI/LocalForge/releases)

---

## Screenshots

### Main Window & Collection Variables
Manage collections, environments, and history from the left sidebar, switch active environments and workspaces from the top bar, monitor live CPU/RAM usage, and configure collection-level variables, authorization, and scripts.

![LocalForge Main Window](Images/Main_window.png)

### Collection Runner Configuration
Select an environment, configure iteration counts and request delays (ms), and review total request/execution counts before launching a run.

![Collection Runner Configuration](Images/execution.png)

### Run Results & Rerun Request
View aggregated pass/fail metrics for requests and test assertions, HTTP status breakdowns, total/average execution time, and trigger single-request reruns directly from the results table.

![Run Results](Images/results.png)

### Export Run Reports
Re-execute the entire run or export detailed execution reports as HTML or JSON.

![Export Run Results](Images/resultsexport.png)

---

## Quick Install (Windows)

1. Download [`LocalForge-Setup-1.0.5-x64.exe`](https://github.com/Koushik-gitcloudAI/LocalForge/releases/download/1.0.5/LocalForge-Setup-1.0.5-x64.exe) from the [v1.0.5 Release page](https://github.com/Koushik-gitcloudAI/LocalForge/releases/tag/1.0.5).
2. *(Recommended)* Verify the SHA-256 checksum (steps below).
3. Run the EXE and follow the NSIS installer dialog. *(Unsigned installer — Windows SmartScreen may warn.)*
4. Launch LocalForge. On first run, select or create a workspace folder. LocalForge stores collections, environments, history, results, and backups there.

### Verify Download (SHA-256)

Because the installer is unsigned, verify the file integrity before running it:

1. Open **PowerShell** in the folder where you downloaded the installer.
2. Run:
   ```powershell
   Get-FileHash .\LocalForge-Setup-1.0.5-x64.exe -Algorithm SHA256
   ```
3. Confirm the output hash matches:
   ```text
   03272BE81293DFC5A275D75737DEA3E37D4214376BB3ABFBCEF40960AF34FB69
   ```

**Uninstall:**
- Use **Windows Settings → Apps → LocalForge → Uninstall**, or run the uninstaller created by the installer. Back up your workspace first.

---

## Workspace Layout & Manual Import

LocalForge uses a local folder-based workspace for full offline persistence:

![Workspace Folder Layout](Images/workspacefolder.png)

**Workspace folder layout:**
- `collections/` — Postman-style collection JSON files
- `environments/` — Environment JSON files
- `requests/` — Standalone request files
- `history/` — Request execution history
- `results/` — Saved collection run results and exports
- `.trash/`, `.localforge/` — App metadata and deletion backups

**Manual import:**
1. Copy a Postman-style collection JSON into `workspace/collections/`.
2. Copy an environment JSON into `workspace/environments/`.
3. In the app, click the **Refresh Workspace** button to detect new files.

> **Note:** Exported files may include saved values (secrets). Redact sensitive values before sharing.

---

## Quick Start

1. Open LocalForge and select your workspace folder.
2. Use the left sidebar to browse **Collections**, **Environments**, and **History**.
3. Open a collection to configure **Variables**, **Authorization**, and **Scripts**.
4. Create or open a request:
   - Set method, URL, query params, headers, and body (`raw` / `form-data` / `urlencoded`).
   - Use `{{variableName}}` placeholders. Variable precedence: `Request (local) > Environment > Collection > Legacy globals`.
5. **Named environments:**
   - Use the `⋮` menu on an environment row to **Edit variables**, **Rename**, **Export**, or **Delete** *(deleting creates a `.trash` backup)*.
6. **Authorization & secrets:**
   - Collection-level auth (Bearer, Basic, API key) saves masked values. Click the eye icon to reveal/re-mask the stored literal or variable reference *(revealing shows what is stored, not the evaluated runtime secret)*.
7. **Run collections:**
   - Click **Run Collection**, select an environment, set iterations and delay, and start the run.
   - From the results view, use **Rerun request** to open a new tab and execute only that request using the run's environment, or export the report via **Export HTML** / **Export JSON**.
8. **Import:**
   - Paste cURL into the import box for individual APIs, or import Postman collections manually by copying them into the workspace `collections/` and `environments/` folders.

---

## Features

- **Request composer:** HTTP methods, URL, query params, headers, and multiple body modes
- **Collection editor:** Variables, Authorization (Bearer / Basic / API key), and Scripts (pre-request / test)
- **Collection runner:** Configurable iterations and delays, aggregated request/test summaries, and single-request reruns
- **Report exports:** Export collection run results to **HTML** and **JSON**
- **Environment manager:** Edit, Rename, Export, and Delete with disk-backed persistence
- **Secret masking:** Masked storage with reveal control for stored values and variable references
- **Import / Export:** Postman collections and cURL support
- **System monitor:** Real-time CPU and RAM usage indicators in the top bar
- **Response handling:** Binary downloads with bounded response handling and sandboxed Visualizer iframe support
- **Local persistence:** Git-friendly workspace folder structure with `.trash` deletion backups

---

## Limitations & Important Caveats

- **Performance testing:** The Performance panel is present, but full production-ready load testing integrations are not complete.
- **Security testing:** Only the passive/static UI is present; scanning is not implemented.
- **Postman/Newman parity:** Some `pm.*` APIs (e.g., `pm.execution.runRequest`), persistent cookie-jar behavior, and advanced Visualizer helpers are unsupported.
- **Secret reveal:** The eye icon displays the stored literal or `{{var}}` reference—it does not resolve or substitute the runtime secret.
- **Large responses:** Very large responses are bounded after decompression and may be truncated.
- **Exported secrets:** Exported files may contain saved secrets—redact before sharing.

---

## Troubleshooting & FAQs

- **App blocked by SmartScreen:** Verify the SHA-256 checksum using the steps under [Verify Download (SHA-256)](#verify-download-sha-256) and run the installer if the hash matches.
- **Workspace empty:** Ensure the correct folder is selected and that `collections/` and `environments/` exist inside it, then click **Refresh Workspace**.
- **Secrets not resolved:** The revealed value shows the stored literal or `{{ref}}`. To use resolved values, run the request with an environment that defines the variable.

---

## Contact & Support

Open an issue in the repository and include:
- Minimal reproduction steps
- Workspace examples (collections/environments)
- Relevant logs (from `workspace/history/` or app logs)

Or email: `senapati.koushik.99@gmail.com`
````[cite: 1, 2, 3, 4, 5, 6, 8]
