# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start development server (localhost:3000)
npm run build    # Production build
npm run lint     # Run ESLint
```

No test runner is configured.

## Architecture

Next.js 16 App Router project with TypeScript and Tailwind CSS v4.

- `app/layout.tsx` — Root layout with Geist fonts and global metadata
- `app/page.tsx` — Homepage
- `app/globals.css` — Global styles with Tailwind v4 (`@import "tailwindcss"`) and CSS custom properties for light/dark theming

Path alias `@/*` maps to the project root (configured in `tsconfig.json`).
