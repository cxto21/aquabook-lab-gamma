# Aqua Book — Lab Gamma · The Reading Room

Alternative experience built from scratch by Lab Gamma (UX / Frontend /
Backend / QA). Only the aquamarine/ivory palette and the open-book +
droplet logo concept carry over; the logo is redrawn as clean SVG.

## Experience
- **Library** home: books as covers on a shelf, org filters, search (⌘K),
  Waiting-for-you inbox, organizations, Connect-your-agent MCP config.
- **Book**: docked sheets explorer (Project → Area → Topic → Detail…,
  max 7 levels, `+` per level), A4 ivory spreads (cover single, then
  open spreads with spine shadow), Observe/Edit modes.
- **Synced artifacts**: `$brand.name` etc. are references, never copies.
  Write `$brand.name` inside a sentence and it renders live; click any
  token or ✎ element, save once, every occurrence updates.
- **Inspector tabs**: Element / Artifacts $ / Waiting for you / Project
  (visibility, brand — per project, never global).
- **Wally**: bottom-sheet agent anchored to the viewport bottom; reads
  by route and *proposes* edits into Waiting for you. Approve to apply.
- Export Markdown, create books/sheets/artifacts, invite members.
  Mock data mirrors the real model (UUID artifacts, parent_id nodes,
  proposals). State persists in localStorage (`gamma.state`).

Static single file, no build step. Deploy: Cloudflare Pages.

Live: https://aquabook-lab-gamma.pages.dev
