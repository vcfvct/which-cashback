# Which Cashback

A lightweight, static reference for comparing popular cashback credit cards and checking their current rewards categories.

The site presents card-level base rates, permanent bonus categories, and quarterly rotating categories. It uses the current date to highlight an active rotating quarter and list scheduled upcoming quarters.

## Features

- Browse available cashback cards in a responsive overview
- Open each card to review base rates and bonus categories
- Automatically show the active rotating quarter based on the local calendar date
- View upcoming rotating categories
- Navigate between the overview and card details with URL hashes
- Run without a build step or application framework

## Run locally

Because the app loads `cards.json` with `fetch`, serve the repository through a local HTTP server rather than opening `index.html` directly.

```bash
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

Any static file server works. For example:

```bash
npx serve .
```

## Project structure

```text
.
├── index.html    # Page markup and client-side templates
├── app.js        # Data loading, routing, and view rendering
├── cards.json    # Card records and rotating-category schedules
└── styles.css    # Layout and visual styling
```

## Updating card data

Card data is stored in `cards.json`.

The top level object must contain both required arrays:

```json
{
  "cards": [],
  "rotating_categories": []
}
```

Each entry in `cards` has this shape:

```json
{
  "id": "card_id",
  "name": "Card Name",
  "issuer": "Issuer",
  "base_rates": ["1% everywhere"],
  "permanent_categories": ["3% in a bonus category"],
  "has_rotating": false
}
```

Each rotating schedule entry has this shape:

```json
{
  "card_id": "card_id",
  "year": 2026,
  "quarter": 4,
  "start_date": "2026-10-01",
  "end_date": "2026-12-31",
  "categories": ["Restaurants", "Entertainment"]
}
```

Use an existing card `id` for `card_id` in rotating schedule entries. Dates should use ISO format (`YYYY-MM-DD`) so the app can determine the active quarter consistently.

After editing `cards.json`, verify that it is valid JSON:

```bash
python3 -m json.tool cards.json
```

## Deployment

This repository can be deployed on any static host, such as GitHub Pages, Cloudflare Pages, or Netlify. Publish the repository root as the site directory; no compiled output or server-side runtime is required.

## Contributing

1. Update `cards.json` with accurate, clearly sourced card information.
2. Run the app locally and verify the overview and detail views.
3. Open a pull request that summarizes the cards or categories changed.

Reward terms and eligible categories can change. Card details should be treated as a reference and confirmed with the issuer before a purchase.
