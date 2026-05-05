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

## Key services

| Service | What it does |
|---|---|
| `permissionService.ts` | `resolveBusinesses(member)` — core permission check, called on every interaction |
| `businessService.ts` | `getProvider(business)` — returns the right `IBusinessProvider` |
| `auditService.ts` | Logs every staff action to `audit_logs` table |
| `interactionCache.ts` | 1-hour in-memory session cache for multi-step interactions |
| `ocStockService.ts` | CRUD for OC clothing stock items |
| `sudoService.ts` | `isSudoUser(member)` — checks `SUDO_ROLE_IDS` env var |
| `presence.ts` | Discord status: Online / Idle (15 min) / DND (on error) |

## Permission model

Every button/select interaction re-validates permissions — never trusts session state alone.

```
resolveBusinesses(member)
  ├─ Queries business_role_mappings for member's Discord roles
  ├─ Checks business_owners table for explicit ownership
  └─ Returns list of { business, rank } — highest rank wins per business

ranks: employee < manager < owner

hasMinRank(rank, 'manager') — true if manager or owner
isSudoUser(member)          — true if has a SUDO_ROLE_IDS role
```

## Interaction session pattern

Multi-step flows (lookup → select character → show embed → click button) use session keys:

```typescript
const sessionKey = storeBusinessRosterSession({ resolved, roster })
// session is valid for 1 hour
// customId: 'business_lookup:{sessionKey}'
```

Never encode raw Discord user IDs in customIds. Exception: OC stock item UUIDs (safe to expose).
