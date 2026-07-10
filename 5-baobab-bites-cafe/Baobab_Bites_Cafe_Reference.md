<style>
    h4 {
        margin-top: 1.75rem;
    }
</style>
<div style="display: flex; justify-content: space-between; align-items: baseline;">
    <img src="../../../../../public/images/logo.png" height="25px">
    <h2 style="text-align: left; text-decoration: none; background: none; border-radius: 0; border: none; box-shadow: none; color: #4B5563; font-size: 18px; font-weight: 500; padding-left: 0; margin-top: 10px; text-transform: uppercase">JCC CS001: Fundamentals of Computer Science</h2>
</div>

<h2 style="text-align: center; margin-bottom: 30px;">Instructor Reference: Baobab Bites Café (HTML + CSS)</h2>

This is a fully-styled sample website demonstrating HTML and CSS best practices for the CS001 final project. The brief: a warm, cosy, appetising website for a neighbourhood Gambian café serving breakfast, lunch, coffee, fresh juices, and daily bakes. No JavaScript.

---

## Project Overview

**Business:** Baobab Bites Café, a warm neighbourhood café on the Senegambia strip, Kololi, The Gambia
**Concept:** Gambian home cooking and café favourites: breakfasts, lunch and mains, coffee and attaya, fresh juices and smoothies, and bakes made from local produce.
**Owner:** Fatou Jallow (owner and head of the kitchen)
**Pages:** 4 (Home, Menu, Gallery, Contact); the café story and team are folded into the Home page
**Styling:** Full CSS with CSS variables, Flexbox, Grid, responsive design, hover effects, and a staggered CSS-only hero reveal
**Mood:** Warm, spiced, hand-made, editorial: a chunky Bitter slab display over a friendly Nunito Sans body, deep cocoa-brown ink with a single persimmon (terracotta) accent on a cream canvas
**Media:** Placeholder JPEG photos for photo slots; inline SVG (no CDN) for all UI icons

---

## Folder Structure

```
5-baobab-bites-cafe/
├── index.html          (Home: split hero, story, today's board, team, testimonials)
├── menu.html           (Services: the café menu, five categories + Dalasi prices)
├── gallery.html        (Gallery: 8-image flexbox portfolio)
├── contact.html        (Contact: booking form + café info + FAQ)
├── css/
│   └── styles.css
├── fonts/              (self-hosted woff2: Bitter + Nunito Sans)
├── images/             (placeholder JPEG photos + README manifest)
│   ├── hero-cafe.jpg
│   ├── page-banner.jpg
│   ├── story-cafe.jpg
│   ├── dish-*.jpg / drink-*.jpg / pastry-*.jpg
│   ├── owner-fatou.jpg / team-*.jpg
│   ├── menu-hero.jpg
│   ├── gallery-1..8.jpg
│   └── README.md
├── style-guide.md
├── Baobab_Bites_Cafe_Reference.md
└── starter/            (unstyled skeleton for students)
```

*A `designs/` folder of reference screenshots will be added once the café's real photos are in place. UI icons (coffee, leaf, clock, phone, mail, whatsapp, croissant, etc.) are inline SVG inside the HTML, not image files.*

---

## Color Palette (Warm / Spiced / Appetising)

Cocoa-brown and persimmon on cream is a warm, hand-made café pairing: the deep cocoa ink reads as roasted and grounded, a single persimmon (terracotta) accent feels appetising and lively, and the cream canvas keeps everything cosy. It is deliberately warm and editorial rather than slick or corporate.

| Color | Hex Code | Usage |
|-------|----------|-------|
| Cocoa Ink | `#40291F` | Headings, primary text, dark panels (hero, testimonials, CTA) |
| Ink Deep | `#2E1B12` | Footer base, gradient overlays |
| Persimmon | `#D9603F` | Accent: primary button, kicker eyebrows, price tags, ribbon, hover borders |
| Persimmon Dark | `#BC4A2B` | Button hover, kicker text, price text |
| Persimmon Bright | `#F0855C` | Accents on dark cocoa panels |
| Cream | `#FBF3E8` | Page background |
| Cream Deep | `#F3E6D3` | Alternating section background |
| Taupe | `#79654F` | Secondary / muted text |
| Border | `#E9DAC5` | Card borders, dividers |
| White | `#FFFFFF` | Cards, content surfaces |

> Keep the persimmon as the single accent. It carries the price tags, the primary CTA, the ribbon, and the kicker eyebrows, and nothing competes with it. Cocoa-brown does the structural work; persimmon does the appetising highlighting.

---

## Typography

The signature move of this brand is a **chunky slab-serif display** over a **friendly humanist sans**, which reads warmer and more hand-made than a refined editorial serif. Headings and the wordmark are set in **Bitter** (a warm slab serif); body copy is **Nunito Sans**. Both are **self-hosted woff2** in `fonts/` (no CDN, no Google Fonts request), declared with `@font-face` as variable fonts, so one file per family covers the whole weight range.

