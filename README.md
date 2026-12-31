# FinSight — Personal Finance Dashboard

A responsive personal finance dashboard built with vanilla JavaScript, HTML and CSS. It demonstrates transaction tracking, category summaries and simple budget monitoring without requiring an account or external service.

## Features
- Income and expense tracking
- Balance and savings-rate summaries
- Category spending breakdown
- Configurable example monthly budget limits
- Search and delete transactions
- Browser localStorage persistence
- Responsive desktop and mobile layout

## Run locally
Open `index.html` in a modern browser. No build step is required. To run the automated checks, use Node.js 20 or newer:

```bash
npm test
npm run check
```

## Data and limitations
All starter entries are fictional sample data. Amounts are displayed in USD for this demo. Records stay in the current browser's localStorage; there is no login, cloud sync, bank connection, encryption or financial advice. Clearing browser storage removes the saved demo records.

## Deploy
Import this repository into Vercel. The included `vercel.json` serves the static app.

## Stack
HTML · CSS · JavaScript · Web Storage API · Node.js test runner
