# wokku-nextjs-starter

Bare-bones Next.js 16 app, configured to one-click-deploy on [Wokku](https://wokku.cloud).

## Deploy

[![Deploy to Wokku](https://wokku.cloud/deploy-button.svg)](https://wokku.cloud/templates/nextjs)

Click → pick a tier → live at `https://<your-app>.wokku.cloud` in ~60 seconds.

## Local development

```bash
npm install
npm run dev
# open http://localhost:3000
```

## What's inside

- Next.js 16 with the App Router (`app/` directory).
- TypeScript on, ESLint and Tailwind off (add them yourself if you want them).
- No database. Add one via Wokku's add-on page if your app needs persistence.

Runtime: Node 22 (pinned in `.node-version`).

Built on top of [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app) defaults.
