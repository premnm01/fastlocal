# FastLocal — RAT landing page

**Live:** https://fastlocal.prem-ium.online/ (GitHub Pages `premnm01/fastlocal` + Cloudflare CNAME proxied; old `premnm01.github.io/fastlocal/` 301s here)
**Idea:** `~/tools/idea-validation-agents/memory/ideas/fasting-tracker-paid-once/` (score 61, verdict TEST)
**Built:** 2026-12-23 · static single page, $0 hosting (GitHub Pages)

## What it measures (14-day RAT)

| Metric | Endpoint | Pass gate |
|---|---|---|
| Visits (one per browser session) | `https://abacus.jasoncameron.dev/get/fastlocal-launch/visits` | ≥100 visitors |
| Reserve intents (click "Reserve for $7.99") | `.../get/fastlocal-launch/reserve-intents` | ≥3 pre-orders OR |
| Successful email signups (reserve + waitlist) | `.../get/fastlocal-launch/signups` | ≥10% of visitors |
| Emails | FormSubmit → lavaboy5237@gmail.com | — |

**Pass:** ≥100 visitors and ≥10% signup, or ≥3 reserve intents, in 14 days.
**Fail:** <30 visitors or <2% signup → pivot to `family-frame-widget`.

## Before sharing the link (one-time, Prem)

FormSubmit sent an activation email to **lavaboy5237@gmail.com** ("Activate Form" link).
Until it is clicked, submissions show "Reservations open in a moment. Please try again shortly."
Click the link, then test the form once on the live page.

## Edit / redeploy

- Source: `index.html` (inline CSS + JS) + `assets/fonts/*.woff2` + `CNAME` (`fastlocal.prem-ium.online`).
- `git add -A && git commit && env -u GITHUB_TOKEN git push origin main` (gh account `premnm01`; the env token belongs to another account).
- Pages rebuilds in ~30–60s.
- DNS: Cloudflare zone `prem-ium.online`, CNAME `fastlocal` → `premnm01.github.io` (proxied, TTL auto). Cloudflare edge serves TLS; plain HTTP 301s to HTTPS.

## Notes

- No cookies, no third-party trackers; counters are two increment-only keys on abacus.
- Email payload also carries `intent` = `reserve` | `waitlist`.
- Product name "FastLocal" and $7.99 are working values.
- "Reserve for $7.99" takes no payment; page says so three times.
