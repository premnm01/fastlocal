# DESIGN — FastLocal RAT landing page

## World

Night-kitchen instrument face: a 24-hour dial with the 16-hour fast lit in ember against deep green ink. Light is not picked by category — it is picked by scene: people check fasting timers at night and before breakfast, in low light.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--ink` | `#0B1411` | page ground |
| `--moss` | `#15231D` | inputs, success panel |
| `--line` | `#2C3B33` | hairlines, borders |
| `--paper` | `#F2EADA` | primary text |
| `--muted` | `#A9B6AB` | secondary text, placeholders |
| `--ember` | `#FFB25B` | active fast arc, primary button, single accent |
| `--ember-ink` | `#1A0F00` | text on ember |

## Type

- Display: **Big Shoulders Display** 700/800 (self-hosted WOFF2) — headline, timer numerals, prices, chips.
- Body: **Public Sans** 400/600 (self-hosted WOFF2).
- Numerals tabular (`font-variant-numeric: tabular-nums`) on the live timer.
- Display sizes: `clamp(3.4rem, 7.4vw, 6rem)` headline; `clamp(3.3rem, 6.4vw, 4.9rem)` timer.

## Components

- **Dial**: SVG, r=150 ring, 24 ticks, fast arc `stroke-dasharray: 628.32 942.48` rotated 210° (=20:00 start), "now" dot rotated live.
- **Field + button**: 54px min height, 10px radius, ember button, focus ring 3px ember.
- **Chips**: display-face pill, ember fill for active plan; non-interactive (visual preview).
- **Spec list**: numbered rows (ordinal is real: features 01–05), hairline dividers, no cards.
- **Math comparison**: two rows, display-face prices, ember on the FastLocal price only.

## Motion

- One authored moment: fast arc draws in over 1.6s (`cubic-bezier(.16,1,.3,1)`), plus a 1s timer tick and moving dot.
- `prefers-reduced-motion: reduce` disables the arc animation, transitions and the tick.
- No parallax, no scroll effects, no entrance animations on sections.

## States

- Form: idle, invalid (native validation), sending (disabled buttons + status line), error (`.status.err`), success (panel replaces form; waitlist button removed).
- No hover-only affordances; focus-visible ring on all controls.

## Layout

- Desktop ≥881px: hero grid `head/form` left (1.04fr) · dial right (0.96fr).
- Mobile ≤880px: single column, order `head → form → dial` so the email field is inside the first 700px viewport.
- Container max 1180px; sections separated by full-width hairlines; no horizontal overflow at 360–390px.

## Copy rules

- No competitor names. Prices only as observed (US App Store, 2026-12-23).
- Honest pre-launch status: "It is not built yet." No invented proof or counts.
