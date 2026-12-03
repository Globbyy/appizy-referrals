# Appizy – Creator referral funnel

Same system as the Trade AI creator funnel (`Globbyy/trade-ai-creators-lp`; live at https://globbyy.github.io/appizy-referrals/), in the Appizy design.
Creators post a story with a link to this page; their followers apply to work with us.

Design copied from the Appizy landing (`app-onboarding-proto/landing.html`): same tokens, Inter, rabbit logo,
starry background, CTA with knob. It's a single static file, `index.html`. No build step: deploy it anywhere
(GitHub Pages, Vercel, Netlify, Cloudflare Pages).

## Sections
1. Hero: offer + 3-step qualification form (`#apply`)
2. Video testimonials wall: 12 slots, as social proof under the form

## Things to edit (all in `index.html`)
| What | Where |
|---|---|
| Video testimonials (10–15) | `TESTIMONIALS` list in the `<script>`: `video` = .mp4 path (vertical 9:16, put files in `assets/videos/`), `poster`, `stat`, `quote` |
| Where form answers go | `FORM_ENDPOINT` = Google Apps Script web app URL (empty = mock, answers only logged in the console). Setup in `apps-script/README.md` |
| Use Tally/Typeform instead | Replace the contents of `<div id="form-slot">` with the embed |

## Referral links (one per creator)
`https://<domain>/?ref=sarah` silently fills in the "Who sent you here?" field. `utm_*` params are also sent
with each application (`source` field). This lets you see how many applications each creator's story brings in,
and pay them for it.

## Form fields (sent as JSON)
`first_name, email, whatsapp, location, social_link, paid_before, paid_before_details, ugc_before,
lifetime_views, started_posting, on_camera, current_job, career, referred_by, source, submitted_at, page`

## Applications → Google Sheet + alert
Answers go to the Google Sheet "Appizy - Candidatures créateurs" through `apps-script/Code.gs`,
which also emails/Slacks the head of setting on every new applicant and tracks speed to lead.
Setup in `apps-script/README.md`.
