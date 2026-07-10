# Baobab Bites Café: Starter Files

This is the **unstyled skeleton** for the CS001 final project (Option E: Café / restaurant). Your job is to build the full café website from here, guided by the instructor reference in `../Baobab_Bites_Cafe_Reference.md` and the `../style-guide.md`.

> A finished instructor sample lives in the parent folder (the built `index.html`, `menu.html`, `gallery.html`, `contact.html`). Study it if you get stuck, but build your own version from this shell first, the design is yours.

## What's provided

- **4 HTML pages** (`index`, `menu`, `gallery`, `contact`) with:
  - Correct `<head>` (charset, viewport, title, CSS link)
  - A shared `<header>` with a `<nav>` linking to all 4 pages (the current page is marked `class="active"`)
  - An empty `<main>` with `<!-- TODO -->` comments listing the sections to build
  - A minimal `<footer>`
- **`css/styles.css`** with only a CSS reset, the `:root` design tokens (colours, fonts, spacing), and the `.container` wrapper.

## What you need to build

1. **HTML**: fill each `<main>` with the sections listed in the TODO comments. Use semantic tags (`<section>`, `<article>`, `<figure>` / `<figcaption>`), exactly one `<h1>` per page, and a correct h2–h6 order.
2. **CSS**: style the header / nav (Flexbox), buttons, hero, dish and offering cards (CSS Grid), the menu price rows, the gallery, the contact form, and the footer. Add a `@media (max-width: 768px)` block so the nav and grids stack on mobile.
3. **Icons**: use small **inline SVG icons** (no emoji, no icon-font CDN) for the logo mark, menu category headers, and contact rows. Colour them with `currentColor`.
4. **Images**: reference the photos from the `images/` manifest (`../images/README.md`) with descriptive `alt` text. The parent sample ships placeholder JPEGs you can swap for real photos.

## The 4 pages

- **`index.html`** (Home): hero with a dual CTA, the café story with Fatou Jallow, today's favourite dishes, an opening-hours highlight, the team, testimonials, and a CTA band.
- **`menu.html`** (the Services page): the menu in categories (Breakfast, Lunch & Mains, Coffee & Attaya, Fresh Juices & Smoothies, Bakes & Cakes), every item with a name, description, and **Dalasi (D)** price, plus a daily-specials note.
- **`gallery.html`**: a **Flexbox** gallery of 8+ dish / interior / drink photos using `<figure>` / `<figcaption>` (figures wrap and grow to fill the row; images keep a fixed height).
- **`contact.html`**: a booking / enquiry form, café contact info outside the form, and an FAQ section.

## Requirements checklist

- [ ] Every page: `<!DOCTYPE html>`, `lang`, charset + viewport, `<title>`, external CSS link
- [ ] Exactly one `<h1>` per page; logical heading order
- [ ] Sticky header nav linking to all 4 pages, `.active` on the current page
- [ ] Menu items priced in **Dalasi (D)**
- [ ] Gallery uses **Flexbox** with `<figure>` / `<figcaption>` and at least 8 images
- [ ] At least one external link with `target="_blank"` and `rel="noopener"` (WhatsApp / social links)
- [ ] Contact form: every input has a `<label>` wired with `for` / `id`
- [ ] Contact form includes a reason `<select>` (Table booking / Catering enquiry / Feedback / Other)
- [ ] Every `<button>` has a `type` attribute
- [ ] Café contact info sits **outside** the form
- [ ] `:root` CSS variables, Flexbox AND CSS Grid, hover effects with `transition`
- [ ] Responsive `@media (max-width: 768px)` block

Refer to the scenario brief and style guide in the parent folder if you get stuck, but try it yourself first!
