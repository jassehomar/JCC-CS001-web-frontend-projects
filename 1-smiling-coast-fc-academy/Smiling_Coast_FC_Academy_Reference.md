<div style="display: flex; justify-content: space-between; align-items: baseline;">
    <span style="font-weight: 700; letter-spacing: 0.02em;">JASSEHCODECAMP</span>
    <span style="color:#4B5563; font-size:18px; font-weight:500; text-transform:uppercase;">JCC CS001 — Fundamentals of Computer Science</span>
</div>

<h2 style="text-align:center; margin-bottom:30px;">Instructor Reference: Smiling Coast FC Academy (HTML + CSS)</h2>

A fully-built, instructor-reference website for the CS001 Web Frontend final
project. Design system: **"Editorial Academy — chalk & ink"** — a restrained,
photography-led, magazine-style identity for a Gambian youth football academy.

---

## Project Overview

**Business:** Smiling Coast FC Academy — youth football academy, Kololi / Bakau, The Gambia
**Pages:** 4 (Home, Programs, Gallery, Contact)
**Styling:** Hand-written CSS with self-hosted fonts, Flexbox layouts, and a responsive `@media` breakpoint. No JavaScript.

> This reference goes beyond what students must produce (self-hosted fonts, an
> editorial type system). Students are marked on their **best 3 pages** and are
> **not** expected to match this complexity — focus on correct HTML, a clean
> Flexbox layout, and a consistent look.

---

## Folder Structure

```
1-smiling-coast-fc-academy/
├── index.html          (Home)
├── programs.html       (Programs & fees)
├── gallery.html        (Gallery)
├── contact.html        (Contact)
├── css/styles.css
├── fonts/              (self-hosted Fraunces + Archivo woff2)
├── images/             (authentic football photos + README credits)
└── designs/            (desktop + mobile screenshots)
```

---

## Colour Palette

| Colour | Hex | Usage |
|--------|-----|-------|
| Paper | `#F5F2EB` | Page background (dominant) |
| Soft | `#ECE8DF` | Recessed section bands |
| Ink | `#17150F` | Text, footer, dark surfaces |
| Rule | `rgba(23,21,15,0.14)` | Hairline dividers ("chalk lines") |
| Pitch Green | `#0E5C33` | Solid CTA, links, value marks |
| Gold | `#B58A2C` | Section index numerals, small accents |

---

## CSS Features Demonstrated

- **CSS variables** (`:root` tokens for colour, type, spacing)
- **Self-hosted fonts** via `@font-face` (`../fonts/*.woff2`, `font-display: swap`) — no CDN
- **Flexbox** for navigation, card rows, the gallery, and the footer
- **Responsive** `@media (max-width: 768px)` that stacks the nav and card rows
- **Hover & transitions** on links, buttons, and gallery images
- **Sticky header** with a translucent, blurred background

---

## HTML Features Demonstrated

- Semantic structure: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`
- `<figure>` / `<figcaption>` in the gallery
- An accessible contact form: labels wired with `for` / `id`, typed buttons
- Inline **SVG icons** (Lucide-style, painted via `currentColor`) — no emoji
- External links with `target="_blank"`

---

## Page Breakdown

### index.html (Home)
Full-bleed hero (authentic Gambia photo + editorial headline + stat rail),
"Our Academy" story + values, age-group programs, and a coaching staff section.

### programs.html (Programs)
Page hero, age-group programme table, three membership tiers (Grassroots /
Development / Elite, in Dalasi) with a featured tier, and a weekly timetable.

### gallery.html (Gallery)
Editorial photo sections built as simple Flexbox cards with `<figcaption>` labels.

### contact.html (Contact)
Two-column enquiry form + studio details (address, phone, WhatsApp, hours, map link).

---

## Key CSS Classes

| Class | Purpose |
|-------|---------|
| `.wrap` | Max-width container with gutter |
| `.section` / `.section--soft` | Section rhythm; soft = recessed band |
| `.sec-head` / `.sec-head__index` | Section header with gold index numeral on a hairline |
| `.btn-solid` / `.btn-ghost` / `.btn-line` | Green CTA / underline CTA / small link |
| `.gallery` | Flexbox photo cards |
| `.program-row` | Editorial age-group row |
| `.tier` / `.tier--featured` | Membership pricing cards |
| `.coach` | Staff portrait card |

---

## Gambian Context Elements

- Dalasi (`D500`–`D1,500`) pricing
- Kololi Sports Ground, Senegambia, Bakau, Serekunda, Banjul
- `+220` phone format, WhatsApp
- GFF / Scorpions pathway references; authentic Gambian football photography

---

## Notes for Students

1. You are **not** expected to self-host fonts or match this type system.
2. Build **at least 3 pages** (Home required); you are marked on your best 3.
3. Use **Flexbox** for your layouts — `display: flex`, `flex-wrap`, `gap`.
4. Keep one `<h1>` per page and wire every form label to its input.
5. Get free images from [Unsplash](https://unsplash.com) / [Pexels](https://pexels.com); credit sources.

---

*By Omar Jasseh*
*Course Instructor*

---

*JCC — Where Users Become Builders*
