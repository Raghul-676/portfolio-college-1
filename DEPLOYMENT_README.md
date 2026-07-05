# Render deploy folder (minimum Vite/React assets)

This folder was created to make deploying to **Render → Static Web Service** easier.

## Deploy from this folder
Use Render settings:
- **Build Command:** `npm run build`
- **Publish Directory:** `dist`

## What’s inside
- `package.json`, `package-lock.json`
- Vite/Tailwind configs + `index.html`
- `src/`
- `public/` (only if present)

## Local verify
From this folder:
```bash
npm ci
npm run build
npm run preview
```

