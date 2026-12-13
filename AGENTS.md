# AGENTS.md: my-portfolio-website

> Compact guidance for OpenCode sessions. Every line answers: "Would an agent likely miss this without help?"

## Commands

| Action | Command |
|--------|---------|
| Start dev server | `npm run dev` (Turbopack, http://localhost:3000) |
| Build for production | `npm run build` |
| Start production server | `npm run start` |
| Lint | `npm run lint` |

No test script is defined in `package.json`.

## Project structure

- **App router**: `src/app/` — page.js (home), layout.js, not-found.jsx
- **Components**: `src/components/` — Navbar.jsx, Marquee.jsx
- **Data**: Projects and skills are hardcoded in `src/app/page.js`
- **Build output**: `.next/` — do not edit directly

## Conventions & quirks

- **Tailwind CSS v4**: Config is in `src/app/globals.css` via `@import "tailwindcss"`, `@plugin "daisyui"`, and `@theme` block for fonts. No separate `tailwind.config.js`.
- **Fonts**: `Plus_Jakarta_Sans` (heading) and `Inter` (sans) loaded from Google Fonts via `next/font` in `layout.js`.
- **CSS loading**: `@tailwindcss/turbopack` rule in `next.config.mjs` enables CSS processing in Turbopack.
- **No TypeScript compile step** — `tsc` is not in `package.json`. ESLint handles linting only.
- **Data-driven UI**: Project data, skill categories, and social links are defined as JS objects in `page.js` and rendered dynamically. Adding new projects/edit skills requires editing `page.js`.
- **Better Auth & MongoDB** appear in project descriptions but no backend code exists in this repo — it's a static portfolio frontend.

## Frequently needed

- Edit `src/app/page.js` to add/modify projects or skills
- Edit `src/components/Navbar.jsx` to change nav links
- Edit `src/app/layout.js` to change metadata or fonts
- Edit `src/app/globals.css` for Tailwind/daisyui theming
- Images referenced via `/image/...` paths — ensure they exist in `public/image/` or the reference will break

## What to verify before committing

1. Run `npm run lint` — fix any errors
2. Run `npm run build` — confirm build succeeds
3. Run `npm run dev` — verify dev server starts and page loads