# Omnifood Landing Page

A static, responsive landing page for Omnifood — a fictional premium food delivery service. Built with semantic HTML, custom CSS, and a small jQuery snippet for smooth in-page navigation.

**Live Demo:** [https://creatifycode.github.io/Omnifood-landingPage/](https://creatifycode.github.io/Omnifood-landingPage/)

## Key Features

- **Single-page marketing layout** — hero, features, meals gallery, how-it-works, cities, testimonials, pricing plans, and contact form sections.
- **Responsive design** — mobile/tablet/desktop layouts with media query breakpoints at `1200px`, `1024px`, `768px`, and `480px`.
- **Semantic HTML structure** — uses `header`, `nav`, `section`, `footer`, `figure`, `blockquote`, and `form` elements.
- **Accessibility-minded markup** — image `alt` text, form `label`/`id` pairings, required fields, and `aria-label`s on icon-only social links.
- **Smooth in-page scrolling** — anchor navigation handled with a small inline jQuery script.
- **UI polish** — hover/transition effects on buttons, links, and meal gallery images.
- **Zero-build static site** — no package manager, bundler, or build step required.

## Tech Stack

- **HTML5**
- **CSS3** (custom styles + media queries)
- **JavaScript** (inline script for smooth anchor scrolling)
- **[jQuery 3.5.1](https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js)** (CDN)
- **[Ionicons 8.0.13](https://ionic.io/ionicons)** (CDN)
- **[Google Fonts — Lato](https://fonts.google.com/specimen/Lato)**
- **Vendor CSS (local):** `vendors/css/normalize.css`, `vendors/css/grid.css`

## Project Structure

```text
Omnifood-landingPage/
├── .gitignore
├── index.html
├── README.md
├── resources/
│   ├── css/
│   │   ├── queries.css
│   │   └── style.css
│   └── img/
│       ├── apple.png
│       ├── c1.jpg
│       ├── c2.jpg
│       ├── c3.jpg
│       ├── f1.webp ... f8.webp
│       ├── flogo.jpg
│       ├── france.jpg
│       ├── g.webp
│       ├── hero-image.jpeg
│       ├── india.jpg
│       ├── italy.jpg
│       ├── phone.webp
│       └── usa.jpg
└── vendors/
    └── css/
        ├── grid.css
        └── normalize.css
```

## Local Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Creatifycode/Omnifood-landingPage.git
   cd Omnifood-landingPage
   ```
2. Run locally (pick one):
   - Open `index.html` directly in your browser, or
   - Serve the folder with a simple static server (recommended for consistent asset loading):
     ```bash
     python -m http.server 8000
     ```
     Then visit `http://localhost:8000`.

## Deployment

This project is deployed as a static site via **GitHub Pages** from the repository:

- Live URL: [https://creatifycode.github.io/Omnifood-landingPage/](https://creatifycode.github.io/Omnifood-landingPage/)

## Notes & License

- **License:** No license specified.
- **Static demo limitations:** This is a front-end-only demo. The signup/contact form uses `action="#"` and does not submit to a backend, and several footer/app-store/social links are placeholder `href="#"` links.
