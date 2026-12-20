# CI-CD-Runner-Guard
# CI/CD Runner Guard — Desktop Edition

A professional Qt 6 desktop security console for file-integrity monitoring, controlled runner-change simulation, live event tracking, and dependency vulnerability (CVE) scanning.

## Requirements (Parrot OS / Debian family)

```bash
sudo apt update
sudo apt install build-essential cmake qt6-base-dev libssl-dev libsqlite3-dev nlohmann-json3-dev -y
```

## Build and run

From this project directory:

```bash
./launch.sh
```

The first launch configures and builds the Qt desktop executable at `build/runner_guard_gui`. No browser or HTTP server is used.

To run the CVE scanner regression test:

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

## Desktop icon

```bash
./install-desktop.sh
```

Then open **CI/CD Runner Guard** from the desktop applications menu.

---

## What's in the new interface

The GUI is now a multi-page security console with a workspace sidebar, a contextual header, a persistent activity console, toast notifications, and a status bar.

| Page | Purpose |
|---|---|
| **Overview** | Live stat cards, quick actions, recent events, and a system-health panel. |
| **File Integrity** | SHA-256 baseline creation, scans, and add/modify/delete of sample files. |
| **Runner Simulation** | Controlled, harmless modification of the monitored source file. |
| **Live Monitoring** | Start/stop the inotify watcher with an animated live indicator. |
| **Security Events** | Searchable full event history with color-coded status badges. |
| **Event Analytics** | Live bar/donut/sparkline charts of event timeline, types, changed files, and daily trend. |
| **Quarantine** | Isolated copies of unexpected changes with one-click rollback from the baseline snapshot. |
| **CVE Scanner** | Offline + online vulnerability scanning of a dependency manifest. |
| **Settings** | Runtime configuration of paths, refresh interval, and online lookups. |

### Design details

- Custom vector-style icons drawn at runtime with `QPainter` (no external icon assets).
- Consistent dark design system with accent colors for status, severity, and actions.
- Non-blocking feedback: toast notifications and a timestamped, color-coded activity console.
- Keyboard/mouse friendly: hover states, disabled states, tooltips, and preserved list selection on refresh.

---

## CVE Scanner

The scanner reads a JSON dependency manifest and reports known vulnerabilities from two independent sources:

