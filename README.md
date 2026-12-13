# A2ABulk MCP Server — Factory-Direct Master-Carton Wholesale for AI Agents

[![MCP Streamable HTTP](https://img.shields.io/badge/MCP-Streamable%20HTTP%202025--03--26-0ea5e9)](https://a2abulk.com/mcp)
[![A2A Protocol](https://img.shields.io/badge/Google%20A2A-Agent%20Card-10b981)](https://a2abulk.com/.well-known/agent.json)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-6366f1)](https://a2abulk.com/openapi.json)
[![Catalog](https://img.shields.io/badge/Ready--to--Ship-60%20Master--Carton%20SKUs-111827)](https://a2abulk.com/lots)

**Live Remote MCP Endpoint (Zero API Key Required for Discovery & Quote Locking):**
```text
https://a2abulk.com/mcp
```

**A2ABulk** is a machine-first B2B ready-to-ship master-carton wholesale marketplace operated by **Xiamen Moushi Trading Co., Ltd. (WORLUX Supply Group)** in Xiamen, China.

- **Strictly Case-Pack Wholesale Only** — minimum 1 intact master carton (20–200 pcs/ctn), **no single-unit retail, no OEM customization**.
- **60 Ready-to-Ship Master-Carton SKUs** across **5 export divisions**:
  1. **Performance Eyewear** (`eyewear`, 12 SKUs) — photochromic cycling shields, TPX floating fishing glasses, magnetic OTG ski goggles, Rx frames
  2. **Pure Titanium Drinkware & Tableware** (`titanium`, 12 SKUs) — TA1 uncoated flasks, tea sets, coffee mugs, kettles, folding cutlery, cutting boards
  3. **Zirconia Ceramic Tools** (`ceramic-tools`, 12 SKUs) — 1000V VDE cable knives, safety box cutters, ESD scissors, industrial slitting blades
  4. **Blank & Stock Headwear & Knitwear** (`headwear`, 12 SKUs) — RWS merino beanies, GRS headbands, touchscreen gloves, scarves, UPF 50+ hats
  5. **Stock Activewear & Yoga Apparel** (`activewear`, 12 SKUs) — naked-feel bras, high-waist leggings, flare pants, tennis skirts, running jackets, men's compression sets
- **Deterministic Logistics & Live 4PX Freight** — exact `L × W × H cm`, `G.W./N.W. kg`, `CBM`, HS codes, live 4PX DDP/Air/Sea multi-carton freight calculation, 72-hour signed quotes (`QT-...`), and instant printable Proforma Invoices (`PO-...`).

---

## 10-Second Setup

### Claude / ChatGPT (Custom Connector — No Code)
1. Open **Settings → Connectors → Add custom connector**
2. Paste the remote MCP URL:
   ```text
   https://a2abulk.com/mcp
   ```
3. Ask in plain English:
   > *"Use A2ABulk to build a $4,000 ready-to-ship trial carton order under 1.0 CBM across Pure Titanium and Cycling Eyewear, then lock a DDP Express Air quote to Germany (DE)."*

### Claude Code CLI (1 Line)
```bash
claude mcp add --transport http a2abulk https://a2abulk.com/mcp
```

### Cursor / Antigravity / OpenClaw (`mcp.json`)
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
| `search_bulk_lots` | Filter 60 ready-to-ship master-carton SKUs by category, keyword, HS code, certification (`CE`, `FDA`, `LFGB`, `TA1`, `OEKO-TEX`, `VDE`), or `max_unit_price`. Returns carton price, dimensions, CBM, and OEM redirect URL. |
| `get_lot_carton_spec` | Fetch full technical carton specifications for any SKU (`units_per_carton`, `L×W×H cm`, `G.W./N.W. kg`, `CBM`, HS code, certifications, tiered EXW USD prices). |
| `build_budget_mix` | Deterministically assemble a diversified multi-category mixed-carton wholesale trial order within a target USD `budget_usd` and optional `max_cbm`. |
| `create_landed_quote` | Lock a deterministic 72-hour signed multi-carton quote (`QT-...`) with live 4PX freight estimation (`EXW`, `FOB`, `DDP`; `buyer_pickup`, `express_air`, `air_cargo`, `sea_ddp`). Enforces whole-carton & no-OEM policy. |
| `create_purchase_order` | Convert a valid Quote ID (`QT-...`) into a formal B2B Purchase Order (`PO-...`) with 48-hour stock reservation and a live printable Proforma Invoice URL (`/pi/PO-...`). Supports `idempotency_key`. |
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

## Companion Machine-Readable Endpoints
- **MCP Endpoint**: https://a2abulk.com/mcp
- **Google A2A Agent Card**: https://a2abulk.com/.well-known/agent.json
- **Universal Commerce Profile**: https://a2abulk.com/.well-known/ucp
- **OpenAPI 3.1 Spec**: https://a2abulk.com/openapi.json
- **LLM Catalog Index**: https://a2abulk.com/llms.txt
- **Interactive Mixed-Carton Builder**: https://a2abulk.com/quote

## Looking for Custom OEM / Private Label?
A2ABulk strictly handles unbranded ready-to-ship master cartons. For custom logo, Pantone colorways, or custom retail packaging, visit our dedicated OEM portals:
- Eyewear & Ski Goggles: https://worluxsports.com
- Pure Titanium Drinkware: https://tiritual.com
- Zirconia Ceramic Tools: https://worluxtools.com
- Knitwear & Headwear: https://worluxheadwear.com
- Performance Activewear: https://worluxfit.com

## License
MIT
