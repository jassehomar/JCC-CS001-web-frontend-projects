# Nunu Fashion House (CS001): Style Guide

A bold, modern, editorial visual system for a Gambian fashion atelier and tailoring house. The identity pairs a **heavy uppercase sans display** for headings and the wordmark with a **clean sans body**, confident aubergine ink, a single bold rose accent, thin gold hairline rules, and uppercase letter-spaced kickers. It is deliberately fashion-forward and distinct from a soft serif look.

## Layout

- Container max-width: 1200px
- Container padding: 0 24px (1.5rem)
- Section vertical rhythm: 4rem top and bottom
- Grids collapse to a single column at 768px

## Colors

### Primary

- **Aubergine / Plum (ink)**: #3B1F35, headings, primary text, footer background

### Accent

- **Magenta / Rose**: #B4326E, buttons, kickers, links, active nav
- **Rose Dark**: #8E2456 (hover state)
- **Gold detail**: #C9A227, thin hairline rules and dividers ONLY, never fills or buttons

### Neutral

- **Blush / Cream**: #F8EFEA (page background)
- **Mauve (muted)**: #8A7683 (secondary text)
- **Border**: #EBDCD6
- **White**: #FFFFFF (cards)

> Keep the rose as the single loud voice. The gold is a whisper: reserve it for 1px/2px rules and hairline dividers so it stays a "detail", not a second accent.

## Typography

The signature move of this brand is the **heavy uppercase display**. Headings and the wordmark are set in **Syne** (a distinctive grotesque), uppercase, with wide letter-spacing on the logo, paired with **Hanken Grotesk** for body copy.

### Fonts

- Display (headings + wordmark): **Syne**, uppercase, weights 700–800
- Body: **Hanken Grotesk**, weights 400–600
- Both are **self-hosted woff2** in `fonts/` and declared via `@font-face` as variable fonts. No CDN, no Google Fonts request. System sans stacks (`'Helvetica Neue', Arial, sans-serif`) are the fallback.
- Weights: 400 (body), 600 (labels), 700–800 (headings, wordmark, buttons)

### Wordmark

- Uppercase, weight 700, `letter-spacing: 0.25em` on "NUNU"; the "Fashion House" sub-label smaller and lighter

### Body Copy

- Font size: 16px
- Line height: 1.7
- Colour: Aubergine for primary, Mauve for secondary

### Headings

- All headings uppercase, weight 700, tight line-height (~1.1)
- H1: 3.4rem (hero) / 2.8rem (page header)
- H2: 2.2rem
- H3: 1.3rem
- H4: 1.1rem
- Letter-spacing: 0.02em to 0.06em on large headings to feel editorial

### Kicker / Label

- Uppercase, 0.75rem, `letter-spacing: 0.25em`, weight 700, rose

## Spacing

- XS: 0.5rem (8px)
- SM: 1rem (16px)
- MD: 1.5rem (24px)
- LG: 2.5rem (40px)
- XL: 4rem (64px)

## Components

### Buttons

- Padding: 0.85rem 2.5rem
- Border radius: 4px
- Uppercase, 0.8rem, `letter-spacing: 0.15em`, weight 700

### Primary Button

- Background: #B4326E
- Text: #FFFFFF
- Hover background: #8E2456

### Outline Button

- Transparent with aubergine border; fills aubergine on hover

### Light Button (on dark imagery)

- Transparent with translucent cream border; fills cream on hover

### Cards

- Background: #FFFFFF
- Border: 1px solid #EBDCD6
- Border radius: 4px
- Hover: `translateY(-6px)` + shadow `0 20px 50px rgba(59,31,53,0.18)` + rose border

### Rule Accent

- 60px x 2px rose bar used under headings; optional 1px gold hairline for dividers between sections

### Transitions

- Default: all 0.35s ease
- Image zoom on hover: `transform: scale(1.06)`
- Figcaptions fade in on hover over lookbook images
