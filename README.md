# Sobti Group — Channel Partner CRM (Phase 1 Prototype)

A clickable, single-file prototype of a real-estate **channel-partner CRM** for Sobti Group. It models how channel partners register, how site guides log client visits by mobile number, and how admins manage approvals, clients, visit conflicts and partner conversion — with a **90-day partner lock** and **30-day active status** running live on a movable demo clock.

> **Prototype only.** All data is in-memory sample data. Nothing is saved to a server, and there is no login. Use sample details, not real ones.

## Quick start

No build step, no dependencies, no server required.

1. Open [sobti-crm-prototype.html](sobti-crm-prototype.html) directly in any modern browser (double-click, or drag it into a browser window).
2. Use the top navigation to switch between the three roles.
3. Use the **demo clock** bar at the top to move the date forward (+1 / +10 / +30 days) and watch locks and active status change. **Reset** restores the starting sample data.

The only external request is the Google Fonts stylesheet (Cormorant + Inter); the page renders fine offline with system fallbacks.

## What it demonstrates

Three top-level views, selected from the header:

| View | Who it's for | What it does |
|------|--------------|--------------|
| **Partner registration** | Channel partners | Register once (name, firm, mobile, RERA, PAN). After approval they can be credited on visits — no login to remember. |
| **Site guide** | On-site guides | Look up a client by mobile number and log a visit; the form adapts to new vs. returning clients and shows lock/credit status. |
| **Admin** | Sobti team | Dashboard plus tabs for Channel Partners, Clients, Visits, Conflicts, Performance, and a proposed Phase 2. |

### Core rules (the "engine")

The business logic lives in the `#engine` script as pure functions over a single state object `S`. Key rules:

- **90-day lock** — the first partner to bring a client to a site is credited for that client at that site for 90 days from the first visit.
- **30-day active status** — a client counts as "active" if their last visit was within the last 30 days.
- **7-day backdating** — guides may log a visit up to 7 days late; older visits require an admin override with a reason.
- **Conflict detection** — if a different approved partner brings an already-locked client, the visit is recorded but credit stays with the original partner, and the conflict is flagged.
- **Mobile normalisation** — Indian 10-digit numbers are validated and normalised to `+91…`, with support for an alternate number per client.

## Deploy to Vercel

This is a static site, so no build command or framework is needed.

**Option A — Git integration (recommended)**

1. Push this folder to a GitHub/GitLab/Bitbucket repo.
2. In Vercel, **Add New → Project** and import the repo.
3. Leave **Framework Preset** as *Other*, and leave Build Command / Output Directory empty.
4. Deploy. The included `vercel.json` serves the prototype at the root URL (`/`).

**Option B — Vercel CLI**

```bash
npm i -g vercel
vercel          # preview deployment
vercel --prod   # production deployment
```

Run the command from inside this folder.

### How it's wired

[vercel.json](vercel.json) does two things:

- **`rewrites`** maps `/` to `/sobti-crm-prototype.html`, so visitors land on the prototype without needing to know the file name. (The file is still directly reachable at `/sobti-crm-prototype.html` too.)
- **`cleanUrls`** lets the file be opened without the `.html` extension.

No other configuration is required — Vercel serves the HTML file as-is. If you'd rather not keep a rewrite, you can instead rename the file to `index.html` and delete `vercel.json`.

## Project structure

```
Shobit-Group-CRM/
├── sobti-crm-prototype.html   # The entire prototype: markup, styles, and logic
├── vercel.json                # Serves the prototype at the root URL on Vercel
├── .gitignore
└── README.md
```

Everything is in the one HTML file:

- **`<style>`** blocks — navy / brass / cream styling, responsive layout, the 90-day lock track and dashboard components.
- **`#engine` script** — constants (`LOCK=90`, `ACTIVE=30`, `BACKDATE=7`), stages, sample projects/guides, and the pure functions (`registerVisit`, `norm`, `info`, lock/visit lookups…).
- **Render + state script** — `VIEWS` / `SUBS` route the views, and a small render layer draws forms, tables and the dashboard from `S`.

## Styling

Navy (`--blue:#031641`), brass (`--brass:#b88a4f`) and cream (`--cream:#f4ece2`), with Cormorant for headings and Inter for body text. Fully responsive, with tables that collapse to stacked cards on small screens and `prefers-reduced-motion` honoured.

## Scope & limitations

- In-memory only — a page reload clears everything back to the sample data.
- No authentication, no backend, no persistence, no real file uploads (uploaded file names are kept, not the files).
- Phase 1 scope; the Admin **Phase 2 (proposed)** tab sketches what could come next.
