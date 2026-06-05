# OC Stock System

## How it works

The Original Clothing stock system lets OC managers update item statuses in Discord and shows the current stock to anyone via `/oc`. Stock lives in the `oc_stock` table; the public card and the manager editor share one renderer (`src/embeds/ocEmbed.ts`).

## Stock statuses

| Status | Emoji | Meaning (shown in the Stock Key) |
|---|---|---|
| `in_stock` | 🟢 | 10+ slots available |
| `low_stock` | 🟠 | Fewer than 10 slots open |
| `out_of_stock` | 🔴 | No slots open |

Status is set manually by managers — the slot numbers are guidance shown in the card's Stock Key, not enforced thresholds.

## Managing stock

OC managers (via the OC manager Discord role) and sudo see a **Manage Stock** button on `/oc`. From the editor:

- Select an item → see current status + URL
- 🟢/🟠/🔴 buttons to change status
- 🔗 Set Product Link — add/update the product-page URL
- ➕ Add Item — add a new clothing item
- 🗑️ Remove Item — permanently delete an item

The editor is ephemeral; the public `/oc` card can be posted with **Send to Channel**.

## Custom buttons & editable Requirements text

`/oc` also supports the shared manager features (see [Commands](Commands)):

- **Custom buttons** (`business_buttons`) — managers add Link or Info buttons below the built-in ones.
- **Editable Requirements card** — the Requirements button's text can be overridden per-business via `business_messages`, falling back to the hardcoded default.

## Items

The seed (`scripts/seedOcStock.ts`) ships **23** starter items (19 in stock, 3 low, 1 out of stock). The live list drifts from the seed as managers add/remove items — view the current state with `/oc`. Items without a product URL render without a link until one is set via Manage Stock → Set Product Link.

## Re-seeding items

If items are lost (e.g. a database wipe), re-run the seed against the compose network (the DB has no host port):

```bash
docker compose exec otterbot node_modules/.bin/tsx scripts/seedOcStock.ts
```
