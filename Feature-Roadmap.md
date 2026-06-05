# Feature Roadmap

Authoritative tracking lives on the [Bot Development project board](https://github.com/users/jason-tucker/projects/3) — this page is a lightweight ideas list.

## Recently shipped

- ✅ CI/CD auto-deploy to the VPS (GitHub Actions → GHCR → Watchtower)
- ✅ Interactive `/help` with role-aware sections
- ✅ DB-backed `/portal` business management (role mappings, owners, permission flags)
- ✅ Editable card text (`business_messages`) + manager custom buttons (`business_buttons`) on `/oc` / `/caked` / `/info`
- ✅ botpanel command bus (RPC verbs) + cache-invalidate subscriber
- ✅ Ticket auto-lookup with the Account Made / Retry / Ask-for-Help flow

## Planned improvements

### Lookups
- [ ] Show API marker count separately from local notes
- [ ] Filter notes by source (API vs bot-added)
- [ ] Character photo/avatar if available in the API

### OC Stock
- [ ] Sort items alphabetically option
- [ ] Bulk status update
- [ ] Stock history / audit log
- [ ] Low-stock alert DM to OC managers
- [ ] Add missing product URLs as items are added

### Business management
- [ ] `/portal` improvements: better navigation, confirmation dialogs
- [ ] Role sync: auto-apply role mapping when an employee is hired
- [ ] Business-level branding (custom colors)

## Ideas backlog

- **Cross-business search** — look up a Discord user across all businesses at once
- **Standing history** — track when/why standing changed
- **Note templates** — common presets for frequent scenarios
- **Ticket auto-lookup improvements** — better handling when multiple users are mentioned
- **Employee bulk operations** — hire/fire multiple at once
- **Export** — business roster to CSV
- **Scheduled reports** — weekly DM to owners with an activity summary
