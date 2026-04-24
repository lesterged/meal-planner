# Meal Planner & Recipe Manager — User Documentation

## Overview

The Meal Planner & Recipe Manager is a fully offline, single-page web application that helps you plan daily meals, manage recipes, generate grocery lists, and consolidate cooking steps — all stored securely in your browser. No internet connection or installation is required after opening the file.

---

## Getting Started

### How to Open the App

1. Download the `meal-planner.html` file to your computer.
2. Double-click the file to open it in any modern web browser (Chrome, Firefox, Edge, or Safari).
3. The app runs entirely offline — no login or internet connection needed.

### Data Storage

All your meal data is automatically saved in your browser's **localStorage** under the key `"meals"`. Data persists across page refreshes and browser restarts, as long as you use the same browser on the same device.

> ⚠️ **Note:** Clearing your browser's site data or cache will erase saved meals. Export or print your plan regularly as a backup.

---

## App Structure

The app has two main tabs accessible from the top navigation:

| Tab | Purpose |
|-----|---------|
| 🍽️ **Manage Meals** | Add, view, edit, and delete meal entries |
| 📅 **Meal Planner** | Generate a randomized weekly plan, grocery list, and cooking steps |

---

## Tab 1: Manage Meals

This is the primary tab for building your meal library.

### Searching & Filtering Meals

At the top of the Manage Meals tab, a **Filter Bar** lets you quickly find meals:

| Control | Function |
|---------|----------|
| 🔍 **Search box** | Type any keyword to search by meal name or ingredient in real time |
| **Category dropdown** | Filter by Breakfast, Lunch, or Dinner |
| **Consumer Type dropdown** | Show only Adult or Toddler meals |
| **Sort dropdown** | Sort meals A → Z, Z → A, or by Newest |
| **Result counter** | Displays how many meals match the current filters (e.g., "3 of 8 meals") |
| **Clear filters** | Resets all filters and search back to default |

### Meal Grouping

Meals are automatically grouped into two sections:

- 👤 **Adult Meals** — meals tagged for adults
- 🧒 **Toddler Meals** — meals tagged for toddlers

Each group shows a count badge. When a consumer type filter is active, only the relevant group is displayed.

---

### Adding a Meal

1. Click the **+ Add Meal** button in the top-right of the Manage Meals tab.
2. Fill in the meal form:

| Field | Description | Required |
|-------|-------------|----------|
| **Meal Name** | Name of the dish (e.g., "Chicken Adobo") | ✅ Yes |
| **Prep Time** | Estimated preparation time (e.g., "30 mins") | No |
| **Categories** | Select one or more: Breakfast, Lunch, Dinner | ✅ Yes |
| **Consumer Type** | Choose Adult or Toddler | ✅ Yes |
| **Ingredients** | Add individual ingredients as separate line items | No |
| **Steps** | Add ordered cooking steps | No |

3. Click **Save Meal** to add the meal to your library.

#### Adding Ingredients

- Click **+ Add Ingredient** to add a new ingredient row.
- Type the ingredient in the text field (e.g., "2 cups rice").
- Click the ✖ icon to remove an ingredient.

#### Adding Cooking Steps

- Click **+ Add Step** to add a new step row.
- Type the step description.
- Use the **▲ Up** and **▼ Down** arrow buttons to reorder steps.
- Click the ✖ icon to remove a step.

---

### Viewing a Recipe

Click the **👁 View Recipe** button on any meal card to open a full recipe view, including:

- Category tags and consumer type
- Prep time
- Full ingredients list
- Numbered cooking steps

---

### Editing a Meal 🔐

Editing is **passphrase-protected**.

1. Click the **✏️ Edit** button on a meal card.
2. A passphrase prompt will appear — enter the correct passphrase.
3. If the passphrase is correct, the Edit Meal form opens pre-filled with the meal's existing data.
4. Make your changes and click **Save Meal**.

> If the passphrase is incorrect, an error message will appear and you can try again. The UI will not freeze.

---

### Deleting a Meal 🔐

Deleting is **passphrase-protected**.

1. Click the **🗑 Delete** button on a meal card.
2. A passphrase prompt will appear — enter the correct passphrase.
3. If correct, the meal is permanently removed from your library.

---

## Tab 2: Meal Planner

This tab generates a complete meal plan, grocery list, and cooking steps based on your saved meals.

### Generating a Meal Plan

1. Set the **Number of Days** (1 to 7).
2. Choose the **Consumer Type** (Adult, Toddler, or Both).
3. Click **Generate Plan**.

