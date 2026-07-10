<style>
    h4 {
        margin-top: 1.75rem;
    }
</style>
<div style="display: flex; justify-content: space-between; align-items: baseline;">
    <img src="../../../../../public/images/logo.png" height="25px">
    <h2 style="text-align: left; text-decoration: none; background: none; border-radius: 0; border: none; box-shadow: none; color: #4B5563; font-size: 18px; font-weight: 500; padding-left: 0; margin-top: 10px; text-transform: uppercase">JCC CS001: Fundamentals of Computer Science</h2>
</div>

<h2 style="text-align: center; margin-bottom: 30px;">Instructor Reference: Teranga Frames (HTML + CSS)</h2>

This is a fully-styled sample website demonstrating HTML and CSS best practices for the CS001 final project. The brief: an elegant, editorial, gallery-forward website for a professional photography studio in The Gambia. No JavaScript.

---

## Project Overview

**Business:** Teranga Frames, Editorial Photography Studio, Fajara/Serekunda, The Gambia
**Concept:** *Teranga* is Wolof for the warm hospitality The Gambia is known for.
**Pages:** 4 (Home, Services, Gallery, Contact); the studio "About" story and team are folded into the Home page
**Styling:** Full CSS with CSS variables, Flexbox, Grid, responsive design, hover effects
**Mood:** Elegant, editorial, high-end: serif display headings paired with a clean sans body
**Media:** Real royalty-free JPEG photos for photo slots; inline SVG (no CDN) for all UI icons

---

## Folder Structure

```
2-teranga-frames/
├── index.html          (Home: includes folded About + team)
├── portfolio.html      (Services: packages + Dalasi pricing)
├── gallery.html        (Gallery: 10-image masonry grid)
├── contact.html        (Contact: booking enquiry form)
├── css/
│   └── styles.css
├── images/             (29 real JPEG photos + README manifest)
│   ├── hero-portrait.jpg
│   ├── page-banner.jpg
│   ├── cta-couple.jpg
│   ├── studio.jpg
│   ├── work-*.jpg
│   ├── service-*.jpg
│   ├── gallery-1..10.jpg
│   ├── founder-awa.jpg / team-*.jpg
│   ├── map.jpg
│   └── README.md
├── style-guide.md
├── Teranga_Frames_Reference.md
└── starter/            (unstyled skeleton for students)
```

*UI icons (camera, phone, map-pin, instagram, etc.) are inline SVG inside the HTML, not image files.*

---

## Color Palette (Elegant / Editorial Aesthetic)

| Color | Hex Code | Usage |
|-------|----------|-------|
| Ink | `#1F1B18` | Headings, primary text |
| Black | `#141414` | Footer background |
| Terracotta | `#C8703A` | Accent: buttons, kickers, rules, hover borders |
| Terracotta Dark | `#A85826` | Primary button hover |
| Cream | `#FAF8F5` | Page background, light text on dark |
| Taupe | `#8A8178` | Secondary / muted text |
| Border | `#E7E1D8` | Card borders, dividers |
| White | `#FFFFFF` | Cards, content surfaces |

---

## CSS Features Demonstrated

### CSS Variables
```css
:root {
    --color-ink: #1F1B18;
    --color-accent: #C8703A;
    --font-display: 'Georgia', 'Times New Roman', serif;
    --font-body: 'Helvetica Neue', Arial, sans-serif;
    --spacing-lg: 2.5rem;
    --transition: all 0.35s ease;
}
```

### Flexbox (Header & Navigation)
```css
.header-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}

nav ul {
    display: flex;
    gap: var(--spacing-xs);
}
```

### CSS Grid (Portfolio, Gallery, Pricing)
```css
.gallery-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    grid-auto-rows: 220px;
    gap: var(--spacing-sm);
}

.gallery-item.tall { grid-row: span 2; }
.gallery-item.wide { grid-column: span 2; }
```

### Responsive Design
```css
@media (max-width: 768px) {
    .header-content { flex-direction: column; }

    .gallery-grid,
    .pricing-grid,
    .contact-grid,
    .footer-content {
        grid-template-columns: 1fr;
    }
}
```

### Hover Effects & Transitions
```css
.card:hover {
    transform: translateY(-6px);
    box-shadow: var(--shadow-hover);
    border-color: var(--color-accent);
}

.gallery-item:hover img { transform: scale(1.06); }
.gallery-item:hover figcaption { opacity: 1; }
```

---

## HTML Features Demonstrated

### Semantic Structure
- `<header>` with **sticky** navigation
- `<nav>` with proper `ul > li > a` structure and an `.active` class on the current page
- `<main>` for primary content
- `<section>` for content grouping
- `<figure>` / `<figcaption>` for gallery and portfolio images
- `<footer>` with four columns
- `<article>`, `<aside>`, `<blockquote>`, `<cite>` used semantically

