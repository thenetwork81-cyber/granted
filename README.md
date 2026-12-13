# GR6NT3D — Grant matching for rural applicants

**Status: working demo (sample data).** Built by THE GILA TECHNOLOGY GROUP, DBA GILA-TECK (LLC formation being verified), Silver City, New Mexico.

GR6NT3D scores grant programs against an organization profile — entity type, rural/tribal flags, SAM.gov readiness, match capacity, and focus tags — so rural applicants can see which money actually fits before they spend weeks writing.

## What's in the demo

- **Desk** — morning summary: top-fit programs, pipeline at a glance, dollars in play.
- **Discover** — searchable, filterable program list (level, deadline ≤ 60d, match ≤ $50k, no SAM requirement, rural bonus), every card fit-scored live against the active org.
- **Pipeline** — tracked pursuits with status, fit, amount, and deadline.
- **Org** — editable organization profile. Flip entity type, flags, or focus tags and every score in the app recomputes. Tag overlap is worth up to 22 points.

Three seeded sample organizations (GILA-TECK, County ECC, Mimbres) and nine sample programs ship with the demo. **All organizations, programs, scores, and dollar figures are illustrative sample data** — not live solicitations, eligibility determinations, or commitments. No EIN or UEI is collected. Profile edits persist only in the browser's local storage; nothing leaves the device.

## Run it

Static site, no build step. Open `index.html` in a browser, or serve the folder with any static host.

## Origin

Prototyped in Grok (gr6nt3d.grok.me), then rebuilt and polished in the Gila-Teck brand (Obsidian `#0F172A`, Electric Cyan `#00F0FF`, Tactical Gold `#FFB703`) for GitHub and eventual embedding at [gilateck.com](https://gilateck.com).

## Roadmap

- Live program data (Grants.gov / state portals) replacing the seeded sample set
- Deadline calendar with reminders
- Narrative builder seeded from the org profile
- Partner matching (fiscal sponsor / consortium roles for rural applicants)
- Saved pursuits with document checklists per program
