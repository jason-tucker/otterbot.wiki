# Commands

All staff responses are ephemeral. Public info (`/oc`, `/caked`, `/info`, print references) can be posted publicly via the **Send to Channel** button.

## Public (anyone)

| Command | Description |
|---|---|
| `/oc` | Original Clothing current stock with product-page links. Shows 🟢/🟠/🔴 status. OC managers get a **Manage Stock** button. Card text is editable via `business_messages`; managers can add custom buttons. |
| `/caked` | Caked Up order info, pricing, and intake forms. Card text editable via `business_messages`; managers can add custom buttons. |
| `/info` | Generic per-business launcher (autocompleted `business` picker) for discord-only businesses without a dedicated command (e.g. Backside, EXTRA). Shows the business name + optional `settings.description` + its custom buttons. Send to Channel. |
| `/printinfo` | McKenzie Enterprises printing reference with pricing by product. Button navigation. |
| `/artsize` | Art / print size reference guide. |
| `/tcsheet` | Trading card order sheet reference. |
| `/help` | Dynamic command list based on your roles. Includes a select menu for section drill-down. |
| `/report` | File a bug or feature request. Owner reviews via DM and (on approve) files a GitHub issue. |

## Staff (McKenzie staff role)

| Command | Description |
|---|---|
| `/lookup` | Look up a Discord user's characters, standing, and notes. Character name in the embed header links to the MKE profile page. Standing auto-derives from the most recent Good/Bad MKE marker (Change Standing was removed in 0.9.1). Buttons: Add Note, View Notes (API markers + local notes, filtered to Note/Good/Bad), Send to Channel. Sessions persist in `lookup_sessions` so buttons survive restarts. Owners can `/lookup` themselves without staff rank for an info-only view. |
| `/business` | Search a business roster by name. Staff of that business get a Lookup Employee button. Roster lines show CSN, phone, bank. |
| Right-click → **Lookup** | Same as `/lookup` — faster shortcut. |

## Manager+

| Command | Description |
|---|---|
| `/employee` | Hire, fire, promote, demote. Custom-role support. Business selector if managing multiple. McKenzie is read-only. |
| `/movechannel` | Move a (ticket) channel to a different category. |
| Right-click → **Manage Employee** | Same as `/employee` — faster shortcut. |

> **Custom buttons & editable cards (manager+).** On `/oc`, `/caked`, and `/info`, managers (and sudo) can add their own **Link** buttons (open a URL) or **Info** buttons (reveal an editable card) via a **Manage Buttons** panel — also editable from botpanel. The built-in card text on `/oc` (Requirements) and `/caked` (Contact / Event / Pricing) is overridable per-business through the `business_messages` table, falling back to hardcoded defaults.

## Sudo only

| Command | Description |
|---|---|
| `/portal` | Create/edit/deactivate businesses. Manage role mappings, designated owners, and permission flags. |

## Automatic

| Event | What happens |
|---|---|
| Ticket Tool creates a channel | Bot fetches McKenzie characters for the mentioned user. 0 → sign-up prompt with an Account Made retry flow. 1 → embed. 2+ → select menu. See [Auto-Ticket](Auto-Ticket). |
