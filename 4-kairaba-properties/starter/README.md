# Kairaba Properties: Starter Files

This is the **unstyled skeleton** for the CS001 final project. Your job is to build the full estate-agency website from here, guided by the instructor reference in `../Kairaba_Properties_Reference.md` and the `../style-guide.md`.

> A finished instructor sample lives in the parent folder (the built `index.html`, `listings.html`, `gallery.html`, `contact.html`). Study it if you get stuck, but build your own version from this shell first, the design is yours.

## What's provided

- **4 HTML pages** (`index`, `listings`, `gallery`, `contact`) with:
  - Correct `<head>` (charset, viewport, title, CSS link)
  - A shared `<header>` with a `<nav>` linking to all 4 pages (the current page is marked `class="active"`)
  - An empty `<main>` with `<!-- TODO -->` comments listing the sections to build
  - A minimal `<footer>`
- **`css/styles.css`** with only a CSS reset, the `:root` design tokens (colours, fonts, spacing, radius), and the `.container` wrapper.

## What you need to build

1. **HTML**: fill each `<main>` with the sections listed in the TODO comments. Use semantic tags (`<section>`, `<article>`, `<figure>` / `<figcaption>`), exactly one `<h1>` per page, and a correct h2–h6 order.
2. **CSS**: style the header / nav (Flexbox), buttons, hero, property listing cards and gallery (CSS Grid), the contact form, and the footer. Add a `@media (max-width: 768px)` block so the nav and grids stack on mobile.
3. **Icons**: use small **inline SVG icons** (no emoji, no icon-font CDN) for property specs (beds, baths, size) and contact rows. Colour them with `currentColor`.
4. **Images**: reference royalty-free photos from the `images/` manifest (`../images/README.md`) with descriptive `alt` text.

## The 4 pages

- **`index.html`** (Home): hero with a search-intent headline, agency intro (folded About + team), a 3-card featured listings preview, a Buy / Rent / Manage services overview, testimonials, and a CTA to enquire.
- **`listings.html`** (Services): a grid of property listing cards (photo, Dalasi price, For Sale / For Rent tag, location, beds / baths / size) plus an "Our Services" list (Sales, Rentals, Property Management, Land & Plots).
- **`gallery.html`**: a **Flexbox** gallery of at least 8 property / interior / coast photos using `<figure>` / `<figcaption>` (figures wrap and grow to fill the row; images keep a fixed height).
- **`contact.html`**: an enquiry form, office contact info outside the form, a map placeholder with an external Google Maps link, and an FAQ section.

## Requirements checklist

- [ ] Every page: `<!DOCTYPE html>`, `lang`, charset + viewport, `<title>`, external CSS link
- [ ] Exactly one `<h1>` per page; logical heading order
- [ ] Sticky header nav linking to all 4 pages, `.active` on the current page
- [ ] Property listing cards show a Dalasi price, a For Sale / For Rent tag, location, and beds / baths / size
- [ ] Gallery uses `<figure>` / `<figcaption>` with at least 8 images
- [ ] At least one external link with `target="_blank"` and `rel="noopener"` (Google Maps or WhatsApp)
- [ ] Contact form: every input has a `<label>` wired with `for` / `id`
- [ ] Contact form includes an interest `<select>` (Buying / Renting / Selling / Property management)
- [ ] Every `<button>` has a `type` attribute
- [ ] `:root` CSS variables, Flexbox AND CSS Grid, hover effects with `transition`
- [ ] Responsive `@media (max-width: 768px)` block

Refer to the scenario brief and style guide in the parent folder if you get stuck, but try it yourself first!
