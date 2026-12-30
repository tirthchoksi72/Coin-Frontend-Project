# Crypto Currency Tracker

A React frontend for checking live cryptocurrency prices. You pick a coin from the dropdown, click **Get Data**, and the app shows its current USD price from the [CoinGecko API](https://www.coingecko.com/en/api).

> 🚀📊 Stay ahead of the market: track and analyse crypto in real time.

## Features

- A dropdown with **Bitcoin**, **Ethereum** and **Matic-Network**.
- Fetches the live USD price from CoinGecko's `simple/price` endpoint.
- A responsive dark UI built with Tailwind CSS 4.

## Tech stack

- React 19
- Vite 6
- Tailwind CSS 4 (`@tailwindcss/vite`)

## Getting started

```bash
git clone https://github.com/tirthchoksi72/Coin-Frontend-Project.git
cd Coin-Frontend-Project
npm install
npm run dev
```

Open the URL Vite prints, usually http://localhost:5173.

## Project structure

```
src/
├── App.jsx                # Header, fetch logic and price display
├── assets/Placeholder.jsx # Coin selection dropdown
├── App.css
└── index.css
```

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run preview` | Preview the build |
| `npm run lint` | Run ESLint |

## Related

- Backend: [Coin-Backend-Project](https://github.com/tirthchoksi72/Coin-Backend-Project), which stores price history and serves stats and standard deviation.
