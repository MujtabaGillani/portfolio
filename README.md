# Syed Mujtaba Rizwan — Developer Portfolio

A fast, responsive, single-page portfolio for **Syed Mujtaba Rizwan** (Senior Python Backend Developer).
Built with plain **HTML, CSS, and JavaScript** — no build step, no dependencies — so it deploys
straight to **GitHub Pages**.

🔗 **LinkedIn:** [mujtaba-gillani-4000mg](https://www.linkedin.com/in/mujtaba-gillani-4000mg)
📧 **Email:** mujtaba3198@gmail.com

---

## ✨ Features

- 🌗 **Dark & light theme** — toggle in the navbar, remembers your choice (`localStorage`) and respects your OS preference on first visit.
- 📱 **Fully responsive** — looks great on phones, tablets, and desktops.
- 🧭 **Sticky nav** with scroll progress bar and active-section highlighting.
- 🎬 **Subtle animations** — scroll reveals, animated stat counters, hover effects (all disabled for users who prefer reduced motion).
- 🗂️ **Filterable projects** — filter by SaaS / AI / Full-stack / Data.
- ⚡ **Zero dependencies** — only Google Fonts loaded from CDN. Loads instantly.
- ♿ **Accessible & SEO-friendly** — semantic HTML, Open Graph tags, alt text.

---

## 📁 Project structure

```
Portfolio/
├── index.html      # Page markup (hero, about, skills, projects, experience, contact)
├── styles.css      # All styling + theme tokens (dark/light) + responsive rules
├── script.js       # Theme toggle, nav, reveal animations, counters, filters
├── assets/
│   └── profile.jpg  # ← Add your photo here (see below)
└── README.md
```

---

## 🖼️ Add your profile photo

The hero shows your photo in a circular frame. Add it so it appears:

1. Save your headshot as **`assets/profile.jpg`** (a square image, ~500×500px, works best).
2. That's it — the page references `assets/profile.jpg` automatically.

> If the image is missing, the site gracefully falls back to your initials (**SMR**) — so it never looks broken.

> **Note:** the hero references `assets/profile.jpeg`. If you save your photo as `.jpg` instead, update the `src` in `index.html` (or rename the file to `.jpeg`).

---

## 📄 Add your downloadable résumé

The hero has a **"Download Résumé"** button. Make it work:

1. Save your résumé PDF as **`assets/Mujtaba_Gillani_Resume.pdf`**.
2. The button downloads it automatically.

> Using a different filename? Update the `href` of the *Download Résumé* link in `index.html`.

---

## 🚀 Deploy to GitHub Pages

1. **Create a repository** on GitHub (e.g. `portfolio` or `<your-username>.github.io`).

2. **Push these files** to the repo:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo>.git
   git push -u origin main
   ```

3. **Enable Pages:** Repo → **Settings** → **Pages** → under *Build and deployment*,
   set **Source** to `Deploy from a branch`, **Branch** to `main` / `/(root)`, then **Save**.

4. Wait ~1 minute. Your site goes live at:
   - `https://<your-username>.github.io/<repo>/`
   - or `https://<your-username>.github.io/` if you named the repo `<your-username>.github.io`.

> The included **`.nojekyll`** file tells GitHub Pages to serve files as-is (no Jekyll processing).

---

## 🛠️ Run locally

No tooling needed — just open `index.html` in a browser.

For live-reload while editing, use any static server:

```bash
# Python
python -m http.server 8000

# Node (if you have it)
npx serve .
```

Then visit `http://localhost:8000`.

---

## 🎨 Customizing

| Want to change… | Edit… |
|---|---|
| Colors / accent gradient | CSS variables at the top of `styles.css` (`--accent`, `--accent-grad`) |
| Projects | The `.project` cards in `index.html` (set `data-cat` for filtering) |
| Skills | The `.skill-group` chips in `index.html` |
| Experience timeline | The `.tl-item` blocks in `index.html` |
| Stats numbers | `data-count` attributes in the `.stats` section |

---

© Syed Mujtaba Rizwan. Built from scratch with HTML, CSS & JavaScript.
