# 🍽️ LET'S EAT — Premium Food Delivery

> *Savour Every Bite* — A production-ready landing page for a premium food delivery brand, built with pure HTML & CSS.

---

## 📸 At a Glance

| | |
|---|---|
| **Brand** | LET'S EAT |
| **Tagline** | Premium Food Delivery — Crafted with Care |
| **Design Theme** | 🥃 Whisky Peat |
| **Tech Stack** | HTML5 + Vanilla CSS3 |
| **Typography** | Playfair Display · Lora (Google Fonts) |
| **Responsive** | ✅ Desktop · Tablet · Mobile |

---

## 🎨 Design System — "Whisky Peat"

The entire page follows the **Whisky Peat** design language — inspired by peated scotch whisky. Think: smoke-black nights, oak barrel warmth, and a single burnt-orange flame that drives every interaction.

### 🖤 Color Palette

| Swatch | Token | Hex | Usage |
|:---:|---|---|---|
| ⬛ | **Neutral** | `#0F0B08` | Page foundation — the darkest peat-smoke black |
| 🟫 | **Surface** | `#1A130E` | Cards, alternating sections, elevated areas |
| 🟡 | **Primary** | `#F0E6D1` | Headlines, core text — aged parchment tone |
| 🟤 | **Secondary** | `#A89574` | Captions, borders, metadata — barrel oak |
| 🟠 | **Tertiary** | `#D17A2C` | **The accent.** Buttons, CTAs, interactive elements — burnt orange |

#### 🚦 Color Rules

- ✅ **DO** — Use Tertiary (`#D17A2C`) for exactly **one action** per screen
- ✅ **DO** — Let Neutral carry the composition — negative space is a feature
- ❌ **DON'T** — Introduce gradients. This system is intentionally flat
- ❌ **DON'T** — Mix Tertiary with alternate accents. The single-accent rule is load-bearing

---

### ✏️ Typography

