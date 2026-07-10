# Baobab Bites Café (CS001): Style Guide

A warm, spiced visual system for a Gambian neighbourhood café. The identity pairs a **chunky Bitter slab-serif display** for headings and the wordmark with a **friendly Nunito Sans body**, generous whitespace, a single persimmon (terracotta) accent, and a soft cream canvas grounded by deep cocoa-brown panels. Editorial, hand-made, appetising.

## Layout

- Container max-width: 1200px
- Container padding: 0 24px (1.5rem)
- Section vertical rhythm: 6rem top and bottom (4rem on mobile)
- Grids collapse to a single column at 768px

## Colors

### Primary (ink)

- **Cocoa Ink (deep brown)**: #40291F (headings, primary text, dark panels)
- **Ink Deep**: #2E1B12 (footer base, gradient overlays)

### Accent

- **Persimmon (terracotta)**: #D9603F (buttons, kicker eyebrows, price tags, active nav)
- **Persimmon Dark**: #BC4A2B (hover state, accent text on light)
- **Persimmon Bright**: #F0855C (accents on dark cocoa panels)

### Neutral

- **Cream (off-white)**: #FBF3E8 (page background)
- **Cream Deep**: #F3E6D3 (alternating section background)
- **Taupe (muted)**: #79654F (secondary text)
- **Border**: #E9DAC5
- **White**: #FFFFFF (cards)

> Keep the persimmon as the single accent. It carries the price tags, the primary CTA, the ribbon, and the kicker eyebrows, and nothing competes with it. Cocoa-brown does the structural work; persimmon does the appetising highlighting.

## Typography

The signature move of this brand is the **slab-display / sans-body pairing**, friendly and chunky rather than refined.

### Fonts

- Display (headings + wordmark): `'Bitter', Georgia, 'Times New Roman', serif`
- Body: `'Nunito Sans', 'Helvetica Neue', Arial, sans-serif`
- Weights: 700 (display headings, wordmark, kickers, labels, buttons), 400 (body)

Both **Bitter** and **Nunito Sans** are **self-hosted woff2** in `fonts/` (no CDN, no Google Fonts request), declared with `@font-face` as variable fonts, so a single file per family covers the whole 400 to 700 weight range. The serif and sans stacks are the system fallbacks.

```css
@font-face {
    font-family: 'Bitter';
    src: url('../fonts/bitter.woff2') format('woff2');
    font-weight: 400 700;
    font-display: swap;
}
@font-face {
    font-family: 'Nunito Sans';
    src: url('../fonts/nunito-sans.woff2') format('woff2');
    font-weight: 400 700;
    font-display: swap;
}
```

### Body Copy

- Font size: 16px
- Line height: 1.7
- Colour: Cocoa Ink for primary, Taupe for secondary

### Headings

- H1 (hero): `clamp(2.5rem, 4.2vw, 4.4rem)`; accent phrase underlined in persimmon
- H1 (page header): `clamp(2.2rem, 5vw, 3.6rem)`
- Section title: `clamp(1.9rem, 3.6vw, 2.7rem)`
- H3: 1.15rem to 1.35rem

### Kicker / Eyebrow

- A small **pill**: uppercase, 0.7rem, `letter-spacing: 0.16em`, weight 800, persimmon text on a tinted persimmon background, sized to its content

## Spacing

- XS: 0.5rem (8px)
- SM: 1rem (16px)
- MD: 1.5rem (24px)
- LG: 2.5rem (40px)
- XL: 4rem (64px)
- 2XL: 6rem (96px)

## Components

### Buttons

- Padding: 0.9rem 1.9rem
- Border radius: 50px (pill)
- Weight 700

### Primary Button

- Background: #D9603F (persimmon)
- Text: #FFFFFF
- Hover background: #BC4A2B

### Outline Button

- Transparent with cocoa-ink border; fills cocoa ink on hover

### Light Button (on dark panels / imagery)

- Transparent with translucent white border; fills white on hover

### Cards

- Background: #FFFFFF
- Border: 1px solid #E9DAC5
- Border radius: 20px (rounded, cosy)
- Hover: `translateY(-6px)` + shadow `0 24px 50px rgba(64,41,31,0.2)` + persimmon border

### Price Tag

- Persimmon background, white text, small rounded pill on dish photos

### Ribbon

- A persimmon band under the hero listing menu items and Dalasi prices with small dot separators

### Transitions

- Default: `all 0.3s cubic-bezier(0.4, 0, 0.2, 1)`
- Image zoom on hover: `transform: scale(1.06)`
- Figcaptions fade in on hover over gallery images
- Staggered CSS-only reveal on the hero panel content
