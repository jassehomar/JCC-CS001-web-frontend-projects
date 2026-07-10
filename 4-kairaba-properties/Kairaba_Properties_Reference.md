<style>
    h4 {
        margin-top: 1.75rem;
    }
</style>
<div style="display: flex; justify-content: space-between; align-items: baseline;">
    <img src="../../../../../public/images/logo.png" height="25px">
    <h2 style="text-align: left; text-decoration: none; background: none; border-radius: 0; border: none; box-shadow: none; color: #4B5563; font-size: 18px; font-weight: 500; padding-left: 0; margin-top: 10px; text-transform: uppercase">JCC CS001: Fundamentals of Computer Science</h2>
</div>

<h2 style="text-align: center; margin-bottom: 30px;">Instructor Reference: Kairaba Properties (HTML + CSS)</h2>

This is a fully-styled sample website demonstrating HTML and CSS best practices for the CS001 final project. The brief: a premium, trustworthy, corporate-clean website for an established Gambian estate agency handling sales, rentals, property management, and land. No JavaScript.

---

## Project Overview

**Business:** Kairaba Properties, Real Estate Agency, Kairaba Avenue, Fajara, The Gambia
**Concept:** A trusted, family-run estate agency serving the Kombo coast: property sales, rentals, and full property management, plus land and plots.
**Lead agent:** Modou Sowe (founder)
**Pages:** 4 (Home, Listings, Gallery, Contact); the agency "About" story and team are folded into the Home page
**Styling:** Full CSS with CSS variables, Flexbox, Grid, responsive design, hover effects, and a staggered CSS-only hero reveal
**Mood:** Premium, professional, trustworthy: calm sentence-case headings over a clean humanist body, navy ink with a single brass accent
**Media:** Placeholder JPEG photos for photo slots; inline SVG (no CDN) for all UI icons

---

## Folder Structure

```
4-kairaba-properties/
├── index.html          (Home: includes folded About + team)
├── listings.html       (Services: property cards + Our Services list + Dalasi prices)
├── gallery.html        (Gallery: 8-image flexbox portfolio)
├── contact.html        (Contact: enquiry form + office info + map + FAQ)
├── css/
│   └── styles.css
├── fonts/              (self-hosted woff2: Schibsted Grotesk + IBM Plex Sans)
├── images/             (placeholder JPEG photos + README manifest)
│   ├── hero-villa.jpg
│   ├── page-banner.jpg
│   ├── cta-coast.jpg
│   ├── office.jpg
│   ├── listing-*.jpg
│   ├── agent-*.jpg
│   ├── gallery-1..8.jpg
│   ├── map.jpg
│   └── README.md
├── designs/            (desktop + mobile reference screenshots)
├── style-guide.md
├── Kairaba_Properties_Reference.md
└── starter/            (unstyled skeleton for students)
```

*UI icons (map-pin, bed, bath, area, home, key, shield-check, phone, mail, clock, whatsapp, etc.) are inline SVG inside the HTML, not image files.*

---

## Color Palette (Premium / Corporate Estate Agency)

Navy and brass is a classic premium real-estate pairing: navy reads as trustworthy and established, brass/gold adds a restrained touch of luxury, and a warm sand background keeps it calm and approachable.

| Color | Hex Code | Usage |
|-------|----------|-------|
| Navy Ink | `#12263A` | Headings, primary text, dark panels, footer |
| Navy Deep | `#0E1E30` | Footer base, gradient overlays |
| Brass | `#C2A050` | Accent: primary button, kickers, prices, hover borders |
| Brass Dark | `#A5863B` | Button hover, kicker text, price text |
| Warm Sand | `#F4EFE7` | Page background |
| Sand Deep | `#ECE4D6` | Alternating section background |
| Slate | `#5B6B7B` | Secondary / muted text |
| Border | `#E2DACE` | Card borders, dividers |
| White | `#FFFFFF` | Cards, content surfaces |

> Keep the brass as the single accent. It carries the price, the primary CTA, and the kicker rules, and nothing competes with it. Navy does the structural work; brass does the highlighting.

---

## Typography

The signature move of this brand is **sentence-case grotesque headings** (never ALL CAPS, never serif) over a calm humanist body. Headings and the wordmark are set in **Schibsted Grotesk**; body copy is **IBM Plex Sans**. Both are **self-hosted woff2** in `fonts/` (no CDN, no Google Fonts request), declared with `@font-face` as variable fonts.

