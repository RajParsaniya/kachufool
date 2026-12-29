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

- TypeScript
- React 18
- Vite 6
- Chakra UI 2
- Emotion
- Framer Motion
- Lodash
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
- npm; version is not pinned in the repository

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

The project is deployed with GitHub Pages through `.github/workflows/deploy.yml`. The workflow deploys when changes are pushed to `main` or when run manually from GitHub Actions.

The workflow uses Node.js 20, builds the Vite application, uploads the `dist` directory, and deploys it to the GitHub Pages environment.

## Production URL

https://rajparsaniya.github.io/kachufool/
