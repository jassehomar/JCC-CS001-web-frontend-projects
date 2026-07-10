# Teranga Frames — Starter Files

This is the **unstyled skeleton** for the CS001 final project. Your job is to build the full website from here.

## What's provided

- **4 HTML pages** (`index`, `portfolio`, `gallery`, `contact`) with:
  - Correct `<head>` (charset, viewport, title, CSS link)
  - A shared `<header>` with a `<nav>` linking to all 4 pages (the current page is marked `class="active"`)
  - An empty `<main>` with `<!-- TODO -->` comments listing the sections to build
  - A minimal `<footer>`
- **`css/styles.css`** with only a CSS reset, the `:root` design tokens (colours, fonts, spacing), and the `.container` wrapper.

## What you need to build

1. **HTML** — fill each `<main>` with the sections listed in the TODO comments. Use semantic tags (`<section>`, `<article>`, `<figure>`/`<figcaption>`), exactly one `<h1>` per page, and a correct h2–h6 order.
2. **CSS** — style the header/nav (Flexbox), buttons, hero, cards and galleries (CSS Grid), the contact form, and the footer. Add a `@media (max-width: 768px)` block so the nav and grids stack on mobile.
3. **Icons** — use small **inline SVG icons** (no emoji, no icon-font CDN). Colour them with `currentColor`.
4. **Images** — add an `images/` folder and reference real photos (or placeholders) with descriptive `alt` text.

## Requirements checklist

- [ ] Every page: `<!DOCTYPE html>`, `lang`, charset + viewport, `<title>`, external CSS link
- [ ] Exactly one `<h1>` per page; logical heading order
- [ ] Sticky header nav linking to all 4 pages, `.active` on the current page
- [ ] At least one external link with `target="_blank"`
- [ ] Contact form: every input has a `<label>` wired with `for`/`id`
- [ ] Every `<button>` has a `type` attribute
- [ ] `:root` CSS variables, Flexbox AND CSS Grid, hover effects with `transition`
- [ ] Responsive `@media (max-width: 768px)` block

Refer to the finished instructor sample in the parent folder if you get stuck — but try it yourself first!
