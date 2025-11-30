<!-- .github/copilot-instructions.md - project-specific guidance for AI coding agents -->
# Project-2 — Copilot instructions

Purpose: Help AI coding agents become productive quickly in this repo.

- **Big picture**: This is a small static frontend built with Vite + Tailwind. Source lives under `src/` (CSS and JS). `index.html` includes `./src/css/output.css` and `./src/js/main.js` directly; Tailwind generates `output.css` from `src/css/main.css`.

- **Key files**:
  - `index.html` — app entry; references `./src/css/output.css` and `./src/js/main.js`.
  - `package.json` — contains npm scripts used for development (see examples below).
  - `src/css/main.css` — Tailwind input (contains `@import "tailwindcss"`).
  - `src/css/output.css` — generated Tailwind CSS (committed here).
  - `src/js/main.js` — application JS (currently empty placeholder).

- **Build & dev workflows (exact commands)**:
  - Start dev server (vite dev): `npm run dev` — serves the site with HMR.
  - Build for production: `npm run build` — runs `vite build`.
  - Preview production build: `npm run preview`.
  - Tailwind watch (rebuild CSS into `src/css/output.css`): `npm run tailwind` — runs the Tailwind CLI in watch mode.

- **Patterns & conventions specific to this repo**:
  - The project serves the generated Tailwind CSS from `src/css/output.css` (not from `public/`), so keep the Tailwind output path stable.
  - `src/js/main.js` is loaded directly by `index.html`; when adding modules prefer ESM imports (project `type: "module"`).
  - Vite is used with default config (no `vite.config.js` present). Assume Vite defaults unless you add a config file.
  - Committed `output.css` means changes to `src/css/main.css` may require running `npm run tailwind` locally to reproduce CI/dev output.

- **Integration points & external dependencies**:
  - `tailwindcss` and `@tailwindcss/cli` are dependencies; the CLI is used by the `tailwind` script to compile and watch CSS.
  - `vite` is the dev server/bundler listed in `devDependencies`.

- **When making edits** (practical examples):
  - Add Tailwind utilities or components by editing `src/css/main.css`, then run `npm run tailwind` to update `src/css/output.css` used by `index.html`.
  - Add app logic in `src/js/main.js` using ESM imports (e.g., `import {foo} from './module.js'`) and run `npm run dev` to test HMR.

- **What to avoid / be aware of**:
  - Do not change the `index.html` references arbitrarily — they expect `./src/css/output.css` and `./src/js/main.js` relative to project root.
  - There are no test or CI scripts present — do not assume test frameworks or CI configs exist unless added.

If anything is unclear or you want more detail about workflow (e.g., recommended Vite config, adding CI, or switching Tailwind output to `public/`), tell me which area to expand and I'll update this file.
