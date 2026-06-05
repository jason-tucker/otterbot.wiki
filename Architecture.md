# Architecture

## Provider pattern

All business data access goes through the `IBusinessProvider` interface. The bot never calls the API or DB directly from commands — it always goes through a provider:

```
command / interaction
  └─ resolveBusinesses(member)        ← which businesses does this member have access to?
       └─ getProvider(business)       ← return correct provider for this business
            ├─ MckenzieProvider       ← Euphoric REST API (McKenzie Enterprises)
            └─ DiscordOnlyProvider    ← Discord roles + local DB (all other businesses)
```

Providers are selected by `business.providerType` (`mckenzie` | `discord-only`) in `src/services/businessService.ts`. The interface lives in `src/services/providers/IBusinessProvider.ts`.

## Key services

| Service | What it does |
|---|---|
| `permissionService.ts` | `resolveBusinesses(member)` — core permission check, called on every interaction; also `hasMinRank`, `isBusinessOwner`, `ownedBusinessIds` |
| `businessService.ts` | `getProvider(business)` — returns the right `IBusinessProvider` |
| `auditService.ts` | Logs every staff action to the `audit_logs` table |
| `interactionCache.ts` | 1-hour in-memory session cache for multi-step interactions |
| `ocStockService.ts` | CRUD for OC clothing stock items |
| `businessButtonsService.ts` | Manager custom buttons (`business_buttons`). 30 s read cache, cap 10/business |
| `businessMessagesService.ts` | Editable card text (`business_messages`) for `/oc`, `/caked`, `/info` |
| `sudoService.ts` | `isSudoUser(member)` — checks `SUDO_ROLE_IDS` env var |
| `presence.ts` | Discord status: Online / Idle (after 60 min of no use) / DND (on error). Persists last-used time to `.presence-state.json`; throttles pushes to once per 5 min |
| `rpcServer.ts` | HMAC-verified Redis subscriber for the botpanel command bus (`cmd.otter.*` → verb registry) |
| `cacheInvalidator.ts` | Redis subscriber that drops business / McKenzie caches on panel edits — no restart needed |
| `eventBus.ts` | ioredis publisher (events + RPC replies) |

## Permission model

Every button/select interaction re-validates permissions — never trusts session state alone.

```
resolveBusinesses(member)
  ├─ Queries business_role_mappings for member's Discord roles (active businesses, this guild)
  ├─ Checks business_owners table for explicit ownership (always resolves to owner)
  └─ Returns list of { business, rank } — highest rank wins per business

ranks: employee < manager < owner

hasMinRank(rank, 'manager') — true if manager or owner
isSudoUser(member)          — true if has a SUDO_ROLE_IDS role (bypasses business limits, unlocks /portal)
```

## botpanel command bus

The companion web UI (botpanel) drives the bot over Redis instead of importing its logic:

- `rpcServer.ts` `psubscribe`s `cmd.otter.*`. Each envelope is HMAC-SHA256-verified against `BOTPANEL_RPC_SECRET`, replay-checked (30 s window + LRU of recent request IDs), then dispatched to a verb registry (`src/services/rpc/registry.ts`, handlers under `src/services/rpc/handlers/`). Replies publish on `res.<requestId>`.
- `cacheInvalidator.ts` subscribes to `bot.otter.settings.invalidate` and drops the relevant cache by `params.table` so panel edits show up without a bot restart.
- Both are **optional**: if `BOTPANEL_RPC_SECRET` is unset (or Redis is unreachable), each logs one warning at boot and the bot keeps running as a publish-only client.

## Interaction session pattern

Multi-step flows (lookup → select character → show embed → click button) use random-hex session keys stored in `interactionCache.ts`:

```typescript
const sessionKey = storeBusinessRosterSession({ resolved, roster })
// session is valid for 1 hour
// customId: 'business_lookup:{sessionKey}'
```

`/lookup` sessions are additionally persisted in the `lookup_sessions` table (24 h TTL) so Add Note / View Notes buttons survive bot restarts.

Never encode raw Discord user IDs in customIds. Exception: OC stock item UUIDs and `business_buttons` UUIDs (safe to expose).
