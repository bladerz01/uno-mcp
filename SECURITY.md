# Security Policy & Threat Model — Uno Official Remote MCP Server

This document describes the security architecture, threat mitigations (aligned with **OWASP Top 10 for Agentic Applications** and **MITRE ATLAS**), and vulnerability reporting process for the Uno Remote MCP Server (`https://console.uno4.dev/api/v1/mcp`).

> **Scope of this repository:** `bladerz01/uno-mcp` is a thin, documentation-and-manifest public repository containing zero backend source code and zero embedded credentials. All tool execution runs remotely on Uno's production infrastructure (`console.uno4.dev` for the current OAuth resource) behind OAuth 2.1.

---

## 1. Security Architecture Overview

| Control Layer | Implementation |
|---|---|
| **Compute Isolation** | Every Uno cloud computer runs inside a dedicated **Firecracker microVM** with its own Linux kernel and isolated filesystem—no shared container kernel across tenants. |
| **Transport** | HTTPS-only MCP **Streamable HTTP** (`https://console.uno4.dev/api/v1/mcp`). Plain HTTP and `localhost` OAuth resource bindings are rejected. |
| **Authentication** | **OAuth 2.1** with mandatory **PKCE (`S256`)**, **RFC 8414** Authorization Server Metadata, **RFC 9728** Protected Resource Metadata, **RFC 8707** Resource Indicators, **RFC 7591** Dynamic Client Registration (DCR), and **Client ID Metadata Documents (CIMD)**. |
| **Token Lifecycle** | Short-lived OAuth access tokens with `refresh_token` rotation and an explicit revocation endpoint (`/api/v1/oidc/mcp/revoke`). Console API keys expire after 90 days and can be revoked in one click. |
| **Least-Privilege Consent** | High-impact scopes (`boxes:write`, `boxes:create`) are **unchecked (opt-in) by default** on the OAuth consent screen. Users can restrict access to all computers or a single computer. |
| **Human-in-the-Loop Hints** | Read tools declare `readOnlyHint: true`. State-changing, publishing, file-writing, deleting, and shell-execution tools declare `destructiveHint: true` (and `openWorldHint: true` for command/network tools) so MCP clients prompt the user before execution. |
| **Audit Trail** | Every command executed and file read/written on a computer is recorded in that computer's **Access Log** attributed to the caller (e.g., `Connected app "ChatGPT"`, `Connected app "Claude"`, or `Agent token "<name>"`). |
| **Zero Payment Capability** | Connected apps and agent keys have **no access** to billing mutations, payment methods, passwords, or other API keys. Plan-gated operations return `402 PLAN_REQUIRED` with a human-only checkout or 3-day free trial link (`get_trial_link`). |

---

## 2. OAuth 2.1 Scopes & Default Consent Posture

When connecting Uno from ChatGPT, Claude, Claude Code, Codex, or Cursor, the user signs in on Uno's OAuth screen and explicitly reviews each permission:

| OAuth Scope | Capability | Default on Consent Screen |
|---|---|---|
| `account:read` | Read account status, plan, usage, and generate human-only trial links | **Ticked** |
| `boxes:read` | List computers and inspect status / command output | **Ticked** |
| `hosting:read`, `hosting:publish` | View, publish, and password-protect static sites | **Ticked** |
| `spark:write` *(rolling out)* | Deploy and manage free Spark serverless functions | **Ticked** |
| `drive:read`, `drive:write` | Find, save, and share files in Uno Drive (S3) | **Ticked** |
| `boxes:write` | Wake/sleep computers, run shell commands as root, manage scheduled tasks | **Unticked (opt-in)** |
| `boxes:create` | Create new computers within the user's existing plan quota | **Unticked (opt-in)** |

---

## 3. OWASP Agentic & MITRE ATLAS Threat Model

| Risk / Threat Pattern | Reference | Uno Mitigation |
|---|---|---|
| **Prompt Injection → Unauthorized Shell Execution** | OWASP Agentic: Agent Goal Hijack & Tool Misuse · MITRE ATLAS `AML.T0051` | `boxes:write` is unticked by default; `run_command` carries `destructiveHint: true` and `openWorldHint: true` so the client requests user approval; execution is confined to the user's isolated Firecracker microVM; full command recorded in Access Log. |
| **Excessive Agency / Financial Abuse** | OWASP Agentic: Excessive Agency · MITRE ATLAS `AML.T0048` | Hard architectural boundary: MCP tokens cannot purchase plans, add cards, change billing, or read account passwords. Calling a server action without an active plan returns `402 PLAN_REQUIRED`, leaving payment exclusively to a human click in Stripe. |
| **Privilege Escalation Across Tenants** | OWASP Agentic: Identity & Privilege Abuse | Firecracker hardware-virtualized microVMs isolate kernels, memory, and NVMe disks per computer. OAuth tokens are bound to the authenticated account and optional single-computer scope, validated with RFC 8707 `resource` indicators. |
| **Credential Exfiltration / Static Key Leakage** | OWASP Agentic: Credential Exposure | OAuth 2.1 PKCE `S256` eliminates pasting long-lived API keys into chat history. Revocation is one click in Console → **Agents & API** / **Access**. Spark deployments mint scoped short-lived tokens (`POST /api/v1/spark/token`) instead of exposing account keys. |
| **Resource Exhaustion / Runaway Agent Loops** | OWASP Agentic: Unbounded Consumption | Enforced server-side limits: 60 s default / 3,600 s max command timeout, 1 concurrent command per computer (`409 BOX_BUSY`), 30 MCP commands/minute, 5 new computers/hour, and automatic idle sleep. |
| **Lack of Observability / Non-Repudiation** | OWASP Agentic: Insufficient Auditability | Every tool-driven command and file operation is written to the computer's immutable **Access Log** with the connected client name (`Connected app "ChatGPT"` / `"Claude"`). |

---

## 4. Operational Guardrails & Limits

- **Command timeout:** 60 seconds default, 3,600 seconds maximum.
- **Concurrency:** One command at a time per computer (`409 BOX_BUSY` on concurrent attempts).
- **MCP rate limits:** 30 commands per minute; 5 new computers per hour.
- **Public HTTP proxy timeout:** Synchronous calls without output are cut after ~90 seconds; long-running jobs should use `wait_s` or streaming.
- **Root execution warning:** When `boxes:write` is explicitly ticked, shell commands execute as `root` inside the user's microVM. Enable `boxes:write` only for clients and workflows you trust, and scope access to a single computer when possible.

---

## 5. Reporting a Vulnerability

If you discover a security issue in the Uno Remote MCP Server, OAuth endpoints, or isolation layer, please report it responsibly before public disclosure:

- **Uno Support (Telegram):** [https://t.me/get_uno_support](https://t.me/get_uno_support)
- **Console Feedback:** Sign in at [https://console.uno.place/](https://console.uno.place/) and submit a security report via feedback (`POST /support/feedback`).
- **Operator:** Uno4 Labs LLC ([Privacy Policy](https://uno.place/privacy/) · [Terms of Service](https://uno.place/terms/))

Please include reproduction steps, affected endpoint or tool name, and impact assessment. Do not test against accounts or computers you do not own.
