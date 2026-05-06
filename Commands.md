# Commands

All staff responses are ephemeral. Public info (OC, Caked, print reference) can be sent to channel via the "Send to Channel" button.

## Public (anyone)

| Command | Description |
|---|---|
| `/oc` | Original Clothing current stock with product page links. Shows 🟢/🟠/🔴 status. OC Managers get a Manage Stock button. |
| `/caked` | Caked Up order info, pricing, and intake forms. |
| `/printinfo` | McKenzie Enterprises printing reference with pricing by product. |
| `/artsize` | Art commission size reference. |
| `/tcsheet` | Trading card sheet reference. |
| `/help` | Dynamic command list based on your roles. Includes a select menu for section drill-down. |
| `/report` | File a bug or feature request. Owner reviews via DM and (on approve) files a GitHub issue. |

## Staff (McKenzie staff role)

| Command | Description |
|---|---|
| `/lookup` | Look up a Discord user's characters, standing, and notes. Character name in the embed header links to the MKE profile page. Standing is auto-derived from the most recent Good/Bad MKE marker (Change Standing was removed in 0.9.1). Buttons: Add Note, View Notes (API + local, filtered to Note/Good/Bad), Send to Channel. Sessions persist in the `lookup_sessions` table so buttons survive bot restarts. |
| `/business` | Search a business roster by name. Staff of that business get a Lookup Employee button. |
| Right-click → **Lookup** | Same as `/lookup` — faster shortcut. |

## Manager+

| Command | Description |
|---|---|
| `/employee` | Hire, fire, promote, demote. Custom role support. Business selector if managing multiple. McKenzie is read-only. |
| `/movechannel` | Move current ticket channel to a different category. |
| Right-click → **Manage Employee** | Same as `/employee` — faster shortcut. |

## Sudo only

| Command | Description |
|---|---|
| `/portal` | Create/edit/deactivate businesses. Manage role mappings, designated owners, and permission flags. |

## Automatic

| Event | What happens |
|---|---|
| Ticket Tool creates a channel | Bot fetches McKenzie characters for the mentioned user. Single char → embed. Multiple → select. None → sign-up link. |