```css
@font-face {
    font-family: 'Schibsted Grotesk';
    src: url('../fonts/schibsted-grotesk.woff2') format('woff2');
    font-weight: 400 700;
    font-display: swap;
}
:root {
    --font-display: 'Schibsted Grotesk', 'Helvetica Neue', Arial, sans-serif;
    --font-body: 'IBM Plex Sans', 'Helvetica Neue', Arial, sans-serif;
}
```

- Display (headings + wordmark): Schibsted Grotesk, sentence case, weights 600–700, tightened letter-spacing on large sizes
- Body: IBM Plex Sans, 16px, line-height 1.7
- Kicker / label: uppercase, 0.72rem, `letter-spacing: 0.22em`, brass

---

## CSS Features Demonstrated

### CSS Variables
```css
:root {
    --color-navy: #12263A;
    --color-brass: #C2A050;
    --color-sand: #F4EFE7;
    --space-lg: 2.5rem;
    --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
```

### Flexbox (Header, trust strip, listing specs, gallery, buttons)
```css
.header-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.gallery {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-sm);
}
.gallery figure { flex: 1 1 320px; }
```

### CSS Grid (Listing cards, service cards, team, contact)
```css
.listings-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-md);
}
```

### Responsive Design
```css
@media (max-width: 768px) {
    .split,
    .contact-grid { grid-template-columns: 1fr; }

    .listings-grid,
    .cards-grid,
    .quotes,
    .faq-grid,
    .form-row { grid-template-columns: 1fr; }
}
```

### Hover Effects, Transitions & a CSS-only Hero Reveal
```css
.listing-card:hover { transform: translateY(-6px); box-shadow: var(--shadow-hover); }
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
- `<article>` for listing cards, service cards, and team cards
- `<figure>` / `<figcaption>` for the gallery
- `<blockquote>` / `<cite>` for testimonials
- `<footer>` with four columns

### Forms (contact.html)
- Text, email, and tel inputs
- `<select>` dropdown for the **enquiry interest** (Buying / Renting / Selling / Property management)
- A **budget** `<select>` of Dalasi price bands
- `<textarea>` for the message
- **Every** input paired with a `<label>` via `for`/`id`
- Submit and reset buttons; **every `<button>` has a `type` attribute**

### Links
- Internal navigation across all 4 pages on every page
- External links with `target="_blank"` and `rel="noopener"` (WhatsApp, Google Maps, Instagram, Facebook)
- `tel:` and `mailto:` links

### Inline SVG Icons (no CDN, no emoji)
- Lucide/Feather-style icons hand-written inline and coloured with `currentColor`
- Used for the logo mark, trust strip, property specs (beds / baths / area), service cards, and contact rows
```html
<span class="spec">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
       stroke-linecap="round" stroke-linejoin="round">
    <path d="M2 4v16"/><path d="M2 8h18a2 2 0 0 1 2 2v10"/><path d="M2 17h20"/><path d="M6 8v9"/>
  </svg>
  3 bed
