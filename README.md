# Hrithik Singh — Digital Headquarters

Frontend-only portfolio for Hrithik Singh and the Codersvoice ecosystem.

## Stack
React, TypeScript, Vite, Motion, Lucide React and custom CSS.

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Render Static Site
Build command: `npm ci && npm run build`
Publish directory: `dist`
The included render.yaml configures the static site and SPA rewrite.

Edit `src/data/content.ts` to update portfolio content. Replace placeholder images and social URLs in the data before launch. This is a static frontend: content updates require a Git commit and redeploy.
