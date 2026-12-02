# Portfolio Web Page: GoMyCode HTML Checkpoint

This is my personal portfolio page, built with plain HTML for the GoMyCode Full-Stack Software Engineering program (Checkpoint 2).

I'm a direct-response marketer in Nairobi, now learning to build software. The page introduces who I am, shows my work, lists my experience, and has a way to contact me.

---

## The Brief

The checkpoint asked for a portfolio page that:

- uses **semantic tags**
- includes a **video or audio** element
- uses **local links, lists, or tables**
- uses an **HTML form**

It also had to include:

1. A navbar with **Home, About, Work, Resume, Contact**
2. **About**, **Work**, **Resume**, and **Contact** sections (Contact built with a form)
3. A page **footer**

The layout was inspired by [this tribute page example](https://github.com/The-Marcy-Lab-School/tribute-page-image/blob/main/tribute-page-image.png).

---

## How Each Requirement Was Met

| Requirement | Where it is in the page |
|---|---|
| Semantic tags | `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, `<address>` |
| Video | Embedded YouTube showreel (`<iframe>`) in the **Work** section |
| Local links | Navbar links jump to `#about`, `#work`, `#resume`, `#contact` |
| Lists | Skills list in **About**, education list in **Resume**, nav menu |
| Table | "Experience at a glance" table with `<caption>`, `<thead>`, `<tbody>`, `scope` headers |
| HTML form | **Contact** form: text, email, tel, select dropdown, textarea, submit button, with `<label for>` and `required` validation |
| Footer | Email and phone links, location, social links, copyright |

---

## Page Sections

- **Header & Navbar**: name and the five navigation links
- **Hero**: short intro and a "Get in touch" button
- **About**: photo, background in paid ads, the move into software engineering, and the tools I work with
- **Work**: a video walkthrough of systems I've built
- **Resume**: downloadable CV (PDF), education, and an experience table
- **Contact**: a form to send me a message
- **Footer**: contact details and social links

---

## Project Structure

```
HTML-Project-1/
├── html-folder/
│   └── portfolio-site.html   ← this checkpoint (HTML only)
├── css-project/              ← the next checkpoint (CSS restyle)
├── images/
│   ├── enoch.png             ← profile photo
│   └── html5.png             ← favicon
├── CV (1).pdf                ← downloadable resume
└── README.md
```

---

## How to View It

1. Clone the repo:
   ```bash
   git clone https://github.com/oguna-design/HTML-Project-1.git
   ```
2. Open `html-folder/portfolio-site.html` in your browser.

No installs or build steps. It's just HTML.

---

## What I Practised

- Structuring a full page with semantic HTML instead of a pile of `<div>`s
- Linking within a page using `id` anchors
- Embedding media with `<iframe>`
- Building an accessible table (`<caption>`, `scope`)
- Building forms with labels, input types, a dropdown, and built-in validation
- Linking local files (images, the CV download) with relative paths

---

## Built With

- HTML5
- VS Code
- Git & GitHub

---

**Author:** Enoch Oguna · [GitHub](https://github.com/oguna-design)
