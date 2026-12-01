# Third-Party Licenses — DeskPilot MT5 v2.1

**Axiom Zeta Innovations LLC**

This document enumerates third-party packages used across the TypeScript/Node.js backend, React frontend, and Windows Python execution gateway. Each dependency remains governed by its respective upstream license.

---

## 1. Node.js / Frontend Dependencies (`package.json`)

| Package | Version Range | License | Usage |
| :--- | :--- | :--- | :--- |
| `@google/genai` | `^3.6.1` | Apache-2.0 | Server-side Gemini structured intent adapter |
| `@tailwindcss/vite` | `^4.3.3` | MIT | Tailwind CSS v4 Vite build plugin |
| `@vitejs/plugin-react` | `^6.1.1` | MIT | React Vite compiler integration |
| `dotenv` | `^17.2.3` | BSD-2-Clause | Server-side environment variable loading |
| `express` | `^4.21.2` | MIT | Backend REST API and middleware server |
| `jszip` | `^3.10.2` | MIT / GPL-3.0 (dual, used under MIT) | Packaging downloadable Windows MT5 gateway bundle |
| `lucide-react` | `^0.546.0` | ISC | UI vector icon set |
| `motion` | `^12.23.24` | MIT | UI transitions and motion primitives |
| `react` | `^19.0.1` | MIT | Frontend component runtime |
| `react-dom` | `^19.0.1` | MIT | Frontend DOM renderer |
| `vite` | `^8.3.0` | MIT | Frontend bundler and dev middleware |

### Development & Build Tooling

| Package | Version Range | License | Usage |
| :--- | :--- | :--- | :--- |
| `@types/express` | `^4.17.21` | MIT | Express TypeScript type definitions |
| `@types/node` | `^22.14.0` | MIT | Node.js TypeScript type definitions |
| `@types/react` | `^19.3.0` | MIT | React TypeScript type definitions |
| `@types/react-dom` | `^19.3.0` | MIT | React DOM TypeScript type definitions |
| `autoprefixer` | `^10.4.21` | MIT | CSS vendor prefixing |
| `esbuild` | `^0.25.0` | MIT | Fast TypeScript/JS bundling |
| `tailwindcss` | `^4.3.3` | MIT | Utility CSS framework |
| `tsx` | `^4.21.0` | MIT | TypeScript execution for server and `node:test` suites |
| `typescript` | `^7.0.2` | Apache-2.0 | Static type checking (`tsc --noEmit`) |

---

## 2. Windows Python Execution Gateway Dependencies (`requirements.txt`)

| Package | Minimum Version | License | Usage |
| :--- | :--- | :--- | :--- |
| `MetaTrader5` | `>=5.0.45` | Proprietary (MetaQuotes Ltd.) | Official MetaTrader 5 terminal IPC & order SDK (Windows only) |
| `fastapi` | `>=0.115.0` | MIT | Local loopback execution gateway HTTP API |
| `uvicorn` | `>=0.32.0` | BSD-3-Clause | ASGI server hosting `mt5_service.py` on `127.0.0.1` |
| `pydantic` | `>=2.9.0` | MIT | Request/schema validation |
| `pyautogui` | `>=0.9.54` | BSD-3-Clause | Restricted non-trading window focus/screenshot helper |
| `pywinauto` | `>=0.6.8` | BSD-3-Clause | Windows UI Automation inspection for terminal focus only |
| `psutil` | `>=5.9.8` | BSD-3-Clause | Terminal process monitoring (`terminal64.exe`) |
| `mss` | `>=9.0.1` | MIT | Local screen capture for diagnostics |
| `Pillow` | `>=10.3.0` | HPND (MIT-CMU style) | Diagnostic screenshot encoding |
| `requests` | `>=2.32.0` | Apache-2.0 | AI adapter & HTTP diagnostics |
| `keyboard` | `>=0.13.5` | MIT | Local hotkey fail-safe listener (`Alt+Shift+H`) |
| `python-dotenv` | `>=1.0.1` | BSD-3-Clause | Local `.env` loading |
| `keyring` | `>=25.0.0` | MIT | Windows Credential Manager integration for broker secrets |

---

## 3. Compliance Notes

- **`MetaTrader5` Python Package**: Supplied by MetaQuotes Ltd. for Windows only and requires an installed MetaTrader 5 desktop terminal (`terminal64.exe`).
- **Node.js Built-in Modules**: Uses `node:sqlite`, `node:crypto`, `node:test`, `node:http`, and `node:child_process` under the Node.js MIT license.
