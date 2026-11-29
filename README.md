# Digital Wedding Invitation

A single-page invitation: a sealed envelope the guest taps, which opens into a
scrolling invitation. Deborah & Kunle — 5 December 2026, Suleja, Niger State.

## Deploying

Static. No build step, no dependencies. Serve the folder, or point any static
host at it (Vercel, Cloudflare Pages, Netlify, GitHub Pages).

## Re-using it for another couple

Everything editable lives in one `CONFIG` object near the top of the `<script>`
block in `index.html`:

| Key | What it drives |
|---|---|
| `bride`, `groom`, `brideFull`, `groomFull`, `monogram` | Names in the hero, the formal invitation, the seal and the footer |
| `dateISO`, `endISO` | Countdown and the Add-to-Calendar link |
| `dateLabel`, `dateLong`, `heroVenue` | Dates as displayed |
| `familyBride`, `familyGroom`, `inviteBody` | The formal invitation wording |
| `schedule[]` | Order of the day (time, what, note) |
| `venues[]` | One location card and Maps link each — church, reception, however many |
| `dressCode`, `palette[]` | Colours of the day and swatches |
| `gallery[]` | Photo carousel — paths under `img/`. Empty hides the section |
| `rsvpPhones[]` | One WhatsApp send button and one tap-to-call link each |
| `giftNote`, `gifts[]` | Gift accounts with copy-to-clipboard. Empty hides the section |
| `musicUrl` | A licensed audio file; empty uses the built-in instrumental |

Set `heroPhoto` to a portrait under `img/` to fill the arch; leave it empty for the
illustrated floral arch. Gallery images go in `gallery[]`.

Sections with no content remove themselves, and the torn paper edges recolour to
match whatever sections remain.

## Notes

- Fonts are embedded as base64, so the page needs no CDN and never flashes a
  fallback. That's most of the file size.
- The music is synthesised in the browser — no audio file, nothing to licence.
  Set `musicUrl` to override with a track you hold the rights to.
- Without JavaScript the envelope is skipped and the invitation renders plain.
