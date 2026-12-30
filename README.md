# Kachufool

Kachufool is a browser-based trick-taking card game for one user and configurable bot opponents. It runs four rounds with Spades, Diamonds, Clubs, and Hearts as the round trump suits, tracks predictions and tricks won, calculates scores, and displays a final per-player report.

## Key Features

- Start, finish, replay, and reset game flows
- Four rounds, each with a fixed trump suit
- Configurable players: You, Bot 1, Bot 2, Bot 3, Bot 4, and Bot 5
- Bot prediction and card-play behavior
- Judgment prediction controls for 0 through 8 tricks or a random prediction
- Suit-following and trump-aware card selection
- Trick winner calculation and round-to-round score reporting
- Final report with round details, player scores, and player rankings
- All-time best score persistence in browser local storage
- Chakra UI interface with animated cards, profiles, and status messages

## Tech Stack

- React 18
- React DOM 18
- TypeScript 5
- Vite 6
- Chakra UI 2
- Emotion
- Framer Motion
- Lodash 4
- ESLint 10
- CSS

## Folder / Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yml
├── public/
│   ├── assets/
│   │   └── icon.svg
│   ├── card/
│   │   └── *.svg
│   └── type/
│       ├── clubs.svg
│       ├── diamonds.svg
│       ├── hearts.svg
│       └── spades.svg
├── src/
│   ├── components/
│   ├── constants/
│   ├── css/
│   ├── enums/
│   ├── hooks/
│   ├── interfaces/
│   ├── static/
│   ├── theme/
│   ├── type/
│   ├── utils/
│   └── index.tsx
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.app.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

## Prerequisites

- Node.js 20
- npm

## Local Installation & Setup

```bash
npm ci
npm run dev
```

The development server command is started from the repository root.

## Available Scripts / Usage

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Run the TypeScript project build and create the production bundle |
| `npm run lint` | Lint TypeScript and TSX files with zero warnings allowed |
| `npm run preview` | Preview the built application locally |

The GitHub Actions deployment workflow runs `npm ci` and `npm run build` before publishing.

## Deployment

The GitHub Actions workflow in `.github/workflows/deploy.yml` builds the Vite app and deploys its output to GitHub Pages. It runs on pushes to `main` and can also be started manually from the Actions tab.

## Production URL

https://rajparsaniya.github.io/kachufool/