The planner will:

- Assign a **Breakfast**, **Lunch**, and **Dinner** for each day.
- Use only meals matching the selected consumer type.
- Match each slot to the correct category (e.g., only Breakfast-tagged meals appear in the Breakfast slot).
- Avoid repeating meals across days where possible. If the pool is too small, meals may repeat.

> ⚠️ If no meals exist for a particular category and consumer type, an error message will appear for that slot.

---

### Grocery List 🛒

After generating a plan, expand the **Grocery List** section to see a merged, deduplicated list of all ingredients across the entire plan.

- Ingredients are combined from all planned meals.
- Duplicate ingredients (case-insensitive) are automatically removed.
- The list is ready to screenshot, print, or use as a shopping reference.

---

### Cooking Steps 👨‍🍳

Expand the **Cooking Steps** section to see a structured breakdown of all cooking steps, organized by day and meal:

- Each day is listed with a label (e.g., "Day 1 — Monday").
- Under each day, each meal slot (Breakfast, Lunch, Dinner) lists its numbered cooking steps.
- Meals with no steps are automatically skipped.

---

## Export & Print Features

Once a meal plan is generated, two export buttons appear:

| Button | Action |
|--------|--------|
| 🖨️ **Print** | Opens the browser's print dialog |
| 📄 **Export to PDF (Print)** | Opens the print dialog; select "Save as PDF" in your browser's print options |

When printing:
- The app header, tab navigation, filter bar, and all buttons are hidden.
- Only the **Meal Plan**, **Grocery List**, and **Cooking Steps** are printed.

---

## Security — Passphrase Protection 🔐

Edit and Delete actions are protected by a **SHA-256 hashed passphrase** using the browser's Web Crypto API. The plain-text passphrase is never stored anywhere in the app or in localStorage — only the hash is stored as a constant in the code.

### Default Passphrase

```
admin1234
```

### Changing the Passphrase

To set your own passphrase:

1. Open your browser's **DevTools Console** (press `F12` → Console tab).
2. Run the following command, replacing `"your-passphrase"` with your desired passphrase:

```javascript
crypto.subtle.digest("SHA-256", new TextEncoder().encode("your-passphrase"))
  .then(b => Array.from(new Uint8Array(b)).map(x => x.toString(16).padStart(2, '0')).join(''))
  .then(console.log)
```

3. Copy the output hash string.
4. Open `meal-planner.html` in a text editor.
5. Find the line:

```javascript
const APP_PASSPHRASE_HASH = "ac9689e2272427085e35b9d3e3e8bed88cb3434828b43b86fc0596cad4c6e270";
```

6. Replace the hash value with your new hash.
7. Save the file and reopen it in your browser.

> ✅ Keep the passphrase private. Anyone with access to the file can change the hash if they open it in a text editor.

---

## Meal Data Structure

Each meal is stored with the following fields:

```json
{
  "id": "unique-string",
  "name": "Meal Name",
  "categories": ["Breakfast", "Lunch", "Dinner"],
  "ingredients": ["Ingredient 1", "Ingredient 2"],
  "steps": ["Step 1", "Step 2"],
  "prepTime": "30 mins",
  "consumerType": "Adult"
}
```

---

## Tips & Best Practices

- **Add at least one meal per category (Breakfast, Lunch, Dinner)** before generating a plan, otherwise some slots will show "No meal available."
- **Add meals for both Adult and Toddler** if you plan to use the "Both" consumer filter.
- **Use descriptive ingredient names** (e.g., "2 cups jasmine rice" instead of just "rice") so the grocery list is actionable.
- **Print or export your plan** regularly since clearing browser data will erase all saved meals.
- **Use the Sort A → Z** option to quickly scan your full meal library alphabetically.

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Escape` | Close any open modal (Add/Edit Meal, View Recipe, Passphrase prompt) |
| `Enter` (in passphrase field) | Submit the passphrase |

---

## Troubleshooting

| Problem | Solution |
|---------|---------|
| Passphrase not working | Ensure you are using the correct passphrase. Default is `admin1234`. Check for extra spaces. |
| Meals not saving | Check that your browser allows localStorage. Try a different browser. |
| Meal plan slots show "No meal available" | Add meals with the correct category and consumer type tags. |
| Print cuts off content | Use the browser's print preview to adjust margins or scale. |
| App looks broken | Open in a modern browser (Chrome, Firefox, Edge, or Safari). Internet Explorer is not supported. |

---

*Meal Planner & Recipe Manager — Single-file offline app. All data stored locally in your browser.*
