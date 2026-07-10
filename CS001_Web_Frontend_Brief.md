<style>
    h4 { margin-top: 1.75rem; }
</style>
<div style="display: flex; justify-content: space-between; align-items: baseline;">
    <span style="font-weight: 700; letter-spacing: 0.02em;">JASSEHCODECAMP</span>
    <h2 style="text-align: left; text-decoration: none; background: none; border-radius: 0; border: none; box-shadow: none; color: #4B5563; font-size: 18px; font-weight: 500; padding-left: 0; margin-top: 10px; text-transform: uppercase">JCC CS001 — Fundamentals of Computer Science</h2>
</div>

<h2 style="text-align: center; margin-bottom: 30px;">Final Project — Web Frontend (Individual): Build a Styled Multi-Page Website</h2>

**Module:** Fundamentals of Computer Science — Web track (HTML & CSS)

**Category:** Web Frontend (Individual)

**Total Marks:** 100 (**25%** of your overall CS001 grade — the individual project component)

**Assigned:** `[TBD]`

**Due Date:** `[TBD]` (11:59 PM GMT)

---

## Overview

For the individual component of your CS001 final project, you will build a
**multi-page website (at least 3 pages)** for a fictional Gambian business using
**HTML and CSS only** (no JavaScript). This is your capstone for the web track:
it pulls together everything you have learned — HTML5 document structure,
semantic elements, navigation, forms, images, links, the box model, Flexbox,
and responsive design.

> **Choose-one rule:** the individual project can be satisfied with **either**
> this Web Frontend project **or** the Database project — not both. Pick the one
> that excites you. Everyone also completes the mandatory Flask **group**
> project separately.

This is your chance to build something real, deploy it to the web, and be proud
of it.

---

## Learning Objectives

By completing this project, you will demonstrate your ability to:

- Structure web pages using valid, semantic HTML5.
- Build a consistent multi-page navigation.
- Create an accessible form with properly connected labels.
- Apply a coherent visual design with a CSS design system (variables, spacing, type scale).
- Lay out pages with Flexbox.
- Make a site responsive across desktop and mobile.
- Organise project files professionally and deploy with GitHub Pages.

---

## Step 1: Choose Your Business Scenario

Select **ONE** of the following fictional Gambian businesses. Each has a
**scenario reference** (business brief + page guidance) and a **style guide** in
its folder to get you started.

| Option | Business                        | Type              | Services page      |
| ------ | ------------------------------- | ----------------- | ------------------ |
| **A**  | **Smiling Coast FC Academy**    | Youth football academy | `programs.html`    |
| **B**  | **Teranga Frames**              | Photography studio | `portfolio.html`   |
| **C**  | **Nunu Fashion House**          | Fashion / tailoring | `collections.html` |
| **D**  | **Kairaba Properties**          | Real estate       | `listings.html`    |
| **E**  | **Baobab Bites Café**           | Café / restaurant | `menu.html`        |

> 💡 **Tip:** Options **A** and **B** ship a **full instructor-built reference
> site** you can study (structure, CSS, and screenshots). Options **C, D, E**
> ship a reference brief, style guide, and starter shell for you to build from.
> All five are graded by the same rubric.

---

## Step 2: Pages to Build

Build **at least 3 pages**. The **Home page is required**. Choose your other
pages from the list below. You are **graded on your best 3 pages**, so make those
three count — building more than 3 is welcome, but only your strongest three are
marked.

| Page     | Filename                    | Required?    | Purpose                                                          |
| -------- | --------------------------- | ------------ | ---------------------------------------------------------------- |
| Home     | `index.html`                | **Required** | Welcome visitors, introduce the business, highlight key offerings |
| Services | *(scenario-specific name)*  | Recommended  | What the business offers — programs / portfolio / collections / listings / menu |
| Contact  | `contact.html`              | Recommended  | Contact **form** + business contact details                      |
| Gallery  | `gallery.html`              | Optional     | Photos of the business, work, products, or facilities            |
| About    | `about.html`                | Optional     | Story, mission, team                                             |

> **Recommended core three:** Home + your Services page + Contact. The Contact
> page lets you demonstrate a proper form, which the rubric rewards. Add Gallery
> or About if you have time — but a polished 3-page site beats a rushed 5-page one.

---

## Step 3: Technical Requirements

### HTML Requirements

**Structure (all pages)**