```css
@font-face {
    font-family: 'Bitter';
    src: url('../fonts/bitter.woff2') format('woff2');
    font-weight: 400 700;
    font-display: swap;
}
:root {
    --font-display: 'Bitter', Georgia, 'Times New Roman', serif;
    --font-body: 'Nunito Sans', 'Helvetica Neue', Arial, sans-serif;
}
```

- Display (headings + wordmark): Bitter, weight 700, tightened letter-spacing on large sizes. In the hero, the accent phrase is **underlined in persimmon** rather than recoloured, so it stays high-contrast on the dark panel.
- Body: Nunito Sans, 16px, line-height 1.7
- Kicker / eyebrow: a small pill, uppercase, 0.7rem, `letter-spacing: 0.16em`, weight 800, persimmon on a tinted persimmon background

---

## CSS Features Demonstrated

### CSS Variables
```css
:root {
    --color-ink: #40291F;
    --color-accent: #D9603F;
    --color-cream: #FBF3E8;
    --space-lg: 2.5rem;
    --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
```

### Flexbox (Split hero, header, ribbon, price rows, gallery, buttons)
```css
.hero { display: grid; grid-template-columns: 1.02fr 0.98fr; }
.hero__panel { display: flex; flex-direction: column; justify-content: center; }

.gallery { display: flex; flex-wrap: wrap; gap: var(--space-sm); }
.gallery figure { flex: 1 1 320px; }
```

### CSS Grid (Today's board, numbered steps, team, menu rows, contact)
```css
.board-layout {
    display: grid;
    grid-template-columns: 1.15fr 1fr;
    gap: var(--space-lg);
}

.steps { display: grid; grid-template-columns: repeat(3, 1fr); }
```

### Responsive Design
```css
@media (max-width: 768px) {
    .hero { grid-template-columns: 1fr; }
    .hero__media { order: -1; }            /* photo on top when stacked */

    .story,
    .contact-grid { grid-template-columns: 1fr; }
    .steps,
    .board-layout { grid-template-columns: 1fr; }
}
```

### Hover Effects, Transitions & a CSS-only Hero Reveal
```css
.dish-card:hover { transform: translateY(-6px); box-shadow: var(--shadow-hover); }
.gallery figure:hover figcaption { opacity: 1; }

.reveal { animation: reveal-up 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
@keyframes reveal-up { to { opacity: 1; transform: translateY(0); } }
```

---

## HTML Features Demonstrated

### Semantic Structure
- `<header>` with **sticky** navigation
- `<nav>` with proper `ul > li > a` structure and an `.active` class on the current page
- `<main>` for primary content
- `<section>` for content grouping
- `<article>` for dish cards, offering steps, and team cards
- `<figure>` / `<figcaption>` for the gallery
- `<blockquote>` / `<cite>` for testimonials
- `<footer>` with a brand block plus Explore and Opening Hours columns

### Forms (contact.html)
- Text, email, tel, number, and date inputs
- `<select>` dropdown for the **reason for enquiry** (Table booking / Catering enquiry / Feedback / Other)
- A **party size** number input and a **preferred date** date input
- `<textarea>` for the message
- **Every** input paired with a `<label>` via `for`/`id`
- Submit and reset buttons; **every `<button>` has a `type` attribute**

### Links
- Internal navigation across all 4 pages on every page
- External links with `target="_blank"` and `rel="noopener"` (WhatsApp, Instagram, Facebook)
- `tel:` and `mailto:` links

### Inline SVG Icons (no CDN, no emoji)
- Lucide/Feather-style icons hand-written inline and coloured with `currentColor`
- Used for the coffee-cup logo mark, menu category headers, dish price tags, and contact rows
```html
<span class="menu-category__icon">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
       stroke-linecap="round" stroke-linejoin="round">
    <path d="M17 8h1a4 4 0 1 1 0 8h-1"/>
    <path d="M3 8h14v9a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4Z"/>
    <line x1="6" y1="2" x2="6" y2="4"/><line x1="10" y1="2" x2="10" y2="4"/><line x1="14" y1="2" x2="14" y2="4"/>
  </svg>
</span>
```

---

## Page Breakdown

### index.html (Home)
- **Split hero**: a solid cocoa panel (amber-pill kicker, oversized slab H1 with a persimmon-underlined phrase, lead, dual CTA, staggered CSS reveal) beside a framed café photo with a floating "Open now" chip
- A persimmon **menu ribbon** listing signature items and Dalasi prices with dot separators
- **Our Story** (the folded "About"): a photo overlapping a warm panel with an "est. 2019" round stamp, an editorial intro to Fatou Jallow, an inline dotted promise list, and her signature line
- **Today's board**: one large feature dish (Benachin, D250) beside a priced "Also on today" list panel (Yassa D300, Akara D150, Baobab Smoothie D120)
- **What we serve**: three numbered editorial columns: 01 Breakfast / 02 Coffee & Juices / 03 Fresh Bakes
- **Testimonials**: two clean cards on a cocoa band, each with a persimmon star row and an initials avatar (`<blockquote>` + `<cite>`)
- **Meet the team**: three circular-portrait cards (Fatou Jallow, Musa Camara, Aji Sowe)
- **CTA band**: a solid cocoa band with a warm radial glow

