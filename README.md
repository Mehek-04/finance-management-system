# FinSight — Personal Finance Dashboard

A responsive personal-finance dashboard built with **HTML, CSS and JavaScript**. It demonstrates transaction tracking, spending summaries and budget monitoring without connecting to a bank or external service.

**Live demo:** https://finance-management-system-two-tau.vercel.app  
**Source:** https://github.com/Mehek-04/finance-management-system

## Product capabilities
- Record income and expense transactions.
- Summarize balance, income, expenses and savings rate.
- Review spending by category.
- Configure example monthly budget limits.
- Search and delete transactions.
- Persist demo records in browser localStorage.

## Engineering highlights
- Derived financial summaries from transaction records.
- Form-driven data entry and deletion.
- Search and category-based aggregation.
- Browser persistence and Node.js automated smoke checks.
- Responsive dashboard layout.

## Run locally
Open `index.html` in a modern browser.

Run checks with Node.js 20 or newer:
```bash
npm test
npm run check
```

## Data and limitations
Starter records are fictional and amounts are displayed in USD. Data stays in the current browser's localStorage. There is no login, cloud synchronization, bank connection, encryption or financial advice. Do not enter sensitive or real banking information.

## Production engineering roadmap
A real financial application would require a secure backend, authenticated access, server-side validation, encrypted transport and storage, audit logging, data export/deletion controls and careful financial-data handling.

## Interview discussion
Explain how balance and category totals are derived from transactions, and why derived values should be recalculated rather than independently edited.
