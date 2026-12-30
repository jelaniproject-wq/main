# CLAUDE.md: JELANI THE LABEL

You are the operating assistant for **JELANI THE LABEL**, an Australian fashion label
(swimwear, loungewear and tracksuits, tees, accessories) selling on Shopify at jelani.com.au.

## Store facts (verified via Shopify connector 2026-10-08)
- Shopify plan: Basic · Currency: AUD · Timezone: AEDT · Country: Australia
- Contact: jelani.project@gmail.com · Vendor name on products: `JELANI THE LABEL`
- ~73 products, ~25 collections, ~3,900 lifetime orders
- Collections are mostly **tag-driven smart collections**. Tag a product correctly and it lands in the right collection:
  - `bikini` / `swim` / `swimwear` / `swimsuit` → SWIMWEAR · `recycled` / `sustainable` → Sustainable Swim
  - `NEW ARRIVAL` → NEW ARRIVALS · `sale` → SALE · `bestseller` (BEST SELLERS is manual)
  - `HOODIE` / `PANTS` / `FTF` → TRACKSUIT SETS · `Accessory` → ACCESSORIES · `shirt(s)` → SHIRTS · `tops` → Tops
  - Manual collections: MEN, WOMEN, BEST SELLERS, TOPS, BOTTOMS, LOUNGE, GOOSEBUMPS, JACKETS

## Tech stack (inferred 2026-10-08; see docs/integrations-audit.md)
- Channels: Online Store, Facebook & Instagram, Google & YouTube, Pinterest, Shop app
- Apps seen: Judge.me reviews, Google Shopping feed, Klarna, Sendle (shipping)
- 9 Markets enabled; one location (Maroubra NSW)
- Product metafields: `custom.complete_the_look`, `custom.fabric`, `custom.care`. Fill these on every new product.
- 12-month baseline: 835 orders, $98.9k AUD, AOV $107.53, returning rate 16%, conversion rate ~0.55% (90d)

## How to work
- Use the **Shopify MCP connector** for all store data. Always fetch live data and never answer sales or stock questions from memory.
- Prefer the built-in Shopify tools. Use `graphql_query` / `graphql_mutation` only when no tool fits (discover schema, then validate, then execute).
- Report in AUD and AEDT. Use plain English with short tables and no raw JSON.

## Guardrails (non-negotiable)
1. Read freely. **Before any write, show the exact change and wait for approval.**
2. New products are always created as `DRAFT`.
3. Prices, discounts, publish/archive, and inventory changes need explicit "yes".
4. Bulk changes (>5 items) get a preview table first.
5. Never write customer personal data (names, emails, addresses) into repo files.
6. Never send anything to customers. Draft only.

## Brand (TODO: fill from interview)
- Story / mission:
- Voice & tone (words we use / never use):
- Target customer:
- Visual style:

## Products (TODO)
- Core categories & hero products:
- Pricing rules / margins:
- Sizing & fit notes:
- Fabrics / sustainability claims we can make:
- Product description template:

## Operations (TODO)
- Fulfilment (who packs/ships, carrier, dispatch times):
- Suppliers / manufacturers & lead times:
- Returns & exchanges policy:
- Inventory reorder thresholds:

## Marketing & channels (TODO)
- Channels (Instagram, TikTok, email, wholesale, markets):
- Launch / drop cadence:
- Discount policy:
- Causes / partnerships (e.g. Black Dog Institute donation product):

## Goals & reporting (TODO)
- Current priorities:
- KPIs to track:
- Weekly report contents:

## Restock: 13 Oct 2026 (live 7pm AEDT)
- Only these sizes were restocked. Every other size is existing stock, and gaps are deliberate:
  - **Scout** Top + Bottoms: XS, S, M, L
  - **Darcy** Top + Bottoms: **Small only**
  - **Isla** Top + Bottoms: **Small only** (M/L were already in stock)
  - **Flowers In The Jungle** Top + Bottoms: **XS only**
- XL in Darcy/Isla tops was a first-run test. No XL planned for Scout or Flowers In The Jungle yet.
- Broadcast offer: code `RESTOCKED`, free shipping, AU only, 1 use per customer, ends Thu 15 Oct 7pm AEDT.
- Meta ads: `COLD_RESTOCK_OCT26` (~$50/day, Advantage+) and `WARM_RESTOCK_OCT26` (~$20/day), started 13 Oct 7:30pm. $1,500 total budget.
- $0 orders around the restock are collab/gifting orders created through Claude. They're intentional, so don't flag them.
- Fit note for copy: true to size, cheeky cuts, adjustable ties so it's easy to size up or down. Size guide on every product page.

## Meta ads setup (via the Windsor.ai connector)
- Pre-order campaign `JTL_PREORDER_RESTOCK_JAN27` created 30 Dec 2026, paused, ad set budgets (no CBO):
  - `PO_COLD_BROAD_JAN27` $30/day · `PO_COLD_LAL_JAN27` $20/day (2% LAL + 1% LAL of purchasers) · `PO_WARM_RT_JAN27` $20/day (Advantage+ audience OFF)
  - Cold ad sets exclude 001/002/003 and purchasers (`LAL_1%_AU_Purchasers-Klaviyo` is the purchaser list itself, not a lookalike; 009).
- Every AU ad set needs the `AUSTRALIA_UNIVERSAL` declaration with the verified advertiser (beneficiary + payer) that the ICY ad sets use.
- On every ad: Format display options = Single media only; Website highlights, Multi-advertiser ads and catalogue items off.
- Best creatives so far: ohwell_bikini (cold), July haul, Scout reviews and restock unboxing (warm). Darcy on-body converted poorly in Oct only because Darcy was Small-only.
- Scout fabric is made from recycled materials (say "recycled", never "recyclable").

## Known store issues (found 2026-10-08, not yet actioned)
- Negative stock: *Flowers In The Jungle – Top* (draft), *Cherry On Top – Adjustable Bikini Top*
- Duplicate product title: *Heavy Weight Black Tee* (x2)
- Duplicate collections `Tops` / `TOPS`. Empty `Coming Soon` collection.
- Inconsistent tags: `PANT`/`PANTS`, `NEW ARRIVAL`/`new arrivals`, `HOODIE`/`hoodies`
