# BTC Conferences 2026

A single-file, offline-capable Bitcoin conferences tracker built for analysts and BD professionals.

**Live demo →** _enable GitHub Pages in repo settings to get a public URL_

114 Bitcoin / mining / general-crypto conferences from across 2026, with built-in BD/CRM features for tracking who you know, who's speaking, what you've committed to, and what's next.

---

## Features

- **Pure HTML** — single `.html` file, no build step, no server, no dependencies. Open it in any browser.
- **Local-first** — all your edits, BD notes, contact tracking, and column preferences persist in `localStorage`. Nothing leaves your browser.
- **Bloomberg / terminal aesthetic** — dark theme, JetBrains Mono, Bitcoin-orange accent, designed for a power-user desktop tool feel.

### Database

- 114 conferences seeded from the embedded CSV.
- Sort by any column (start date, end date, name, location, region, category, BD status, days until).
- Per-column filters with multi-select.
- Active filter chips with `+ ADD FILTER` discovery affordance.
- Drag column headers to reorder.
- Drag column edges to resize. Widths persist.
- Horizontal scroll for the full data set.
- Zebra-striped rows with bold conference names.
- Cmd+K / Ctrl+K command palette to jump to any conference.
- Full-text search across name, city, symbol, contacts.

### Side panel

- Click a row to open a detail panel.
- Drag the panel's left edge to resize (double-click to reset).
- **EDIT / SAVE** toggle — view mode shows clean static info; edit mode unlocks all fields.
- Tabs: Overview, People, Details.
- Inline editing for every field — including category and region with Notion-style pickers (type to filter, Enter to create new options).
- Track speakers / organizers with a `KNOWN` flag for contacts.
- Action items with checkboxes.
- BD status pipeline: interested → tracking → registered → attending → attended.

### Import / Export

- Export your full state to CSV (one click).
- Import a CSV to bulk update or add new conferences.
- Backward-compatible with the legacy `Bitcoin-Only` / `Mining Focus` columns.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Cmd+K` / `Ctrl+K` | Open command palette |
| `/` | Focus search |
| `N` | New conference |
| `E` | Toggle edit mode on the open panel |
| `Esc` | Close panel / dialog / palette |

---

## Quick start

```bash
git clone https://github.com/KenobiNakamoto/BTC-Conferences-2026.git
cd BTC-Conferences-2026
open index.html   # macOS — or just double-click it
```

That's it. Your edits stay in your browser.

---

## Data source

The seed list lives in `conferences.csv` and is also embedded directly inside `index.html` so the app works fully offline. Columns:

```
Conference Name, Start Date, End Date, Month, Quarter,
City, Country, Region, Type, Bitcoin-Only, Mining Focus,
Website, Status, Notes / Key Details, Verified
```

Plus runtime additions: `Category`, `BD Status`, `Priority`, `Our Contacts`, `Internal Notes`, `Speakers`, `Organizers`, `Action Items`.

---

## Tech

Vanilla HTML / CSS / JavaScript. No framework. No bundler. ~3,200 lines.

Design influences: Linear, Raycast, Notion databases, and a Bloomberg terminal.

---

## License

MIT — use, fork, modify freely.
