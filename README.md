![MK-NeuralLab — project banner](assets/banner.svg)

# MK NeuralLab

**AI Engineering Knowledge & Utility Platform**

Practical AI engineering knowledge, tools, and utilities for developers. Prompt formatter, JSON validator, token estimator, and curated articles.

🔗 **Live**: [https://14-web-ai-research.vercel.app](https://14-web-ai-research.vercel.app)

## Features

- 📚 Curated AI engineering articles
- 🔧 AI developer tools (prompt formatter, JSON validator, token estimator)
- 🔍 Search and filter content
- 🏷️ Tags and categories
- 📖 Bookmarks (localStorage)
- 🌙 Dark/light theme
- 📱 Responsive glassmorphism design

## Tech Stack

- React 19, TypeScript, Vite 6
- Tailwind CSS 4, Framer Motion, Lucide React

## Getting Started

```bash
npm install
npm run dev
```

## License

MIT — Built by **Kazi Musharraf** — [Kazi Musharraf](https://mkazi.live) — [AI engineering portfolio](https://devtools.mkazi.live)

## Scripts

| Script | Runs |
|---|---|
| `production` | npm run build && npm start |
| `lint` | eslint . |
| `dev` | vite |
| `build` | tsc && vite build |
| `preview` | vite preview |
| `type-check` | tsc --noEmit |
| `test` | vitest run |
| `test:ui` | vitest --ui |
| `predeploy` | npm run build |
| `deploy` | gh-pages -d dist |
| `lint:fix` | eslint . --fix |
| `format` | prettier --write . |
| `format:check` | prettier --check . |
| `test:watch` | vitest |
| `test:coverage` | vitest run --coverage |
