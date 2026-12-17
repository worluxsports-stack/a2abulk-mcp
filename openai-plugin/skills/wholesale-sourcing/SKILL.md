---
name: wholesale-sourcing
description: Source factory-direct ready-to-ship master-carton wholesale lots from A2ABulk, verify carton dimensions and CBM, calculate live 4PX DDP/FOB/EXW landed costs, optimize budget assortments, and draft confirmed Proforma Invoices.
---

# A2ABulk Master-Carton Wholesale Sourcing Workflow

Use the bundled `a2abulk` MCP server (`https://a2abulk.com/mcp`) whenever the user asks to source factory-direct wholesale cartons, check master-carton specs, build a landed DDP/FOB/EXW wholesale quote, optimize a wholesale buying budget, or track an A2ABulk Purchase Order.

## Core Commercial Rules (Enforce Strictly)
1. **Whole Master Cartons Only (No Retail / No Split Cartons):** Every SKU is sold strictly in integer factory-sealed export cartons (minimum 1+ carton as specified per lot). Never promise single-unit retail purchases or split cartons.
2. **Ready-to-Ship Stock Only (No Custom Logo / OEM):** A2ABulk inventory ships in neutral unbranded factory stock packaging within 2–5 business days. If the user asks for custom logo printing, Pantone colors, or bespoke OEM tooling, explain that A2ABulk is ready-to-ship wholesale only and pass along the dedicated WORLUX OEM factory URL returned by the server.
3. **Always Verify 1:1 Variant & Carton Specs Before Quoting:** Many parent lots carry multiple color/size variants (`hub_variant_id`). Always call `get_lot_carton_spec` to inspect exact carton dimensions (`L×W×H cm`), gross weight (`GW kg`), CBM, units per carton, tier prices, and `checkout_mode` (`instant_checkout` vs `po_quote_required`).

## Recommended Tool Sequence
1. **Discovery (`search_bulk_lots`):** Filter by `category` (`eyewear`, `titanium`, `ceramic-tools`, `headwear`, `activewear`), `query`, `max_carton_price_usd`, or `limit`.
2. **Carton Verification (`get_lot_carton_spec`):** Fetch full 1:1 variant pricing tiers, verified carton dimensions, weight, CBM, HS code, origin port, and stock cartons for a chosen SKU.
3. **Budget Assortment (`build_budget_mix`):** When the buyer gives a target budget (e.g., `$2,000 USD`) and destination country, generate an optimized multi-carton mix with freight consolidation math.
4. **Landed Quote (`create_landed_quote`):** Compute a 72-hour locked landed quote — including a 24-hour HMAC-SHA256 signed `quote_token` (`quote_token_expires_at`) — comparing EXW, FOB, and live 4PX DDP channels (Sea DDP, Matson Fast Sea, Air DDP, Express Air). Note `0.80 CBM` sea consolidation savings, 20GP/40HQ container-mix utilization, and `<= $1,500` PayPal/Card online settlement vs `0%`-fee corporate T/T wire options.
5. **Order Creation (`create_purchase_order`) — Always Ask User Confirmation First:** Because `create_purchase_order` creates a binding Proforma Invoice record, ALWAYS present the complete line items, exact variant codes, carton counts, destination, incoterm, and grand total USD, and ask the user to explicitly confirm before calling `create_purchase_order`. Pass both `quote_no` and the signed `quote_token` returned by `create_landed_quote` so the server cryptographically verifies locked pricing, freight, and SKU/carton parity.
6. **Order Tracking (`get_order_status`):** Look up status and payment/dispatch progress using the exact `A2A-PO-...` number.
