# Tiến Lên Miền Núi: Frontend

Installable web game for **Tiến Lên**, the popular Vietnamese card game. Play online with friends, challenge bots, and customise your cards and avatar.

**Play now:** https://tienlenmiennui.vercel.app  
**Related repositories:** [Backend](https://github.com/minhduc080204/tienlen-be) · [AI model](https://github.com/minhduc080204/tienlen-ai)

## Features

**Gameplay**
- Online rooms for 2 to 4 players: create, join or quick join, with live updates over WebSocket and in-room chat
- Bot matches against the server (Easy, Medium, and Hard powered by a reinforcement learning model)
- Offline bot mode that runs the rules and the bot in the browser
- Animated cards, sound effects and background music

**Account and shop**
- Sign up, sign in, or continue with Google
- Profile with match history, transaction history, owned items and avatar
- Card skin and avatar shop
- Token top-up with MetaMask on the Polygon Amoy testnet

**Admin panel**
- Dashboard and management screens for users, matches, transactions, card skins, avatars and token packages

**Experience**
- Progressive Web App: installable, full screen, auto-updating
- Designed for landscape, with a prompt to rotate the device
- Route-level lazy loading and split vendor bundles

## Tech stack

React 19 · TypeScript 5.9 · Vite 7 · Tailwind CSS 4 · Zustand · React Router 7 · Axios · Framer Motion · Howler.js · ethers.js 6 · Google OAuth · vite-plugin-pwa · deployed on Vercel

## Getting started

### Requirements

- Node.js 20.19+ or 22.12+
- The [backend](https://github.com/minhduc080204/tienlen-be) running, except for offline bot mode

### Configure

Create a `.env` file in the project root:

```env
VITE_BASE_URL=http://localhost:8080
VITE_WS_BASE_URL=ws://localhost:8080
VITE_BASE_AVATAR_URL=https://i.pravatar.cc/100
VITE_R2_URL=<public-asset-url>
VITE_GOOGLE_CLIENT_ID=<google-oauth-client-id>
VITE_CONTRACT_ADDRESS=<nft-contract-address>
VITE_ADMIN_WALLET_ADRESS=<receiving-wallet>
```

`VITE_ADMIN_WALLET_ADRESS` is spelled this way in the code. Values prefixed with `VITE_` are bundled into the client, so never put secrets here.

### Run

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # type check and production build into dist/
npm run preview   # serve the production build
npm run lint
```

## Project structure

```text
src/
├── api/          # Axios client and endpoint modules
├── components/   # Gameplay, modals, profile, admin and shared UI
├── page/         # Login, register, home and game screens
├── pages/Admin/  # Admin screens
├── stores/       # Zustand stores: auth, room, socket, chat, sound, settings
├── hooks/        # Web3 wallet, settings sync, admin context
├── utils/        # Card helpers and offline bot logic
├── routes/       # Route constants and guards
└── type/         # Shared TypeScript types
```
