# Database Schema

Schema is managed via **drizzle-kit push** — no SQL migration files in git. Applied automatically on each container start.

Postgres port on VPS: `localhost:5433`

---

## businesses

| Column | Description |
|---|---|
| `id`, `slug`, `name` | Business identity |
| `providerType` | `mckenzie` or `discord-only` |
| `guildId` | Guild where this business operates |
| `active` | Whether business is active |
| `settings` | JSON: custom settings (e.g. `apiBusinessName`) |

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
| `businessId`, `characterId` | Business + McKenzie character ID |
| `standing` | `good`, `neutral`, `bad`, `blacklisted` |
| `reason` | Optional reason text |

## notes

Staff notes on characters.

| Column | Description |
|---|---|
| `businessId`, `characterId` | Business + character |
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
| `details` | JSON with extra context |

## oc_stock

Original Clothing item inventory.

| Column | Description |
|---|---|
| `name` | Item name |
| `status` | `in_stock`, `low_stock`, `out_of_stock` |
| `sortOrder` | Display order |
| `url` | Product page URL |
| `updatedByDiscordId` | Who last changed it |

## lookup_sessions

DB-backed `/lookup` sessions so Add Note / View Notes / Change Standing buttons keep working after the bot restarts.

| Column | Description |
|---|---|
| `key` | Random hex session key — encoded into customIds as `action_name:{key}` |
| `characterId`, `characterName` | The MKE character the session targets |
| `businessId`, `targetDiscordId`, `rank` | Context needed to re-validate permissions on each click |
| `expiresAt` | 24-hour TTL; expired rows are swept on insert |
