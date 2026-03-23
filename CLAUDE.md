# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Important: Next.js Version Notice

This project uses **Next.js 16** which has breaking changes from prior versions. APIs, conventions, and file structure may differ from training data. Before writing any code, check `node_modules/next/dist/docs/` for the relevant guide and heed all deprecation notices.

## Commands

```bash
npm run dev      # Start development server (http://localhost:3000)
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

## Architecture

**Stack:** Next.js 16 · React 19 · TypeScript 5 · Tailwind CSS 4

**App Router:** Uses the `app/` directory pattern. `layout.tsx` is the root layout; `page.tsx` files are route entry points. Components are Server Components by default — add `'use client'` only when needed.

**Styling:** Tailwind CSS v4 uses the new `@import "tailwindcss"` syntax in `globals.css` (no separate `tailwind.config` file). Theme variables (light/dark) are defined as CSS custom properties under `prefers-color-scheme`.

**Path aliases:** `@/*` maps to the project root (`portfolio/`).

**Fonts:** Geist family loaded via `next/font/google` in the root layout.
