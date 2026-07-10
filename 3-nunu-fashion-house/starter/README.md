# Nunu Fashion House: Starter Files

This is the **unstyled skeleton** for the CS001 final project (Option C). Your job is to build the full website from here, guided by the instructor reference in `../Nunu_Fashion_House_Reference.md` and the `../style-guide.md`.

## What's provided

- **4 HTML pages** (`index`, `collections`, `gallery`, `contact`) with:
  - Correct `<head>` (charset, viewport, title, CSS link)
  - A shared `<header>` with a `<nav>` linking to all 4 pages (the current page is marked `class="active"`)
  - An empty `<main>` with `<!-- TODO -->` comments listing the sections to build
  - A minimal `<footer>`
- **`css/styles.css`** with only a CSS reset, the `:root` design tokens (colours, fonts, spacing), and the `.container` wrapper.

> A finished instructor sample lives in the parent folder (the built `index.html`, `collections.html`, `gallery.html`, `contact.html`). Study it if you get stuck, but build your own version from this shell first. The design is yours.

## What you need to build

1. **HTML**: fill each `<main>` with the sections listed in the TODO comments. Use semantic tags (`<section>`, `<article>`, `<figure>`/`<figcaption>`), exactly one `<h1>` per page, and a correct h2–h6 order.
2. **CSS**: style the header/nav (Flexbox), buttons, hero, cards (CSS Grid), the lookbook (Flexbox), the contact form, and the footer. Add a `@media (max-width: 768px)` block so the nav and grids stack on mobile.
3. **Icons**: use small **inline SVG icons** (no emoji, no icon-font CDN). Colour them with `currentColor`.
4. **Images**: add an `images/` folder and reference real photos (or placeholders) with descriptive `alt` text. See `../images/README.md` for a per-slot filename manifest.

## The 4 pages

- **`index.html`** (Home): hero, atelier story, featured collections preview, made-to-measure highlight, testimonials, CTA to book a fitting.
- **`collections.html`** (Services page): ready-to-wear collections showcase, a ready-to-wear price list, and made-to-measure services (bespoke, bridal) with Dalasi prices, CTA.
- **`gallery.html`**: a flexbox lookbook of 8+ garment/model photos using `<figure>`/`<figcaption>`.
- **`contact.html`**: an appointment / enquiry form, boutique contact info outside the form, a map placeholder, and an FAQ section.

## Requirements checklist

- [ ] Every page: `<!DOCTYPE html>`, `lang`, charset + viewport, `<title>`, external CSS link
- [ ] Exactly one `<h1>` per page; logical heading order
- [ ] Sticky header nav linking to all 4 pages, `.active` on the current page
- [ ] At least one external link with `target="_blank"` (WhatsApp, Google Maps, Instagram)
- [ ] `collections.html`: ready-to-wear prices AND a tailoring services list, both in **Dalasi (D)**
- [ ] Contact form: every input has a `<label>` wired with `for`/`id`
- [ ] Every `<button>` has a `type` attribute
- [ ] `:root` CSS variables, Flexbox AND CSS Grid, hover effects with `transition`
- [ ] Responsive `@media (max-width: 768px)` block

Refer to the business brief and style guide in the parent folder whenever you get stuck, but sketch and plan each page yourself first!
