# AegisDesk MT5 v3.0 — One-Click Windows Desktop & Automated MT5 Integration

**Developer:** Axiom Zeta Innovations LLC  
**Architecture:** Electron Windows Desktop App (`AegisDesk-MT5-Setup.exe`) + Express/SQLite Control Plane + Managed Isolated Python MetaTrader 5 Execution Workers

---

## Overview

AegisDesk MT5 v3.0 evolves DeskPilot MT5 v2.1 into an automated, production-oriented Windows desktop trading copilot with zero manual Python, pip, batch-script, or `.env` configuration for normal users—while preserving every deterministic risk guardrail, multi-account isolation boundary, cryptographic execution gate, and analytical workspace.

### Key v3.0 Capabilities
- **Unified Windows Installer (`AegisDesk-MT5-Setup.exe`)**: Electron + NSIS packaging (`electron-builder.yml`, `build/installer.nsh`, `scripts/prepare-python-runtime.ps1`) built automatically via `.github/workflows/build-windows-installer.yml`.
- **Automatic Bridge Lifecycle & Dynamic Ports (`electron/bridgeManager.ts`)**: Ownership-verified worker management with dynamic `127.0.0.1` loopback port allocation (eliminating `WinError 10048`) and zero interference with unrelated Python/Node/MT5 processes.
- **Authoritative Credential Vault (`electron/credentialManager.ts`)**: Automatic 256-bit Bearer & HMAC secret provisioning in Windows DPAPI / `safeStorage` with single-source precedence (eliminating `/health HTTP 401` desync).
- **Automatic MT5 Discovery & 4-Screen Onboarding**: Auto-detects running & installed `terminal64.exe` across processes, Registry, and broker folders, connects to existing authenticated sessions, and keeps trading disabled by default.
- **Integrated 12-Check Diagnostics & One-Click Repair**: Live verification and automatic recovery via **`Repair Connection`**, with advanced manual tools neatly separated in **Developer Settings**.

### Documentation
- **[WINDOWS_DEPLOYMENT.md](./WINDOWS_DEPLOYMENT.md)** — Building and installing `AegisDesk-MT5-Setup.exe`
- **[docs/MIGRATION_V2_TO_V3.md](./docs/MIGRATION_V2_TO_V3.md)** — Upgrading cleanly from DeskPilot MT5 v2.1
- **[docs/SECURITY_AND_LIMITATIONS.md](./docs/SECURITY_AND_LIMITATIONS.md)** — Security boundaries, official MT5 SDK multi-terminal constraints, and verification matrix
- **[PRODUCTION_READINESS.md](./PRODUCTION_READINESS.md)** — Release verification ledger

### Supported Accounts & Isolation Model

Each broker-connected account runs against an isolated managed Python worker process, dynamically allocated loopback port, and separate SQLite database—never via shared-session account switching:

| Profile ID | Label | Nominal Balance | Port Management | Isolation Boundary |
| :--- | :--- | :--- | :--- | :--- |
| `upcomers-25k` | Upcomers Account A ($25,000) | $25,000 | Auto-allocated `127.0.0.1` | Dedicated worker, DB & risk rules |
| `upcomers-5k` | Upcomers Account B ($5,000) | $5,000 | Auto-allocated `127.0.0.1` | Dedicated worker, DB & risk rules |
| `mt5-demo-default` | Generic MT5 Demo | $10,000 | Auto-allocated `127.0.0.1` | Dedicated worker, DB & risk rules |
| `custom-prop` | Custom Prop Firm Profile | $10,000 | Auto-allocated `127.0.0.1` | Dedicated worker, DB & risk rules |
| `sim-5k` | Simulation Core | $5,000 | Internal Simulator | Isolated simulation ledger |
| `mt5-live-locked` | Local Windows MT5 Live (Locked) | $5,000 | Auto-allocated `127.0.0.1` | Locked on every startup |

### Non-Negotiable Safety Invariants

