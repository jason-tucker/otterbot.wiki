# McKenzie API

## Base URL

Configured via `EUPHORIC_API_BASE_URL` (default: `https://mke.api.euphoric.gg`)

## Authentication

All requests include the header: `EUPHORIC-API-KEY: {value of EUPHORIC_API_KEY env var}`

## Endpoints used

### GET /character-profiles/discord/{discordId}

Returns an array of character profiles linked to a Discord user.

Response: `MkCharacterProfile[]`

Fields: `id`, `status`, `userId`, `name`, `csn`, `dob`, `phoneNumber`, `bankNumber`, `created`

Used by: `/lookup` (via `MckenzieProvider.lookupByDiscordId`)

### GET /character-profiles/csn/{csn}

Returns a single character profile by CSN. Includes optional `__businessAccounts__` and `__has_businessAccounts__` hints.

Used by: `MckenzieProvider.getCharacterByCsn` (powers `/business` → Lookup Employee).

### GET /business-accounts/find?name={name}

Returns a business account with its owner and employee list.

Used by: `/business` (via `MckenzieProvider.getBusinessRoster`)

### GET /character-profiles/csn/{csn}/markers

Returns the markers (notes / good experiences / bad experiences) for a character.

Response: `ApiNote[]` — each item has at minimum `created`, `content`, and `type`. Other fields (`id`, `profileId`, `employeeId`, `editHistory`) pass through when present.

Used by: **View Notes** button — markers are merged with local bot-added notes.

> **Resolved.** The path was discovered by mining the SPA bundle for
> `character-profiles/markers/...` action names and probing CSN-based
> sub-resources. The earlier ID-based guesses (`/character-profiles/{id}/notes`,
> `/notes/{id}`, etc.) all returned 404. Failures are logged with HTTP code +
> body via `console.warn` so future regressions surface in the container logs
> (`docker logs otterbot-otterbot-1`) instead of being swallowed.

### POST /character-profiles/csn/{csn}/markers

Creates a new marker on a character.

Request body: `{ employeeDiscordId, type, content }` — `type` is the marker type integer (see below). `content` is the note text.

Response: the created marker (`ApiNote`) on success.

Used by: **Add Note** button → marker type select → modal → `MckenzieProvider.createMarker`.

## Marker types

The MKE API uses integer marker types. The bot exposes only three to users:

| Type | Const | Label | Emoji |
|---|---|---|---|
| `0` | `MARKER_TYPE_NOTE` | Note | 📝 |
| `1` | `MARKER_TYPE_GOOD` | Good Experience | ✅ |
| `2` | `MARKER_TYPE_BAD` | Bad Experience | ❌ |

`VISIBLE_MARKER_TYPES = [0, 1, 2]` — any other type returned by the API is filtered out of `/lookup` and **View Notes**. Standing on the lookup embed is derived from the most recent Good/Bad marker.

Constants live in `src/services/providers/IBusinessProvider.ts`.

## Timeout

All requests have an 8-second timeout (`AbortSignal.timeout(8000)`). On failure, the bot shows an error message without crashing.

## Notes behavior

When you click **View Notes** on a lookup result:
1. Bot calls `GET /character-profiles/csn/{csn}/markers` (McKenzie API)
2. Result is filtered to `VISIBLE_MARKER_TYPES` (Note / Good / Bad)
3. Bot queries local `notes` table (bot-added notes)
4. API markers shown first (labeled `[MKE]` with type emoji), then local notes
5. Total count shown on the lookup embed = visible API markers + local notes
