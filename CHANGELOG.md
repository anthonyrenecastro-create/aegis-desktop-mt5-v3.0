# Changelog — AegisDesk MT5 (formerly DeskPilot MT5)

**Axiom Zeta Innovations LLC**

## [3.0.0] — One-Click Windows Desktop Installer & Automated MT5 Integration

### Unified Windows Desktop Installer & CI
- Added Electron + `electron-builder` + NSIS Windows installer architecture (`desktop/package.json`, `electron-builder.yml`, `build/installer.nsh`) targeting **`AegisDesk-MT5-Setup.exe`** with bundled frontend, 64-bit Python 3.11 runtime (`scripts/prepare-python-runtime.ps1`), local FastAPI bridge export (`scripts/export-bridge-sources.mjs`), desktop & Start Menu shortcuts, `%APPDATA%\AegisDesk MT5` setup, and clean install/repair/upgrade/uninstall.
- Added automated GitHub Actions Windows CI workflow (`.github/workflows/build-windows-installer.yml`) that tests TypeScript & Python suites and builds/publishes `AegisDesk-MT5-Setup.exe` as a downloadable artifact.

### Automated Bridge Lifecycle, Authoritative Credentials & MT5 Discovery
- Implemented `electron/bridgeManager.ts`: automatic per-account worker lifecycle, ownership manifest (`workers.json`) with PID + command-line verification (never terminating unrelated Python/Node/MT5 processes), dynamic loopback port allocation resolving `WinError 10048`, bounded auto-restart, and graceful shutdown.
- Implemented `electron/credentialManager.ts`: single authoritative encrypted credential vault (Windows DPAPI / Electron `safeStorage`), eliminating `.env` vs env var vs keyring conflicts (`/health HTTP 401`), supporting rotation, repair invalidation, and strict secret redaction.
- Implemented `electron/mt5Discovery.ts` & enhanced `mt5_connector.py`: multi-source automatic `terminal64.exe` discovery (running processes, Windows Registry, Program Files / LocalAppData, wildcard broker folders, manual browse fallback) with zero hardcoded broker paths.
- Implemented `electron/v2Migration.ts`: idempotent upgrade migration from v2.1 -> v3.0 stripping legacy hardcoded broker paths and preserving SQLite ledgers & journals, plus clean uninstall runtime cleanup.

### 4-Screen Onboarding Wizard, 12-Check Diagnostics & Developer Settings
- Created `src/components/OnboardingWizard.tsx`: Welcome -> Terminal Discovery -> Account Confirmation -> Connection Complete flow with trading disabled by default.
- Created `electron/diagnosticsRepair.ts` and refactored `src/components/WindowsBridgeView.tsx` into **MT5 Connection & Diagnostics** featuring distinct Bridge / MT5 / Trading Readiness indicators, 12 automated checks, single-click **`Repair Connection`**, and collapsible **Developer Settings**.
- Added comprehensive 16-scenario v3.0 automated test suite (`electron/v3.test.ts`), `docs/MIGRATION_V2_TO_V3.md`, and `docs/SECURITY_AND_LIMITATIONS.md`.

## [2.1.0] — Production Hardening Release

### Security & Authentication
- Removed static fallback signing secret in `server/lifecycleEngine.ts`; replaced with process-lifetime `crypto.randomBytes(32)` ephemeral fallback when `DESKPILOT_SIGNING_SECRET` / `DESKPILOT_BRIDGE_TOKEN` are unset.
- Enforced server-side `requireAuth`, `requireRole('admin', 'operator')`, and `enforceReplayAndRateLimit` on `/api/agent/plan` and all mutating lifecycle, halt/reset, bridge, and backtest endpoints in `server/apiApp.ts`.
- Preserved strict origin allowlist CORS policy (no wildcard `*` on authenticated routes) and SSRF host validation for bridge URLs.

### Windows MT5 Execution Gateway (`src/engine/windowsModules.ts`)
- Added `expected_account_id` worker isolation (`_verify_account_isolation`) returning HTTP `403` on any cross-account execution attempt (`upcomers-25k` vs `upcomers-5k`).
- Added tick timestamp staleness validation (with optional `DESKPILOT_BROKER_TZ_OFFSET_SEC`), bid/ask validity gates (`bid <= 0` or `ask < bid`), broker volume-step alignment validation, and free-margin floor checks before `mt5.order_check()` and `mt5.order_send()`.
- Implemented `execute_limit_order()` (`TRADE_ACTION_PENDING`) with `order_check()` and `order_send()`, plus `order_check()` pre-validation on `modify_position_sltp()`.
- Hardened `close_position()` with `order_check()`, margin-mode handling, and post-close `positions_get(ticket=...)` broker state confirmation so positions remain open unless MT5 verifies closure or partial volume reduction.
- Expanded `Mt5Connector.get_open_positions()` (`swap`, `commission`) and `get_history_deals()` (`position_id`, `entry`, `swap`), plus `history_orders` in `/reconcile`.

### Trade Lifecycle, Market Data & Prop-Firm Compliance (`server/`)
- Blocked `mt5_live` unlock in `POST /api/mode` unless prop-firm accounts (`upcomers-25k`, `upcomers-5k`, `custom-prop`) have `propRulesConfirmed`, `contractualRulesAttested`, and `automationPermitted` verified.
- Enforced cross-account ownership validation in `POST /api/proposals/:id/execute` (HTTP `404` on unknown proposal, HTTP `403` on mismatched `accountId` with `CROSS_ACCOUNT_BLOCKED` audit event).
- Removed simulation quote fallback from `POST /api/risk/preview-size` in `mt5_demo` and `mt5_live` modes (now fails closed with HTTP `503`).
- Enhanced `reconcileWithBroker()` to close local open snapshots/transactions against MT5 `recent_deals` when positions are closed externally or hit SL/TP, handle `BROKER_ACCEPTED`/`RECONCILING` recovery states, and persist `drawdown_history` entries.
- Added periodic background reconciliation loop (15s `.unref()` timer) for connected demo/live bridges.
- Added `fromDate`/`toDate` filtering to `runHistoricalBacktest()` in `server/backtestEngine.ts`.

### Tests & Deliverables
- Updated and expanded `server/v2.test.ts`, `src/engine/engine.test.ts`, and embedded Python `tests/test_sovereign.py` covering cross-account isolation, RBAC/replay checks, live unlock attestation, signed gateway HTTP round-trips, timeout reconciliation, close-failure preservation, trailing/static drawdown persistence, pending-order exposure, and CSV backtesting.
- Added `LICENSE`, `THIRD_PARTY_LICENSES.md`, `WINDOWS_DEPLOYMENT.md`, `CHANGELOG.md`, `PRODUCTION_READINESS.md`, and updated `README.md`.