</span>
```

---

## Page Breakdown

### index.html (Home)
- Full-bleed hero with a navy gradient overlay, brass kicker, oversized sentence-case H1 (with a brass highlight word), dual CTA, and a staggered CSS reveal on load
- A static **trust strip** (verified titles / clear paperwork / honest valuations / trusted by the diaspora) with inline SVG icons
- Agency intro (the folded "About"): a two-column split with the office photo, a "15+ years" tag badge, the trust promise, and a checklist
- Featured listings: three property cards (photo, Dalasi price, For Sale / For Rent tag, location, beds / baths / area) with a link to the full listings page
- Services overview: three cards: Buy / Rent / Manage (Manage shows the ~8% management fee)
- Meet the team: four agent cards with a photo header and a name + role body (Modou Sowe, Awa Ceesay, Lamin Darboe, Binta Njie)
- Two testimonials using `<blockquote>` + `<cite>`
- CTA band over imagery

### listings.html (Services)
- Page-header banner with one `<h1>`
- Six property listing cards in a grid: 3-bed villa Brufut Gardens (D8,500,000), 2-bed apartment Kotu (D3,200,000), 4-bed family house Brufut (D12,000,000), furnished 2-bed Kololi (D25,000/month), studio Senegambia (D12,000/month), serviced plot Sanyang (D450,000), each with a For Sale / For Rent tag and a beds / baths / area spec row
- "Our Services": four detailed service rows: Sales, Rentals, Property Management (about 8% of monthly rent), and Land & Plots
- CTA band

### gallery.html (Gallery)
- Page-header banner with one `<h1>`
- An 8-image **flexbox** gallery using `<figure>` / `<figcaption>` with a category label + place name that fade in on hover
- CTA band

### contact.html (Contact)
- Page-header banner with one `<h1>`
- Two-column layout: enquiry form + navy office-info panel
- Full enquiry form (name, email, phone, interest select, budget select, message, submit + reset)
- Office contact info **outside** the form (address, phone, WhatsApp, email, hours) with inline SVG icons
- Map placeholder with an external Google Maps link
- Four-card FAQ grid (title verification, property management, diaspora buyers, viewings)

---

## Key CSS Classes

| Class | Purpose |
|-------|---------|
| `.container` | Max-width wrapper with auto margins |
| `.kicker` | Uppercase letter-spaced brass label with a brass tick |
| `.hero` | Full-bleed hero with image + navy overlay |
| `.trust-strip` | Static navy band of trust points under the hero |
| `.page-header` | Inner-page banner |
| `.split` / `.split--reverse` | Two-column text/image grid |
| `.listings-grid` / `.listing-card` | Property listing grid + white card with hover lift |
| `.listing-price` | Brass price line |
| `.listing-tag--sale` / `.listing-tag--rent` | For Sale (navy) / For Rent (brass) pill |
| `.listing-specs` / `.spec` | Beds / baths / area row with inline SVG icons |
| `.cards-grid` / `.service-card` | Buy / Rent / Manage service cards |
| `.service-row` | Detailed "Our Services" row (icon + body + fee) |
| `.team-grid` / `.team-card` | Agent cards with a photo header + name/role body |
| `.quote-card` | Testimonial card |
| `.gallery` / `.gallery figure` | **Flexbox** image gallery with hover captions |
| `.cta-band` | Full-width call-to-action over imagery |
| `.contact-grid` / `.contact-form` / `.contact-info` | Contact layout |
| `.faq-card` | FAQ item |
| `.btn` / `.btn-primary` / `.btn-outline` / `.btn-light` / `.btn-reset` | Button variants |

---

## Gambian Context Elements

- **Dalasi (D) currency** throughout (serviced plots from D450,000 up to D12,000,000 houses; rentals D12,000–D25,000 / month; management ~8% of monthly rent)
- **Local places:** Kairaba Avenue, Fajara, Bakau, Kotu, Kololi, Brufut, Brufut Gardens, Bijilo, Senegambia, Sanyang, Tanji
- **Gambian phone format:** +220 776 1420
- **WhatsApp** enquiry link (very popular in The Gambia)
- **Realistic Gambian names:** Modou Sowe (founder), Awa Ceesay, Lamin Darboe, Binta Njie, Ebrima Touray
- **Sector touches:** freehold and leasehold, serviced plots, verified land titles, diaspora buyers, landlords abroad, honest valuations

---

## Notes for Students

This is an **instructor reference** demonstrating expected techniques. For your project:

1. You are **not** expected to match this exact complexity.
2. Get the **HTML structure** right first: semantic tags, one `<h1>` per page, proper heading order.
3. Wire **every form label** to its input with `for`/`id`, and give **every `<button>` a `type`**.
4. Add CSS progressively: start with the `:root` variables and `.container`, then layout, then polish.
5. The **navy + brass, sentence-case** look is what makes this feel like a premium agency. Keep headings sentence case and let weight and whitespace do the work.
6. This reference uses **placeholder photos** and **inline SVG icons**: no emoji, no icon-font CDN. Swap in your own photos at the end, keeping the filenames so no HTML/CSS changes are needed.
7. The listing prices are realistic for the Gambian coast market; keep everything in Dalasi.

---

## Image Sources Suggestions

For students sourcing real images from Unsplash/Pexels (see `images/README.md` for the full per-file list):
- Search: "modern villa", "west africa house", "luxury home exterior"
- Search: "apartment interior", "modern kitchen", "living room"
- Search: "real estate agent", "business portrait africa"
- Search: "beach coast", "tropical land plot", "aerial neighbourhood"

---

*By Omar Jasseh*
*Course Instructor*

---

*JCC: Where Users Become Builders*
