# Phish Fishing

A browser game that teaches you to spot phishing. You fish in the Florida Everglades, and every bite is a message. Decide whether it's a phish or the real thing, then learn which clues gave it away.

Built with React, TypeScript, and Vite. It runs entirely in the browser, with no backend, database, or API keys.

Live Deployment: https://465-project.vercel.app/ 

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) **22.13 or newer** (22 LTS or 24 recommended)
- npm (included with Node.js)
- [Git](https://git-scm.com/)

Check your versions:

```bash
node -v
npm -v
```

### Install and run

```bash
git clone https://github.com/lukechambers5/465-Project.git
cd 465-Project
npm install
npm run dev
```

Open **http://localhost:5173** in your browser. If that port is busy, Vite picks another and prints the address in the terminal. Press `Ctrl+C` to stop the server.

### Production build

```bash
npm run build     # type-check, then build into dist/
npm run preview   # serve the build at http://localhost:4173
```

The `dist/` folder is a static site. Serve it with any static web host, from the root of the domain. Hosting under a subpath requires setting [`base`](https://vite.dev/config/shared-options.html#base) in `vite.config.ts`. Opening `dist/index.html` directly from disk will not work.

## Scripts

| Command           | What it does                              |
| ----------------- | ----------------------------------------- |
| `npm run dev`     | Start the development server with reload  |
| `npm run build`   | Type-check and create a production build  |
| `npm run preview` | Serve the production build locally        |
| `npm run lint`    | Run ESLint                                |

## How to play

1. **Pick your water** on the signpost.
2. **Cast your line** and wait for a bite.
3. **Read the message.** "Open full email" or "Open full message" shows the whole text, links, attachments, and header details. Hover or tap a link to see where it really goes.
4. **Make the call:**

| The message is | You choose   | Result                                        |
| -------------- | ------------ | --------------------------------------------- |
| A phish        | Reel it in   | Correct: you keep a unique fish               |
| Legitimate     | Cut it loose | Correct: you earn 25–250 coins                |
| A phish        | Cut it loose | Wrong: it gets away, and the gator takes note |
| Legitimate     | Reel it in   | Wrong: out of season, and the gator takes note |

5. **Review the tells** explaining why the message was or wasn't a phish.

### Waters

| Water              | Difficulty   | What bites                      |
| ------------------ | ------------ | ------------------------------- |
| Gator Hole         | Easy water   | Mostly Common messages          |
| Shark River Slough | Moving water | Mostly Common to Epic           |
| Florida Bay        | Open water   | Mostly Epic and harder          |

Rarity (Common, Rare, Epic, Legendary, Mythic) reflects how hard a message is to judge.

### Other screens

- **Livewell:** your catch. Each fish has its own finish, pattern, wear, and weight. Sell fish for coins.
- **Bait shop:** buy rods (better odds of rare bites and shorter waits), bobbers, boat paint, and themes.
- **Field guide:** records each phishing technique you catch, along with how to spot it.

## Saved progress

Progress is stored in your browser's `localStorage` under the key `phish-fishing-save-v1`. It does not sync between browsers or devices. To start over, use **Burn the log and start over** at the bottom of the Bait shop.

## Project structure

```
src/
├── main.tsx            # Entry point
├── App.tsx             # Game state and round flow
├── components/         # UI: signpost, notebook, full message, livewell, shop, field guide
├── data/
│   ├── messages.ts     # Phishing and legitimate messages
│   └── species.ts      # Fish species and waters
├── game/
│   ├── catalog.ts      # Shop items
│   ├── fishgen.ts      # Fish generation and sale value
│   ├── rarity.ts       # Rarity odds and payouts
│   └── save.ts         # localStorage persistence
└── scene/              # SVG artwork: scenery, fish, tackle, color palettes
```

## Adding messages

Add an entry to `MESSAGES` in `src/data/messages.ts`, following the `Message` interface at the top of that file:

- Give it a unique numeric `id`.
- Set `isPhish` and `rarity`.
- Fill in `channel`, `technique`, `lever`, `from`, `body`, `headers`, and `flags` (the explanations shown after answering).
- `subject`, `paragraphs`, `fold`, `links`, and `attachments` are optional.

Use the existing header helper functions so that phishing and legitimate messages have the same detail layout. Otherwise the layout itself can give away the answer. Links are only displayed, never followed.

## Troubleshooting

| Problem | Fix |
| ------- | --- |
| Errors about an unsupported Node version | Upgrade to Node 22.13 or newer, delete `node_modules`, and run `npm install` again |
| `vite: command not found` | Run `npm install` first |
| `npm run dev` can't find `package.json` | Make sure you are inside the `465-Project` folder |
| Progress disappeared | Check that you're using the same browser and address. The dev and preview servers use different ports, so each has its own save. Private windows don't keep saves after closing |
