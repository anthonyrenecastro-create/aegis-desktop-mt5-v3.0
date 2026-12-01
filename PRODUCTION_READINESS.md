# Production Readiness Report — AegisDesk MT5 v3.0

**Company:** Axiom Zeta Innovations LLC  
**Platform:** AegisDesk MT5 v3.0 — One-Click Windows Desktop & Automated MT5 Integration  
**Assessment Scope:** Electron + NSIS desktop architecture (`AegisDesk-MT5-Setup.exe`), automated bridge lifecycle, authoritative credential vault, multi-source MT5 discovery, 4-screen onboarding wizard, 12-check diagnostics & repair, deterministic risk & execution engines, and automated verification suites.

---

## 1. Executive Status Summary

| Domain | Code & Linux Verification Status | Windows CI / Live MT5 Status |
| :--- | :--- | :--- |
| TypeScript Build, Type Check & Bridge Export | **Verified** (`tsc --noEmit`, `vite build`, `export-bridge-sources.mjs --check`) | Automated on `windows-latest` CI |
| Desktop Lifecycle, Port Allocation & Credential Vault | **Verified** (`electron/v3.test.ts` all 16 required scenarios pass) | DPAPI & bundled Python verified in Windows CI |
| Electron + NSIS Windows Installer (`AegisDesk-MT5-Setup.exe`) | **Packager config & CI workflow ready** (`.github/workflows/build-windows-installer.yml`) | Built & uploaded as artifact on `windows-latest` |
| Security Hardening (Auth, RBAC, Replay, Signing, CORS, SSRF) | **Verified** (automated API & unit tests pass) | Zero manual `.env` required in desktop mode |
| Multi-Account Isolation ($25k vs $5k) | **Verified** (separate workers, dynamic ports, DBs, HTTP `403` cross-account block) | Requires separate MT5 terminal installs for simultaneous runs |
| Upcomers Prop-Firm Compliance Engine | **Verified** (unconfirmed profiles & `mt5_live` unlock blocked) | Operator must enter & attest actual contract terms |
| Broker Lifecycle & Reconciliation | **Verified** (mocked signed gateway HTTP round-trips & Python `FakeMT5` tests pass) | Pending live MT5 Demo order/close/SLTP verification |

> **Honest Production Gate Statement:** All TypeScript control-plane, desktop manager, 16-scenario v3.0, and generated Python gateway tests passed in this Linux workspace. Because Windows `.exe` compilation (`AegisDesk-MT5-Setup.exe`), bundled 64-bit Windows Python staging, and the official `MetaTrader5` Python SDK execute exclusively on Windows, **building `AegisDesk-MT5-Setup.exe` requires running `.github/workflows/build-windows-installer.yml` (or local Windows `npm run pack:win`), and live Demo MT5 execution requires operator verification on Windows before unlocking live capital**.

---

## 2. Hardening Controls Implemented

1. **Authenticated & Signed Execution Gateway (`src/engine/windowsModules.ts`, `server/lifecycleEngine.ts`)**:
   - HMAC-SHA256 request signing (`X-DeskPilot-Signature`), `X-Request-Id` persistent SQLite replay nonces, expiration timestamps, and canonical `param_hash` verification.
   - Removed static signing secret fallback in favor of an in-memory `crypto.randomBytes(32)` fallback when env vars are unset.
   - Added `expected_account_id`, `expected_login`, and `expected_server` isolation checks on both sides of the bridge.
   - Added broker tick freshness checks, bid/ask validity, volume-step validation, free-margin floor enforcement, `OPEN_LIMIT` pending order support, `order_check()` before `order_send()`, and post-close `positions_get()` verification.
2. **Backend API Security & Fail-Closed Market Data (`server/apiApp.ts`, `server/lifecycleEngine.ts`)**:
   - Enforced `requireAuth`, `requireRole('admin', 'operator')`, and `enforceReplayAndRateLimit` across all mutating endpoints including `/api/agent/plan`, `/api/halt`, `/api/reset`, `/api/bridge/connect`, `/api/bridge/heartbeat`, `/api/proposals/reconcile`, and `/api/backtest`.
   - Added `/favicon.ico` SVG route on both Express and FastAPI bridges (`200 OK`) and separated unauthenticated liveness (`GET /ping`) from Bearer-authenticated structured diagnostics (`GET /health`).
   - Upgraded `/api/bridge/connect` to probe `/ping` before `/health` so HTTP `401` token mismatches and cloud-sandbox loopback isolation produce actionable diagnostics rather than generic fetch failures.
   - Blocked `mt5_live` unlock when prop-firm rules, contractual attestation, or automation permission are unconfirmed.
   - Blocked cross-account proposal execution (`403 CROSS_ACCOUNT_BLOCKED`) and verified explicit approved human `authorization_records` prior to bridge `/execute` dispatch.
   - Eliminated synthetic quote fallback in `POST /api/risk/preview-size` (fails closed with HTTP `503` in `mt5_demo`/`mt5_live` when quotes are unavailable).
