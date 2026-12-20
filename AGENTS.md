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
- **Data**: Projects, skills, and social links are defined as JS objects in `src/app/page.js` and rendered dynamically. Add new projects/edit skills by editing `page.js`.
- **Build output**: `.next/` — do not edit directly

## Conventions & quirks

- **Tailwind CSS v4**: Config lives in `src/app/globals.css` via `@import "tailwindcss"`, `@plugin "daisyui"`, and `@theme` block for fonts. No separate `tailwind.config.js`; `[turbopack]` rules in `next.config.mjs` process CSS.
- **Fonts**: `Plus_Jakarta_Sans` (heading) and `Inter` (sans) loaded from Google Fonts via `next/font` in `layout.js`.
- **No TypeScript compile step** — `tsc` is not in `package.json`. ESLint handles linting only.
- **Better Auth & MongoDB** appear in project descriptions but no backend code exists in this repo — it's a static portfolio frontend.

## Frequently needed

- Edit `src/app/page.js` to add/modify projects or skills
- Edit `src/components/Navbar.jsx` to change nav links
- Edit `src/app/layout.js` to change metadata or fonts
- Edit `src/app/globals.css` for Tailwind/daisyui theming
- Images referenced via `/image/...` — ensure they exist in `public/image/` or the reference will break

## What to verify before committing

1. Run `npm run lint` — fix any errors
2. Run `npm run build` — confirm build succeeds
3. Run `npm run dev` — verify dev server starts and page loads

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
