# Auto-Ticket (Ticket Tool Helper)

Otterbot watches the Ticket Tool integration's ticket category. When Ticket Tool opens a new channel and pings a user, otterbot automatically looks up that user's McKenzie character(s) so staff don't have to run `/lookup` themselves.

## Trigger conditions

The handler is wired in `src/bot/events/ticketChannelCreate.ts` and only fires when **all** of these are true:

1. A `channelCreate` event lands on a `GuildText` channel under the configured ticket category (`TICKET_CATEGORY_ID = 1101739267908177991`). The channel ID is added to a `pendingTicketChannels` set.
2. A subsequent `messageCreate` arrives in that same channel from the Ticket Tool bot (`TICKET_BOT_USER_ID = 722196398635745312`).
3. That message mentions at least one user — the **first** mentioned user is treated as the ticket subject (`targetDiscordId`).

Once both events fire, the channel ID is removed from the pending set and the lookup runs exactly once per ticket.

## Lookup outcomes

`fetchCharacters(targetDiscordId)` calls `${EUPHORIC_API_BASE_URL}/character-profiles/discord/{discordId}` (8 s timeout) and filters to `status: true`. The response shape determines what otterbot posts:

### 0 characters — "no character linked" message

A silent (suppress-notifications) Components V2 message:

```
Hey @user! It looks like you don't have a character linked to your Discord account.

Please visit https://mke.euphoric.gg/account to create one, then click
**Account Made** below so we can verify and help you further.

[ ✅ Account Made ]
-# via Otterbot
```

The `✅ Account Made` button has customId `ticket_account_made:{targetDiscordId}` and routes to `handleTicketAccountMadeButton`.

### 1 character — character embed

Sends `buildTicketCharacterEmbed(character, targetDiscordId, { sessionKey, lookupMethod: 'discord' })`. The session key is stored via `storeLookupSession()` so the embed's Add Note / View Notes / standing buttons work.

### 2+ characters — select menu

Sends a Components V2 container with a `ticket_char_select:{targetDiscordId}` string-select listing each character (label = name, description = `CSN: …` or "No CSN on record").

## "Account Made" button (`ticket_account_made:{targetDiscordId}`)

Located in `src/interactions/buttons/ticketAccountMade.ts`. Re-runs the same MKE lookup, and:

- **Permission gate.** Only the ticket subject themselves can click — unless the clicker has `ManageChannels` in the guild (staff bypass).
- **Rate limit.** One retry per user every **4 minutes** (`RETRY_COOLDOWN_MS = 4 * 60 * 1000`). Enforced in-memory via `lastRetry: Map<userId, lastEpoch>`. Hitting the limit replies ephemerally `⏳ Hang on — try again in {N}s.`.
- **API failure.** Ephemeral `⚠️ Could not reach the API. Try again in a moment.` — does not consume the retry quota? It does (the rate-limit Map is updated before the API call).

### Outcome 1 — character now exists

Edits the **original** ticket message in place (so the no-account warning becomes the proper character embed or selector) and acks the click ephemerally with `✅ Found your character — updated the message above.`.

| Found | What replaces the message |
|---|---|
| Exactly 1 | `buildTicketCharacterEmbed(...)` payload |
| 2+ | The same multi-character select menu used by the auto-lookup |

### Outcome 2 — still no character

Ephemeral message (only the clicker sees it):

```
Still no character linked. Make sure you assigned one at the website,
then click **Retry**. If you need a hand, click **Ask for Help** —
that pings the Printing Press Operator team in this ticket.

[ 🌐 Website ] [ 🆘 Ask for Help ] [ 🔁 Retry ]
```

| Button | Behavior |
|---|---|
| 🌐 **Website** | Link button to `https://mke.euphoric.gg/account`. |
| 🆘 **Ask for Help** | `ticket_account_help:{targetDiscordId}` — see below. |
| 🔁 **Retry** | Same `ticket_account_made:{targetDiscordId}` customId — re-runs the whole flow including the rate-limit gate. |

## "Ask for Help" button (`ticket_account_help:{targetDiscordId}`)

`handleTicketAccountHelpButton` posts a **silent** message in the ticket channel pinging the Printing Press Operator role:

```
<@&1308966159516827688> — <@{targetDiscordId}> needs help linking their character.
```

`allowedMentions` whitelists the role + the ticket subject (so no other users get pinged accidentally). The clicker gets an ephemeral `🆘 Pinged the team in this ticket — someone will be with you shortly.`.

## Operational notes

- **Hard-coded IDs.** `TICKET_CATEGORY_ID`, `TICKET_BOT_USER_ID`, and `HELP_ROLE_ID` are constants in the source files, not env vars. Changing the ticket category or the help role requires a code change + redeploy.
- **No DB rows.** The pending-channel set, the rate-limit map, and the per-ticket state are all in-memory. A bot restart between channel creation and the Ticket Tool message means otterbot misses the auto-lookup for that ticket (staff can run `/lookup` manually instead).
- **`SUPPRESS_NOTIFICATIONS = 1 << 12`.** Both the "no character linked" message and the help-ping message use this flag so opening a ticket doesn't fire a notification on the subject's phone.
- **`session_key` continuity.** The 1-character path stores a `lookup_sessions` row tied to the McKenzie business so the embed's Add Note / View Notes buttons survive bot restarts. The Account Made re-lookup also stores a fresh session key when it edits the message in place.
