---
name: grocy-household-ops
description: >-
  Operate a live Grocy household via mcp-grocy MCP tools and the Grocy REST API
  (stock, products, units, recipes, meal plan). Use when the user asks to manage
  food inventory, consume/purchase stock, extend best-before dates, create
  products/units, plan meals, or when the user-grocy / mcp-grocy MCP server is
  involved. Prefer this over rediscovering MCP vs API quirks by trial and error.
---

# Grocy household ops (MCP + API)

Operate the user's Grocy instance without re-learning transport quirks each session.

## Credentials (never invent)

Read from project `mcp-grocy.yaml` (`grocy.base_url`, `grocy.api_key`) or env `GROCY_BASE_URL` / `GROCY_API_KEY`.

- Header: `GROCY-API-KEY: <key>`
- Do not paste the API key into chat replies or commit it into this skill.

## Decision rule: MCP vs API

| Need | Prefer | Why |
|------|--------|-----|
| Write that an **enabled** MCP tool covers (consume, purchase, mealplan add/delete, …) | **MCP** `CallMcpTool` on `user-grocy` | Matches user intent; ack tokens surface in the text reply |
| Read lists/details (stock, products, entries, meal plan, units) | **API via `curl`** | MCP success text is often only `"Operation completed successfully"`; payload lives in `structuredContent` and is frequently **not** shown to the agent |
| No MCP tool, or tool `enabled: false` in `mcp-grocy.yaml` | **API** | e.g. edit stock entry BBD, create quantity units, some product admin |
| MCP returns HTTP 4xx / wrong semantics | **API**, then verify | Known gaps below |

**Always** check which tools are enabled: read `mcp-grocy.yaml` `tools:` and/or `GetMcpTools` on `user-grocy`. Disabled tools do not appear (or fail) at runtime.

## MCP usage

1. `GetMcpTools` for the tool schema before `CallMcpTool`.
2. Treat a bare success string as **ack only**, not proof of payload. Re-read via API when you need IDs, amounts, or dates.
3. `ack_token` in YAML is **appended to successful results** (e.g. `Acknowledgment token: SAGE_…`). It is not an input argument unless a schema says otherwise.
4. Stock entry tools need numeric **entry `id`** (from `/stock/products/{id}/entries`), not the string `stock_id`.

## API usage (curl only)

Cloudflare may return **403 / error code 1010** for Python `urllib`. Use **`curl`** with a normal User-Agent:

```bash
UA="Mozilla/5.0 (compatible; mcp-grocy-helper/1.0)"
curl -sS -A "$UA" -H "GROCY-API-KEY: $API_KEY" "$BASE/..."
```

Common paths:

| Action | Method / path |
|--------|----------------|
| Full stock | `GET /api/stock` |
| Entries for product | `GET /api/stock/products/{productId}/entries` |
| Purchase / add stock | `POST /api/stock/products/{productId}/add` |
| Consume | `POST /api/stock/products/{productId}/consume` |
| Edit entry (BBD, amount, note, location) | `PUT /api/stock/entry/{entryId}` |
| Products / units / locations | `GET/POST /api/objects/{products\|quantity_units\|locations}` |
| Recipes | `GET/POST /api/objects/recipes` |
| Meal plan | `GET/POST/PUT /api/objects/meal_plan` |

More field notes: [api-cheatsheet.md](api-cheatsheet.md).

## Known MCP / handler pitfalls

1. **Meal plan “tối” / dinner** — `recipes_mealplan_add_recipe` may ignore `sectionId` and default Grocy `type` to `lunch`. After add, `GET /api/objects/meal_plan` and if wrong, `PUT /api/objects/meal_plan/{id}` with `"type":"dinner"` (or the correct type).
2. **`recipes_management_create` via MCP** may 400 while `POST /api/objects/recipes` with `name`, `base_servings`, `type: "normal"` works.
3. **Product create** — omit `qu_factor_purchase_to_stock` on instances that reject that column (HTTP 400). Mirror fields from an existing product (`GET /api/objects/products/{id}`).
4. **Default BBD** — purchase without `best_before_date` often sets BBD = purchase day; extend with `PUT /api/stock/entry/{id}` when the user asks.

## Typical workflows

### Consume one product
1. API: entries for `productId` → note entry `id`, `amount`.
2. MCP: `inventory_stock_entry_consume` with `stockId` (= entry id), `productId`, `amount`.
3. API verify: stock amount 0 / entry gone.

### Purchase / import a shopping list
1. Ensure units exist (`quantity_units`); create missing via API.
2. Ensure products exist; create via API if no create tool.
3. MCP `inventory_transactions_purchase` **or** API `POST .../add` (batch → API is fine).
4. Set location (e.g. ngăn đông) and notes from the list.

### Extend best-before (+N days), exclude some products
1. API: list stock → for each product except exclusions, load entries.
2. `PUT /api/stock/entry/{id}` with new `best_before_date`, keep `amount`, `purchased_date`, `location_id`, `note`, `open`.

### Plan a meal
1. Find/create recipe (MCP if it works, else API).
2. MCP `recipes_mealplan_add_recipe` (date `YYYY-MM-DD`, servings, sectionId).
3. **Verify** meal plan entry `type` / section; fix dinner with API PUT if needed.
4. Do **not** consume ingredients unless the user said they already ate / cooked.

## Response style

- Confirm what changed (product, amount, date, meal slot).
- Never dump API keys.