3. **Windows MT5 Initialization, Execution Safety & Browser Connectivity (`src/engine/windowsModules.ts`, `src/engine/windowsBundle.ts`, `src/components/WindowsBridgeView.tsx`)**:
   - Upgraded `Mt5Connector` with terminal discovery, explicit `MT5_TERMINAL_PATH` / `MT5_LOGIN` / `MT5_PASSWORD` / `MT5_SERVER` / `MT5_TIMEOUT_MS` / `MT5_EXPECTED_ACCOUNT` / `MT5_DEMO_ONLY` env support, credential redaction, bounded reconnects, error `-6` diagnostics, and demo-vs-real account classification.
   - Hardened `ExecutionGateway` to require explicit `human_authorized: true` + `proposal_state == 'AUTHORIZED'` and reject `trade_mode == 2` REAL accounts under `MT5_DEMO_ONLY=true` / `mt5_demo`.
   - Hardened `SovereignDatabase` with `threading.RLock()`, WAL mode, and `busy_timeout=10000`, and replaced `NamedTemporaryFile` with Windows-safe `TemporaryDirectory()` cleanup in `tests/test_sovereign.py`.
   - Added explicit CORS allowlist + `Access-Control-Allow-Private-Network: true` middleware, optional local built SPA hosting (`DESKPILOT_UI_DIST_DIR`), interactive `configure.bat` / `configure_bridge.py`, and the 10-Step Windows Connection Wizard + **Copy Sanitized Diagnostics** button.
4. **Backtest Date Filtering & Provenance (`server/backtestEngine.ts`)**:
   - Implemented `fromDate` / `toDate` bar filtering alongside OHLC integrity validation, deduplication, gap reporting, and synthetic-series warning labels.

---

## 3. Automated Test Coverage Observed (Linux Environment)

Command executed: `npx tsx --test src/engine/engine.test.ts server/v2.test.ts`

- **TypeScript Suite (`server/v2.test.ts` + `src/engine/engine.test.ts`)**: **All test groups passing**:
  - Position size rounding and minimum-lot budget rejection.
  - Risk engine rejection of missing SL, oversized lot, wide spread, stale quote, out-of-session hour, drawdown limits, consecutive-loss cooldown, duplicate submission, pending-order exposure, and zero-bid quotes.
  - Upcomers $25k / $5k / custom-prop unconfirmed profile blocking and `mt5_live` startup lock reset across DB restarts.
  - Parameter hash tamper detection, human authorization requirement, idempotency, `UNKNOWN_EXECUTION_STATUS` recovery, and persistent kill switch across restarts.
  - RBAC (`401`/`403` on `/api/agent/plan`), `/favicon.ico` (`200`), replay protection (`409`), `/ping` vs `401` Bearer token distinction on `/api/bridge/connect`, structured diagnostic fields, cross-account execution block (`403`), live unlock prop-attestation gate (`400`), fail-closed `preview-size` (`503`), signed gateway HTTP round-trips, failed-close position preservation, kill-switch risk-reducing close allowance, and timeout reconciliation.
  - Chronological anti-lookahead backtesting (synthetic warning + CSV date-range filtering), passcode hashing/redaction, and CSV journal export.
- **Generated Windows Python Suite (`python3 -m ast` + `unittest`)**: Segregated into unit tests, multi-threaded DB concurrency tests, mock MT5 (`FakeMT5` covering error `-6`, credential redaction, disconnect heartbeat, `MT5_DEMO_ONLY`), 12-step `ExecutionGateway` safety tests (human authorization enforcement, expired proposals, replay, idempotency, kill switch, cross-account 403, stale/spread/margin, close verification, timeout 504), FastAPI `TestClient` auth/CORS tests (runs in Windows `.venv` with `httpx`), and Windows-only / opt-in live terminal tests.

---

## 4. Operator Acceptance Checklist (Required Before Live Capital)

- [ ] Install isolated MetaTrader 5 terminals for Account A ($25,000) and Account B ($5,000) per `WINDOWS_DEPLOYMENT.md`.
- [ ] Set strong matching `DESKPILOT_ADMIN_PASSCODE`, `DESKPILOT_BRIDGE_TOKEN`, and `DESKPILOT_SIGNING_SECRET` values in environment secrets.
- [ ] Run `diagnostics.bat` on Windows and verify `MT5 init: True` for both terminal instances.
- [ ] Verify read-only connectivity (`CONNECTED_READ_ONLY`) before enabling MT5 Algo Trading on Demo.
- [ ] Verify live broker quote provenance (`broker_mt5`), minimum-lot Demo order fill, SL/TP modification, partial close, full close, and broker reconciliation.
- [ ] Verify emergency kill switch blocks new orders while allowing position closure.
- [ ] Enter and attest exact contractual Upcomers $25k and $5k rules (daily/overall drawdown, reset timezone, news/weekend/overnight/copy-trading, consistency, automation permission) before unlocking `mt5_live`.

---

## 5. Known Scope Boundaries & Limitations

1. **Windows-Only MetaTrader5 SDK**: The official `MetaTrader5` Python package is Windows-only; Linux CI/container verification relies on `FakeMT5` and mock HTTP gateway fixtures.
2. **Prop-Firm Rule Verification**: Contractual rules that brokers do not expose via MT5 API (e.g., Upcomers payout eligibility, news-window calendars, copy-trading policies, EA permission) require explicit operator entry and attestation and cannot be auto-detected from `terminal_info()`.
3. **Stop-Loss Execution Risk**: Stop-loss orders mitigate risk under normal liquidity but do not guarantee maximum realized loss during market gaps, rollovers, or broker outages.
