# Pizza 38 🍕

> A premium, highly elegant, and responsive single-page landing site for **Pizza 38** (artisanal pizzeria in Bra, Italy), fully prepared for Cloudflare Pages.

---

## 🔗 Live Links & Repository

*   **Live Deployment URL:** [https://pizzeria-38.pages.dev](https://pizzeria-38.pages.dev)
*   **GitHub Repository:** [https://github.com/V1b3Harshal/pizzeria-38-landing-page](https://github.com/V1b3Harshal/pizzeria-38-landing-page)

---

## 🎯 Project Overview & Creative Focus

Pizza 38 showcases a clean, elegant layout that highlights artisanal pizza craftsmanship. It provides a visual menu, user reviews, and structured contact info in a sleek aesthetic format.

### Key Visual & UX Design Decisions:
*   **Artisanal Font Pairing:** Seamlessly integrates Google Fonts (Inter, Bebas Neue, and the elegant handwritten accent font Caveat) to establish an authentic Italian pizzeria vibe.
*   **Dynamic Business Status:** Live Javascript computations immediately verify if the kitchen is currently taking orders based on the restaurant's operational hours.
*   **Responsive Menu Showcases:** Premium layout grids detailing pizza menus and prices clearly across mobile, tablet, and desktop viewports.
*   **Integrated Locations Matrix:** Hosts custom Google Maps overlays and clean review carousels to drive high customer conversion.

---

## 🛠️ Technology Stack & Optimization

*   **Markup:** High-performance semantic **HTML5** structure featuring OpenGraph, SEO meta tags, and structured JSON-LD schemas.
*   **Styling:** Modular vanilla **CSS3** utilizing custom layout grids, transitions, typography variables, active hover effects, and modern styling resets.
*   **Logic:** Native **Vanilla JavaScript** (ES6+) governing opening hours check indicators, responsive header scrolling, and mobile drawers.
*   **Deploy Configuration:** Fully ready for Cloudflare Pages out-of-the-box with:
    *   `wrangler.toml`: Pointed to serve from the root directory `.`.
    *   `package.json`: Configured with an automated build bypass script.

---

## ⚙️ How to Run & Build

### Local Preview
Simply open `index.html` in your browser or run a lightweight static file server in the project directory:
```bash
python -m http.server 8080
```

---

## ☁️ Cloudflare Pages Deploy Configuration

*   **Framework preset:** `None`
*   **Build command:** `npm run build` *(runs our lightweight echo script)*
*   **Build output directory:** `/` *(or leave empty / default to root)*
