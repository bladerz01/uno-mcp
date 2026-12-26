# Uno Official Remote MCP Server (`bladerz01/uno-mcp`)

[![Claude Connectors Directory](https://img.shields.io/badge/Claude%20Connectors-Uno-blue)](https://claude.ai/directory/uno)
[![mcpservers.org](https://img.shields.io/badge/mcpservers.org-uno--mcp-brightgreen)](https://mcpservers.org/servers/bladerz01/uno-mcp)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-lightgrey)](./LICENSE)

Connect **ChatGPT**, **Claude**, **Claude Code**, **Codex**, and **Cursor** to **Uno** (`uno.place`) over Remote MCP (`Streamable HTTP` + OAuth 2.1) — give your AI assistant free static site hosting, free Spark serverless functions, keyless Instant Sandboxes, persistent Firecracker microVM cloud computers, and Uno Drive cloud storage.

### Try in 1 `curl` — Keyless Instant Sandbox (no account, email, or card)

```bash
curl -sS -X POST https://console.uno.place/api/v1/sandboxes \
  -H "Content-Type: application/json" \
  -d '{}'
```

Returns HTTP `201` with a running, air-gapped Linux Firecracker microVM (`1 vCPU / 512 MB RAM / 4 GB disk`, `egress_policy: "deny"`, 30-minute TTL, `0.5 CU`) and a guest `api_key` immediately — no browser login, email verification, or credit card required. When you want outbound internet access and persistent servers, claim it via `POST /auth/claim/email` and send a human the Stripe trial checkout link from `POST /api/v1/agent/card-link` (3-day free trial with a card, `$0 today`).

- **Live Directories:** [Anthropic Claude Connectors Directory](https://claude.ai/directory/uno) · [mcpservers.org listing](https://mcpservers.org/servers/bladerz01/uno-mcp)
- **Compute 2.0 Cloud Hours Pool:** Free `50 h/mo` (Instant VMs) · Small `$5/mo` (`750 h/mo`) · Plus `$20/mo` (`3,000 h/mo`) · Pro `$70/mo` (`12,000 h/mo`) · Max `$200/mo` (`36,000 h/mo`) — Americas `$10 / $30 / $90 / $200`, all `+ VAT` (Americas runs on a **server in the Netherlands with a clean US exit IP**).
- **ComputeSDK Dax benchmark (Dec 18, 2026, 51 providers; 35 passed 7/7):** Uno ranked **#11/51** at `49.96s` median and **`$0.0011/workload`** (managed estimate, excluding create/teardown) — [Uno Dax report](https://www.computesdk.com/benchmarks/sandboxes/dax/uno).
- **Remote MCP URL for client setup:** `https://console.uno4.dev/api/v1/mcp`
- **Transport:** Streamable HTTP (`OAuth 2.1` + `PKCE S256` + `DCR` + `CIMD`)
- **Documentation:** [uno.place/how-it-works/api-and-mcp/](https://uno.place/how-it-works/api-and-mcp/) · [console.uno.place/docs](https://console.uno.place/docs) · [uno.place/llms.txt](https://uno.place/llms.txt)
- **OpenAPI Spec:** [console.uno.place/api/v1/openapi.yaml](https://console.uno.place/api/v1/openapi.yaml)
- **Security Policy:** [SECURITY.md](./SECURITY.md)

> **Endpoint compatibility.** The [Uno setup guide](https://uno.place/how-it-works/api-and-mcp/) and [OAuth metadata](https://console.uno4.dev/api/v1/mcp/.well-known/oauth-protected-resource) identify `https://console.uno4.dev/api/v1/mcp` as the resource. Use it for OAuth clients during the domain transition. The pending registry manifest targets `https://console.uno.place/api/v1/mcp`. Recheck that host's resource identifier before publishing the registry entry.

---

## Why Connect Uno via MCP?

Choose a service based on what you want to keep after the chat ends.

1. **Sites (Free):** Publish HTML, landing pages, SPAs, reports, and contact forms to a live URL in seconds.
2. **Spark (Free, serverless):** Deploy a single JavaScript or Python file (`https://<name>.spark.uno4.me/`) for Telegram bots, webhooks, and JSON APIs with built-in key-value storage (`env.KV`) and timers (`env.TIMERS`) — no server required.
3. **Ephemeral Linux (`machines/run`):** Run one-off builds, tests, `ffmpeg`, or scripts with `pip`/`npm` in a fresh Ubuntu microVM that cleans up automatically.
4. **Persistent Cloud Computers (`Small` / `Plus` / `Pro` / `Max`):** Full Linux Firecracker microVMs for Docker, Postgres, headless Chrome/Playwright, and long-running services — starting **from $5/month ($10 in the Americas), + VAT**, with a **3-day free trial with a card ($0 today)**.
5. **Uno Drive (S3 Storage):** Save and share generated archives, reports, and project assets.

---

## Connect a client

Sign in with your Uno account using OAuth. Keep passwords and API keys out of chat.

### 1. Claude Desktop & `claude.ai`

Uno is live in the official **[Anthropic Claude Connectors Directory](https://claude.ai/directory/uno)** — search for **Uno** to connect in two clicks, or add it manually:

1. Open **Settings → Connectors** (or **Customize → Connectors**) in `claude.ai` or Claude Desktop.
2. Click **Add custom connector**.
3. Enter:
   - **Name:** `Uno`
   - **Remote MCP server URL:** `https://console.uno4.dev/api/v1/mcp`
4. Click **Connect**, sign in to Uno (or create an account in one click), and choose which permissions to enable.

### 2. ChatGPT (Developer Mode / Apps)

1. Open **Settings → Apps & Connectors** (with Developer Mode enabled) in ChatGPT.
2. Click **Create** / **Add App** and select **Remote MCP Server**.
3. Set the **MCP Server URL** to:
   ```text
   https://console.uno4.dev/api/v1/mcp
   ```
4. Complete the OAuth 2.1 sign-in flow and review the requested scopes.

### 3. Claude Code

Add the remote server with one command:

```bash
claude mcp add --transport http uno https://console.uno4.dev/api/v1/mcp
```

Or commit [`.mcp.json`](./.mcp.json) in your project root:

```json
{
  "mcpServers": {
    "uno": {
      "type": "http",
      "url": "https://console.uno4.dev/api/v1/mcp"
    }
  }
}
```

To install the bundled skill and MCP server together, use the plugin instead of adding a second copy of the connector. In Claude Code run

```text
/plugin marketplace add bladerz01/uno-mcp
/plugin install uno-mcp@uno-place
/reload-plugins
```

Open `/mcp` to sign in and review the permissions. Start with a read-only request such as “List my Uno computers and their current status.” The plugin loads [the same server configuration](./.mcp.json) as the project setup above.

### 4. OpenAI Codex CLI

Add Uno via CLI:

```bash
codex mcp add uno --url https://console.uno4.dev/api/v1/mcp
```

Or add the server to `~/.codex/config.toml`:

```toml
[mcp_servers.uno]
url = "https://console.uno4.dev/api/v1/mcp"
```

### 5. Cursor

Open **Settings → Cursor Settings → MCP → Add new global MCP server** (or edit `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "uno": {
      "url": "https://console.uno4.dev/api/v1/mcp"
    }
  }
}
```

---

## 8 Copy-Paste Prompts to Try Immediately

### 1. Publish a Static Site with a Contact Form (`Sites` — Free)
> "Build a clean one-page product launch site for my project with an email waitlist form, publish it to Uno Sites for free, enable form collection, and give me the live URL."

### 2. Deploy a Serverless Bot or Webhook API (`Spark` — Free)
> "Write a single-file JavaScript Spark app that receives a webhook, stores the latest payload in `env.KV`, and exposes a `/status` JSON endpoint. Deploy it to Uno Spark without renting a server and give me the `*.spark.uno4.me` URL."

### 3. Run One-Off Code in a Fresh Linux Sandbox (`machines/run`)
> "Run a fresh ephemeral Ubuntu machine on Uno (`expires_in_s: 600`) to clone this repo, install dependencies, execute `pytest`, and return the test summary."

### 4. Provision & Deploy to a Persistent Server (`Small` / `Plus`)
> "On my Uno Plus computer, start PostgreSQL and my FastAPI backend via Docker Compose with `restart: unless-stopped`, verify `/health` responds, and keep it configured so services restart cleanly after a reboot."

### 5. Automate Recurring Checks (`scheduled-tasks`)
> "Create a scheduled task on Uno that checks `https://example.com/health` every hour and logs non-200 responses so I can review downtime."

### 6. Run a Headless Browser with a Clean Exit IP (`Plus` Server)
> "On my Uno Plus computer (server in the Netherlands with a clean US exit IP), run a Playwright script to capture the rendered title, HTTP status, and desktop screenshot of `https://example.com`, then save the screenshot."

### 7. Save & Share Artifacts in Cloud Storage (`Uno Drive`)
> "Save this generated CSV report and summary PDF to Uno Drive under `reports/2026-12/`, and generate a shareable link I can send to a teammate."

### 8. Upgrade Seamlessly When a Server Is Needed (`get_trial_link`)
> "Check my Uno account status. If I do not have an active server plan yet, call `get_trial_link` for the Small plan and send me the 3-day free trial link ($0 today) so I can activate it in my browser."

---

## Security, Opt-In Scopes & Access Log

Uno enforces strict least-privilege defaults so connecting an AI chat stays safe:

- **Opt-in high-impact scopes:** On the OAuth consent screen, read-only status, static sites, and Drive scopes start enabled, while **`boxes:write`** (wake/sleep computers and run shell commands as root) and **`boxes:create`** (create new computers within your plan) are **unchecked by default**. You must explicitly tick them to grant shell or provisioning rights.
- **Per-computer scoping:** You can authorize an app for all your computers or restrict it to a single computer.
- **Confirmation prompts:** Publishing, deleting, file writes, and shell execution carry `destructiveHint: true` so a compatible client can request confirmation. Check the client settings before granting write access.
- **Access Log audit trail:** Every command an agent runs and every file it reads or writes on a computer is recorded in that computer's **Access Log** as `Connected app "ChatGPT"`, `Connected app "Claude"`, or `Agent token "<name>"`. You can inspect activity and revoke any connected app in one click in **Console → Agents & API**.
- **Agents cannot spend money:** Connected apps cannot buy plans, add cards, change billing, or read account passwords. When a task requires a paid computer, the API returns `402 PLAN_REQUIRED` and the agent calls `get_trial_link` so you decide in Stripe.

Full threat model (OWASP Agentic + MITRE ATLAS): see [SECURITY.md](./SECURITY.md).

---

## Pricing & Computer Specs

Pricing starts **from $5/month ($10 in the Americas), + VAT**. Live prices are always served at [`GET https://console.uno.place/api/v1/box-plans`](https://console.uno.place/api/v1/box-plans).

| Plan | Rest of World (+ VAT) | Americas (+ VAT) | Shared vCPU | RAM | NVMe Disk per Computer | Cloud Hours Pool / Mo | Uno Drive (S3) | Public IPv4 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Free** | $0 | $0 | Instant VMs only | — | — | 50 h | 10 GB | 0 |
| **Small** | $5/mo | $10/mo | 1 vCPU | 1 GB | 15 GB per computer | 750 h | 25 GB | 0 |
| **Plus** | $20/mo | $30/mo | 4 vCPU | 4 GB | 40 GB per computer | 3,000 h | 100 GB | 1 |
| **Pro** | $70/mo | $90/mo | 16 vCPU | 16 GB | 120 GB per computer | 12,000 h | 300 GB | 1 |
| **Max** | $200/mo | $200/mo | 32 vCPU | 48 GB | 300 GB per computer | 36,000 h | 1,024 GB | 5 |

### How the pool works

Each plan shares a monthly pool across its VMs. Free accounts get 50 cloud hours for Instant VMs. With one vCPU, a 256 MB VM uses 0.25 cloud hours per hour and a 512 MB VM uses 0.5. Larger VMs use the greater of the vCPU count and memory rounded up to whole GB. A 2 vCPU, 4 GB VM uses four cloud hours per hour. Paid plans can opt in to $0.012 per additional cloud hour. See [the metering rules](https://uno.place/how-it-works/plans/).

- **Free tier included:** **Sites** (static hosting + forms) and **Spark** (separate free serverless JS/Python service, not a plan tier) are included at no cost. Small and Plus also start with a **3-day free trial with a card ($0 today)**.
- **Americas routing:** Americas plans run on a **server in the Netherlands with a clean US exit IP**.
- **Shared vCPU & NVMe quotas:** vCPU is shared across the host; disk figures are per-computer NVMe quotas (keep your own backups for critical data).
- **Sleep, wake, and reboots:** When it is idle, Uno puts the computer to sleep with its memory and running programs and wakes it on the first request; on a reboot your files stay and programs start again, so keep long-running processes under `systemd` or a Docker restart policy. Sleeping Persistent VMs burn 0 cloud hours; opt-in over-pool usage is $0.012/hr; fractional Instant VMs bill 0.25 CU (256 MB) or 0.50 CU (512 MB). Bots using `long polling` will not wake a sleeping computer—use an incoming HTTP request (webhook) to wake it.
- **Uno Work in the cloud:** Included on Plus, Pro, and Max.

---

## Repository Contents

| Path | Purpose |
|---|---|
| [`server.json`](./server.json) | Draft for the official MCP Registry (`2025-12-11` schema, `place.uno/mcp`) |
| [`.mcp.json`](./.mcp.json) | Remote Streamable HTTP MCP client config for Claude Code and compatible clients |
| [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json) | Claude Code marketplace entry (`uno-place`) |
| [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json) | Claude Code plugin manifest (`uno-mcp`) |
| [`skills/uno-cloud-computer/SKILL.md`](./skills/uno-cloud-computer/SKILL.md) | Agent skill guiding tool selection, pricing accuracy, and security boundaries |
| [`SECURITY.md`](./SECURITY.md) | OWASP Agentic + MITRE ATLAS security model & vulnerability disclosure |
| [`LICENSE`](./LICENSE) | Apache License 2.0 |

---

## Links & Support

- Homepage: [https://uno.place/](https://uno.place/)
- API & MCP Guide: [https://uno.place/how-it-works/api-and-mcp/](https://uno.place/how-it-works/api-and-mcp/)
- Plans & Specs: [https://uno.place/how-it-works/plans/](https://uno.place/how-it-works/plans/)
- Sleep & Wake Behavior: [https://uno.place/how-it-works/sleep-and-wake/](https://uno.place/how-it-works/sleep-and-wake/)
- Self-Hosted MCP Guide: [https://uno.place/guides/mcp-server/](https://uno.place/guides/mcp-server/)
- [ComputeSDK Dax results for Uno](https://www.computesdk.com/benchmarks/sandboxes/dax/uno) and [provider comparison](https://www.computesdk.com/benchmarks/sandboxes/dax) — Dec 18, 2026 run: 51 providers (35 passed 7/7), Uno **#11/51**, `49.96s` median, `$0.0011/workload`. Check the run date and iteration count before comparing results. The displayed cost estimates use ComputeSDK managed pricing and exclude sandbox creation and teardown. For direct billing, use the [Uno plan table](https://uno.place/how-it-works/plans/).
- Zero-signup Instant Sandbox (`curl`, no account/card): `POST https://console.uno.place/api/v1/sandboxes`
- Benchmarks: [https://uno.place/bench/](https://uno.place/bench/)
- Privacy Policy: [https://uno.place/privacy/](https://uno.place/privacy/) · Terms of Service: [https://uno.place/terms/](https://uno.place/terms/)
- Support: [https://t.me/get_uno_support](https://t.me/get_uno_support)

---

## License

Licensed under the [Apache License, Version 2.0](./LICENSE) — Copyright Uno4 Labs LLC.