1. **Offline database** — `config/cve_database.json`, a bundled set of representative known CVEs with version ranges. Works with no internet connection.
2. **Online lookup** — the free [OSV.dev](https://osv.dev/) API (`POST /v1/query`), queried asynchronously via `QNetworkAccessManager`. No API key required.

### Manifest format

`config/dependencies.json` (editable in a text editor or via the **Browse...** button):

```json
{
  "project": "My project",
  "dependencies": [
    { "name": "log4j-core", "ecosystem": "Maven", "version": "2.14.1" },
    { "name": "lodash",     "ecosystem": "npm",   "version": "4.17.20" }
  ]
}
```

Ecosystem values follow OSV conventions, e.g. `npm`, `PyPI`, `Maven`, `Go`, `crates.io`, `NuGet`, `Debian`.

### Scan results

The results table shows **CVE/GHSA ID, package, installed version, severity, fixed version, and source**. Severity is color-coded, and the fixed version is chosen as the first release greater than the installed version so the recommendation is actionable.

Notes and limits:

- The offline database is a curated demo dataset, not a complete CVE feed. For production use, import a real feed (NVD/OSV) and refresh it regularly.
- A hash mismatch or a CVE match indicates a change or a known issue; it does not by itself prove malicious intent.
- Online scanning needs network access; failed lookups are reported in the activity console while offline results still appear.

---

## Quarantine & rollback

When an integrity scan reports `MODIFIED`, `NEW FILE`, or `DELETED`, the affected file is copied into `logs/quarantine/` (a tombstone is recorded for deleted files) and an audit entry is written to `quarantine.json`. The controlled simulation also quarantines `app.cpp`.

At the same time a baseline is created, a full content snapshot is stored in `config/baseline_snapshot/`. The **Quarantine** page lists every isolated change and offers:

- **Restore Selected** / **Restore All** — copy the original content back from the snapshot and mark the entry `RESTORED`.
- **Delete Selected** / **Clear All** — permanently remove quarantine records and stored copies.

Tray and toast notifications announce new quarantines and rollbacks. Repeated scans do not create duplicate pending entries for the same file/reason.

## Real-time analytics

The **Event Analytics** page builds four charts from the same SQLite query that feeds the event table, refreshing automatically with the dashboard:

- event count per hour for the last 24 hours,
- distribution by event type (donut with legend),
- most frequently changed files,
- a 7-day activity sparkline.

Charts are drawn with `QPainter` in `src/gui/chartwidget.*`, so there is no QtCharts dependency.

## System tray mode

When a desktop tray is available, Runner Guard installs a tray icon with a context menu for showing/hiding the window, running a scan, toggling monitoring, and quitting. Closing the main window minimizes it to the tray instead of exiting, and balloon notifications report new events, quarantines, monitoring state, and CVE findings. On headless systems the tray is skipped gracefully.

---

## Making it dynamic

Everything that used to be hardcoded now lives in `config/settings.json` and can be changed from the **Settings** page at runtime:

```json
{
  "watchDirectory": "sample_app",
  "baselinePath": "config/baseline.json",
  "databasePath": "logs/security_events.db",
  "cveManifestPath": "config/dependencies.json",
  "cveDatabasePath": "config/cve_database.json",
  "quarantinePath": "logs/quarantine",
  "snapshotPath": "config/baseline_snapshot",
  "refreshIntervalMs": 2500,
  "onlineCveLookup": true
}
```

Changing the event database path safely closes and reopens the SQLite connection; the refresh timer and all scan/monitor operations immediately use the new values.

---

## Original core behaviour (unchanged)

- Create a SHA-256 baseline and scan sample files.
- Run a controlled simulation that appends a harmless test comment to `sample_app/app.cpp`.
- Start and stop Linux inotify monitoring.
- Add, modify, and delete files inside the watched directory.
- View recent SQLite security events and reset the event history / recreate the baseline.

The live inotify monitor watches the top level of the configured directory, matching the original implementation's scope. The hash scanner is recursive.

---

## Ideas to make the project even more advanced

A few high-value next steps, roughly in order of impact:

Items 5 (quarantine & rollback), 7 (real-time charts), and 8 (system tray mode) from the original list are now implemented. Remaining high-value ideas:

1. **Real SBOM support** — parse CycloneDX/SPDX documents and extract packages automatically from lockfiles (`package-lock.json`, `requirements.txt`, `go.sum`, `pom.xml`). This turns the manifest from a manual list into a real supply-chain input.
2. **CVE feed sync** — a background job that downloads OSV/NVD data into a local SQLite vulnerability index, with incremental updates and an "offline database last updated" indicator. Enables fully offline, comprehensive scanning.
3. **Severity policy & gating** — configurable thresholds (e.g. fail on CRITICAL/HIGH), saved scan reports, and a `ci-guard check` CLI mode that returns a non-zero exit code for CI pipelines.
4. **Baseline signing** — sign the baseline JSON with an Ed25519 key and verify the signature before scanning, so an attacker cannot silently rewrite the "known good" hashes.
5. **Rule engine** — user-defined rules combining file path patterns, event types, and hash status into custom alerts (e.g. "any change under `/config` is critical").
6. **Audit & export** — export events and scan results to CSV/JSON/SARIF, plus a tamper-evident append-only log (hash chain) for compliance use cases.
7. **Role-based UI & themes** — multiple profiles, light/dark themes, and localization, plus Qt Quick styling for a fully custom look.
8. **Remote runner agents** — a lightweight agent that reports hashes/events from multiple build machines to a central dashboard.
9. **Automated tests** — extend the existing CTest suite with UI smoke tests and OSV response fixtures, so behaviour stays correct as it grows.

Most of these can be added incrementally without changing the existing core modules — the new settings and scanner APIs are designed as separate layers.
