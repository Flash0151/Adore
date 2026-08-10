# Adore — Restaurant & Cafe Website

A polished, production-quality demo website built for pitching **Adore Restaurant & Cafe** in Ismailia, Egypt.

> **Demo / pitch site.** No real menu items, prices, social media accounts, or specific claims have been fabricated. Every replaceable field is clearly marked.

---

## 📁 File overview

| File | What it is | When to edit it |
| --- | --- | --- |
| `index.html` | **Arabic (default).** All page content + structured data (JSON-LD) | When you want to change Arabic text, the menu, hours, or SEO/structured data |
| `en.html` | **English** mirror of the site (same content, same structure) | When you want to change the English text |
| `styles.css` | All visual styling (incl. RTL + Arabic-font overrides) | When you want to change colours, fonts, spacing, or layout |
| `main.js` | Mobile menu, scroll animations, sticky header, language persistence | Rarely — only if you want to change interactions |
| `README.md` | This file | — |

There is **no build step**. Open `index.html` directly in a browser to preview, or upload all files to any static host (Netlify, Vercel, Cloudflare Pages, GitHub Pages, etc.).

> **Note on the two files:** `index.html` is `<html lang="ar" dir="rtl">` (Arabic, right-to-left) and is the default landing page. `en.html` is `<html lang="en" dir="ltr">` (English). Keep the two in sync when you edit content — both carry a full copy of every section.

---

## 🌐 Languages (Arabic default + English)

The site ships bilingual:

- **`index.html` — Arabic (default).** Loads with `dir="rtl"`; Arabic web fonts (Tajawal + El Messiri) load automatically. RTL mirroring + Arabic typography live in `styles.css` under the `/* 22. RTL OVERRIDES */` block.
- **`en.html` — English.** Standard LTR.

**Switching:** every page has a language button in the desktop nav and inside the mobile menu (a globe/العربية / English tile). Clicking it:

1. saves the choice to `localStorage` (`adore-lang` = `ar` | `en`), and
2. navigates to the matching file.

On the next visit, a tiny `<head>` script reads that stored value and silently redirects to the visitor's last-chosen language — so the default (Arabic) shows for first-time visitors, and returning visitors land on whatever they picked.

> To change which language is the *default* for brand-new visitors, swap which file is the "entry": keep `index.html` as Arabic (recommended for an Egyptian audience) or rename/repoint as needed. The redirect logic in both files' `<head>` keeps them in sync.

**Editing copy in both languages:** the two files are independent copies. When the real menu, hours, or wording are finalised, make the same change in *both* `index.html` and `en.html` (and the JSON-LD block in each). The language button and persistence logic don't need touching.

---

## ✏️ Edit-by-section guide

> Tip: open `index.html` in any text editor and use **Find & Replace** (`Ctrl/Cmd + F`) with the placeholders below.

### 1. Business name & tagline
Search for: `Adore`

- Hero `<h1>` and the `Adore` wordmark in the header and footer
- Page `<title>` and meta description (top of file, inside `<head>`)
- Footer copyright

### 2. Phone, WhatsApp, links
Search the file for: `201200827080` and `0120 082 7080`

- Replace with the new number (Egypt format: `+20` + 10-digit mobile, drop leading 0)
- Update the `tel:` href, the `wa.me/` link, the JSON-LD `telephone`, the visible number in header / hero / contact / footer

### 3. Address
Search for: `Street Golf Club, Al Temsah` and `Ismailia`

- Section: Location card address
- Section: Footer address
- Section: Google Maps iframe `src=` and the two `<a href=…>` "Get Directions" / "View on Google Maps" buttons (just update the encoded URL)

### 4. Opening hours
The hours are currently dummy data: every day shows `10:00 صباحاً – 1:00 صباحاً` (Arabic) / `10:00 AM – 1:00 AM` (English), because the only verified fact from the brief is the **1:00 AM closing time**.

Each `<div class="hours-row">` row represents one day. Replace the opening time (and confirm the closing time) with the real values in **both** `index.html` and `en.html`.

You may also want to update the JSON-LD `<script type="application/ld+json">` block near the top of each file:

```jsonc
"openingHoursSpecification": [
  {
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"],
    "opens": "10:00",
    "closes": "01:00"
  }
]
```

> ⚠️ The user-supplied brief said the business "is currently listed as closing at 1 AM" — that's the only verified data point. **Confirm actual opening hours with the business before going live.**

### 5. Menu
The site is pre-filled with realistic **dummy** dishes, prices, and descriptions (e.g., Ful Medames `E£ 65`, Grilled Kofta `E£ 195`, Cappuccino `E£ 65`, Baklava `E£ 85`) so the layout looks finished in the pitch. Swap them for the real menu when it's ready.

- Each `<li class="menu-item">` is one dish
- The first text node inside `<h4>` is the dish name
- The `<p class="menu-desc">` immediately below is the description
- The `<span class="menu-price">` is the price (e.g., `E£ 165`)
- To add a dish: copy any existing `<li class="menu-item">…</li>` block and paste it inside the same `<ul class="menu-list">`
- To add a whole new category: copy one `<div class="menu-category">…</div>` block

> ⚠️ The dummy menu exists in **both** `index.html` (Arabic) and `en.html` (English). Edit the matching version for each language.

