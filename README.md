# Weekly Grocery Planner

A single-file web app that plans a week of meals, turns them into one grocery list rounded to real package sizes, and keeps the week inside a budget. It works on its own in any modern browser. AI tools help through copy and paste; the app itself never depends on one.

## Files

| File | What it is |
|---|---|
| `index.html` | The complete app. One file, no build step. |
| `grocery-planner-prompt.md` | A prompt that turns any AI into a meal planner, with the RECIPE and PRICES formats the app reads. |
| `README.md` | This guide. |

## Put it online (free)

**GitHub Pages**
1. Create a public repository and upload the HTML file renamed to `index.html`.
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
3. Your link appears on that page after a minute or two.

**Netlify**
1. Rename the file to `index.html` and put it in a folder.
2. Drag the folder onto app.netlify.com/drop.

No server, account, API key or paid service is needed. The only outside request is for the Fredoka and Inter fonts from Google Fonts; without internet the app falls back to system fonts.

## Where your data lives

- Everything saves automatically to **this browser on this device** (browser local storage).
- It does **not** sync. Your phone, another computer, another browser, or a private window each start empty.
- Clearing your browser's site data deletes it.
- **Your data → Export backup** downloads a `.json` file with all recipes, meal plans, settings, budget, stores, prices and ingredients. **Import backup** restores it after checking the file and asking before anything is replaced. **Undo restore** puts back what you had.
- If a page host blocks downloads (some AI canvases do), use **Copy backup text** and keep the text somewhere safe.
- If the browser refuses to save (some private modes), the app says so and warns you before you close the page.

When the app runs inside Claude as a Claude artifact, it also saves to your Claude account. The portable copy never does.

### Backup file format (version 1)

```json
{
  "app": "weekly-grocery-planner",
  "backupVersion": 1,
  "appBuild": "2026-12-05",
  "exportedAt": "2026-12-05T19:40:00.000Z",
  "theme": "auto",
  "data": { "days": [/* 7 days */], "custom": { "recipes": {}, "items": {} }, "stores": [], "sp": {}, "pm": {}, "...": "..." }
}
```

A backup is rejected, with nothing changed, if it isn't valid JSON, wasn't made by this app, comes from a newer backup version, or has a damaged meal plan, recipe, store list or price table.

## Using any AI

The app does all the math: quantities, package rounding, unit prices, budgets and validation. AI only finds and reads things.

### Recipes
1. **Add a recipe → Paste text → Copy prompt for any AI.**
2. Paste the prompt into Claude, ChatGPT, Gemini or another assistant, along with the recipe text, a link it can open, a video caption or screenshots.
3. Paste the `RECIPE` block it returns and tap **Read recipe**. The app reads the block itself.
4. Review the form. The app never fills in missing information:
   - Missing servings or recipe name: you must fill them in before saving.
   - Missing quantities, units that can't be converted (like cups of shredded cheese into ounces), missing package details for new ingredients, or no instructions: highlighted, listed, and saved only after **Save anyway**.
   - Ingredients without a quantity are kept with the recipe but left off the grocery list, and the recipe is marked **Incomplete** until you finish it.

Inside Claude, **Read recipe** can also read plain recipes and screenshots directly. Those results go through the same review.

### Prices
1. Add your stores under **My stores**.
2. **Copy price-check request** (tick "Only missing or old prices" to refresh just those) and paste it into an AI that can browse websites, such as Claude with Claude in Chrome or ChatGPT agent mode.
3. Paste its `PRICES` reply and tap **Review prices**. Every line is checked and shown before anything is saved:
   - **Can't be used:** unknown item, no usable price, no store line.
   - **Flagged:** no product name, no package size, size that can't be compared with the item, product name that doesn't look like the item, unusual price, out of stock, no date, date in the future, date more than 14 days old, no source link.
4. Untick anything you don't want, then import.

### Price status

| Status | Meaning |
|---|---|
| Verified | You typed the price or marked it checked ("I checked this price, mark verified"). |
| AI-researched | Reported by an AI with an https source link. Not confirmed by the app. |
| Estimated | Starting estimates, your own estimates, or AI prices without a source link. |
| Unavailable | The AI reported it couldn't find a price. The estimate is used and labeled. |

AI prices are never marked Verified automatically. Prices more than 14 days old, or with no date, show a warning wherever they appear. In the "Estimates" view every price is labeled as an estimate, including ones based on a store's recent price. In a store view, items without a price from that store say so.

### Unit prices and package sizes

The app reads package sizes (oz, lb, g, kg, fl oz, gallons, quarts, pints, ml, liters, counts and dozens) and compares stores by price per ounce, fluid ounce or item, not by package price. Each store's total uses that store's own package size, so a 32 oz bag is bought once instead of two 16 oz bags. When sizes can't be compared (for example "each" against ounces), the price is used per package and flagged. A simple word check flags products whose names don't match the list item.

## Tests run on this version

Run in a headless Chromium browser with no Claude features available. 50 of 50 checks passed:

- Exporting a backup, changing data, re-importing with confirmation, and undoing the restore.
- Rejecting malformed JSON, JSON from another app, a backup with a damaged meal plan, and a backup from a newer version, each with data left untouched.
- Reading an incomplete RECIPE block: blank servings stay blank, missing quantities aren't invented, cups of cheese aren't converted to ounces, 16 oz of beef becomes 1 lb, saving is blocked without servings and needs "Save anyway" for warnings, and unfinished ingredients stay off the list.
- Reviewing an incomplete PRICES reply: unknown items and bad prices rejected, missing sources saved as estimates, old dates flagged, nothing saved before import, nothing auto-verified.
- Package sizes: a 32 oz bag at $6.95 beats a 16 oz bag at $3.65 on unit price, and the store total buys one 32 oz bag.
- A 30-day-old price shows "checked 30 days ago" in the list, the totals and the store comparison.
- Older saved data (recipes, meal plan, stores, prices) loads unchanged after the upgrade.
- The budget planner, price request and recipe import all work without Claude.

## Limitations

- **No automatic price lookups.** Browsers don't let a web page read other websites (CORS), and grocery sites block automated access. Prices come from you or from an AI you run yourself. Automatic lookups would need a server and usually a paid data service; none is included.
- **The app can't check an AI's sources.** It can't open links, so "AI-researched" means an AI said so and gave a link. Only you can mark a price Verified.
- **No sync across devices** without a backup file. Real sync would need an account and a server.
- **Unit conversion is limited** to weight, volume and counts. Converting between them (cups of shredded cheese to ounces) depends on the food, so it's flagged for you instead.
- **Product matching is a simple word check.** It can miss differences in brand, quality or organic versus regular. Read the product names in the review.
- **Location isn't used** for store suggestions. Add stores by name; store ideas by ZIP are only available inside Claude.
- **Downloads may be blocked** inside some AI canvases and app previews. Copy backup text works everywhere.
- **Starting prices** come from one Aldi in Birmingham, AL, in December 2026, scaled by the "Where you usually shop" setting. They are estimates, not current local prices.
