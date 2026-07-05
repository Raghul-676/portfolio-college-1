# Render deployment pack (Vite)

This folder contains only the minimum files needed to deploy the portfolio to Render as a **Static Web Service**.

## Use
1. Open `render/` in a new repo/folder (or copy these contents into your existing repo).
2. Deploy to **Render → Static Web Service** with:

- **Build Command**:
  ```bash
  npm run build
  ```
- **Publish Directory**:
  ```text
  dist
  ```

## Files included
- `package.json`, `package-lock.json`
- `vite.config.ts`, `tsconfig.json`
- Tailwind/PostCSS configs
- `index.html`
- `src/` (all)
- `public/` (if present)

## Local verify
```bash
npm ci
npm run build
npm run preview
```