- [ ] Valid HTML5 document (`<!DOCTYPE html>`, `<html lang>`, `<head>`, `<body>`)
- [ ] Descriptive `<title>` per page
- [ ] `charset` and `viewport` meta tags
- [ ] Link to external CSS file
- [ ] Exactly ONE `<h1>` per page, with a logical `<h2>`–`<h6>` hierarchy

**Semantic elements**

- [ ] `<header>` for the page header / navigation area
- [ ] `<nav>` for the navigation menu
- [ ] `<main>` for primary content
- [ ] `<section>` for grouping content
- [ ] `<footer>` for the page footer
- [ ] `<figure>` + `<figcaption>` for images (at least in the gallery)

**Navigation (all pages)**

- [ ] Navigation built as `<nav>` → `<ul>` → `<li>` → `<a>`
- [ ] Links to **all the pages you built** from every page
- [ ] At least ONE external link (social media, Google Maps, WhatsApp)
- [ ] External links open in a new tab (`target="_blank"`)

**Content (for each page you choose to build)**

- [ ] **Home** *(required)* — welcome heading, intro, at least 2 images (`src`, `alt`, `width`), highlights of what the business offers
- [ ] **Services page** — an ordered or unordered list of offerings with descriptions and **prices in Dalasi (D)** where applicable, at least 1 image
- [ ] **Gallery** — at least 4 images, all with descriptive `alt`, using `<figure>`/`<figcaption>`
- [ ] **About** — story or mission, an unordered list (values / team / facilities), at least 1 image
- [ ] **Contact** — a form containing:
  - Text input for **Name**
  - Email input for **Email**
  - Tel input for **Phone**
  - `<select>` dropdown for **inquiry / session type**
  - `<textarea>` for **Message**
  - **Submit** and **Reset** buttons (every `<button>` has a `type` attribute)
  - All inputs connected to `<label>` via `for` / `id`
  - Business contact info (address, phone, email, hours) **outside** the form

### CSS Requirements

**Design system**

- [ ] External stylesheet `css/styles.css` linked on every page
- [ ] `:root` CSS variables for colours, spacing, and radius
- [ ] Consistent colour scheme (3–4 colours) and a readable type scale
- [ ] Styled headings, paragraphs (line-height, spacing), and links (with hover)

**Navigation styling**

- [ ] Horizontal nav bar with a background colour
- [ ] Hover effect on nav links
- [ ] A visual indicator for the current/active page

**Layout**

- [ ] Use **Flexbox** for your layouts (e.g. header/nav, card rows, gallery) — `display: flex`, `flex-wrap`, `gap`, `justify-content`, `align-items`
- [ ] A `.container` wrapper with a `max-width` and centred content
- [ ] Consistent spacing via margins and padding

**Component styling & polish (choose at least 3)**

- [ ] Box shadows on cards or images
- [ ] Rounded corners (`border-radius`)
- [ ] `transition`s for smooth hover effects
- [ ] Background colours or gradients for sections
- [ ] Styled form controls and buttons
- [ ] Styled footer with a different background

**Responsive**

- [ ] At least one `@media` query (e.g. `max-width: 768px`) that stacks the nav and card rows on small screens

---

## Step 4: Folder Structure

Organise your project like this (include `index.html` plus your other chosen
pages — at least 3 in total):

```
[your-name]-cs001-web/
├── index.html          (required)
├── (programs | portfolio | collections | listings | menu).html
├── contact.html
├── gallery.html        (optional)
├── about.html          (optional)
├── css/
│   └── styles.css
└── images/
    └── ... (all your images, lowercase, hyphenated, no spaces)
```

- All CSS lives in the external stylesheet (no inline styles except rare special cases).
- All images live in `images/`.

---

## Step 5: Deployment

Deploy your finished site with **GitHub Pages**:

1. Create a GitHub repository and push all project files.
2. Enable GitHub Pages in the repository settings.
3. Confirm your live site works and all images load.

> 📚 GitHub and deployment are covered in class before the deadline.

---

## Step 6: Submission

Submit through the **JCC Student Portal** with all three of:

1. **ZIP file** — your entire project folder, named `[YourName]-CS001-Web.zip`.
2. **GitHub repository link** — e.g. `https://github.com/you/your-project`.
3. **GitHub Pages link** — e.g. `https://you.github.io/your-project`.

**All three are required for full submission credit.**

---

## Grading Rubric (100 marks)

