# OC Stock System

## How it works

The Original Clothing stock system lets OC managers update item statuses in Discord, and shows the current stock to anyone via `/oc`.

## Stock statuses

| Status | Emoji | Meaning |
|---|---|---|
| `in_stock` | 🟢 | 10+ slots available |
| `low_stock` | 🟠 | Fewer than 10 slots open |
| `out_of_stock` | 🔴 | No slots available |

## Managing stock

OC Managers (via Discord role) see a **Manage Stock** button in `/oc`. From there:
- Select an item → see current status + set URL
- 🟢/🟠/🔴 buttons to change status
- 🔗 Set Product Link — add/update the product page URL
- ➕ Add Item — add a new clothing item
- 🗑️ Remove Item — permanently delete an item

## Current items (22)

**In Stock (18):** Apron (With Polo Tee), Armour/Vest, Backpack, Baseball Cap, Biker Helmet, Chest Bag, Duffelbag, Face Bandana, Joggers, Lanyard, Mechanic Overalls, Neck Gaiter, Open Jacket, Pocket Flag, T-Shirt, Slim Hoodie, Sweatshirt (Jumper), Zipped Jacket

**Low Stock (3):** Baseball Tee (L-Sleeve Shirt), Hoodie, Polo Tee

**Out of Stock (1):** Kuttes

**Missing product URLs:** Chest Bag, Kuttes — add via Manage Stock → Set Product Link

## Re-seeding items

If items are lost (e.g. database wipe):
```bash
DATABASE_URL=postgresql://otterbot:pass@localhost:5433/otterbot \
  node_modules/.bin/tsx scripts/seedOcStock.ts
```
