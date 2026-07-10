# Kairaba Properties (CS001): Style Guide

A premium, corporate visual system for a Gambian estate agency. The identity pairs a **refined grotesque display** (Schibsted Grotesk) for headings with a **calm humanist sans body** (IBM Plex Sans). Deep navy ink carries trust, a single brass/gold accent adds restrained luxury, and a warm sand background keeps it calm and approachable. Headings are **sentence case**, never bold-uppercase, and never serif.

## Layout

- Container max-width: 1200px
- Container padding: 0 24px (1.5rem)
- Section vertical rhythm: 4rem top and bottom
- Grids collapse to a single column at 768px

## Colors

### Primary

- **Navy Ink**: #12263A (headings, primary text, footer)

### Accent

- **Brass**: #C2A050
- **Brass Dark**: #A5863B (hover state)

### Neutral

- **Warm Sand**: #F4EFE7 (page background)
- **Slate**: #5B6B7B (secondary text)
- **Border**: #E2DACE
- **White**: #FFFFFF (cards)

## Typography

The signature move of this brand is **sentence-case grotesque headings** over a **calm humanist body**. The two families are close in tone, so the page reads as one calm, corporate voice rather than a loud display/body contrast.

### Fonts

- Display (headings + wordmark): **Schibsted Grotesk**, sentence case, weights 600–700
- Body: **IBM Plex Sans**, weights 400–600
- Both are **self-hosted woff2** in `fonts/` and declared via `@font-face` as variable fonts. No CDN, no Google Fonts request. System sans stacks (`'Helvetica Neue', Arial, sans-serif`) are the fallback.
- Weights: 400 (body), 500 (nav, labels), 600 (headings, kickers, buttons), 700 (hero, prices, wordmark)

### Body Copy

- Font size: 16px
- Line height: 1.7
- Colour: Navy for primary, Slate for secondary

### Headings

- H1: 3.4rem (hero) / 2.8rem (page header)
- H2: 2.2rem
- H3: 1.35rem
- H4: 1.1rem
- Keep headings **sentence case** (not ALL CAPS), with slightly tightened letter-spacing for the display sizes

### Kicker / Label

- Uppercase, 0.75rem, `letter-spacing: 0.22em`, weight 600, brass

## Spacing

- XS: 0.5rem (8px)
- SM: 1rem (16px)
- MD: 1.5rem (24px)
- LG: 2.5rem (40px)
- XL: 4rem (64px)

## Components

### Buttons

- Padding: 0.85rem 2rem
- Border radius: 4px (soft, corporate)
- Sentence case or small-caps label, 0.9rem, weight 600
- Every `<button>` has a `type` attribute

### Primary Button

- Background: #C2A050
- Text: #12263A (navy on brass reads premium)
- Hover background: #A5863B

### Outline Button

- Transparent with navy border; fills navy (white text) on hover

### Light Button (on dark hero imagery)

- Transparent with translucent white border; fills white (navy text) on hover

### Cards

- Background: #FFFFFF
- Border: 1px solid #E2DACE
- Border radius: 8px
- Hover: `translateY(-6px)` + shadow `0 18px 40px rgba(18,38,58,0.15)` + brass border

### Listing Card

- White card with a photo slot on top and details below
- **Price** in brass, prominent (weight 600)
- **For Sale / For Rent** tag as a small pill (navy or brass background)
- **Specs row** (beds / baths / size) in slate with inline SVG icons coloured via `currentColor`

### Rule Accent

- 60px x 2px brass bar used under headings and kickers

### Transitions

- Default: all 0.3s ease
- Image zoom on hover: `transform: scale(1.05)`
- Card lift on hover with a soft navy-tinted shadow
