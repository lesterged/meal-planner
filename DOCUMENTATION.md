# MealCraft — Full Documentation

**Version:** 1.0.0  
**Last Updated:** April 2026  
**File:** `index.html` (single-file SPA)

---

## Table of Contents

1. [Overview](#1-overview)
2. [Getting Started](#2-getting-started)
3. [Tab 1 — Manage Meals](#3-tab-1--manage-meals)
4. [Tab 2 — Meal Planner](#4-tab-2--meal-planner)
5. [Tab 3 — Custom Meal Plan](#5-tab-3--custom-meal-plan)
6. [Tab 4 — Grocery List](#6-tab-4--grocery-list)
7. [Search Functionality](#7-search-functionality)
8. [Passphrase Security](#8-passphrase-security)
9. [Print & Export](#9-print--export)
10. [Data Persistence](#10-data-persistence)
11. [Dark Mode](#11-dark-mode)
12. [Keyboard & Accessibility](#12-keyboard--accessibility)
13. [Changing the Passphrase](#13-changing-the-passphrase)
14. [Troubleshooting](#14-troubleshooting)
15. [Data Models Reference](#15-data-models-reference)
16. [Core Functions Reference](#16-core-functions-reference)
17. [Architecture Notes](#17-architecture-notes)

---

## 1. Overview

MealCraft is a fully self-contained, offline-capable Meal Planner and Recipe Manager built as a single HTML file. It requires no installation, no internet connection, no server, and no external dependencies. All application logic, styles, and scripts are embedded in one file.

**Key capabilities:**

- Create and manage a personal recipe library with ingredients and cooking steps
- Auto-generate randomized meal plans for up to 7 days
- Build custom meal plans by hand-picking recipes
- Maintain a grocery shopping list (manual + auto-aggregated from plans)
- Search meals by name, category, ingredient, prep time, and more
- Secure passphrase protection on destructive actions (edit, delete)
- Full print/export layout for meal plans, grocery lists, and cooking steps

---

## 2. Getting Started

### Opening the App

1. Save `index.html` to your computer
2. Double-click the file, or drag it into a browser window
3. The app loads instantly — no internet required

### First Use

- Navigate using the four tabs at the top: **Manage Meals**, **Meal Planner**, **Custom Meal**, **Grocery List**
- Start by adding meals in the **Manage Meals** tab
- Once meals exist, generate a plan in **Meal Planner** or build one manually in **Custom Meal**
- The **Grocery List** tab aggregates all ingredients from your plans automatically

### Browser Requirements

The app uses `crypto.subtle` for secure passphrase hashing, which requires a **secure context**:

| Environment | Works? | Notes |
|-------------|--------|-------|
| Chrome / Edge — local file | ✅ | Opens directly from filesystem |
| Firefox — local file | ⚠️ | May block `crypto.subtle`; serve via `localhost` if needed |
| Safari — local file | ✅ | Works from filesystem |
| Any browser via `http://localhost` | ✅ | Use `python3 -m http.server` in the file's folder |
| HTTPS server | ✅ | Always works |

**Quick localhost server (if needed):**
```bash
# In the folder containing index.html:
python3 -m http.server 8080
# Then open: http://localhost:8080
```

---

## 3. Tab 1 — Manage Meals

The Manage Meals tab is your recipe library. All meals stored here are available to the Meal Planner, Custom Meal Plan, and Grocery List features.

### Adding a Meal

1. Click the **Add Meal** button (top right of the tab)
2. Fill in the form fields:

| Field | Required | Notes |
|-------|----------|-------|
| **Meal Name** | ✅ | Must be non-empty after trimming whitespace |
| **Prep Time** | No | Free text, e.g. "30 minutes" or "1 hr 15 min" |
| **Categories** | ✅ | Select one or more: Breakfast, Lunch, Dinner |
| **Consumer Type** | ✅ | Select Adult or Toddler |
| **Ingredients** | ✅ | At least one required; add rows with the "+ Add Ingredient" button |
| **Steps** | ✅ | At least one required; add rows with the "+ Add Step" button |

3. Click **Save Meal** to add it to your library

### Managing Ingredients

- Click **+ Add Ingredient** to add a new row
- Type each ingredient in its own row (e.g., "2 cups flour", "1 tsp salt")
- Click the **✕** button on any row to remove it
- At least one non-empty ingredient is required to save

### Managing Steps

- Click **+ Add Step** to add a new numbered step
- Use the **▲ / ▼** arrows on each row to reorder steps
- Steps are automatically renumbered when reordered
- Click **✕** to remove a step
- At least one non-empty step is required to save

### Meal Cards

Each saved meal appears as a card showing:
- Meal name
- Category badges (color-coded: gold = Breakfast, orange = Lunch, teal = Dinner)
- Consumer type badge (green = Adult, pink = Toddler)
- Prep time badge
- Ingredient and step count

**Card action buttons:**

| Button | Action | Requires Passphrase |
|--------|--------|---------------------|
| 👁 View | Opens recipe modal with full ingredients and steps | No |
| ✏️ Edit | Pre-populates form with existing data for editing | ✅ Yes |
| 🗑 Delete | Permanently removes meal (also removes from custom plan) | ✅ Yes |
| ＋ Custom | Adds meal to the Custom Meal Plan | No |

### Editing a Meal

1. Click **✏️ Edit** on the meal card
2. Enter the passphrase when prompted
3. The form opens pre-populated with the meal's current data
4. Make changes and click **Save Meal**

### Deleting a Meal

1. Click **🗑 Delete** on the meal card
2. Enter the passphrase when prompted
3. Confirm the deletion in the confirmation dialog
4. The meal is removed from the library and from any custom plans

> **Note:** Deleted meals that were used in a generated random plan are not retroactively removed from the current plan view, but will not appear in new plans.

---

## 4. Tab 2 — Meal Planner

The Meal Planner generates a randomized meal plan automatically based on your meal library.

### Generating a Plan

1. Select the **Number of Days** (1–7)
2. Select a **Consumer Type** filter:
   - **All** — uses all meals regardless of consumer type
   - **Adult** — only uses meals tagged as Adult
   - **Toddler** — only uses meals tagged as Toddler
3. Click **Generate Plan**

### How Generation Works

For each day, the planner assigns one meal per slot (Breakfast, Lunch, Dinner):

1. Filters your meal library by the selected consumer type
2. Further filters by category matching the slot (e.g., only "Breakfast" meals for the Breakfast slot)
3. Picks randomly from the filtered pool
4. Avoids repeating the same meal across days **if enough unique meals exist**
5. Falls back to allowing repeats if the pool is smaller than the number of days

**If no meals exist for a slot**, the plan shows:  
`"No [Category] meals available for [ConsumerType]"`

### Plan Display

The plan is displayed as a responsive grid of day cards. Each card shows:
- Day number (header)
- Breakfast, Lunch, and Dinner meal names
- Prep time under each meal name

### Clearing the Plan

Click **Clear Plan** to remove the generated plan from the view. This also removes plan meals from the auto-aggregated grocery ingredient list.

---

## 5. Tab 3 — Custom Meal Plan

The Custom Meal Plan tab lets you hand-pick meals and build your own plan without randomization.

### Adding Meals to the Custom Plan

**Method 1 — From the Custom Meal tab:**
1. Use the **"Add from Meal List"** dropdown to select any meal from your library
2. Click **Add to Plan**

**Method 2 — From the Manage Meals tab:**
- Click the **＋ Custom** button on any meal card

Both methods prevent duplicate entries. If you attempt to add a meal already in the plan, a warning toast appears: *"[Meal Name] is already in your custom plan."*

### Managing the Custom Plan

| Button | Action |
|--------|--------|
| 👁 View | Opens the full recipe modal |
| 🗑 Remove | Removes the meal from the custom plan only (does not delete the recipe) |
| **Clear All** | Removes all meals from the custom plan (requires confirmation) |

### Custom Plan & Grocery Aggregation

All meals in the custom plan automatically contribute their ingredients to the **"Aggregated Ingredients"** section in the Grocery List tab. Ingredients are deduplicated case-insensitively.

---

## 6. Tab 4 — Grocery List

The Grocery List tab combines a manual shopping checklist with auto-generated ingredient aggregation from your meal plans.

### Manual Grocery List

#### Adding Items

1. Type an item name in the input field at the top
2. Press **Enter** or click **Add Item**
3. Empty inputs are rejected; whitespace is trimmed automatically

#### Checking Off Items

- Click the **checkbox** next to any item to toggle its completion state
- Completed items appear with strikethrough text and reduced opacity
- The completion state is saved immediately to `localStorage`

#### Editing Items

1. Click the **✏️** button on any item
2. Enter the passphrase when prompted
3. A prompt dialog appears pre-filled with the current text
4. Enter the new text and confirm

#### Deleting Items

1. Click the **🗑** button on any item
2. Enter the passphrase when prompted
3. The item is removed immediately

#### Clearing All Items

1. Click **Clear All** (top right)
2. Confirm the action in the dialog

### Auto-Generated Ingredients Section

Below the manual list, the **"Aggregated Ingredients (From Meal Plans)"** section automatically displays all unique ingredients from:
- All meals in the **Custom Meal Plan**
- All meals in the currently generated **Random Meal Plan**

Ingredients are deduplicated case-insensitively (e.g., "Olive Oil" and "olive oil" count as one). This section is read-only and updates automatically when plans change.

### Cooking Steps Section

Below the ingredients, the **"Cooking Steps (From Meal Plans)"** section shows all cooking steps from planned meals, grouped by:
- **Day** (for the random plan)
- **Custom Meals** (for the custom plan)

Within each group, steps are organized by meal type (Breakfast / Lunch / Dinner) and meal name.

---

## 7. Search Functionality

Live search is available on both the **Manage Meals** and **Custom Meal** tabs.

### How to Search

1. Type in the search box at the top of the tab
2. Results filter instantly as you type — no need to press Enter
3. The number of matching results is shown below the search box (e.g., *"3 meals found"*)
4. Click the **✕** button inside the search box to clear and show all meals

### What Gets Searched

**Manage Meals tab** — searches across:
- Meal name
- Categories (e.g., "Breakfast", "Lunch", "Dinner")
- Consumer type ("Adult" or "Toddler")
- Prep time
- Ingredients list
- Cooking steps

**Custom Meal tab** — searches across:
- Meal name
- Categories
- Consumer type
- Prep time
- Ingredients list

### Search Highlighting

Matching text within meal names is highlighted in gold so you can quickly see why a result was matched.

### Empty Search Results

When no meals match your query, a friendly "No Results Found" empty state is shown with the search term displayed. Clearing the search restores the full list.

---

## 8. Passphrase Security

MealCraft uses passphrase authentication to protect editing and deleting of meals and grocery items.

### Protected Actions

| Action | Tab | Requires Passphrase |
|--------|-----|---------------------|
| Edit a meal | Manage Meals | ✅ |
| Delete a meal | Manage Meals | ✅ |
| Edit a grocery item | Grocery List | ✅ |
| Delete a grocery item | Grocery List | ✅ |

### How Authentication Works

1. Click a protected action (Edit or Delete)
2. A passphrase modal appears
3. Enter the passphrase and press **Enter** or click **Confirm**
4. If correct → the action proceeds
5. If incorrect → an error message appears; you can retry without any lockout

### Security Implementation

- The passphrase is **never stored in plain text** anywhere in the code or `localStorage`
- Authentication uses **SHA-256 hashing** via the browser's native `crypto.subtle` Web Crypto API
- Only the hash of the correct passphrase is stored as a constant in the JavaScript
- Failed attempts show an error message but do not lock the user out

### Default Passphrase

```
1234
```

---

## 9. Print & Export

### Triggering a Print

Click the **Export / Print** button in the Grocery List tab (top right). This calls `window.print()` and opens your browser's print dialog.

### What Prints

The print layout hides all UI chrome (navigation, buttons, forms, input fields) and shows only the content:

- **Full Meal Plan** — both random and custom plans, formatted cleanly
- **Auto-Generated Ingredient List** — all deduplicated ingredients from plans
- **Cooking Steps** — grouped by day and meal type
- **Manual Grocery List** — with checkbox symbols:
  - `☐` for incomplete items
  - `✔` for completed items

### Print Tips

- **Save as PDF** — in the print dialog, change the destination to "Save as PDF"
- **Paper size** — A4 or Letter both work well
- **Margins** — default browser margins are fine; narrow margins give more space
- **Headers/footers** — optionally disable browser-generated headers/footers in the print dialog for a cleaner output

---

## 10. Data Persistence

All data is stored in your browser's `localStorage` under the following keys:

| Key | Contents | Type |
|-----|----------|------|
| `meals` | Your full recipe library | `Meal[]` |
| `customMeals` | Your custom meal plan entries | `Meal[]` |
| `manualGroceryList` | Your manual grocery list items | `GroceryItem[]` |

### Important Notes

- Data is **browser-specific** — data saved in Chrome is not visible in Firefox
- Data is **device-specific** — not synced across devices
- Clearing browser data (cookies, site data, cache) will erase all app data
- The randomly generated meal plan is **not persisted** — it resets on page reload
- All read/write operations are wrapped in `try/catch` to handle corrupted data gracefully

### Backing Up Your Data

To back up manually, open the browser console (`F12` → Console) and run:

```javascript
// Export all data
const backup = {
  meals: localStorage.getItem('meals'),
  customMeals: localStorage.getItem('customMeals'),
  manualGroceryList: localStorage.getItem('manualGroceryList')
};
console.log(JSON.stringify(backup));
```

Copy the output and save it. To restore:

```javascript
// Restore data (paste your backup JSON as the value of `backup`)
const backup = { /* paste your JSON here */ };
if (backup.meals) localStorage.setItem('meals', backup.meals);
if (backup.customMeals) localStorage.setItem('customMeals', backup.customMeals);
if (backup.manualGroceryList) localStorage.setItem('manualGroceryList', backup.manualGroceryList);
location.reload();
```

---

## 11. Dark Mode

The app supports both light and dark color themes.

### Switching Themes

Click the **sun/moon icon** in the top-right corner of the header to toggle between light and dark mode.

### System Preference

On first load, the app automatically respects your operating system's color scheme preference (`prefers-color-scheme` media query). If your system is set to dark mode, the app opens in dark mode.

### Theme Persistence

The selected theme is applied in memory for the current session. It does not persist across page reloads (the system preference is used on each reload). To always use a specific theme, set your OS preference accordingly.

---

## 12. Keyboard & Accessibility

### Keyboard Navigation

| Key | Action |
|-----|--------|
| `Tab` | Move focus to the next interactive element |
| `Shift+Tab` | Move focus to the previous interactive element |
| `Enter` | Activate buttons; submit forms; confirm passphrase |
| `Escape` | Close open modals (recipe view, passphrase prompt) |

### Accessibility Features

- Semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<article>`)
- ARIA roles and labels on tabs, modals, and icon buttons
- `aria-live` regions on search result counts and toast notifications
- Visible `:focus-visible` rings on all interactive elements
- Minimum 44×44px touch targets for all buttons
- Descriptive `alt` and `aria-label` attributes throughout

---

## 13. Changing the Passphrase

To set a new passphrase:

**Step 1 — Generate a SHA-256 hash of your new passphrase**

Open your browser's developer console (`F12` → Console) and run:

```javascript
crypto.subtle.digest("SHA-256", new TextEncoder().encode("your-new-passphrase"))
  .then(b => Array.from(new Uint8Array(b))
    .map(x => x.toString(16).padStart(2, '0'))
    .join('')
  )
  .then(hash => console.log(hash));
```

Copy the 64-character hex string that appears.

**Step 2 — Update the hash in `index.html`**

Open `index.html` in a text editor and find this line (around line 1192):

```javascript
const APP_PASSPHRASE_HASH = "03ac674216f3e15c761ee1a5e255f067953623c8b388b4459d0f6c8f5d7e7a3c";
```

Replace the hash value with your new hash:

```javascript
const APP_PASSPHRASE_HASH = "your-new-64-character-hash-here";
```

**Step 3 — Save the file**

The new passphrase takes effect immediately on next load. Do not write the plaintext passphrase anywhere in the file.

---

## 14. Troubleshooting

### Passphrase Not Working

**Symptom:** Correct passphrase is rejected.

**Check:**
- Ensure Caps Lock is off
- Ensure you are not copying trailing spaces
- If you changed the hash, verify the 64-character hex string was copied completely

**Firefox-specific:** If `crypto.subtle` is unavailable (security error in console), serve the file via `localhost`:
```bash
python3 -m http.server 8080
# Open: http://localhost:8080
```

---

### Data Not Saving

**Symptom:** Meals or grocery items disappear on reload.

**Check:**
- Browser is not in Private/Incognito mode (localStorage is cleared on window close in private mode)
- Browser storage is not full (rare, but possible)
- Site data clearing is not set to automatic in browser settings

---

### App Looks Broken / Layout Issues

**Symptom:** Layout is misaligned or CSS is not applying.

**Check:**
- Use a supported browser (Chrome 90+, Firefox 90+, Edge 90+, Safari 15+)
- Do not open the file inside a browser extension sandbox
- Try a hard refresh: `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (macOS)

---

### Meal Plan Not Generating

**Symptom:** Clicking "Generate Plan" shows empty slots for all days.

**Check:**
- At least one meal must exist in the library (Manage Meals tab)
- Meals must be tagged with the correct category for each slot (Breakfast/Lunch/Dinner)
- If filtering by Adult or Toddler, ensure meals exist with that consumer type AND the required category

---

### Print Output is Missing Content

**Symptom:** Printing only shows some sections.

**Check:**
- Use the **Export / Print** button in the Grocery List tab — it is the only print trigger
- Ensure the browser is not blocking `window.print()` (some popup blockers interfere)
- Try `Ctrl+P` / `Cmd+P` as an alternative

---

## 15. Data Models Reference

### Meal Object

```json
{
  "id": "1714500000000",
  "name": "Grilled Chicken Salad",
  "categories": ["Lunch", "Dinner"],
  "ingredients": ["2 chicken breasts", "1 head romaine lettuce", "Cherry tomatoes"],
  "steps": ["Grill chicken for 6 min per side", "Chop lettuce", "Toss all ingredients"],
  "prepTime": "25 minutes",
  "consumerType": "Adult"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | `string` | ✅ | Unique ID generated from `Date.now()` |
| `name` | `string` | ✅ | Meal name |
| `categories` | `string[]` | ✅ | Subset of `["Breakfast","Lunch","Dinner"]` |
| `ingredients` | `string[]` | ✅ | One item per string |
| `steps` | `string[]` | ✅ | Ordered cooking steps |
| `prepTime` | `string` | No | Free-text duration |
| `consumerType` | `"Adult" \| "Toddler"` | ✅ | Target consumer |

---

### GroceryItem Object

```json
{
  "id": "1714500001234",
  "text": "2 kg chicken breast",
  "completed": false
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | `string` | ✅ | Unique ID generated from `Date.now()` |
| `text` | `string` | ✅ | Item description |
| `completed` | `boolean` | ✅ | Whether the item has been checked off |

---

## 16. Core Functions Reference

### Meal Functions

| Function | Description |
|----------|-------------|
| `loadMeals()` | Reads and parses `meals` from `localStorage`; returns `[]` on error |
| `saveMeals(meals)` | JSON-stringifies and writes meals array to `localStorage` |
| `renderMeals()` | Renders the meal card grid; shows empty state if no meals exist |
| `resetMealForm()` | Clears the add/edit form and hides the panel |
| `editMeal(id)` | Prompts passphrase, then pre-populates form with meal data |
| `deleteMeal(id)` | Prompts passphrase, confirms, then removes meal from storage |
| `viewRecipe(id)` | Opens the recipe modal with full ingredient and step details |
| `addToCustomFromCard(id)` | Adds a meal to `customMeals` storage with duplicate check |

### Planner Functions

| Function | Description |
|----------|-------------|
| `generateMealPlan()` | Reads inputs, builds `currentMealPlan` array, calls `renderMealPlan()` |
| `filterMealsByCategory(category, consumerType)` | Returns meals matching both category and consumer type |
| `clearMealPlan()` | Resets `currentMealPlan` to `[]` and re-renders |

### Custom Meal Functions

| Function | Description |
|----------|-------------|
| `loadCustomMeals()` | Reads `customMeals` from `localStorage` |
| `saveCustomMeals(data)` | Writes custom meals array to `localStorage` |
| `renderCustomMeals()` | Renders the custom plan list; shows empty state if empty |
| `addToCustomMeal()` | Adds selected meal from dropdown; prevents duplicates |
| `removeFromCustom(id)` | Removes a meal from the custom plan |
| `clearCustomPlan()` | Clears all custom meals after confirmation |

### Grocery Functions

| Function | Description |
|----------|-------------|
| `loadGroceryList()` | Reads `manualGroceryList` from `localStorage` |
| `saveGroceryData(data)` | Writes grocery items array to `localStorage` |
| `renderGroceryList()` | Renders checklist items; shows empty state if none |
| `addGroceryItem()` | Reads input, validates, appends new item, re-renders |
| `toggleGroceryItem(id)` | Flips `completed` state and saves |
| `editGroceryItem(id)` | Prompts passphrase, then `prompt()` for new text |
| `deleteGroceryItem(id)` | Prompts passphrase, then removes item |
| `clearGroceryList()` | Clears all items after `confirm()` |
| `printGroceryList()` | Calls `window.print()` |

### Aggregation Functions

| Function | Description |
|----------|-------------|
| `aggregateIngredients(mealList)` | Deduplicates ingredients case-insensitively, returns sorted array |
| `aggregateSteps(mealPlan)` | Groups cooking steps by day and meal type |
| `updateGroceryAggregates()` | Re-renders both the ingredient list and the cooking steps section |

### Security Functions

| Function | Description |
|----------|-------------|
| `hashString(str)` | Async; returns SHA-256 hex digest of input using `crypto.subtle` |
| `verifyPassphrase(input)` | Async; returns `true` if hash of input matches `APP_PASSPHRASE_HASH` |
| `promptPassphrase()` | Returns a Promise that resolves `true` (correct) or `false` (cancelled) |
| `submitPassphrase()` | Handles modal confirm; resolves promise correctly before closing modal |
| `closePassphraseModal()` | Hides modal; resolves pending promise with `false` if still open |

### Search Functions

| Function | Description |
|----------|-------------|
| `filterMealsUI(query)` | Filters and re-renders meal cards matching the query |
| `filterCustomMealsUI(query)` | Filters and re-renders custom meal entries matching the query |
| `clearMealsSearch()` | Clears search input and restores full meal list |
| `clearCustomSearch()` | Clears search input and restores full custom meal list |
| `highlightText(text, query)` | Returns HTML-escaped text with matching segments wrapped in `<mark>` |

---

## 17. Architecture Notes

### Single-File SPA Pattern

The entire application is one HTML file with embedded `<style>` (in `<head>`) and `<script>` (before `</body>`). Tab switching uses JavaScript show/hide with no page reloads. Each tab is a `<div>` with `class="tab-panel"` and `role="tabpanel"`.

### State Management

There is minimal global state. The primary mutable global is `currentMealPlan` (the active random plan array). All other state is read directly from `localStorage` on demand via the `load*` functions. This ensures the UI always reflects the stored state after any mutation.

### Security Architecture

```
User input
    ↓
crypto.subtle.digest("SHA-256")
    ↓
64-char hex string
    ↓ compare
APP_PASSPHRASE_HASH constant
    ↓
true / false → resolve Promise
```

The passphrase modal uses a JavaScript Promise (`promptPassphrase()`) that gates the protected action. The `passphraseResolve` reference is captured **before** the modal is closed to prevent a race condition where `closePassphraseModal()` would nullify the reference before the success branch could call `resolve(true)`.

### CSS Design System

The app uses a full design token system via CSS custom properties:
- **Fluid type scale** — `clamp()`-based sizes from `--text-xs` (12px) to `--text-xl` (36px)
- **4px spacing grid** — all spacing values are multiples of 4px via `--space-N` tokens
- **OKLCH color palette** — warm neutral surfaces (Nexus design system) with teal primary accent
- **Light + dark mode** — via `[data-theme="light"]` / `[data-theme="dark"]` on `<html>`

### localStorage Safety

All reads are wrapped in `try/catch` with fallback to `[]`. Writes are also wrapped to catch `QuotaExceededError`. Corrupted or missing data gracefully degrades to an empty state rather than crashing.
