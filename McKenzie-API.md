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

### GET /business-accounts/find?name={name}

Returns a business account with its owner and employee list.

Used by: `/business` (via `MckenzieProvider.getBusinessRoster`)

### GET /character-profiles/{characterId}/notes ⚠️ ENDPOINT UNKNOWN — RETURNS 404

> **Status: blocked.** The bot probed `/character-profiles/{id}/notes`, `/notes/{id}`,
> `/notes?profileId=`, `/character/{id}/notes`, `/profiles/{id}/notes`, and several
> other patterns — all return 404. The correct path is unknown. As of commit
> `7aa3f3a`, the bot logs the failure (`console.warn` with HTTP code + body) instead
> of swallowing it silently. Tracked as Tucker Action issue otterbot#8.
>
> Once the correct path is known, update `getNotes()` in
> `src/services/providers/MckenzieProvider.ts`.

Returns an array of notes for a character.

Response: `MkNote[]`

Fields: `id`, `created`, `profileId`, `type`, `content`, `employeeId`, `editHistory`

Used by: **View Notes** button — notes shown alongside local bot-added notes

## Timeout

All requests have an 8-second timeout (`AbortSignal.timeout(8000)`). On failure, the bot shows an error message without crashing.

## Notes behavior

When you click **View Notes** on a lookup result:
1. Bot calls `GET /character-profiles/{id}/notes` (McKenzie API)
2. Bot queries local `notes` table (bot-added notes)
3. API notes shown first (labeled `[MKE]`), then local notes
4. Total count shown on the lookup embed = API notes + local notes
