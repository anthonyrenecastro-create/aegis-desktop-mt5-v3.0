# AegisDesk MT5 v3.0 — Windows Desktop Deployment Guide

**Axiom Zeta Innovations LLC**

AegisDesk MT5 v3.0 replaces manual Python, `.venv`, `.bat`, and `.env` setup with a unified Windows desktop installer (**`AegisDesk-MT5-Setup.exe`**) that bundles the compiled frontend, 64-bit Python 3.11 runtime, `MetaTrader5` SDK, and local FastAPI execution bridge.

---

## 1. Building `AegisDesk-MT5-Setup.exe` (GitHub Actions or Windows 10/11)

### Option A — Automated GitHub Actions Windows Build (Recommended)
1. Push this repository to GitHub (or trigger **Actions -> Build Windows Installer (`AegisDesk-MT5-Setup.exe`) -> Run workflow**).
2. The workflow (`.github/workflows/build-windows-installer.yml`) runs on `windows-latest` and:
   - Type-checks and builds the frontend (`dist/`).
   - Exports the canonical Python bridge modules (`npx tsx scripts/export-bridge-sources.mjs`).
   - Runs the full TypeScript v2.1 + v3.0 16-scenario test suite.
   - Stages the bundled 64-bit Python 3.11 runtime with `MetaTrader5`, `fastapi`, `uvicorn`, `httpx`, `keyring`, and `psutil` (`scripts/prepare-python-runtime.ps1`).
   - Runs Python unit tests against the bundled Windows Python runtime.
   - Compiles the Electron main/preload bundles and packages **`release/AegisDesk-MT5-Setup.exe`** via `electron-builder` + NSIS (`electron-builder.yml` + `build/installer.nsh`).
3. Download **`AegisDesk-MT5-Setup-win-x64`** from the workflow artifacts.

### Option B — Local Windows 10/11 Build
```powershell
npm ci
npm run build
npx tsx scripts/export-bridge-sources.mjs
./scripts/prepare-python-runtime.ps1 -PythonVersion "3.11.9" -StageDir "desktop-stage"
cd desktop
npm install
npm run pack:win
```
The compiled installer is written to `release\AegisDesk-MT5-Setup.exe`.

---

## 2. End-User Installation (3–5 Interactions, No Command Prompt)

1. Run **`AegisDesk-MT5-Setup.exe`** (installs shortcuts in Start Menu and Desktop, configures `%APPDATA%\AegisDesk MT5`, requires no manual Python, npm, or pip setup).
2. Launch **AegisDesk MT5** — local cryptographic credentials are automatically provisioned in Windows DPAPI (`safeStorage`).
3. **Onboarding Screen 1 (Welcome)**: Click **`Connect MetaTrader 5`**.
4. **Onboarding Screen 2 (Terminal Discovery)**: Confirm your auto-detected MetaTrader 5 installation (or browse to `terminal64.exe`).
5. **Onboarding Screen 3 (Account Confirmation)**: Confirm your verified broker, masked account number, balance, and Demo/Live type, then click **`Confirm Account`**.
6. **Onboarding Screen 4 (Connection Complete)**: All 12 read-only diagnostics execute automatically. Click **`Open Trading Dashboard`**. Trading remains **disabled by default**.

---

## 3. Multi-Account Isolation (e.g. Upcomers 25K & 5K)

- Each account profile runs its own isolated local bridge worker process, dynamically allocated loopback port (`127.0.0.1`), and separate SQLite ledger inside `%APPDATA%\AegisDesk MT5\accounts\`.
- Users never enter port numbers, Bearer tokens, or HMAC secrets.
- For **simultaneous** dual-account MT5 connectivity, install two separate MetaTrader 5 terminal directories (or `/portable` instances) logged into each account, and configure each profile via the Setup Wizard. See `docs/SECURITY_AND_LIMITATIONS.md` for official MT5 Python SDK session isolation rules.

---

## 4. Integrated 12-Check Diagnostics & One-Click Repair

Open **MT5 Connection** in the left navigation bar to view:
- Separate live indicators for **Local Bridge Service**, **MetaTrader 5 Terminal**, and **Trading Readiness**.
- All **12 Automated Checks** (bundled runtime, dependencies, bridge process, credential sync, authenticated health, MT5 discovery, IPC initialization, account authorization, identity verification, market data, trading permissions, execution safeguards).
- Single-click **`Repair Connection`** to automatically clean stale app-owned workers, resolve port conflicts (`WinError 10048`), re-discover invalid terminal paths, rotate & resynchronize credentials (fixing `/health 401`), and re-verify diagnostics.

---

## 5. Developer Settings (Optional Manual Mode)

Power users can expand **Developer Settings & Manual Bridge Tools** at the bottom of **MT5 Connection** to:
- Rotate local credentials on demand.
- Toggle `.env` developer override mode.
- Point manually to a custom loopback `127.0.0.1` worker.
- Inspect or download the standalone Python bridge source archive (`AegisDesk-MT5-v3.0-Bridge-Developer.zip`).
