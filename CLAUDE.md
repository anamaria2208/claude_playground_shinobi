# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build production application
- `npm run start` - Start production server
- `npm run lint` - Run Next.js linting
- `npm run test` - Run all Vitest tests
- `npm run test:ui` - Run tests with UI interface
- `npx vitest src/components/ui/Button/Button.test.tsx` - Run a single test file

## Architecture Overview

**Shinobi** is a Next.js 15 blog application. The architecture follows modern React patterns with App Router.

### Key Technologies

- **Next.js 15** with App Router and Turbopack
- **React 19** with TypeScript
- **Tailwind CSS v4** with custom CSS variables for theming
- **Vitest** + React Testing Library with JSDOM environment
- **DOMPurify** for HTML sanitization of CMS content
- **GraphQL** for content management via Hygraph CMS
- **lucide-react** for icons

### Data Flow

- Blog content is fetched server-side from Hygraph (GraphQL CMS) via `HYGRAPH_ENDPOINT` env var
- Queries are defined in `src/lib/queries.ts` and fetched directly with `fetch()` (no GraphQL client)
- Server components fetch with `next: { revalidate: 3600 }` (1-hour ISR)
- CMS HTML content is always passed through `sanitizeHTML()` from `src/lib/sanitize.ts` before rendering with `dangerouslySetInnerHTML`

### Theme System

- CSS variables defined in `globals.css` for light/dark mode (colors like `--color-primary`, `--color-surface`, etc.)
- Tailwind is configured to use these CSS variables as custom color tokens (e.g. `bg-surface`, `text-foreground`)
- Dark mode is toggled by adding/removing the `dark` class on `<html>` via the `useTheme` hook (`src/hooks/useTheme.ts`)
- Theme persists via `localStorage` and respects `prefers-color-scheme` on first visit

### UI Components

Components in `src/components/ui/` follow a co-located pattern: each component lives in its own folder with a matching test file (e.g. `Button/Button.tsx` + `Button/Button.test.tsx`). UI components accept `size` and `variant` props mapped to Tailwind classes. They use the CSS variable-based color tokens from the theme system.

### Testing Setup

- Vitest configured in `vitest.config.mts` with `vite-tsconfig-paths` (so `@/*` imports resolve)
- Setup file `src/test/setup.ts` imports `@testing-library/jest-dom` matchers
- Custom type definitions in `src/test/vitest.d.ts`

## Project Structure

```
src/
├── app/                          # Next.js App Router pages
│   ├── layout.tsx                # Root layout with navbar and theme provider
│   ├── page.tsx                  # Homepage
│   ├── globals.css               # CSS variables, Tailwind config, base styles
│   ├── about/
│   │   └── page.tsx              # About page
│   ├── blog/
│   │   ├── page.tsx              # Blog listing page
│   │   └── [slug]/
│   │       ├── page.tsx          # Individual blog post page
│   │       └── BlogPost.module.css
│   └── preview/
│       └── page.tsx              # UI component preview/sandbox page
├── components/
│   ├── BlogSidebar.tsx           # Sidebar with recent posts and categories
│   ├── DarkModeToggle.tsx        # Button that calls useTheme to toggle dark mode
│   └── ui/                       # Reusable UI primitives (co-located with tests)
│       ├── Avatar/               # User avatar with image or initials fallback
│       ├── Button/               # Button with size and variant props
│       ├── Card/                 # Card container component
│       ├── Icon/                 # Wrapper around lucide-react icons
│       └── Modal/                # Accessible modal dialog
├── hooks/
│   └── useTheme.ts               # Dark/light mode toggle; persists to localStorage
├── lib/
│   ├── queries.ts                # GraphQL query strings for Hygraph CMS
│   ├── sanitize.ts               # DOMPurify wrapper — sanitizes CMS HTML output
│   └── types.ts                  # Shared TypeScript types (Post, Author, etc.)
└── test/
    ├── setup.ts                  # Vitest setup — imports @testing-library/jest-dom
    └── vitest.d.ts               # Type augmentations for custom matchers
```

## Development Notes

- Uses `@/*` path alias for `src/` imports
- When making new page components, always add a link to that page in the header (`src/app/layout.tsx`); do not add links for UI or drop-in components
- Use Context7 to check up-to-date docs when implementing new libraries or framework features
