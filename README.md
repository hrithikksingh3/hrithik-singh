# Hrithik Singh — Engineering Digital Headquarters

A multi-page, frontend-only digital portfolio and knowledge index for Hrithik Singh and the Codersvoice ecosystem.

## Experience
- Independent routes for About, Experience, Engineering, Projects, Products, Codersvoice, Knowledge and Contact.
- Individual technical case-study routes at `/projects/:slug`.
- Command search (Ctrl/Cmd + K), project filtering and responsive navigation.
- Structured content lives in `src/data/content.ts`.

## Stack
React 19, TypeScript, Vite, Lucide React and custom CSS. No backend or database is required.

## Local development
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## Render Static Site
- Build command: `npm install && npm run build`
- Publish directory: `dist`
- `render.yaml` includes an SPA rewrite so direct route visits and refreshes resolve to the app.

## Content accuracy
Project descriptions are public-facing summaries. Add screenshots, diagrams, publication links and any approved client details only after reviewing what can be shared publicly. Product statuses distinguish live properties from concepts and experiments.
