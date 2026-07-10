<style>
    h4 {
        margin-top: 1.75rem;
    }
</style>
<div style="display: flex; justify-content: space-between; align-items: baseline;">
    <img src="../../../../../public/images/logo.png" height="25px">
    <h2 style="text-align: left; text-decoration: none; background: none; border-radius: 0; border: none; box-shadow: none; color: #4B5563; font-size: 18px; font-weight: 500; padding-left: 0; margin-top: 10px; text-transform: uppercase">JCC CS001: Fundamentals of Computer Science</h2>
</div>

<h2 style="text-align: center; margin-bottom: 30px;">Instructor Reference: Nunu Fashion House (HTML + CSS)</h2>

This is a fully-styled sample website demonstrating HTML and CSS best practices for the CS001 final project. The brief: a bold, editorial, fashion-forward website for a contemporary Gambian fashion atelier and tailoring house. No JavaScript.

---

## Project Overview

**Business:** Nunu Fashion House, Contemporary Fashion Atelier & Tailoring House, Kairaba Avenue, Serekunda, The Gambia
**Concept:** A modern Gambian atelier blending Ankara / wax-print heritage with modern ready-to-wear, made-to-measure tailoring, and bridal.
**Founder:** Isatou "Nunu" Njie
**Pages:** 4 (Home, Collections, Gallery, Contact); the atelier "About" story and stats are folded into the Home page
**Styling:** Full CSS with CSS variables, Flexbox, Grid, responsive design, hover effects, and a CSS-only marquee
**Mood:** Bold, modern, editorial: heavy uppercase display headings paired with a clean sans body
**Media:** Real royalty-free JPEG photos for photo slots; inline SVG (no CDN) for all UI icons

---

## Folder Structure

```
3-nunu-fashion-house/
├── index.html          (Home: includes folded atelier story + stats)
├── collections.html    (Services: ready-to-wear + tailoring + Dalasi pricing)
├── gallery.html        (Gallery: 8-image flexbox lookbook)
├── contact.html        (Contact: appointment enquiry form)
├── css/
│   └── styles.css
├── fonts/              (self-hosted woff2: Syne + Hanken Grotesk)
├── images/             (real JPEG photos + README manifest)
│   ├── hero-model.jpg
│   ├── page-banner.jpg
│   ├── cta-atelier.jpg
│   ├── collection-*.jpg / rtw-*.jpg
│   ├── lookbook-1..8.jpg
│   ├── founder-nunu.jpg / atelier-story.jpg
│   ├── map.jpg
│   └── README.md
├── designs/            (desktop + mobile reference screenshots)
├── style-guide.md
├── Nunu_Fashion_House_Reference.md
└── starter/            (unstyled skeleton for students)
```

*UI icons (scissors, arrow, map-pin, phone, mail, clock, instagram, whatsapp, etc.) are inline SVG inside the HTML, not image files.*

---

## Color Palette (Bold / Editorial Atelier)

| Color | Hex Code | Usage |
|-------|----------|-------|
| Aubergine / Plum | `#3B1F35` | Headings, primary text, dark panels |
| Aubergine Deep | `#2A1526` | Footer, overlays |
| Magenta / Rose | `#B4326E` | Accent: buttons, kickers, links, active nav |
| Rose Dark | `#8E2456` | Primary button hover |
| Gold | `#C9A227` | Hairline rules and section numerals only |
| Blush / Cream | `#F8EFEA` | Page background, light text on dark |
| Mauve | `#8A7683` | Secondary / muted text |
| Border | `#EBDCD6` | Card borders, dividers |
| White | `#FFFFFF` | Cards, content surfaces |

---

## Typography

The signature move of this brand is the **heavy uppercase display**. Headings and the wordmark are set in **Syne** (a distinctive grotesque), uppercase, paired with **Hanken Grotesk** for body copy. Both are **self-hosted woff2** in `fonts/` (no CDN, no Google Fonts request), declared with `@font-face` as variable fonts.

