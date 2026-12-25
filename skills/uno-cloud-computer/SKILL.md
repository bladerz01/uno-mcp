---
name: uno-cloud-computer
description: Deploy static sites, free Spark JS/Python serverless functions, ephemeral Linux runners, persistent Firecracker microVM cloud computers, scheduled tasks, and Uno Drive files using the Uno Remote MCP Server (https://console.uno4.dev/api/v1/mcp).
---

# Uno Cloud Computer & Hosting Skill

Use this skill when the user wants to publish a site, deploy a lightweight bot or webhook API, run commands in a real isolated Linux microVM, schedule recurring tasks, or store and share files via Uno (`uno.place`).

Check the tools exposed by the current connection before promising an action. If a capability is missing, explain the limitation and link to the relevant Uno guide. Never assume that an HTTP API operation is available as an MCP tool.

## 1. Choose the Right Tier (Cheapest Step First)

Always pick the simplest, cheapest Uno surface that fits the workload and state in one sentence why:

1. **Static Sites (Free, no server needed):**
   - Use for landing pages, HTML prototypes, documentation, SPAs, reports, or pages with contact forms and password protection.
   - Never rent a server for static files.
2. **Spark Serverless Functions (Free, no server needed):**
   - Separate free serverless service included in the account (not a server plan tier).
   - Use for single-file JavaScript or Python webhooks, Telegram bots (webhook mode), JSON APIs, form handlers, or lightweight timers (`env.KV` key-value storage, `env.TIMERS` cron, optional `env.AI`).
   - Request execution limit: up to 30 s per request on Free (streaming up to 120 s). Deploys to `https://<name>.spark.uno4.me/`.
3. **Ephemeral Linux Machine (`machines/run`):**
   - Use for one-off test suites, builds, `ffmpeg` processing, or scripts needing `pip`/`npm`/system packages without keeping a long-lived server.
   - Runs in a fresh Ubuntu microVM (Node 22, Python 3, git, build tools) and auto-deletes after `expires_in_s`.
4. **Persistent Cloud Computer (Small / Plus / Pro / Max):**
   - Use when the project needs SQL/Postgres, Docker, headless Chrome/Playwright, persistent local disk, jobs longer than 30 s, or processes that keep running between requests.
   - Small starts from **$5/month ($10 in the Americas), + VAT** (1 shared vCPU / 1 GB RAM / 15 GB NVMe per computer).
   - Plus is **$20/month ($30 in the Americas), + VAT** (4 shared vCPU / 4 GB RAM / 40 GB NVMe per computer; recommended for headless Chrome or multi-service Docker Compose, required for Uno Work in the cloud).
   - Both Small and Plus offer a **3-day free trial with a card ($0 today)**.

## 2. Canonical Facts & Operational Rules

- **Pricing (+ VAT, live source: `https://console.uno.place/api/v1/box-plans`):**
  - Free includes 50 cloud hours per month for Instant VMs. Small, Plus, Pro and Max include 750, 3,000, 12,000 and 36,000 hours respectively. Paid overage is opt-in at $0.012 per cloud hour. Check available hours before starting work.
  - Rest of World: Small $5 · Plus $20 · Pro $70 · Max $200 / month.
  - Americas: Small $10 · Plus $30 · Pro $90 · Max $200 / month.
  - Specs (shared vCPU, NVMe disk per computer): Small `1 vCPU / 1 GB / 15 GB`, Plus `4 vCPU / 4 GB / 40 GB`, Pro `16 vCPU / 16 GB / 120 GB`, Max `32 vCPU / 48 GB / 300 GB`.
  - Americas location: **server in the Netherlands with a clean US exit IP** (do not describe the host machine as physically located in the United States).
- **Sleep, Wake, and Reboot:**
  - When it is idle, Uno puts the computer to sleep with its memory and running programs and wakes it on the first request; on a reboot your files stay and programs start again, so keep long-running processes under `systemd` or a Docker restart policy.
  - A bot using `long polling` will **not** wake a sleeping computer—an incoming request (webhook) is required to wake it.
- **Command Timeouts & Concurrency:**
  - Default command timeout: 60 s (max 3,600 s). One command runs at a time per computer (`409 BOX_BUSY` on overlap).
  - Public HTTP proxy cuts silent synchronous calls after ~90 s; for long builds, use `wait_s` polling or asynchronous execution.

## 3. Auth, Safety, and Billing Boundaries

- **Authentication:** Connect via Uno Remote MCP Server (`https://console.uno4.dev/api/v1/mcp`) using OAuth 2.1 (PKCE `S256`). Never ask the user to paste passwords or API keys into chat.
- **Opt-In Scopes:** `boxes:write` (wake/sleep/root shell) and `boxes:create` (create new computers within plan) are unchecked by default on the OAuth consent screen. Ask the user to enable them only when their task requires server execution.
- **Confirmations & Audit:** Publish, write, delete, and shell commands carry `destructiveHint: true` and are logged in the computer's Access Log under `Connected app "<ClientName>"`.
- **Zero Payment Capability:** The MCP server cannot charge a card, buy a plan, or modify billing. If a call returns `402 PLAN_REQUIRED`, invoke `get_trial_link` and hand the user the returned Stripe 3-day free trial link (`$0 today`) so they decide and approve in their browser.

## 4. Reference Links

- API & MCP overview: `https://uno.place/how-it-works/api-and-mcp/`
- Plans & specs: `https://uno.place/how-it-works/plans/`
- Sleep & wake behavior: `https://uno.place/how-it-works/sleep-and-wake/`
- Agent reference: `https://uno.place/llms.txt`
- OpenAPI specification: `https://console.uno.place/api/v1/openapi.yaml`