> **How pages are counted:** you are marked on your **best 3 pages** (the Home
> page always counts). The criteria below are assessed across those three pages.
> To unlock every mark — especially **Forms** and **Gallery** — build the pages
> that let you demonstrate those techniques (Home + Services + Contact is the
> safest core three, with Gallery as a strong fourth).

### HTML (50 marks)

| Criteria               | Marks | Description                                                                 |
| ---------------------- | ----- | --------------------------------------------------------------------------- |
| **Document Structure** | 8     | Correct DOCTYPE, html/head/body on all pages; meta tags present.            |
| **Semantic Elements**  | 8     | Proper header, nav, main, section, footer, figure.                          |
| **Headings**           | 5     | One h1 per page; correct h2–h6 hierarchy.                                    |
| **Navigation**         | 7     | Semantic nav (nav > ul > li > a); all links work; external link new-tab.    |
| **Images**             | 6     | All images have src, alt, width and load correctly.                         |
| **Lists**              | 4     | Correct ul/ol with li.                                                       |
| **Forms**              | 8     | All required fields; labels connected with for/id; buttons typed.           |
| **Content Quality**    | 4     | Relevant, realistic Gambian content for the chosen business.                |

### CSS (40 marks)

| Criteria                | Marks | Description                                                    |
| ----------------------- | ----- | -------------------------------------------------------------- |
| **CSS Organisation**    | 5     | External stylesheet linked; `:root` variables; tidy code.      |
| **Colour & Typography** | 6     | Consistent palette; readable fonts; styled headings.           |
| **Navigation Styling**  | 6     | Styled navbar, link states, hover, active page.                |
| **Layout**              | 8     | Flexbox used well across layouts; good spacing and alignment.  |
| **Form Styling**        | 5     | Styled inputs, select, textarea, buttons.                      |
| **Responsive & Polish** | 6     | `@media` query works; shadows / radius / transitions applied.  |
| **Consistency**         | 4     | Styles applied consistently across all pages.                  |

### Project Organisation & Deployment (10 marks)

| Criteria              | Marks | Description                                                    |
| --------------------- | ----- | ------------------------------------------------------------- |
| **Folder Structure**  | 3     | Correct `css/` and `images/` folders; clean file naming.      |
| **GitHub Repository** | 3     | Repo created; files uploaded; meaningful commits.             |
| **GitHub Pages**      | 4     | Site deployed and reachable; all images load live.            |

### Total: 100 marks

---

## Grade Boundaries

| Grade | Marks  | Description                   |
| ----- | ------ | ----------------------------- |
| A     | 85-100 | Excellent work                |
| B     | 70-84  | Good work, meets requirements |
| C     | 50-69  | Satisfactory                  |
| D     | 40-49  | Below expectations            |
| F     | 0-39   | Incomplete                    |

---

## Tips for Success

1. Sketch each page and pick your colour scheme before you code.
2. Build all HTML first, then style progressively (base → layout → polish).
3. Test every navigation link and confirm each image loads.
4. Click each `<label>` — it should focus its input (proves `for`/`id` pairing).
5. Resize the browser to check your `@media` query.
6. Free images: [Unsplash](https://unsplash.com) and [Pexels](https://pexels.com). Reference W3Schools / MDN for syntax.

---

## Academic Integrity

This is an **individual project**. You **may**:

- Use class notes, source code, and course materials.
- Reference W3Schools, MDN, and other documentation.
- Ask conceptual questions in the group chat.
- **Use AI tools to understand concepts or debug errors.**

You may **NOT**:

- Have AI **generate** your website (HTML, CSS, or content) — AI is a tutor, not a ghostwriter.
- Copy another student's code.
- Submit work that is not your own.
- Share your code with other students.

**Plagiarism or AI-generated submissions will result in a zero grade and may
lead to further disciplinary action.**

---

## Getting Help

- **WhatsApp Group** — ask questions, share challenges.
- **In-Person Sessions** — hands-on help.
- **Office Hours** — `[TBD]`.

---

## Important Dates

| Date    | Event                                        |
| ------- | -------------------------------------------- |
| `[TBD]` | Project assigned                             |
| `[TBD]` | Progress review session                      |
| `[TBD]` | **Final submission deadline (11:59 PM GMT)** |

> ⚠️ **Late submissions** lose 10 marks per day, up to 3 days. After 3 days,
> submissions are not accepted.

---

_By Omar Jasseh_ · _Course Instructor_
_JCC — Where Users Become Builders_
