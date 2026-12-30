# KACIMI Mohamed — Portfolio

![Version](https://img.shields.io/badge/version-3.0-6c63ff?style=flat-square)
![Status](https://img.shields.io/badge/status-live-00d4aa?style=flat-square)
![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-yellow?style=flat-square)

My personal portfolio, in plain HTML, CSS and JavaScript. No framework and no build step. Typed.js, EmailJS, Font Awesome and Google Fonts are loaded from CDNs.

---

## Live Preview

https://medkacimi.github.io/Portfolio/

To run it locally, open `index.html` in a browser. An internet connection is needed for the CDN files.

---

## Tech Stack

| Layer        | Technology                                       |
| ------------ | ------------------------------------------------ |
| Markup       | HTML5 (semantic)                                 |
| Styling      | Custom CSS3 (CSS variables, Grid, Flexbox)       |
| Scripting    | Vanilla JavaScript (ES6+)                        |
| Fonts        | Syne (display) + DM Sans (body) via Google Fonts |
| Icons        | Font Awesome 6                                   |
| Typed effect | Typed.js 2.1                                     |
| Email        | EmailJS                                          |

> Bootstrap is no longer used.

---

## Project Structure

```
Portfolio/
├── index.html                  # Main entry point
├── Readme.md
└── assets/
    ├── css/
    │   └── style.css           # All styles (CSS variables, layout, animations)
    ├── js/
    │   └── main.js             # Interactions, animations, form handling
    └── imgs/
        ├── images.png
        ├── jupyter-logo.png
        ├── cpge_lycee_moulay_idriss_logo.jpg
        └── Youtube_logo.png
```

---

## Features

- **Hero section** — soft radial gradient background, staggered load-in animations
- **Typed.js integration** — cycling role descriptions with custom cursor character
- **Scroll reveal** — IntersectionObserver-powered fade-in on scroll
- **Animated skill bars** — fire when the section enters the viewport
- **Mobile responsive** — hamburger nav, single-column layouts, touch-friendly
- **Floating label form** — contact form with CSS floating label animation
- **Toast notifications** — replaces Bootstrap alerts for form feedback
- **Smooth scroll + active nav** — highlights current section in navbar

---

## Design System

```css
/* Colours */
--bg: #080810;         /* page background */
--accent: #6c63ff;     /* purple, primary accent */
--accent-2: #00d4aa;   /* teal, secondary accent */
--text: #e8e8f0;       /* main text */
--text-muted: #6b6b88; /* muted text and labels */

/* Fonts */
--font-display: 'Syne', sans-serif;  /* headings, brand, numbers */
--font-body: 'DM Sans', sans-serif;  /* body text, labels */
```

To retheme the portfolio, update the CSS variables in `:root` inside `style.css`.

---

## Sections

| #   | Section     | Description                               |
| --- | ----------- | ----------------------------------------- |
| 01  | À propos    | Bio, key skills, stat counters            |
| 02  | Expériences | BI internships and tools used             |
| 03  | Formation   | Vertical timeline of academic history     |
| 04  | Projets     | Project cards with hover overlay          |
| 05  | Compétences | Animated skill bars grouped by category   |
| 06  | Langues     | Language cards with dot-level indicators  |
| 07  | Contact     | Floating label form + EmailJS integration |

---

## EmailJS Configuration

The contact form uses EmailJS. To connect your own account:

1. Create a free account at [emailjs.com](https://www.emailjs.com)
2. Create a service and email template
3. Update these three values in `assets/js/main.js`:

```js
emailjs.init("YOUR_PUBLIC_KEY");
emailjs.send("YOUR_SERVICE_ID", "YOUR_TEMPLATE_ID", templateParams);
```

---

## Customization

**Add a project** — Duplicate a `.project-card` block in `index.html` and update the image, tags, title, description, and GitHub link.

**Update skills** — Edit the `data-width` attribute on `.skill-fill` elements (value = percentage, 0–100) and the percentage text shown next to it.

**Change typed strings** — Edit the `strings` array in `main.js`:

```js
new Typed('#typed-description', {
  strings: ['Your role', 'Another title', '...'],
  ...
});
```

**Adjust colors** — Edit the variables in `:root`. Some colours are set directly, such as the hero gradient, the scrolled navbar and the toast messages in `main.js`.

---

## Author

**KACIMI Mohamed**
M2 Systèmes d'Information et Innovation Numérique (S2IN), en alternance — IAE Savoie Mont Blanc

- [LinkedIn](https://www.linkedin.com/in/mohamed-kacimi/)
- [GitHub](https://github.com/medkacimi)