1. **Default Read-Only / Locked Startup**: Live execution (`live_unlocked`) resets to `0` on every startup/restart (`mt5_live` downgrades to `mt5_demo` until re-verified and explicitly unlocked).
2. **Never Substitute Synthetic Data**: In `mt5_demo` and `mt5_live` modes, quotes and risk sizing fail closed (HTTP 503) if verified broker quotes are missing, stale, or invalid (`bid <= 0` or `ask < bid`).
3. **12-Step Signed Windows Execution**: Every broker trade (`OPEN_MARKET`, `OPEN_LIMIT`, `close`, `modify SL/TP`, `cancel`) uses HMAC-SHA256 signing, canonical parameter hashing (`param_hash`), persistent replay nonces (`replay_nonces`), expiration checks, account/server verification, `mt5.order_check()`, `mt5.order_send()`, and deal/position reconciliation.
4. **Cross-Account Execution Blocking**: Both the TypeScript API (`/api/proposals/:id/execute`) and the Python `ExecutionGateway` (`expected_account_id`) enforce strict account isolation (HTTP 403 on cross-account mismatch).
5. **Upcomers Contractual Attestation Gate**: Prop-firm profiles start unconfirmed (`prop_rules_confirmed = 0`, `contractual_rules_attested = 0`, `automation_permitted = 0`). No contractual rules are invented; operators must inspect and attest actual contract rules before trading or unlocking `mt5_live`.
6. **Broker-Confirmed Position Closure**: Positions remain marked open in SQLite unless MT5 confirms closure via `positions_get()` and opposing deal verification.
7. **Deterministic Risk Over AI**: AI adapters (`aiAdapters.ts`, `/api/agent/plan`) produce untrusted drafts only; deterministic `riskEngine.ts` and `risk_engine.py` enforce mandatory stop loss, lot-step rounding, margin, spread, exposure (including pending orders), drawdown buffers, and kill switches.

---

## Quick Start (Control Plane)

### Prerequisites
- Node.js `>= 22.14.0` (built-in `node:sqlite`)
- Python `>= 3.10` (for running generated Windows bundle tests and Windows execution workers)

### Run Locally
```bash
npm install
cp .env.example .env
# Edit .env and configure DESKPILOT_ADMIN_PASSCODE, DESKPILOT_SIGNING_SECRET, etc.
npm run dev
```

The server binds to port `3000`. Verify health at `http://127.0.0.1:3000/api/health`.

### Environment Variables (`.env.example`)
- `DESKPILOT_ADMIN_PASSCODE`: Server-side admin/operator login passcode (if omitted, first-run UI allows one-time admin bootstrap claim).
- `DESKPILOT_VIEWER_PASSCODE`: Optional read-only viewer passcode.
- `DESKPILOT_SESSION_SECRET`: HMAC session token signing secret (ephemeral random fallback in memory if unset).
- `DESKPILOT_SIGNING_SECRET`: Shared HMAC-SHA256 secret between TypeScript control plane and Windows Python gateway.
- `DESKPILOT_BRIDGE_TOKEN`: Bearer token authenticating requests to Windows Python workers.
- `DESKPILOT_DB_PATH`: Optional custom SQLite path (defaults to `./deskpilot_v2.sqlite`).
- `DESKPILOT_ALLOW_REMOTE_BRIDGE`: Set to `1` only for verified HTTPS remote bridges (loopback HTTP `127.0.0.1`/`localhost` is permitted by default; private/metadata IPs are blocked).
- `GEMINI_API_KEY`: Optional server-side Google Gemini API key for structured intent parsing and Vision planning.

### Verification Commands
```bash
# TypeScript static type check
npm run lint

# Production frontend bundle
npm run build

# Automated TypeScript + Python AST + Python unittest suites
npx tsx --test src/engine/engine.test.ts server/v2.test.ts
```

For full Windows MetaTrader 5 terminal setup (dual Upcomers $25k + $5k terminals), see **[WINDOWS_DEPLOYMENT.md](./WINDOWS_DEPLOYMENT.md)**.
For audit verification status and pre-live acceptance checklist, see **[PRODUCTION_READINESS.md](./PRODUCTION_READINESS.md)**.

---

## Risk & Compliance Disclosure

Stop-loss orders and automated risk controls cannot guarantee maximum realized losses during market gaps, flash crashes, illiquidity, widening spreads, broker rejections, or connectivity disruptions. Historical backtesting and simulation results do not guarantee future trading performance.