### Forms (contact.html)
- Text, email, tel inputs
- `<select>` dropdown for session type (Wedding / Portrait / Event / Product / Family)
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
- Used for service cards, footer social links, and contact rows
```html
<span class="icon">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
       stroke-linecap="round" stroke-linejoin="round">
    <path d="M20 10c0 4.993-5.539 10.193-7.399 11.799a1 1 0 0 1-1.202 0C9.539 20.193 4 14.993 4 10a8 8 0 0 1 16 0"/>
    <circle cx="12" cy="10" r="3"/>
  </svg>
</span>
```

---

## Page Breakdown

### index.html (Home)
- Large hero with dark overlay, left-aligned kicker + serif H1 + dual CTA
- Intro split (text + studio image): the folded "About the Studio" story
- Six service cards (inline SVG icons)
- Featured work grid (masonry-style with `wide`/`tall` spans + hover figcaptions)
- "Meet the studio" team section: three photographers with circular portraits (Awa, Modou, Fatou)
- Stats strip
- Two testimonials
- CTA band over imagery

### portfolio.html (Services)
- Three signature pricing cards with a featured "Most Booked" badge (Portrait D7,500 / Wedding D45,000 / Brand D18,000)
- Five detailed service rows (alternating image + description with Dalasi "from" prices)
- Three add-on cards
- CTA band

### gallery.html (Gallery)
- 10-image masonry grid using `wide`/`tall` grid spans
- `<figure>`/`<figcaption>` with category label + title, fading in on hover
- CTA band

### contact.html (Contact)
- Two-column layout: booking form + dark studio-info panel
- Full booking form (name, email, phone, session select, date, message, submit + reset)
- Studio contact info **outside** the form (address, phone, WhatsApp, email, Instagram, hours)
- Map placeholder with external Google Maps link
- Four-card FAQ grid

---

## Key CSS Classes

| Class | Purpose |
|-------|---------|
| `.container` | Max-width wrapper with auto margins |
| `.kicker` | Uppercase letter-spaced terracotta label |
| `.rule` | Thin 60px terracotta accent bar |
| `.hero` | Full-bleed hero with image + overlay |
| `.page-header` | Inner-page banner |
| `.split` | Two-column text/image grid |
| `.cards-grid` | Three-column feature card grid |
| `.card` | Bordered card with lift-on-hover |
| `.work-grid` / `.work-item` | Masonry portfolio grid with span modifiers |
| `.pricing-grid` / `.price-card` | Package pricing cards |
| `.price-card.featured` | Highlighted plan with badge |
| `.service-row` | Alternating image + description service block |
| `.gallery-grid` / `.gallery-item` | Masonry image gallery with hover captions |
| `.team-card` | Photographer card with circular portrait |
| `.stats-strip` / `.stat` | Four-up statistics row |
| `.quote-card` | Testimonial card |
| `.cta-band` | Full-width call-to-action over imagery |
| `.contact-grid` / `.contact-form` / `.contact-info` | Contact layout |
| `.form-group` / `.form-row` | Form field wrappers |
| `.faq-card` | FAQ item: neutral hairline card with hover lift |
| `.btn` / `.btn-primary` / `.btn-outline` / `.btn-light` / `.btn-reset` | Button variants |

---

## Gambian Context Elements

- **Dalasi (D) currency** throughout (D7,500 – D45,000 packages, D3,200 add-ons)
- **Local places:** Fajara, Serekunda, Kololi, Bakau, Banjul, Kartong, Kairaba Avenue, Senegambia
- **Gambian phone format:** +220 776 1420
- **WhatsApp** contact link (popular in The Gambia)
- **Realistic Gambian names:** Awa Ceesay, Modou Jallow, Fatou Sanneh, Ndey Jobe, Ebrima Touray, the Njie family
- **Cultural touches:** attaya (tea) ritual set, naming ceremonies, henna night, Independence gala
- *Teranga* framing: warm Gambian hospitality as the brand promise

---

## Notes for Students

This is an **instructor reference** demonstrating expected techniques. For your project:

1. You are **not** expected to match this exact complexity.
2. Get the **HTML structure** right first: semantic tags, one `<h1>` per page, proper heading order.
3. Wire **every form label** to its input with `for`/`id`, and give **every `<button>` a `type`**.
4. Add CSS progressively: start with the `:root` variables and `.container`, then layout, then polish.
5. The **serif-heading / sans-body pairing** is what makes this feel editorial. Try it before reaching for downloaded fonts.
6. This reference uses **real placeholder photos** (from loremflickr) and **inline SVG icons**: no emoji and no icon-font CDN. Swap in your own photos at the end, keeping the filenames.
7. The package prices are realistic for the Gambian market.

---

## Image Sources Suggestions

For students sourcing real images from Unsplash/Pexels (see `images/README.md` for a full per-file list):
- Search: "african wedding", "bride portrait", "beach wedding"
- Search: "studio portrait", "headshot", "editorial portrait"
- Search: "product photography", "brand photography", "still life"
- Search: "family portrait outdoor", "event photography", "photographer working"

---

*By Omar Jasseh*
*Course Instructor*

---

*JCC: Where Users Become Builders*
