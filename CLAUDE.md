# Expense Tracker

A React-based personal finance tracker built with Vite.

## Tech Stack

- **Framework:** React 19 with Vite 7
- **Language:** JavaScript (JSX)
- **Styling:** Vanilla CSS (no CSS framework)
- **Linting:** ESLint 9

## Project Structure

```
src/
├── main.jsx            # Entry point (StrictMode + createRoot)
├── index.css           # Global reset and base styles
├── App.jsx             # Root component, owns transactions state
├── App.css             # Application styles
├── Summary.jsx         # Income/Expenses/Balance summary cards
├── TransactionForm.jsx # Add transaction form with validation
├── TransactionList.jsx # Filtered transaction table
└── assets/             # Static assets
```

## Architecture

- **App** — Root component. Owns the `transactions` state array and passes it down to children.
  - **Summary** — Receives `transactions`, computes `totalIncome`, `totalExpenses`, and `balance` internally.
  - **TransactionForm** — Owns form state (`description`, `amount`, `type`, `category`). Calls `onAddTransaction` callback to add new transactions.
  - **TransactionList** — Receives `transactions`, owns filter state (`filterType`, `filterCategory`), renders the filtered table.

Data flows one-way: App → children via props. New transactions flow up via the `onAddTransaction` callback.

## Commands

- `npm run dev` — Start dev server (http://localhost:5173)
- `npm run build` — Production build
- `npm run lint` — Run ESLint
- `npm run preview` — Preview production build

## Code Style

- Use functional components with hooks
- Use `const` for component declarations
- CSS class names use kebab-case (e.g., `summary-card`, `income-amount`)
- Keep components focused and reusable — each component owns its own local state
- Use semantic HTML elements
- Amounts should be stored as numbers, not strings