All fonts are loaded via [Google Fonts](https://fonts.google.com/) — no local installs needed.

| Style | Font Family | Size | Weight | Extra |
|---|---|---|---|---|
| **Display** | Playfair Display | `5rem` | 700 | `letter-spacing: -0.02em` |
| **H1** | Playfair Display | `2.4rem` | 600 | — |
| **H2** | Playfair Display | `2rem` | 600 | — |
| **H3** | Playfair Display | `1.4rem` | 600 | — |
| **Body** | Lora | `1.02rem` | 400 | `line-height: 1.7` |
| **Label** | Lora | `0.74rem` | 600 | `letter-spacing: 0.2em` · UPPERCASE |

> 💡 **Playfair Display** brings editorial elegance to headings. **Lora** provides a warm, readable serif for body content. Together they feel like a high-end restaurant menu.

---

### 📐 Spacing & Rounding

| Token | Value |
|---|---|
| `--spacing-sm` | `8px` |
| `--spacing-md` | `16px` |
| `--spacing-lg` | `32px` |
| `--rounded-sm` | `2px` |
| `--rounded-md` | `4px` |
| `--rounded-lg` | `6px` |

> Minimal rounding is intentional — keeps the design sharp and premium. No bubbly pill-shaped buttons here.

---

## 📂 File Structure

```
📁 CSS selectors/
├── 📄 index.html      ← Full landing page (HTML5 semantic markup)
├── 🎨 styles.css      ← Complete styling (Whisky Peat design system)
└── 📖 README.md       ← You are here!
```

Only **two files** power the entire page — no frameworks, no build tools, no JavaScript. Just clean HTML and CSS.

---

## 🏗️ Page Sections

The landing page is broken into **7 distinct sections**, each serving a clear purpose:

| # | Section | ID | Purpose |
|:---:|---|---|---|
| 1 | 🧭 **Navigation** | `header` | Sticky nav bar — brand logo on left, links on right, CTA button |
| 2 | 🏠 **Hero** | `#home` | Display heading "Savour Every Bite" + hero image + quick links |
| 3 | 📖 **About** | `#about` | Brand story + 8 key value propositions in a 2-column grid |
| 4 | 🏆 **Featured Restaurants** | `#best-restaurants` | 4 restaurant cards with side-by-side image + details layout |
| 5 | ⭐ **Editor's Pick** | `#top-restaurants` | Numbered list of 5 hand-picked restaurants with accent badges |
| 6 | 🔥 **Most Ordered** | `#best-sellers` | 4 food item cards with alternating image layout |
| 7 | 📞 **Contact** | `#contact` | Contact form with styled inputs (name, email, mobile, message) |
| 8 | 🦶 **Footer** | `footer` | Brand, legal links, social media icons |

---

## 🧩 Component Breakdown

### 🔘 Primary Button (`.btn`)
```css
background-color: #D17A2C;    /* Tertiary accent */
color: #F0E6D1;               /* On-primary text */
border-radius: 4px;           /* Sharp, not round */
font-size: 0.74rem;           /* Label-sized */
letter-spacing: 0.2em;        /* Wide tracking */
text-transform: uppercase;    /* All caps */
```

### 🃏 Restaurant / Food Card
```
┌──────────────┬────────────────────────────┐
│              │  Restaurant Name           │
│    IMAGE     │  Description paragraph     │
│  (360px)     │  Rating · Location · Time  │
│              │  [ Order Now ]             │
└──────────────┴────────────────────────────┘
```
- Uses **CSS Grid** (`grid-template-columns: 360px 1fr`)
- Image fills the left column, text content fills the right
- Hover lifts the card with a subtle `translateY(-4px)` + shadow

### 📝 Form Inputs
- Minimal border (`1px solid` with low-opacity secondary)
- On focus: tertiary-colored border + soft glow ring
- Placeholder text uses faded secondary color

---

## 🖼️ Images

All images are **real, high-quality photographs** sourced from [Unsplash](https://unsplash.com/) — no dummy placeholders.

| Image | Source | Quality |
|---|---|---|
| Hero — gourmet plated dish | Unsplash | `w=1200, q=85` |
| Restaurant interiors (×4) | Unsplash | `w=800, q=85` |
| Food items — burger, pizza, biryani, pancakes (×4) | Unsplash | `w=800, q=85` |
| Social icons — LinkedIn, Twitter, YouTube, Instagram | Flaticon | `28×28px` |

> All images use `auto=format` for browser-optimized delivery (WebP where supported).

---

## 📱 Responsive Breakpoints

| Breakpoint | What Changes |
|---|---|
| `≤ 1024px` | Cards stack to single column · About grid becomes 1-column |
| `≤ 768px` | Nav wraps · Hero title shrinks to `2.8rem` · Section padding reduced |

---

## ✨ Interactions & Micro-Animations

| Element | Effect |
|---|---|
| 🃏 Cards | `translateY(-4px)` on hover + deeper shadow |
| 🔘 Buttons | `translateY(-2px)` on hover + warm glow shadow |
| 📷 Images | `scale(1.02)` on hover — subtle zoom |
| 📋 List items | `translateX(8px)` slide-right on hover |
| 🧭 Nav links | Background fills on hover |
| 📄 Sections | `fadeInUp` entrance animation |

> ♿ All animations respect `prefers-reduced-motion` — disabled for users who prefer no motion.

---

## 🛠️ How to Run

No build step. No dependencies. Just open the file:

```bash
# Option 1 — Double-click
Open index.html in any modern browser

# Option 2 — VS Code Live Server
Right-click index.html → "Open with Live Server"

# Option 3 — Python quick server
cd "CSS selectors"
python -m http.server 8000
# Then visit http://localhost:8000
```

---

## 🧠 Design Principles

1. **Single Accent Rule** — Burnt orange (`#D17A2C`) is the only color that drives interaction. It is never diluted with other accents.

2. **Flat, Not Gradient** — The Whisky Peat system is intentionally flat. No gradients, no glass effects. Depth comes from layered surface colors.

3. **Typography Hierarchy** — Playfair Display creates clear visual weight at display/heading level. Lora provides warmth and readability at body level. Labels use Lora too, but at `0.74rem` with wide letter-spacing and uppercase — creating a distinct "label" voice.

4. **Negative Space** — The dark neutral background is a feature, not a void. Generous padding and spacing let the content breathe.

5. **No Emoji in UI** — The production page avoids emoji in favour of clean typography and structured layout. Emoji belongs in documentation (like this README!), not in the product.

---

## 📜 License

This project is built for educational and portfolio purposes.  
Images are sourced from [Unsplash](https://unsplash.com/) (free to use) and [Flaticon](https://www.flaticon.com/) (attribution required for free tier).

---

<p align="center">
  <strong>LET'S EAT</strong> · Crafted with care 🤎
</p>
