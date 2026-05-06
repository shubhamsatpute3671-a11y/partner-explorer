# Partner Explorer

A production-ready starter for **Partner Explorer**: a dating/social discovery platform with backend API, Next.js website, and Expo Android app.

## Structure

```text
partner-explorer/
├── backend/      # Express + MongoDB API + Socket.IO
├── frontend/     # Next.js website
├── mobile/       # Expo React Native Android app
├── docs/         # deployment and GitHub setup guides
├── .github/      # CI workflow
├── render.yaml   # Render backend blueprint
└── package.json  # root helper scripts
```

## Quick start

```bash
npm run install:all
```

Create env files:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
cp mobile/.env.example mobile/.env
```

Run locally:

```bash
npm run dev:backend
npm run dev:frontend
npm run dev:mobile
```

## Production setup

Read:

```text
docs/GITHUB_SETUP.md
docs/DEPLOYMENT.md
```

## Do not commit secrets

Never commit `.env`, `.env.local`, MongoDB passwords, JWT secrets, or API keys.
