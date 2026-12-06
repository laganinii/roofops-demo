# RoofOps demo page — design system

A short public page so people can see RoofOps. It is not a sales funnel.
Direction comes from the RoofOps app itself (orange, light surfaces, white cards)
and from Basecamp’s plain-spoken “white sheet on tinted paper” idea. The page
does not copy Basecamp’s brand, type or layout.

## Colour

| Token | Value | Role |
| --- | --- | --- |
| `--canvas` | `#F3EFE9` | Page background, warm paper |
| `--ink` | `#1C1917` | Headings and body text |
| `--muted` | `#5E574F` | Supporting lines, captions, footer |
| `--accent` | `#F66D20` | Taken from the app’s featured-job orange. Links, status, focus ring companion |
| `--accent-ink` | `#FFFFFF` | Text on accent |
| `--surface` | `#FFFFFF` | Cards if needed |
| `--line` | `#E4DDD4` | Hairline rules |
| `--bezel` | `#1C1917` | Phone frame |

Text contrast on `--canvas` is above 4.5:1 for `--ink` and `--muted`.

## Typography

- Family: **IBM Plex Sans** (400, 500, 600), with `ui-sans-serif, system-ui, sans-serif` as fallback. One family only, to feel like a tool rather than a marketing site.
- Body: 17px / 1.5, measure about 40–60 characters in the hero.
- Pitch (h1 is the product name): `clamp(40px, 7vw, 72px)`, weight 600, line-height 1.05, slight negative tracking.
- Captions: 14px / 1.4, muted.
- Status line: 16–17px, accent colour, weight 500.

## Spacing and shape

- 8-based scale: 8, 16, 24, 32, 48, 64, 96.
- Content width: 1120px. Side padding 20–32px.
- Phone bezel radius 28px, screenshot radius 22px. One soft shadow: `0 24px 48px rgba(28, 25, 23, 0.12)`.
- Focus: 2px ink outline, 3px offset.

## Components

- Header: official RoofOps icon + name, one GitHub text link.
- Hero: name, one-line pitch, one honest status line, no buttons except the GitHub link.
- Screens: five real app screenshots in phone frames, with short captions. Horizontal snap-scroll on small screens, a single row from about 960px.
- Footer: status repeated, GitHub link. No pricing, badges, testimonials or counters.

## Imagery

- Official app icon from the RoofOps iOS / web icon set.
- Screenshots from `/workspace/roofops-appstore/screenshots/` (6.9" App Store set, 20 Oct 2026), signed in as the demo account with labelled sample data. Never invent screens.