The four categories (`Small Plates` / `المقبلات الصغيرة`, `Signature Mains` / `الأطباق الرئيسية المميّزة`, `Coffee & Hot Drinks` / `القهوة والمشروبات الساخنة`, `Cold Drinks & Desserts` / `المشروبات الباردة والحلويات`) are real-world examples — replace them with whatever structure the real menu uses.

### 6. Photography
Search for: `https://images.unsplash.com/`

There are seven Unsplash images used as demo photography. Replace any URL with your own hosted image.

Recommended image sizes (Unsplash gives you a CDN with on-the-fly resizing):

| Slot | Current URL | Suggested size |
| --- | --- | --- |
| Hero | `photo-1517248135467-4c7edcad34c4` | ≥ 1920×1080, landscape |
| About | `photo-1414235077428-338989a2e8c0` | ≥ 1200×1500, portrait |
| Gallery × 6 | see file | ≥ 1200×1200, square or landscape |

> 💡 For best performance, export photos as `.webp` and host them yourself before going live.

### 7. Reviews
Search for: `<article class="review-card">` and `Highlight from Google reviews`

Each `<article>` is one review card:

- `<h3 class="review-card-title">` — short title (e.g., "Great food, well worth returning for.")
- `<p class="review-card-body">` — short summary, with a bold "Summary of customer feedback:" prefix
- `<p class="review-card-source">` — attribution (e.g., "— Ahmed M. · Google review")

> ⚠️ The current reviews are clearly labelled as **summaries** of recurring themes, not direct quotes. When the business is signed on, replace them with real quotes from real customers — with their permission.

### 8. SEO & structured data
Near the top of `index.html`, inside `<head>`:

- `<title>` — sets browser tab + Google title
- `<meta name="description">` — sets Google snippet
- Open Graph + Twitter tags — used when sharing on social media
- The JSON-LD block (`@type: Restaurant`) — used by Google for the "Knowledge Panel" / map result

**To enable exact coordinates on the map (recommended):**

```jsonc
"geo": {
  "@type": "GeoCoordinates",
  "latitude": "30.6042",
  "longitude": "32.2727"
}
```

(Use Google Maps → right-click the pin → "What's here?" to get precise numbers.)

### 9. Logo
The current "logo" is a simple `<span class="brand-mark">A</span>` letterform circle.

To replace with a real logo:

1. Save your logo as `logo.svg` next to `index.html`
2. Replace the `<span class="brand-mark">A</span>` with:
   ```html
   <img src="logo.svg" alt="Adore" class="brand-logo" width="38" height="38" />
   ```
3. Add this to `styles.css`:
   ```css
   .brand-logo { width: 38px; height: 38px; border-radius: 50%; }
   ```

### 10. Colours & fonts
All colours and fonts are defined as CSS custom properties at the top of `styles.css` under `:root { … }`. Change those values to rebrand the whole site in one place.

---

## 🚀 Deployment

### Option A — Netlify Drop
1. Visit [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire `Adore (restaurant & cafe)` folder onto the page
3. Done — you get a live URL

### Option B — GitHub Pages
1. Create a repo, push these files
2. Settings → Pages → Deploy from `main` branch, `/` root
3. Live in ~30 seconds

### Option C — Any web host
Upload `index.html`, `styles.css`, `main.js` to the web root. No build step.

---

## ♿ Accessibility built in

- Semantic landmarks: `<header>`, `<main>`, `<footer>`, `<nav>`, `<address>`, `role="list"` / `role="row"`
- Skip-to-main link (press Tab once on load to reveal)
- Visible keyboard focus styles
- `prefers-reduced-motion` honoured throughout
- Alt text on all informative images
- `aria-expanded` on the mobile menu, `aria-label`s on icon-only buttons
- High colour-contrast typography (WCAG AA on body text)

---

## 🔧 Browser support

Modern evergreen browsers: Chrome, Edge, Firefox, Safari (last 2 versions). Uses standard CSS (Grid, custom properties, clamp), no polyfills required.

---

## ❓ FAQ

**Q: I don't have a real menu yet — is this OK to show clients?**
A: Yes. The site is pre-filled with **clearly dummy** dishes, prices, and hours (flagged in this README and the on-page notes) so the pitch looks finished. The structure is the pitch; the real words come later. Replace the dummy content in both `index.html` and `en.html` when the business supplies it.

**Q: Can I add a real online reservation widget?**
A: Yes — once you pick a provider (OpenTable, Resy, Calendly, WhatsApp booking, etc.), paste its embed code into a new section between `#reviews` and `#location` in `index.html`.

**Q: How do I add social media?**
A: Only once the business confirms the actual handles. The site intentionally ships with **no social icons** to avoid fake links. When ready, add them in the footer `<div class="footer-cols">` block, just before `</div>`.

**Q: The map shows a generic area — how do I get the exact pin?**
A: The current embed uses a Google Maps *search* URL (no API key needed). For a precise pin:
1. Open Google Maps, search the business
2. Click "Share" → "Embed a map" → copy the `<iframe>` code
3. Replace the `<div class="location-map">` `<iframe>` in `index.html` with that code

---

Made for Adore · Demo pitch site · Built with semantic HTML, mobile-first CSS, and zero dependencies.
