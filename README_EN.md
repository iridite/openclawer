<div align="center">

# OC-Deploy for fnOS

**One-click OpenClaw AI Gateway deployment & management console for fnOS NAS**

[![CI](https://github.com/iridite/openclawer/actions/workflows/ci.yml/badge.svg)](https://github.com/iridite/openclawer/actions/workflows/ci.yml)
[![GitHub release](https://img.shields.io/github/v/release/iridite/openclawer?style=flat-square)](https://github.com/iridite/openclawer/releases)
[![License](https://img.shields.io/github/license/iridite/openclawer?style=flat-square)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/iridite/openclawer?style=flat-square)](https://github.com/iridite/openclawer/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/iridite/openclawer?style=flat-square)](https://github.com/iridite/openclawer/issues)

English | [简体中文](README.md)

</div>

---

## Overview

OC-Deploy packages **OpenClaw Gateway** into a native fnOS `.fpk` application with a zero-framework Node.js management console and web UI, letting NAS users deploy, configure, monitor, and upgrade an AI agent gateway without manual Docker or CLI setup.

## Architecture

```text
User -> fnOS App Center -> Management Console (18790) -> /dashboard proxy -> OpenClaw Gateway (18789)
```

### Core Components

- **Control-Plane API & Proxy (`app/server/`)**: Zero-dependency Node.js HTTP server (`management-api.js`, `http/router.js`, `http/dashboard-proxy.js`) that injects gateway tokens, strips hop-by-hop headers, and proxies `/dashboard` to the local OpenClaw runtime on port `18789`.
- **Gateway Lifecycle & Config Migration (`services/gateway.js`, `services/config.js`)**: Manages start/stop/restart, PID & CPU/memory telemetry, pre-start legacy config migration, schema validation, live model connectivity testing (`services/model-test.js`), and plugin/skill installation (`services/plugins.js`, `services/skills.js`).
- **Security & Access Boundaries (`services/management-access.js`, `services/api-key-protection.js`, `core/secrets.js`)**: Enforces LAN/loopback vs. WAN access policy (returning `403` when remote access is disabled), masks gateway tokens from `/api/status`, and guards API key exposure.
- **Path-Bounded Backup & Upgrade Hooks (`services/backup.js`, `config/backup-path-specs.tsv`, `cmd/`)**: Shares a single path-spec manifest between the Node backup/import API and fnOS lifecycle shell hooks (`install_*`, `upgrade_*`, `uninstall_*`) so upgrades preserve user configuration without escaping allowed backup roots.
- **End-to-End Regression Suites (`test/`)**: 10 shell-based regression scripts covering smoke checks, access policy toggles, backup path boundaries, streaming multipart import/export, config version conflict handling, and local skill installation.

## Screenshots

| View | Description |
|---|---|
| ![Overview](images/Screenshot@2026-03-15%2010-40-01.png) | **Overview**: Gateway status, PID, CPU/memory metrics, config summary, and lifecycle controls |
| ![Models](images/Screenshot@2026-03-15%2011-11-05.png) | **Models**: Add/edit/delete LLM providers and highlight the active primary model |
| ![Channels](images/Screenshot@2026-03-15%2011-11-09.png) | **Channels**: Guided setup for Telegram, Discord, Feishu, and QQ bots |
| ![Config Editor](images/Screenshot@2026-03-15%2011-11-31.png) | **Config Editor**: Validated JSON editing, import/export, and one-click reset |
| ![Logs](images/Screenshot@2026-03-15%2011-11-36.png) | **Logs**: Live Gateway log viewer and log path inspection |

## Quick Start

1. Download the latest `.fpk` package from [Releases](https://github.com/iridite/openclawer/releases).
2. Upload and install it in the fnOS App Center.
3. Start **OC-Deploy** and open the management console (`:18790`).
4. Add a model provider and messaging channel, start the Gateway, then launch the native dashboard via `/dashboard`.

## Local Development & Verification

```bash
# Run management API locally
export TRIM_PKGVAR="/tmp/oc-deploy-test"
export TRIM_APPDEST="$(pwd)/app"
export MANAGEMENT_PORT="18790"
export BIND_ADDR="127.0.0.1"
export GATEWAY_PORT="18789"
node app/server/management-api.js

# Run smoke & regression tests
bash test/smoke.sh
bash test/access-policy-regression.sh
bash test/backup-boundary.sh
bash test/full-regression.sh
```

## Network & Security Model

- The management server binds `0.0.0.0:18790` by default while enforcing source-IP policy via `POST /api/management/access` (`allowRemote` persisted in `management-access.json`).
- No built-in password auth is added by design; exposure is controlled at the LAN/reverse-proxy boundary.
- `/api/status` reports `tokenConfigured` without returning raw gateway tokens.

## Project Info & License

- **Latest Release**: `v1.2.3` (`manifest` `1.2.3`)
- **Maintainer**: [@iridite](https://github.com/iridite)
- **License**: [MIT](LICENSE)
- *Note: Community FPK packaging for OpenClaw on fnOS, not an official OpenClaw release.*
