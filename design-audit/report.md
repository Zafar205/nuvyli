# Nuvyli Design Tokens Audit

Audit date: 2026-08-09  
Audited source: local Next.js project, rendered at `1440 × 1000` desktop and `390 × 844` mobile viewports.

## Token sources found

- `app/globals.css` — active visual system; no `:root` custom-property token set is currently defined.
- `app/page.tsx` — inline product-swatch colors.
- `public/*.svg` — starter SVG asset colors.
- `app/_sites-preview/*` — unused starter loading-preview palette. It is not imported by the active page.
- No `tailwind.config.js`, `tailwind.config.ts`, `design-tokens.json`, `theme.ts`, or color-constants file was found.

## Colors

### Active brand and primary UI

| Apparent purpose | Values |
| --- | --- |
| Primary orange / CTA / announcement bar / selected states | `#f17529` |
| Secondary warm orange / icon highlight | `#ef732b` |
| Light orange eyebrow / dark-section accent | `#f2a368` |
| Rating gold | `#edac26` |
| Main ink / active text / button border | `#171817` |
| Dark green surface / footer | `#26332d`, `#1d2520` |
| Off-white page base | `#fffdfa` |
| White | `#fff` |

### Active background, surface, and product-swatch colors

| Apparent purpose | Values |
| --- | --- |
| Hero / soft neutral surface | `#f5f6f1`, `#f5f2ea`, `#f3efe7`, `#f3eee3`, `#f4f4ed`, `#f2f0e7`, `#f9f8f1`, `#f8f6ef`, `#f7f4ed`, `#f6f4ed`, `#eef1e9`, `#ecece7`, `#eadfcf` |
| Green / pale-green decorative surfaces | `#e4e7db`, `#e2e7df`, `#dfe4dc`, `#d8e2da`, `#d5d9d3`, `#d2dfd8`, `#d3e0db`, `#d7ddd0`, `#d8e5e4`, `#dddfd5`, `#b7c2b5`, `#aebcae`, `#a4b1a1` |
| Warm / tan decorative surfaces | `#f0e3ca`, `#e9d8c4`, `#e7d7c5`, `#e6ddd2`, `#ece0c9`, `#f3d9a5`, `#e3dce1`, `#e9d8c4`, `#e7d7c5`, `#d6b77f`, `#c89361`, `#c0a8b7`, `#b88855` |
| Product package / hardware neutrals | `#f9f8f1`, `#f7f4ed`, `#eadfcf`, `#e7e4dc`, `#f2f0e7`, `#f4f4ed`, `#ecece7`, `#bdc0b7`, `#aeb3aa`, `#252a27`, `#222` |
| Translucent white gradient stop | `#fff9` |

### Active text, border, and muted UI colors

| Apparent purpose | Values |
| --- | --- |
| Body / supporting dark text | `#444`, `#4d4d48`, `#555` |
| Muted text | `#666`, `#676762`, `#696963`, `#73736e`, `#777`, `#999`, `#919991`, `#aab2aa`, `#b5bdb6`, `#bec5bd` |
| Dark-section supporting text and dividers | `#d5d9d3`, `#667069`, `#89918a` |
| Light borders and rules | `#e9e6df`, `#e6e4df`, `#e4e3df`, `#e2e0dc`, `#e0ddd5`, `#ddd8d1`, `#dcd8d1`, `#ccc8c0`, `#cccac0` |
| Carousel inactive dot | `#aaa` |
| Shadow colors with alpha | `#5d625429`, `#686a6550` |

### Non-active starter/test/SVG colors retained in the repository

These values are present in source but are not used by the rendered Nuvyli page.

| Source | Values |
| --- | --- |
| `app/_sites-preview/preview.css` | `#fbfaf8`, `#18181b`, `#e7e4df`, `#ffffff`, `#ece9e5`, `#dedbd6`, `#77736e`, `#666663`, `rgb(251 250 248 / 0.92)`, `rgb(251 250 248 / 0)`, `rgb(255 255 255 / 0.94)`, `rgb(255 255 255 / 0.72)`, `rgb(255 255 255 / 0.97)`, `rgb(24 24 27 / 0.025)`, `rgb(24 24 27 / 0.035)`, `rgb(24 24 27 / 0.09)` |
| `app/_sites-preview/SkeletonPreview.tsx` | `#eceae7`, `#f9f8f6` |
| `public/favicon.svg` | `#68C4FF`, `#0C79D8`, `#2E9EFF` |
| `public/file.svg`, `public/globe.svg`, `public/window.svg` | `#666`, `#fff` |
| `tests/rendered-html.test.mjs` | `#020617`, `#eceae7`, `#f9f8f6` |

No HSL/HSLA values were found. No `rgba()` values were found; the RGB values above use CSS Color 4 space-separated syntax.

## Typography

| Role | Family stack | Weight |
| --- | --- | --- |
| Default body/UI copy | `Arial, Helvetica, sans-serif` | Browser default/normal; `bold` for navigation, CTAs, strong text, and labels |
| Brand mark and display headings | `Georgia, serif` | `normal` for headings; browser default/bold where `strong`/heading semantics apply |
| Product micro-label | `Arial` | `normal` at `8px` |
| Unused starter preview | `var(--font-geist-sans), Arial, Helvetica, sans-serif` | Not rendered |

There are no active `next/font/google` or `next/font/local` imports. The earlier Geist setup has been removed from `app/layout.tsx`, so no exact hosted font weight files are loaded by the live page.

## Shape and elevation

### Border radius values

| Component / treatment | Values |
| --- | --- |
| Search field / package kit | `3px` |
| Product-art cap | `4px 4px 0 0` |
| Serum bottles | `8px 8px 13px 13px` |
| Main product bottle | `9px 9px 16px 16px` |
| Bag count / small dots / selected-dot pill | `10px`, `50%`, `999px` |
| Wash bottle | `10px 10px 30px 30px` |
| Dropper | `50px` |
| Serum-drop organic shape | `70% 55% 70% 60%` |
| Category card media | `80px 80px 3px 3px` |

### Shadows

- Product artwork: `12px 13px 16px #5d625429`
- Hero dropper: `0 10px 22px #686a6550`

## Spacing scale and layout

The project uses direct CSS values instead of a formal spacing token scale. Repeated major values are:

| Usage | Values |
| --- | --- |
| Main section padding | `88px 7%` desktop; `62px 7%` mobile |
| Hero copy padding | `178px 5% 50px 7%` desktop; `125px 8%` mobile |
| Routine section padding | `90px 7%` desktop; `65px 7%` mobile |
| Footer padding | `64px 7% 28px` |
| Ingredient carousel padding | `82px 2.4% 58px` |
| Header padding | `0 2.4%` desktop; `0 4%` at medium widths |
| Grid/card gaps | `12px`, `15px`, `20px`, `21px`, `23px`, `25px`, `28px`, `30px`, `35px`, `50px`, `80px`, `100px` |
| Control padding | `2px 6px`, `5px 8px`, `10px 13px`, `11px`, `14px 8px`, `16px 26px`, `18px 0`, `19px 0`, `20px` |

## Screenshots

All files are in `/Users/muhammadzafar/Desktop/Nuvyli/design-audit/`.

- `desktop-full.png` — homepage, 1440px-wide desktop, full page
- `mobile-full.png` — homepage, 390px-wide mobile, full page
- `hero-crop.png` — desktop hero section
- `product-grid-crop.png` — desktop best-sellers product-grid section
- `footer-crop.png` — desktop footer
