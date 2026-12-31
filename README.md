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
│   │   └── *.svg
│   ├── card/
│   │   └── *.svg
│   └── type/
│       └── *.svg
├── src/
│   ├── components/
│   │   ├── App.tsx
│   │   ├── Body.tsx
│   │   ├── CardType.tsx
│   │   ├── Content.tsx
│   │   ├── Game.tsx
│   │   ├── Judgment.tsx
│   │   ├── PlayerCard.tsx
│   │   ├── Profile.tsx
│   │   ├── Rank.tsx
│   │   ├── Report.tsx
│   │   ├── ReportDetails.tsx
│   │   ├── Score.tsx
│   │   ├── Table.tsx
│   │   ├── TableCard.tsx
│   │   └── index.ts
│   ├── constants/
│   │   └── index.ts
│   ├── css/
│   │   └── style.css
│   ├── enums/
│   │   ├── ECard.ts
│   │   ├── ECardType.ts
│   │   ├── EJudgment.ts
│   │   ├── EPlayer.ts
│   │   ├── ERound.ts
│   │   ├── ETable.ts
│   │   └── index.ts
│   ├── hooks/
│   │   ├── index.ts
│   │   ├── useApp.ts
│   │   ├── useCard.ts
│   │   ├── useConfig.ts
│   │   ├── useCore.ts
│   │   ├── useDefaultValue.ts
│   │   ├── useLocalStorage.ts
│   │   ├── useMessage.ts
│   │   ├── useReport.ts
│   │   ├── useResource.ts
│   │   ├── useStage.ts
│   │   ├── useStatus.ts
│   │   ├── useTable.ts
│   │   ├── useToast.ts
│   │   ├── useToastValue.ts
│   │   └── useValue.ts
│   ├── interfaces/
│   │   ├── IConfig.ts
│   │   ├── ILocalStorage.ts
│   │   ├── IProfile.ts
│   │   ├── IReport.ts
│   │   ├── IRound.ts
│   │   ├── IStage.ts
│   │   ├── IStatus.ts
│   │   └── index.ts
│   ├── static/
│   │   └── index.ts
│   ├── theme/
│   │   ├── button.ts
│   │   ├── color.ts
│   │   ├── index.ts
│   │   ├── link.ts
│   │   └── text.ts
│   ├── type/
│   │   └── index.ts
│   ├── utils/
│   │   ├── ArrayUtils.ts
│   │   ├── JsonUtils.ts
│   │   ├── ObjectUtils.ts
│   │   ├── StringUtils.ts
│   │   └── index.ts
│   └── index.tsx
├── .eslintrc.cjs
├── .gitignore
├── .prettierrc
├── LICENSE
├── README.md
├── index.html
├── package-lock.json
├── package.json
├── tsconfig.app.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

## Prerequisites

- Node.js 20
- npm

## Local Installation & Setup

Run these commands from the repository root:

```bash
npm ci
npm run dev
```

Vite starts the local development server and prints the local address in the terminal.

## Environment Variables

No environment variables are required or referenced by this project.

## Available Scripts / Usage

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Run strict TypeScript compilation and create the production build in `dist` |
| `npm run lint` | Run ESLint across TypeScript and TypeScript React files |
| `npm run preview` | Preview the production build locally |

The GitHub Actions deployment workflow runs `npm ci` followed by `npm run build`.

## Deployment

The repository uses a GitHub Actions workflow that deploys the Vite build output to GitHub Pages. A deployment runs on pushes to `main` and can also be started manually from the Actions tab.

## Production URL

https://rajparsaniya.github.io/kachufool
