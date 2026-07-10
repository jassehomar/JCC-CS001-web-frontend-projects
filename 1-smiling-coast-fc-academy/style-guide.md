# Smiling Coast FC Academy (CS001) — Style Guide

Design system: **"Editorial Academy — chalk & ink."** Neutral, magazine-like,
photography-led. Colour is used sparingly; type and whitespace do the work.

## Layout

- Content max-width: 1200px (`--measure`)
- Page gutter: `clamp(1.25rem, 5vw, 4rem)` (`--gutter`)
- Section padding: `clamp(3.5rem, 8vw, 7rem)` vertical
- Primary layout tool: **Flexbox** (nav, card rows, gallery, footer)

## Colours

Colour stays under ~10% of the surface — the photography carries the vibrancy.

### Neutrals (dominant)

- **Paper** (background): `#F5F2EB`
- **Soft** (recessed bands): `#ECE8DF`
- **Ink** (text / dark surfaces): `#17150F`
- **Rule** (hairlines): `rgba(23, 21, 15, 0.14)`

### Accents (sparing)

- **Pitch Green**: `#0E5C33` — solid CTA, links, value marks
- **Gold**: `#B58A2C` — section index numerals, small marks, active-nav underline

## Typography

Distinctive, self-hosted (no CDN). Display serif + grotesque body.

- **Display**: `Fraunces` (serif) — headlines, editorial numerals, figures
- **Body / labels**: `Archivo` (grotesque) — paragraphs, uppercase kickers, buttons
- Body: 17px (`1.0625rem`), line-height 1.6
- Headline scale (fluid): hero `clamp(2.2rem, 5.2vw, 4.2rem)`, section title `clamp(1.5rem, 2.9vw, 2.35rem)`
- Eyebrows/kickers: Archivo 600, uppercase, `letter-spacing: 0.22em`
- Weights: Archivo 400/500/600/700 · Fraunces 400/500/600/900

## Spacing

- Section rhythm driven by the `clamp()` scale above
- Consistent hairline rules (`--rule`) frame and divide sections like pitch chalk lines

## Components

### Buttons

- **Solid** (`.btn-solid`): green fill, paper text, uppercase Archivo, hover lifts
- **Ghost** (`.btn-ghost`): text + animated underline, no fill
- **Line** (`.btn-line`): small uppercase link with an arrow that slides on hover

### Section header

Oversized **gold Fraunces index numeral** ("01"–"03") + uppercase Archivo kicker,
sitting on a full-width ink hairline.

### Cards & surfaces

Borderless or single hairline; whitespace-led. **No coloured edge borders.** Hover =
subtle tint / underline reveal, never a coloured stripe.

### Gallery

Simple **Flexbox** cards (`display: flex; flex-wrap: wrap; gap`), uniform image
height via `object-fit: cover`.

### Motion

Quiet: `transition` on hover for links, buttons, and images (0.25–0.6s ease). No JS.
