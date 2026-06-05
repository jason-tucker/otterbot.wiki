# Database Schema

Schema is managed via **drizzle-kit push** — applied automatically on each container start from `src/db/schema/*.ts`. SQL files under `src/db/migrations/` exist as artifacts but are **not** the deploy path; production uses `push`.

The Postgres container has **no host port mapping** (security). For a `psql` shell from the VPS host: `docker exec -it otterbot-db-1 psql -U otterbot` (or `otterbot db:shell`). The bot reaches the DB at `db-otter:5432` over the compose network.

---

## businesses

| Column | Description |
|---|---|
| `id`, `slug`, `name` | Business identity |
| `providerType` | `mckenzie` or `discord-only` |
| `guildId` | Guild where this business operates |
| `active` | Whether the business is active |
| `settings` | JSONB: custom settings (e.g. `description` shown by `/info`) |

## business_role_mappings

Maps Discord roles to business ranks.

| Column | Description |
|---|---|
| `businessId` | FK to businesses |
| `guildId` | Guild ID |
| `roleId` | Discord role ID |
| `roleName` | Role name (for reference) |
| `rank` | `employee`, `manager`, or `owner` |
| `isBase` | Whether this is the base access role |
| `autoGrantEmployee` | Auto-give employee rank when role assigned |
| `minRankToAssign` | Minimum rank needed to assign this role |

## business_owners

DB-authoritative ownership (overrides role-based).

| Column | Description |
|---|---|
| `businessId` | FK to businesses |
| `discordUserId` | Owner's Discord ID |

## standings

Per-character standing per business.

| Column | Description |
|---|---|
| `businessId`, `characterId`, `characterName` | Business + McKenzie character |
| `standing` | `good`, `neutral`, `bad`, `blacklisted` |
| `reason` | Optional reason text |
| `updatedByDiscordId`, `updatedAt` | Audit fields |

## notes

Staff notes on characters.

| Column | Description |
|---|---|
| `businessId`, `characterId`, `characterName` | Business + character |
| `authorName`, `authorDiscordId` | Who wrote the note |
| `content` | Note text |
| `visibility` | `staff`, `manager`, or `owner` |

## audit_logs

All staff actions logged here.

| Column | Description |
|---|---|
| `actorDiscordId`, `actorName` | Who did the action |
| `businessId`, `action` | What business and what action |
| `targetType`, `targetId` | What was affected |
| `success` | Whether it succeeded |
| `details` | JSONB with extra context |

## oc_stock

Original Clothing item inventory.

| Column | Description |
|---|---|
| `name` | Item name |
| `status` | `in_stock`, `low_stock`, `out_of_stock` |
| `sortOrder` | Display order |
| `url` | Product-page URL |
| `updatedByDiscordId` | Who last changed it |

## lookup_sessions

DB-backed `/lookup` sessions so Add Note / View Notes buttons keep working after a bot restart.

| Column | Description |
|---|---|
| `key` | Random hex session key — encoded into customIds as `action_name:{key}` |
| `characterId`, `characterName`, `characterCsn` | The MKE character the session targets |
| `businessId`, `targetDiscordId`, `rank` | Context needed to re-validate permissions on each click |
| `expiresAt` | 24-hour TTL; expired rows are swept on insert |

## business_messages

Per-business overrides for built-in card text on `/oc`, `/caked`, and `/info`. The renderers read `(business_id, message_key) → body` and fall back to hardcoded defaults when no row exists.

| Column | Description |
|---|---|
| `businessId`, `messageKey` | Unique together — identifies which card (e.g. Caked Contact / Event / Pricing, OC Requirements) |
| `body` | Override text (markdown) |
| `updatedAt`, `updatedByDiscordId` | Audit fields |

## business_buttons

Manager-configurable custom buttons appended to `/oc`, `/caked`, and `/info` (30 s read cache; cap 10 per business).

| Column | Description |
|---|---|
| `businessId` | FK to businesses |
| `type` | `link` (opens `url`) or `info` (reveals `body` as an editable card) |
| `label`, `emoji` | Button face |
| `style` | `primary` / `secondary` / `success` / `danger` (info buttons; link always renders as Link) |
| `url` | Target for `link` buttons |
| `body` | Card text for `info` buttons (markdown) |
| `sortOrder`, `enabled` | Ordering and visibility |
| `createdAt/By`, `updatedAt/By` | Audit fields |
