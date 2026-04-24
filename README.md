# 🍽️ Meal Planner & Recipe Manager

A fully offline, single-file web application for planning meals, managing recipes, generating grocery lists, and consolidating cooking steps — secured with SHA-256 passphrase hashing.

***

## ✨ Features

- **Meal Library** — Add, view, edit, and delete meals with full recipe details
- **Smart Search & Filters** — Search by name or ingredient; filter by category (Breakfast, Lunch, Dinner) and consumer type (Adult, Toddler); sort A–Z or Z–A
- **Grouped Display** — Meals automatically grouped into Adult and Toddler sections
- **Meal Planner** — Auto-generate a 1–7 day meal plan with randomized, deduplicated assignments per category
- **Grocery List** — Merged, case-insensitive deduplicated ingredient list across your entire plan
- **Cooking Steps** — Structured per-day, per-meal step consolidation
- **Export & Print** — Print-ready layout; export to PDF via the browser print dialog
- **Passphrase Protection** — Edit and Delete actions secured with SHA-256 hashed passphrase via the Web Crypto API
- **Offline-first** — Zero dependencies, zero internet required after download
- **localStorage Persistence** — All data saved automatically in the browser

***

## 🚀 Getting Started

### Requirements

- Any modern web browser: **Chrome**, **Firefox**, **Edge**, or **Safari**
- No installation, no server, no build tools

### Running the App

1. Download `meal-planner.html`
2. Double-click to open it in your browser
3. Start adding meals!

***

## 🔐 Passphrase Protection

Edit and Delete are protected by a **SHA-256 hashed passphrase** using the browser's native Web Crypto API.

**Default passphrase:** `admin1234`

### Changing the Passphrase

Run this in your browser's DevTools Console (`F12` → Console):

```javascript
crypto.subtle.digest("SHA-256", new TextEncoder().encode("your-passphrase"))
  .then(b => Array.from(new Uint8Array(b)).map(x => x.toString(16).padStart(2, '0')).join(''))
  .then(console.log)
```

Copy the output and replace the value of `APP_PASSPHRASE_HASH` in `meal-planner.html`:

```javascript
// 🔐 CHANGE THIS HASH to your own
const APP_PASSPHRASE_HASH = "your-new-hash-here";
```

> ⚠️ Never store the plain-text passphrase in the file. Only the hash is stored.

***

## 📁 Project Structure

```
meal-planner.html          ← Entire application (HTML + CSS + JS)
README.md                  ← Project overview and usage guide
LICENSE.md                 ← MIT License
meal-planner-documentation.md  ← Full user documentation
```

***

## 🗃️ Meal Data Model

Each meal is stored in `localStorage` under the key `"meals"` as a JSON array:

```json
{
  "id": "unique-string",
  "name": "Chicken Adobo",
  "categories": ["Lunch", "Dinner"],
  "ingredients": ["500g chicken", "1/4 cup soy sauce", "1/4 cup vinegar"],
  "steps": ["Marinate chicken for 30 mins", "Sauté garlic", "Add chicken and simmer"],
  "prepTime": "45 mins",
  "consumerType": "Adult"
}
```

***

## 🖨️ Printing & PDF Export

Once a plan is generated, use the **Print** or **Export to PDF (Print)** buttons. The print stylesheet hides all UI chrome — only the meal plan, grocery list, and cooking steps are rendered.

To save as PDF: in the browser print dialog, set the **Destination** to **Save as PDF**.

***

## 🛡️ Security Notes

- No plain-text passphrase is stored anywhere
- No data is sent to any server — everything stays in your browser
- Passphrase verification uses `crypto.subtle.digest("SHA-256", ...)` — a native, tamper-resistant browser API
- localStorage data is scoped to your device and browser only

***

## ⚠️ Known Limitations

- Data is stored in `localStorage` — clearing browser site data will erase all meals
- The app is not multi-device; data does not sync across browsers or devices
- PDF export quality depends on the browser's built-in print renderer
- Internet Explorer is not supported

***

## 📄 License

This project is licensed under the **MIT License**. See [LICENSE.md](LICENSE.md) for full terms.

***

## 📬 Usage Tips

- Add at least one meal per category (Breakfast, Lunch, Dinner) before generating a plan
- Use descriptive ingredient entries (e.g., `"2 cups jasmine rice"`) for a more actionable grocery list
- Print or screenshot your plan regularly as a backup
- Use the **Clear filters** link to reset all search and filter state instantly
