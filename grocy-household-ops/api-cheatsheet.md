# Grocy API cheatsheet (household ops)

Companion to [SKILL.md](SKILL.md). Base URL from config; all paths below are under `/api`.

## Auth

```bash
curl -sS -A "$UA" -H "GROCY-API-KEY: $API_KEY" -H "Content-Type: application/json" ...
```

## IDs that matter

| Concept | Field | Used in |
|---------|-------|---------|
| Product | `products.id` | purchase, consume, entries URL |
| Stock **entry** (lot) | `entries[].id` (number) | `PUT /stock/entry/{id}`, MCP `stockId` |
| Lot string | `entries[].stock_id` | labels / correlation — **not** MCP stockId |
| Quantity unit | `quantity_units.id` | product `qu_id_stock` / purchase / consume / price |
| Location | `locations.id` | product default + stock location |
| Recipe | `recipes.id` | meal plan `recipe_id` |
| Meal plan row | `meal_plan.id` | update/delete entry |

## Stock

```bash
# Overview (aggregated by product)
GET /stock

# Lots for one product
GET /stock/products/{productId}/entries

# Add (purchase)
POST /stock/products/{productId}/add
{
  "amount": 2,
  "location_id": 3,
  "purchased_date": "2026-07-19",
  "best_before_date": "2026-07-29",
  "note": "optional"
}

# Consume (product-level; Grocy picks lots)
POST /stock/products/{productId}/consume
{
  "amount": 1,
  "transaction_type": "consume",
  "location_id": 3
}

# Edit one lot (BBD extend, note, move location, adjust amount)
PUT /stock/entry/{entryId}
{
  "amount": 2,
  "best_before_date": "2026-07-29",
  "purchased_date": "2026-07-19",
  "location_id": 3,
  "open": false,
  "note": "optional"
}
```

## Products & units

```bash
GET /objects/products
GET /objects/quantity_units
GET /objects/locations

POST /objects/quantity_units
{ "name": "Bịch", "name_plural": "Bịch", "active": 1 }

# Create product — copy shape from an existing product on this instance
POST /objects/products
{
  "name": "Ba rọi",
  "location_id": 3,
  "qu_id_purchase": 3,
  "qu_id_stock": 3,
  "qu_id_consume": 3,
  "qu_id_price": 3,
  "default_consume_location_id": 3,
  "active": 1,
  "due_type": 1
}
```

Avoid sending columns this DB does not have (e.g. `qu_factor_purchase_to_stock` → 400 on some versions).

## Recipes & meal plan

```bash
GET /objects/recipes
POST /objects/recipes
{
  "name": "Thịt bò xào mướp",
  "description": "",
  "base_servings": 1,
  "type": "normal"
}

GET /objects/meal_plan_sections
GET /objects/meal_plan

POST /objects/meal_plan
{
  "day": "2026-07-20",
  "type": "dinner",
  "recipe_id": 1,
  "recipe_servings": 1,
  "section_id": -1
}

PUT /objects/meal_plan/{id}
{
  "day": "2026-07-20",
  "type": "dinner",
  "recipe_id": 1,
  "recipe_servings": 1,
  "section_id": -1,
  "done": 0
}
```

`type` values commonly used: `breakfast`, `lunch`, `dinner` (confirm on the instance if unsure).

## MCP tools ↔ when to use (typical)

| MCP tool | Role |
|----------|------|
| `inventory_stock_get_*` | Prefer API for reading results |
| `inventory_stock_entry_consume` | Good write path after API lookup of entry id |
| `inventory_transactions_purchase` | Good write if enabled |
| `inventory_products_lookup` | Fuzzy name search (still verify via API if payload missing) |
| `system_units_get` / `system_locations_get` | Prefer API if you need the list in-agent |
| `recipes_mealplan_get*` | Prefer API if you need the calendar data |
| `recipes_mealplan_add_recipe` | Write OK — **verify** dinner/lunch afterward |
| `recipes_mealplan_delete_entry` | Write if enabled |
| `recipes_management_create` | Try MCP; on 400 use API |

Enabled flags live in repo `mcp-grocy.yaml`.
