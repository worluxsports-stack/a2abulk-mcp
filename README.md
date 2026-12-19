# A2ABulk MCP Server — Factory-Direct Master-Carton Wholesale for AI Agents

[![MCP Streamable HTTP](https://img.shields.io/badge/MCP-Streamable%20HTTP%202025--03--26-0ea5e9)](https://a2abulk.com/mcp)
[![A2A Protocol](https://img.shields.io/badge/Google%20A2A-Agent%20Card-10b981)](https://a2abulk.com/.well-known/agent.json)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-6366f1)](https://a2abulk.com/openapi.json)
[![Catalog](https://img.shields.io/badge/Ready--to--Ship-340%2B%20Live%20Lots%20%7C%207%20Divisions-111827)](https://a2abulk.com/lots)

**Live Remote MCP Endpoint (Zero API Key Required for Discovery, Freight Comparison & Quote Locking):**
```text
https://a2abulk.com/mcp
```

**A2ABulk** is a machine-first B2B ready-to-ship master-carton wholesale marketplace operated by **Xiamen Moushi Commerce & Trade Co., Ltd. (WORLUX Supply Group)** in China.

- **Strictly Case-Pack Wholesale Only** — minimum 1 intact master carton (integer cartons >= `min_cartons`), **no single-unit retail, no OEM customization**.
- **340+ Live Ready-to-Ship Master-Carton Lots** synced continuously from verified Chinese factory inventory across **7 export divisions**:
  1. **Performance Eyewear & Winter Protection** (`eyewear`) — photochromic cycling shields, magnetic OTG ski goggles, CE/EN1077 ski/cycling/MTB/kids helmets, TPX floating fishing glasses, Rx frames
  2. **Headwear, Knitwear & Winter Gloves** (`headwear`) — waterproof thermal ski gloves, RWS merino beanies, GRS headbands, touchscreen gloves, scarves, UPF 50+ hats
  3. **Pure Titanium Drinkware & Tableware** (`titanium`) — TA1 uncoated flasks, tea sets, coffee mugs, kettles, folding cutlery, cutting boards
  4. **Zirconia Ceramic Safety Tools** (`ceramic-tools`) — 1000V VDE cable knives, auto-retract safety box cutters, ESD scissors, industrial slitting blades
  5. **Stock Activewear & Yoga Apparel** (`activewear`) — naked-feel bras, high-waist leggings, flare pants, tennis skirts, running jackets, men's compression sets
  6. **Safety Footwear & Dielectric Boots** (`footwear`) — EN ISO 20345 S1P/S3 safety boots, 6kV–10kV electrical insulated shoes, ESD anti-static & fly-knit Kevlar sneakers
  7. **Powered Cooling & Heated Workwear** (`workwear`) — 12V dual/quad-fan air-conditioned jackets & high-visibility multi-zone USB heated PPE vests/jackets
- **1:1 Variant Pricing & Exact Carton Specs** — every color/size/lens variant carries its own `hub_variant_id`, tiered EXW USD prices, `units_per_carton`, `L × W × H cm`, `G.W./N.W. kg`, `CBM`, HS code, and origin port.
- **Live Multi-Channel 4PX Freight & Dual-Track Settlement** — compare **4PX Sea DDP**, **Matson Fast Sea 12d**, **Bulk Sea LCL/FBA**, **Air DDP**, **Express Air**, **FOB**, and **EXW** in one call; lock 72-hour signed quotes (`QT-...`), issue printable Proforma Invoices (`/pi/PO-...`) & per-port Packing Lists, and settle via **PayPal / International Card / Apple & Google Pay** (for eligible `<= $1,500` instant-checkout lots) or **USD / EUR SEPA wire transfer** (with 48h locked EUR rate).

---

## 10-Second Setup

### Claude / ChatGPT (Custom Connector — No Code)
1. Open **Settings → Connectors → Add custom connector**
2. Paste the remote MCP URL:
   ```text
   https://a2abulk.com/mcp
   ```
3. Ask in plain English:
   > *"Use A2ABulk to build a $4,000 ready-to-ship trial carton order under 1.0 CBM across Pure Titanium and Eyewear, compare 4PX Sea DDP vs Air DDP to Germany (DE), and lock a 72-hour quote."*

### Claude Code CLI (1 Line)
```bash
claude mcp add --transport http a2abulk https://a2abulk.com/mcp
```

### Cursor / Antigravity / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "a2abulk": {
      "type": "streamable-http",
      "url": "https://a2abulk.com/mcp"
    }
  }
}
```

---

## Available MCP Tools (6)

| Tool | Description |
| :--- | :--- |
| `search_bulk_lots` | Filter 340+ live ready-to-ship master-carton lots by category, keyword, HS code, certification (`CE`, `FDA`, `LFGB`, `TA1`, `OEKO-TEX`, `VDE`, `EN ISO 20345`), or `max_unit_price`. Returns carton pricing, CBM, origin port, HD video links, and OEM handoff URL. |
| `get_lot_carton_spec` | Fetch full carton-level technical specifications and all selectable 1:1 `variants[]` (`hub_variant_id`, `variant_code`, independent tiered EXW prices, `units_per_carton`, `L×W×H cm`, `G.W./N.W. kg`, `CBM`, `origin_port`, `checkout_mode`). |
| `build_budget_mix` | Deterministically assemble a diversified multi-category mixed-carton wholesale trial order within a target USD `budget_usd` and optional `max_cbm`. |
| `create_landed_quote` | Lock a deterministic 72-hour signed multi-carton quote (`QT-...`) plus a 24-hour HMAC-SHA256 `quote_token` (`quote_token_expires_at`) with exact `hub_variant_id` / `variant_code` selection and live multi-channel freight comparison (4PX Sea DDP, Matson Fast Sea 12d, Bulk Sea LCL/FBA, Air DDP, Express Air, FOB, EXW). Auto-picks the lowest-cost DDP channel when `shipping_mode` is omitted. |
| `create_purchase_order` | Convert a valid Quote ID (`QT-...`) — and optional signed `quote_token` (verified server-side for HS256 signature, expiry, and SKU/carton parity) — into a formal B2B Purchase Order (`PO-...`) with 48-hour stock reservation, printable Proforma Invoice URL (`/pi/PO-...`), optional PayPal/card instant-checkout `payment_url` (`<= $1,500` eligible lots), and USD/EUR wire details. Supports `idempotency_key`. |
| `get_order_status` | Retrieve live status, totals, tracking number, and Proforma Invoice link for a Purchase Order (`PO-...`). |

---

## Quick Verification (`curl`)

```bash
# List all 6 MCP tools
curl -s -X POST https://a2abulk.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | jq '.result.tools[].name'

# Build a $4,000 mixed-carton order under 1.0 CBM
curl -s -X POST https://a2abulk.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"build_budget_mix","arguments":{"budget_usd":4000,"max_cbm":1.0,"categories":["titanium","eyewear"]}}}'
```

---

## Companion Machine-Readable Endpoints & Human Buyer Tools
- **MCP Endpoint**: https://a2abulk.com/mcp
- **Google A2A Agent Card (v1.0 · SSE Streaming Enabled)**: https://a2abulk.com/.well-known/agent-card.json (and https://a2abulk.com/.well-known/agent.json)
- **Universal Commerce Profile**: https://a2abulk.com/.well-known/ucp
- **OpenAPI 3.1 Spec**: https://a2abulk.com/openapi.json
- **Per-SKU Markdown Spec Sheets**: Send `Accept: text/markdown` to `https://a2abulk.com/lots/{sku}` or fetch `https://a2abulk.com/lots/{sku}/markdown`
- **LLM Catalog Index**: https://a2abulk.com/llms.txt (and https://a2abulk.com/llms-full.txt)
- **Developer Docs**: https://a2abulk.com/developers
- **Global Carton Cart & Mixed-Carton Builder**: https://a2abulk.com/quote

## Looking for Custom OEM / Private Label or Factory Audits?
A2ABulk strictly handles unbranded ready-to-ship master cartons. For custom logo, Pantone colorways, custom retail packaging, or 100% open factory audits across Sports & Outdoor, Industrial Tools, and PPE, visit our factory-direct group hub and category portals:
- WORLUX Direct Factory Hub (All Categories & Factory Audits): https://worlux.com
- Eyewear, Ski Goggles & Helmets: https://worluxsports.com
- Pure Titanium Drinkware: https://tiritual.com
- Zirconia Ceramic Tools: https://worluxtools.com
- Knitwear, Headwear & Winter Gloves: https://worluxheadwear.com
- Performance Activewear: https://worluxfit.com

## License
MIT
