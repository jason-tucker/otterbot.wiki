# Businesses

## Current businesses

| Business | Slug | Provider | Notes |
|---|---|---|---|
| McKenzie Enterprises | `mckenzie` | Euphoric API | Character lookups, notes, standings via REST API. Read-only in `/employee`. |
| Original Clothing | `original-clothing` | Discord only | Has `/oc` command + `oc_stock` DB table. |
| Backside Skateboards | `backside-skateboards` | Discord only | |
| EXTRA Event Decor | `extra-event-decor` | Discord only | |
| Caked Up | `caked-up` | Discord only | Has `/caked` command. |

Discord-only businesses without a dedicated command (Backside, EXTRA) are reachable through the generic `/info` command. Managers on `/oc`, `/caked`, and `/info` can add custom **Link**/**Info** buttons (`business_buttons`) and override built-in card text (`business_messages`).

## Role mapping

Businesses are linked to Discord roles via the `business_role_mappings` table. The seed script (`pnpm db:seed`) reads role names from Discord and maps them to the businesses configured in `src/config/businesses.config.ts`.

Run after any role changes: `DATABASE_URL=... pnpm db:seed`

## Rank hierarchy

`employee` < `manager` < `owner`

- **Employee** — can use staff commands, view standing/notes at `staff` visibility level
- **Manager** — can hire/fire/promote, view `manager`-level notes, manage OC stock (if OC)
- **Owner** — full access, can view `owner`-level notes

Ownership can be explicit (DB `business_owners` table) or via Discord role mapping.

## Adding a new business

1. Add to `src/config/businesses.config.ts`
2. Run `pnpm db:seed` to create DB record and map roles
3. If it has a custom command (like `/oc`), create the command file

## Managing via /portal

Sudo users can use `/portal` to:
- Create, edit, or deactivate businesses
- Add/remove/update role mappings
- Set or remove designated owners
- Toggle permission flags