```css
@font-face {
    font-family: 'Syne';
    src: url('../fonts/syne.woff2') format('woff2');
    font-weight: 400 800;
    font-display: swap;
}
:root {
    --font-display: 'Syne', 'Helvetica Neue', Arial, sans-serif;
    --font-body: 'Hanken Grotesk', 'Helvetica Neue', Arial, sans-serif;
}
```

- Display (headings + wordmark): Syne, uppercase, weight 700–800
- Body: Hanken Grotesk, 16px, line-height 1.7
- Kicker / label: uppercase, 0.72rem, `letter-spacing: 0.28em`, rose

---

## CSS Features Demonstrated

### CSS Variables
```css
:root {
    --color-ink: #3B1F35;
    --color-accent: #B4326E;
    --color-gold: #C9A227;
    --space-lg: 2.5rem;
    --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}
```

### Flexbox (Header, stats, lookbook, buttons)
```css
.header-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.lookbook {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-sm);
}
.lookbook figure { flex: 1 1 300px; }
```

### CSS Grid (Collection cards, price list, contact)
```css
.cards-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-md);
}
```

### Responsive Design
```css
@media (max-width: 768px) {
    .split,
    .service-row,
    .contact-grid { grid-template-columns: 1fr; }

    .cards-grid,
    .quotes,
    .faq-grid,
    .form-row { grid-template-columns: 1fr; }
}
```

### Hover Effects, Transitions & a CSS-only Marquee
```css
.collection-card:hover img { transform: scale(1.07); }
.lookbook figure:hover figcaption { opacity: 1; }

.marquee__track { animation: marquee 26s linear infinite; }
@keyframes marquee { to { transform: translateX(-50%); } }
```

---

## HTML Features Demonstrated

### Semantic Structure
- `<header>` with **sticky** navigation
- `<nav>` with proper `ul > li > a` structure and an `.active` class on the current page
- `<main>` for primary content
- `<section>` for content grouping
- `<figure>` / `<figcaption>` for lookbook and collection images
- `<footer>` with four columns
- `<article>`, `<blockquote>`, `<cite>` used semantically

### Forms (contact.html)
- Text, email, tel inputs
- `<select>` dropdown for service type (Ready-to-wear / Bespoke tailoring / Bridal / Alterations)
- `date` input for preferred date
- `<textarea>` for the message
- **Every** input paired with a `<label>` via `for`/`id`
- Submit and reset buttons; **every `<button>` has a `type` attribute**

### Links
- Internal navigation across all 4 pages on every page
- External links with `target="_blank"` and `rel="noopener"` (Instagram, WhatsApp, Google Maps)
- `tel:` and `mailto:` links

### Inline SVG Icons (no CDN, no emoji)
- Lucide/Feather-style icons hand-written inline and coloured with `currentColor`
- Used for buttons, footer social links, and contact rows
```html
<span class="icon">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
       stroke-linecap="round" stroke-linejoin="round">
    <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
    <circle cx="12" cy="10" r="3"/>
  </svg>
</span>
```

---

## Page Breakdown

### index.html (Home)
- Full-bleed hero with an aubergine gradient overlay, gold kicker, oversized uppercase H1 (with an outline "stroke" word), dual CTA, and a staggered CSS reveal on load
- A CSS-only marquee ticker (New Season / Ankara / Bespoke / Bridal / Aso-Ebi)
- Atelier story (the folded "About"): a two-column split with a photo, a tag badge, and a three-up stats row
- Featured collections: three tall image cards with hover zoom (Ankara / Bridal / Bespoke)
- Made-to-measure highlight: a reversed split selling the bespoke promise
- Two testimonials using `<blockquote>` + `<cite>`
- CTA band over imagery

### collections.html (Services)
- Page-header banner with one `<h1>`
- Ready-to-wear showcase: three collection cards (Ankara Edit / Aso-Ebi Edit / Modern Edit)
- Ready-to-wear price list: four pieces with Dalasi prices (D1,800 / D3,200 / D2,400 / D4,500)
- Bespoke & Tailoring: two detailed service rows: Bespoke Outfit (from D3,500) and Bridal Gown (from D25,000)
- CTA band

