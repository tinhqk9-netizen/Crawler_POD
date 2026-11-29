# 🚀 Crawler POD — Competitive Intelligence & Multi-Platform Scraper

Multi-platform POD & E-commerce competitive intelligence platform featuring a **Free-first, Paid-fallback** scraping router, **3-Tier PostgreSQL/PGlite Time-Series Storage**, **Resource-Aware Job Scheduler**, and **Model Context Protocol (MCP) Servers** (`Stdio` & `Streamable HTTP`).

---

## ✨ Key Highlights

- **14 Supported E-Commerce & Social Channels:** Amazon, Etsy, eBay, Shopify, TikTok Shop, TikTok Videos (with full comments & saves), Meta Ad Library (Facebook Ads), Facebook Posts/Groups, Google Shopping, Pinterest, Reddit, Instagram, Twitter/X, and CDP-assisted ad intelligence.
- **Dynamic Multi-Backend Scraping Router (Free-first → Paid-fallback):** Prioritizes local stealth scrapers (`Playwright Stealth`, `CloakBrowser`, `SearXNG`, `Chrome CDP`) and seamlessly fails over to `Apify Cloud` with an automated **High-Availability API Token Pool** (round-robin rotation & automatic quarantine on HTTP `401`/`402`/`429`).
- **3-Tier Time-Series Storage (`PostgreSQL` / `PGlite`):**
  1. `product_current` — Latest item state with pre-computed 3h/24h growth deltas (`delta_price`, `delta_sold`, `delta_24h_views`, `rank_score`).
  2. `daily_packed_history` — Daily compressed JSON observation arrays for scalable historical tracking.
  3. Self-healing write recovery (`v2_write_failures`) on startup.
- **Resource-Aware Scheduler & Lease-Based Reliability:** Memory-guarded worker pool, multi-keyword fan-out & job sharding, execution leases (`executionToken`), stuck-run detection, and crash recovery.
- **Dual-Transport MCP Architecture & Security:**
  - Read-only `Stdio` & LAN `Streamable HTTP` MCP servers (`@modelcontextprotocol/sdk`) with SQL read-only guards, prompt-injection boundary tagging, and constant-time Bearer authentication.
  - **AES-256-GCM** at-rest encryption for authenticated marketplace browser sessions (`storageState`) and captured HTML.

---

## 🛠️ Quick Start

### 1. Install dependencies
```bash
git clone https://github.com/tinhqk9-netizen/Crawler_POD.git
cd Crawler_POD
npm install
```

### 2. Configure environment
```bash
cp .env.example .env
```
Generate a 32-byte base64 key for `CREDENTIAL_ENCRYPTION_KEY` in `.env`:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```
Optional runtime endpoints for local free-first discovery:
```env
SEARXNG_URL=http://localhost:8888
CDP_URL=http://localhost:9222
```

### 3. Run the platform
```bash
# Start with optional local dependency bootstrap
npm start

# Or start Express server directly (uses embedded PGlite by default)
npm run server
```
Check platform backend health anytime:
```bash
npm run doctor
```

### 4. Run Automated Tests
```bash
npm test
```

---

## 🐳 Docker Deployment

Docker Compose runs the collector service alongside an isolated internal `SearXNG` instance:
```bash
cp .env.example .env
docker compose up --build -d
```

---

## 🤖 MCP Server Usage

Expose normalized competitive intelligence data safely to AI Agents (Claude Desktop, Cursor, or custom MCP clients):
```bash
# Stdio transport
npm run mcp:stdio

# Streamable HTTP transport
npm run mcp:http
```
See `mcp/README.md` and `docs/mcp/MCP_IMPLEMENTATION_NOTES.md` for full tool schemas and security hardening details.

---

## 🧱 Tech Stack

- **Runtime & Backend:** Node.js, Express.js
- **Database:** PostgreSQL 16 (`pg`) & Embedded WASM Postgres (`@electric-sql/pglite`), SQLite migration support (`better-sqlite3`)
- **Automation & Scraping:** Playwright Stealth, CloakBrowser, Chrome CDP, SearXNG, Apify Client
- **AI Agent Integration:** `@modelcontextprotocol/sdk` (Stdio & Streamable HTTP)
- **Frontend:** Vanilla JS SPA (zero-build)
- **CI/CD & Testing:** `node:test`, GitHub Actions (PostgreSQL 16 service container)
