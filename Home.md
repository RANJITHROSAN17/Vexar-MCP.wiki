# mcp-doctor — Universal MCP Server Auditor

> Cross-language static-analysis engine for Model Context Protocol (MCP) servers. Scans `Python`, `TypeScript`, and `JSON` tool manifests for security, performance, and correctness issues — with **zero execution** of target code.

<p align="center">
  <img src="https://github.com/RANJITHROSAN17/mcp-doctor/raw/main/assets/wiki_badges.png" width="520" alt="A+ Scorecard" />
</p>

---

## Status Badges (Live)

![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)
![TypeScript Loader](https://img.shields.io/badge/loader-ts-%20best%20standard%20-green)
![MCP010](https://img.shields.io/badge/MCP010-timeout%20audit%20-green)
![Safe Design](https://img.shields.io/badge/safe-zero%20execution%20-green)
![Build](https://img.shields.io/badge/build-passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## Quick Start

```bash
python -m pip install -e ".[dev]"
python -m mcp_doctor examples/clean_server.py   # Expected: A+ (100)
```

---

## Architecture (Visual)

<p align="center">
  <img src="https://github.com/RANJITHROSAN17/mcp-doctor/raw/main/assets/wiki_architecture.png" width="720" alt="Loader Architecture Flow" />
</p>

| Source | Loader | Output |
|---|---|---|
| `.py` | `python_ast.py` (AST) | `ToolSpec` + sinks |
| `.ts` / `.js` / `.jsx` | `typescript_loader.py` (best-standard text/regex) | `ToolSpec` + zod params + timeout audit |
| `.json` | `json_manifest.py` | `ToolSpec` |

**Safety contract (all loaders):**

- 🔒 No `eval()` / `exec()` / `subprocess`
- 🔒 Import-aware sink detection (bad module tracking)
- 🔒 Line-accurate diagnostics
- 🔒 `.d.ts` ignored; `node_modules` excluded

---

## TypeScript Loader (`#6`) — Best Standard

<p align="center">
  <img src="https://github.com/RANJITHROSAN17/mcp-doctor/raw/main/assets/wiki_fixtures.png" width="720" alt="Clean vs Vulnerable Fixtures" />
</p>

### Deliverables

| File | What It Does |
|---|---|
| [`src/mcp_doctor/loaders/typescript_loader.py`](https://github.com/RANJITHROSAN17/mcp-doctor/blob/main/src/mcp_doctor/loaders/typescript_loader.py) | Pure text/regex loader; structured split with brace tracking; `timeout_missing` audit |
| [`src/mcp_doctor/engine.py`](https://github.com/RANJITHROSAN17/mcp-doctor/blob/main/src/mcp_doctor/engine.py) | `.ts`/`.js`/`.jsx` registered in `discover_candidate_files` + `scan_paths` |
| [`tests/fixtures/clean_ts_server.ts`](https://github.com/RANJITHROSAN17/mcp-doctor/blob/main/tests/fixtures/clean_ts_server.ts) | Clean: `z.string()`, `.optional()`, `.default()`, `.max()`, nested `z.object()` |
| [`tests/fixtures/vulnerable_ts_server.ts`](https://github.com/RANJITHROSAN17/mcp-doctor/blob/main/tests/fixtures/vulnerable_ts_server.ts) | Vulnerable: `exec(`, `eval(`, `fetch(url)` without `timeout=` |
| [`tests/test_loaders.py`](https://github.com/RANJITHROSAN17/mcp-doctor/blob/main/tests/test_loaders.py) | Loader assertions + fixture verification |

### Design highlights (why it is best)

- **Balanced paren + brace split** — commas inside `{ ... }` never split arguments wrongly
- **Import tracking** — `import { exec } from "child_process"` tracked; bare `exec(` only flagged when sourced from bad modules
- **Precise line tracking** — parameters and sinks report real source lines
- **Zod-aware** — `.describe()`, `.optional()`, `.default()`, `.max()/.min()` parsed; nested properties visible for audit
- **Timeout audit (`MCP010`)** — detects `requests.get`, `httpx.*`, `fetch`, `urllib.request.urlopen` with missing / `None` `timeout=`
- **No execution** — zero `eval`, `exec`, `subprocess`; safe for malicious fixtures

---

## Rule Reference — All Built-In

| ID | Slug | Sev | Cat | Checks |
|---|---|---|---|---|
| MCP005 | dangerous-shell-execution | ERROR | SECURITY | `shell`, `eval`, `os.system` |
| MCP006 | unvalidated-ssrf-sink | WARNING | SECURITY | HTTP without allowlist |
| MCP007 | unconfined-filesystem-access | WARNING | SECURITY | Path traversal / no `.resolve()` |
| MCP008 | unvalidated-file-upload | WARNING | SECURITY | Unvalidated uploads |
| MCP009 | mcp009-protocol | ERROR | PROTOCOL | Protocol compliance |
| **MCP010** | **missing-network-timeout** | **WARNING** | **SECURITY** | **HTTP missing `timeout=` — loader + rule** |
| MCP011 | missing-parameter-bounds | WARNING | SCHEMA | `max_length` / `le=` missing |
| MCP012 | unsafe-deserialization | WARNING | SECURITY | Unsafe loader patterns |
| MCP013 | unsafe-deserialization | ERROR | SECURITY | Unsafe sinks (`python_ast`) |

---

## Safe-by-Design Illustration

<p align="center">
  <img src="https://github.com/RANJITHROSAN17/mcp-doctor/raw/main/assets/wiki_safe_design.png" width="560" alt="Safe Design Shield" />
</p>

> **Rule:** Only upgrade what is needed; never over-build existing surfaces; no unnecessary rebuilds.

---

## How to Contribute / Follow Standards

1. Use `@register_rule(...)` decorator — never manual lists
2. Loader = `load_*(path) -> list[ToolSpec]`
3. Tests = fixture-based (`tests/fixtures/`) + `tests/test_rules.py`
4. Commit messages: `feat(...)`, `fix(...)`, `docs(...)`
5. Push: `git push origin main` (token available via workspace config when needed)

---

## Maintenance Notes (This Repo)

- **Maintainer:** `RANJITHROSAN17` (first-person references)
- **Token / Auth:** Direct `pull/19/head` requires web edit / contributor branch when maintainer token blocked; push uses embedded token (`x-access-token:ghp_...`) when available
- **Pages:** `Settings > Pages > Source = GitHub Actions` requires manual save; `dashboard-deploy.yml` ready
- **PyPI:** `publish-pypi.yml` ready; trusted-publisher link needs external setup

---

*Last updated: 2026-10-27 · All feature upgrades (`MCP009`, `simulate`, marketing, policy spec, 90-day roadmap, bot stack 11 workflows, premium dashboard, TypeScript loader `#6`) delivered at `ae2d779`.*
