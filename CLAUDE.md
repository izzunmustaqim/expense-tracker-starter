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
├── main.jsx        # Entry point (StrictMode + createRoot)
├── index.css       # Global reset and base styles
├── App.jsx         # Main application component
├── App.css         # Application styles
└── assets/         # Static assets
```

## Commands

- `npm run dev` — Start dev server (http://localhost:5173)
- `npm run build` — Production build
- `npm run lint` — Run ESLint
- `npm run preview` — Preview production build

## Code Style

- Use functional components with hooks
- Use `const` for component declarations
- CSS class names use kebab-case (e.g., `summary-card`, `income-amount`)
- Keep components focused and reusable
- Use semantic HTML elements
- Amounts should be stored as numbers, not strings
