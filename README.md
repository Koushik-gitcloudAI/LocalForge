# LocalForge — v1.0.5 (Windows x64)

LocalForge is a Windows-first API workbench for building, sending, and running HTTP requests and collections.

**Release artifact**
- LocalForge-Setup-1.0.5-x64.exe (unsigned)

---

## Screenshots (placeholders)

The images below are placeholders included directly in this README. Replace them by editing this file and replacing the data URIs with your actual screenshots (or upload image files to the repo and replace the src with relative paths).

### Main window

<img src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='800' height='220'><rect width='100%25' height='100%25' fill='rgb(20,20,20)'/><text x='50%25' y='50%25' dominant-baseline='middle' text-anchor='middle' fill='rgb(255,165,0)' font-size='20' font-family='Arial,Helvetica,sans-serif'>Main window placeholder</text></svg>" alt="Main window placeholder" />

### Collection authorization (masked token) placeholder

<img src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='800' height='160'><rect width='100%25' height='100%25' fill='rgb(24,24,24)'/><text x='50%25' y='50%25' dominant-baseline='middle' text-anchor='middle' fill='rgb(46,204,113)' font-size='18' font-family='Arial,Helvetica,sans-serif'>Collection auth (masked token) placeholder</text></svg>" alt="Collection auth placeholder" />

### Environment editor placeholder

<img src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='800' height='180'><rect width='100%25' height='100%25' fill='rgb(18,18,18)'/><text x='50%25' y='50%25' dominant-baseline='middle' text-anchor='middle' fill='rgb(52,152,219)' font-size='18' font-family='Arial,Helvetica,sans-serif'>Environment editor placeholder</text></svg>" alt="Environment editor placeholder" />

### Run results / Rerun request placeholder

<img src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='800' height='160'><rect width='100%25' height='100%25' fill='rgb(16,16,16)'/><text x='50%25' y='50%25' dominant-baseline='middle' text-anchor='middle' fill='rgb(241,196,15)' font-size='18' font-family='Arial,Helvetica,sans-serif'>Run results and Rerun request placeholder</text></svg>" alt="Run results placeholder" />

---

## Quick Install (Windows)

1. Download `LocalForge-Setup-1.0.5-x64.exe` from this release.
2. Run the EXE and follow the NSIS installer dialog. (Unsigned installer — Windows may warn.)
3. Launch LocalForge. On first run, select or create a workspace folder. LocalForge stores collections, environments, history, and backups there.

Uninstall:
- Use Windows Settings → Apps → LocalForge → Uninstall, or run the uninstaller created by the installer. Back up your workspace first.

---

## Workspace layout and manual import

Workspace folder layout:
- `collections/` — drop collection JSON files (Postman-style)
- `environments/` — drop environment JSON files
- `history/`, `results/`, `.trash/`, `.localforge/` — app data/backups

Manual import:
- Copy a Postman-style collection JSON into `workspace/collections/`.
- Copy an environment JSON into `workspace/environments/`.
- In the app click the Refresh Workspace button to detect new files.

Notes:
- Exported files may include saved values (secrets). Redact before sharing.

---

## Quick Start (user-focused)

1. Open LocalForge → choose workspace.
2. Explorer (left): Collections, Environments, History.
3. Open a collection → use the Variables / Authorization / Scripts tabs.
4. Create/open a request:
   - Set method, URL, query params, headers, body (raw / form-data / urlencoded).
   - Use `{{variableName}}` placeholders. Variable precedence: Request (local) > Environment > Collection > Legacy globals.
5. Named environments:
   - Use the ⋮ menu on an environment row for Edit variables, Rename, Export, Delete (Delete creates a `.trash` backup).
6. Authorization & secrets:
   - Collection-level auth (Bearer, Basic, API key) saves masked values; click the eye to reveal/re-mask the stored literal or variable reference (revealing shows what is stored, not the evaluated runtime secret).
7. Run collections:
   - Click Run Collection, pick a run environment, start.
   - From results use **Rerun request** to open a new tab and execute only that request using the run’s environment.
8. Import:
   - Paste cURL into the import box or import Postman collections.

---

## User-visible features

- Request composer (methods, URL, params, headers, body modes)
- Collection editor: Variables, Authorization (Bearer/Basic/API key), Scripts (pre-request/test)
- Environment editor with Edit / Rename / Export / Delete and disk-backed persistence
- Single-request rerun from collection results (opens new tab, one-shot send)
- Secret masking + reveal control for stored values/variable refs
- Import/Export: Postman and cURL variants
- Binary downloads with bounded response handling
- Script support with sandboxed Visualizer iframe
- Workspace persistence and `.trash` backups for deletions

---

## Limitations & important caveats

- Performance testing: the Performance panel is present but full, production-ready performance testing integrations are NOT complete. Use dedicated load tools (JMeter, k6, Locust) for heavy-load testing.
- Security testing: only passive/static checks are included; full dynamic scanning is NOT implemented.
- Not full Postman/Newman parity: some pm.* APIs (e.g., pm.execution.runRequest), persistent cookie-jar behavior, and advanced Visualizer helpers are unsupported.
- Secret reveal: eye shows stored literal or `{{var}}` reference — it does not resolve or substitute the runtime secret.
- Very large responses are bounded after decompression and may be truncated.
- Exported files may include saved secrets — redact before sharing.

---

## Troubleshooting & FAQs

- App blocked by SmartScreen: verify SHA-256 and run installer if you trust the source.
- Workspace empty: ensure the correct folder was selected and `collections/` and `environments/` exist. Click Refresh Workspace.
- Secrets not resolved: revealed value is the stored literal or `{{ref}}`. To get resolved values, run the request with an environment that defines the variable.

---

## Contact / support

Open an issue in the repository and include:
- Minimal repro steps
- Workspace examples (collections/environments)
- Any logs (from the workspace `history/` or app logs)
- Email to senapati.koushik.99@gmail.com

---

*Generated by automation; replace placeholders with real screenshots as needed.*
