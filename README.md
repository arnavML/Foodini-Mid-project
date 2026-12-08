# 🍝 Foodini

**A daily food-guessing game.** Every day there is one hidden dish, the same for every player. You start with **$100**. Face-down cards hide the dish's ingredients and some clues, and each card costs money to flip. Guess the dish with as much money left as you can. A wrong guess costs **$10**. **Your score is the money you have left.**

DH2642 Interaction Programming and the Dynamic Web, KTH HT26.
Group: Radoa Ahmed, Jima Khadrou, Arnav.

- **Live app:** https://foodini-8vd.pages.dev
- Built with React 18, MobX, Tailwind CSS, Firebase (Auth + Firestore), Vite, and the Spoonacular API through our own server-side proxy on Cloudflare Pages Functions.

---

## Features

| Screen | What you can do |
|---|---|
| **Login** | Sign in with Google. Your games are saved to your account. |
| **How to play** | A short pop-up on your first visit (and from the **?** button) with the rules and clue prices. |
| **Today's dish** (game board) | Flip priced cards: **ingredient cards** (priced from Spoonacular's real price breakdown: pricier ingredients cost more) and **clue cards** (origin, dish type, diet, cooking time, blurred photo). Guess with suggestions (filtered from a cached name list, so typing costs no API calls), or give up. Progress is saved, so reloading can't reset the game. |
| **Result** | Your score, an emoji share row you can copy (`🥕🟦❌✅`), the dish's photo, a summary and a link to the recipe. |
| **Free play** | Practice with a random dish from our own dish database, filtered by cuisine and diet. Uses no API calls. Doesn't count toward your streak or the leaderboard. |
| **Stats** | Games played, win %, streak, average and best score, a chart of daily scores, a win/loss chart, and your solved dishes. |
| **Leaderboard** | Today's top scores, for everyone or friends only. Add friends with a friend code. |

## Setup (for developers)

You need [Node.js](https://nodejs.org) (LTS).

```bash
npm install
cp .env.example .env.local    # then paste the Spoonacular key into .env.local (gitignored)
npm run dev                   # http://localhost:8080
npm test                      # game-rule tests + proxy tests(not done yet)
npm run build                 # deployable version in dist/ (NOT minified, as the course requires)
```

## Architecture

```
src/
  main.jsx          start: reactive model, Firebase connection, side effects
  model/            STATE + RULES (no React here). Money is stored in cents.
  services/         talking to the outside world (Spoonacular via our proxy, Firebase)
  presenters/       connect the model to the views (observer components, render only views)
  views/            what you see; pure functions of their props (Tailwind classes)
  css/index.css     Tailwind import + our colour theme
  config/           Firebase web settings (not secret)
functions/
  api/spoonacular/[[path]].js   Cloudflare Pages Function: our Spoonacular proxy
tests/              automatic tests (node --test)(not done yet)
docs/               guide, AI disclosure, user feedback log
```

**Why a proxy?** The browser calls `/api/spoonacular/...` on our own domain. The Pages Function adds the secret key (a Cloudflare environment secret), only allows the two endpoints we use, and caches repeated answers. So the key is never shipped to users, there are no CORS problems, and our small API quota lasts longer.

**Deployment:** Cloudflare Pages is connected to this GitHub repo. Every push to `main` builds (`npm run build`, output `dist`) and deploys automatically. Firestore security rules are in `firestore.rules`.

## Planned improvements
- Implement a dedicated user profile page.
- Investigate and resolve COOP console warnings related to Google authentication.
- Refine game animations and visual feedback.
- Conduct further user testing and implement feedback.

## Third-party components and libraries

Components written by others that the user **sees**:

| Library | Where it's used | What it does |
|---|---|---|
| [`react-card-flip`](https://www.npmjs.com/package/react-card-flip) | `src/views/cardGridView.jsx` | The flip animation of every game card |
| [`recharts`](https://recharts.org) | `src/views/statsView.jsx` | The bar chart (daily scores) and the pie chart (wins and losses) |

Other libraries and tools: `react`, `react-dom`, `mobx`, `mobx-react-lite`, `react-router-dom` (page navigation), `firebase` (login + database), `tailwindcss` (styling), `vite` (dev server and build), Cloudflare Pages (hosting + the proxy function).

Data: [Spoonacular API](https://spoonacular.com/food-api). To save our small API quota, dishes and dish names are cached in Firestore. Ingredient images come from Spoonacular's CDN.

## User feedback

See [`docs/USER_FEEDBACK.md`](docs/USER_FEEDBACK.md) for the user tests and what we changed because of them(later).

## Use of AI

This project used generative AI (Claude) for parts of the code, as the course allows for the project. Every member has read and can explain the code. The prompts are disclosed in [`docs/AI_DISCLOSURE.md`](docs/AI_DISCLOSURE.md).
