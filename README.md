# 🍽 MealCraft — Meal Planner & Recipe Manager

> A fully offline, single-file web application for managing recipes, planning meals, and organizing your grocery shopping — no installation, no server, no internet required.

---

## 📦 What's Inside

| File | Description |
|------|-------------|
| `index.html` | The complete application — open in any modern browser |
| `README.md` | This file — setup, usage, and feature overview |
| `DOCUMENTATION.md` | Full technical and user documentation |
| `LICENSE` | MIT License |

---

## 🚀 Quick Start

1. Download `index.html`
2. Open it in any modern browser (Chrome, Firefox, Edge, Safari)
3. No installation, no internet connection, no server needed
4. All data is saved automatically in your browser's `localStorage`

> ⚠️ **Important:** Data is stored per browser. Clearing your browser data or using a different browser will not carry over your saved meals and grocery list.

---

## 🔐 Default Passphrase

Editing and deleting meals and grocery items requires passphrase authentication.

**Default passphrase: `1234`**

To change it, see the [Changing the Passphrase](#-changing-the-passphrase) section in `DOCUMENTATION.md`.

---

## ✨ Features at a Glance

- **Manage Meals** — Add, edit, view, and delete recipes with ingredients and cooking steps
- **Meal Planner** — Auto-generate a 1–7 day random meal plan by consumer type
- **Custom Meal Plan** — Hand-pick meals and build your own plan
- **Grocery List** — Manual checklist with auto-aggregated ingredients from your plans
- **Search** — Live search on both the Manage Meals and Custom Meal tabs
- **Dark Mode** — Toggle between light and dark themes
- **Print / Export** — Full print layout with meal plan, ingredients, steps, and grocery list

---

## 🌐 Browser Compatibility

| Browser | Supported |
|---------|-----------|
| Chrome 90+ | ✅ |
| Firefox 90+ | ✅ |
| Edge 90+ | ✅ |
| Safari 15+ | ✅ |
| Opera 80+ | ✅ |

> `crypto.subtle` (used for passphrase hashing) requires a **secure context**. Opening `index.html` directly from your filesystem works in Chrome and Edge. Firefox may require the file to be served over `http://localhost`. See `DOCUMENTATION.md` for details.

---

## 🛠 Tech Stack

- **HTML5** — Semantic, accessible markup
- **CSS3** — Custom properties, CSS Grid, Flexbox, `clamp()` fluid type scale
- **Vanilla JavaScript (ES2020+)** — No frameworks, no dependencies
- **Web Crypto API** — SHA-256 passphrase hashing via `crypto.subtle`
- **localStorage** — Client-side persistence

---

## 📄 License

MIT License — see `LICENSE` for details.