### menu.html (Services)
- Page-header banner (cocoa duotone, left-aligned) with one `<h1>`
- A menu banner image and intro
- Five menu categories, each an icon header plus a list of price rows with a name, description, and **Dalasi price**: Breakfast, Lunch & Mains, Coffee & Attaya, Fresh Juices & Smoothies, and Bakes & Cakes (Popular / Vegetarian / Seasonal tags where relevant)
- A dashed "Ask about today's specials" note
- "Three to Try": three dish cards for first-time visitors (tamarind, attaya, croissant)
- CTA band

### gallery.html (Gallery)
- Page-header banner with one `<h1>`
- An 8-image **flexbox** gallery using `<figure>` / `<figcaption>` with a category label + name that fade in on hover
- CTA band

### contact.html (Contact)
- Page-header banner with one `<h1>`
- Two-column layout: booking/enquiry form + cocoa café-info panel
- Full form (name, phone, email, reason select, party size number, preferred date, message, submit + reset)
- Café contact info **outside** the form (address, phone, WhatsApp, email, hours) with inline SVG icons, plus a social row
- Four-card FAQ grid (bookings, catering, vegetarian, delivery)

---

## Key CSS Classes

| Class | Purpose |
|-------|---------|
| `.container` | Max-width wrapper with auto margins |
| `.kicker` | Persimmon pill eyebrow, sized to its content |
| `.hero` / `.hero__panel` / `.hero__media` | Split hero: cocoa text panel + framed photo |
| `.hero__chip` | Floating "open now" chip on the hero photo |
| `.ribbon` | Persimmon band of menu items + Dalasi prices |
| `.page-header` | Inner-page cocoa duotone banner, left-aligned |
| `.story` / `.story__stamp` | Overlapping story photo + round "est." stamp |
| `.board-layout` / `.dish-feature` / `.board` | Asymmetric "today's board": feature dish + priced list |
| `.steps` / `.step__num` | Numbered editorial offering columns |
| `.team-grid` / `.team-card` | Circular-portrait team cards |
| `.quote-card` | Testimonial card with a star row + initials avatar |
| `.menu-category` / `.price-list` / `.price-row` | Menu category with priced rows |
| `.specials-note` | Dashed daily-specials callout |
| `.dish-grid` / `.dish-card` / `.price-tag` | Dish cards with an amber price pill |
| `.gallery` / `.gallery figure` | **Flexbox** image gallery with hover captions |
| `.cta-band` | Full-width solid-cocoa call-to-action |
| `.contact-grid` / `.contact-form` / `.contact-info` | Contact layout |
| `.faq-card` | FAQ item with an inline SVG icon |
| `.btn` / `.btn-primary` / `.btn-outline` / `.btn-light` / `.btn-reset` | Button variants |

---

## Gambian Context Elements

- **Dalasi (D) currency** on every menu item (coffee and juices D75–D130, breakfasts D150–D220, lunch mains D240–D350, bakes D75–D110)
- **Local places:** Kololi, Senegambia strip, Kotu, Fajara, Bakau, Bijilo
- **Gambian phone format:** +220 776 1420
- **WhatsApp** for orders and bookings (very popular in The Gambia)
- **Realistic Gambian names:** Fatou Jallow (owner), Musa Camara (head cook), Aji Sowe (baker), Ebrima Njie, Ndey Faal
- **Food and culture touches:** baobab (bui) fruit, tamarind, wonjo (bissap), attaya (the three-round tea ritual), benachin, chicken yassa, domoda, akara, tapalapa bread, superkanja, Touba coffee, farm-to-table local produce

---

## Notes for Students

This is an **instructor reference** demonstrating expected techniques. For your project:

1. You are **not** expected to match this exact complexity.
2. Get the **HTML structure** right first: semantic tags, one `<h1>` per page, proper heading order.
3. Wire **every form label** to its input with `for`/`id`, and give **every `<button>` a `type`**.
4. Add CSS progressively: start with the `:root` variables and `.container`, then layout, then polish.
5. The **cocoa + persimmon on cream, slab-over-sans** look is what makes this feel like a warm café. Keep it appetising and let whitespace and good food photos carry it.
6. This reference uses **placeholder photos** and **inline SVG icons**: no emoji, no icon-font CDN. Swap in your own photos at the end, keeping the filenames so no HTML/CSS changes are needed.
7. The prices are realistic for the Gambian café market; keep everything in Dalasi.

---

## Image Sources Suggestions

For students sourcing real images from Unsplash/Pexels (see `images/README.md` for the full per-file list):
- Search: "african food", "jollof rice", "grilled chicken", "west african breakfast"
- Search: "smoothie", "fresh juice", "iced drink", "coffee cup", "tea pouring"
- Search: "cafe interior", "cosy cafe", "coffee shop", "bakery pastries"
- Search: "croissant", "banana bread", "cafe owner", "baker"

---

*By Omar Jasseh*
*Course Instructor*

---

*JCC: Where Users Become Builders*
