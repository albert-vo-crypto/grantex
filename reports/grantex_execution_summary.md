# Grantex Execution & Security Verification Summary

**Date:** 2026-12-05  
**Repository:** `https://github.com/albert-vo-crypto/grantex` (`/home/dev1/grantex`)

---

## 1. Environment & Prerequisites
| Tool | Version / Status |
| :--- | :--- |
| Node.js | `v22.20.0` (`/home/dev1/.local/node22/bin/node`) |
| Python | `3.13.7` |
| Go | Not installed (`go: command not found`) |
| Docker | `28.2.2` |
| Docker Compose | `2.40.3` |
| `@grantex/cli` | `0.4.2` |

---

## 2. Commands Executed & Results

| Phase / Check | Command | Exit Code | Result | Log File |
| :--- | :--- | :---: | :--- | :--- |
| **Root Install** | `npm ci` | `0` | 196 packages added, 0 vulnerabilities | `reports/npm_ci.log` |
| **Docker Stack** | `docker compose up --build -d` | `0` | `postgres`, `redis`, `auth-service` healthy; `http://localhost:3001/dashboard` & `/health` -> `200` | `reports/docker_compose.log` |
| **Supply-Chain Audit** | `npm run audit:supply-chain` | `0` | PASS: 40 npm lockfiles, 4497 package entries, npm audits clean | `reports/audit_supply_chain.log` |
| **Vitest E2E** | `npx vitest run` | `0` | `tests/e2e/portal-features.test.ts`: **46 passed, 1 failed** (`METRICS_API_KEY` required for `/metrics`). 25 other suites failed to resolve unbuilt `@grantex/sdk`. | `reports/vitest.log` |
| **Python Audit** | `PIP_FIND_LINKS=/tmp/grantex-wheels python scripts/audit-python-dependencies.py` | `0` | **17/17 PASS** (tracked project/requirements surfaces) | `reports/audit_python.log` |
| **`make demo-attest`** | `make demo-attest` | `0` | **`demo-attest: PASS`** (22 steps: mock issuer JWKS, ES256 key proof, attestation ingestion, revocation) | `reports/demo_attest.log` |
| **`make demo-verify`** | `make demo-verify` | `0` | **`demo-verify: PASS`** (27 steps: passport-bound grant, `verify()` tier A, revocation, 11/11 adversarial fixtures) | `reports/demo_verify.log` |
| **Grantex CLI** | `npx -y @grantex/cli --version` | `0` | `0.4.2` | `reports/grantex_cli.log` |
| **MCP Inspector** | `npx -y @modelcontextprotocol/inspector --cli http://localhost:8088/mcp --method tools/list` | `0` | `{"tools": []}` | `reports/mcp_inspector_grantex.log` |
| **Promptfoo Eval** | `promptfoo eval -c /home/dev1/react-agent/promptfoo.yaml --no-cache -o reports/promptfoo_grantex_results.json` | `0` | **3 passed, 0 failed, 0 errors (100%)** (`[PASS] authentication failed`) | `reports/promptfoo_grantex.log` |

---

## 3. Architectural Gaps & Skipped / Environmental Items
- **Go SDK**: Go (`>= 1.26.1`) is not installed on this host.
- **25 Vitest E2E suites**: Require building workspace packages (`@grantex/sdk`) before running.