### gallery.html (Lookbook)
- Page-header banner with one `<h1>`
- An 8-image **flexbox** lookbook using `<figure>` / `<figcaption>` with a category label + name that fade in on hover
- CTA band

### contact.html (Contact)
- Page-header banner with one `<h1>`
- Two-column layout: booking form + aubergine studio-info panel
- Full booking form (name, email, phone, service select, date, message, submit + reset)
- Boutique contact info **outside** the form (address, phone, WhatsApp, email, hours) with inline SVG icons
- Map placeholder with an external Google Maps link
- Four-card FAQ grid

---

## Key CSS Classes

| Class | Purpose |
|-------|---------|
| `.container` | Max-width wrapper with auto margins |
| `.kicker` | Uppercase letter-spaced rose label with a gold tick |
| `.numeral` | Gold section number (01, 02, …) |
| `.hero` | Full-bleed hero with image + overlay |
| `.marquee` / `.marquee__track` | CSS-only scrolling ticker |
| `.page-header` | Inner-page banner |
| `.split` / `.split--reverse` | Two-column text/image grid |
| `.cards-grid` / `.collection-card` | Image-led collection cards with hover zoom |
| `.price-list` / `.price-row` | Dalasi price list with dotted leaders |
| `.service-row` | Alternating image + description service block |
| `.lookbook` / `.lookbook figure` | **Flexbox** image gallery with hover captions |
| `.quote-card` | Testimonial card |
| `.stats` / `.stat` | Three-up statistics row |
| `.cta-band` | Full-width call-to-action over imagery |
| `.contact-grid` / `.contact-form` / `.contact-info` | Contact layout |
| `.faq-card` | FAQ item |
| `.btn` / `.btn-primary` / `.btn-outline` / `.btn-light` / `.btn-reset` | Button variants |

---

## Gambian Context Elements

- **Dalasi (D) currency** throughout (ready-to-wear D1,800 – D4,500; bespoke from D3,500; bridal from D25,000)
- **Local places:** Kairaba Avenue, Serekunda, Fajara, Westfield, Senegambia
- **Gambian phone format:** +220 761 2200
- **WhatsApp** booking link (very popular in The Gambia)
- **Realistic Gambian names:** Isatou "Nunu" Njie, Adama Bah, Fatoumata Ceesay, Mariama Touray, Ndey Sarr, Ousman Jallow
- **Cultural touches:** Ankara and wax print, aso-ebi, naming ceremonies, Tobaski and Koriteh occasion wear

---

## Notes for Students

This is an **instructor reference** demonstrating expected techniques. For your project:

1. You are **not** expected to match this exact complexity.
2. Get the **HTML structure** right first: semantic tags, one `<h1>` per page, proper heading order.
3. Wire **every form label** to its input with `for`/`id`, and give **every `<button>` a `type`**.
4. Add CSS progressively: start with the `:root` variables and `.container`, then layout, then polish.
5. The **heavy uppercase display headings** are what make this feel like a modern fashion house. Lean into them.
6. This reference uses **placeholder photos** and **inline SVG icons**: no emoji, no icon-font CDN. Swap in your own photos at the end, keeping the filenames so no HTML/CSS changes are needed.
7. The prices are realistic for the Gambian market; keep everything in Dalasi.

---

## Image Sources Suggestions

For students sourcing real images from Unsplash/Pexels (see `images/README.md` for the full per-file list):
- Search: "african fashion", "ankara dress", "wax print"
- Search: "african bride", "occasion gown", "aso ebi"
- Search: "tailor", "dressmaker", "atelier"
- Search: "african menswear", "agbada", "fashion model portrait"

---

*By Omar Jasseh*
*Course Instructor*

---

*JCC: Where Users Become Builders*
