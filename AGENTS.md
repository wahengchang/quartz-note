# Repository Guidelines

## Project Structure & Module Organization
- `content/`: Markdown notes and pages that become the site (primary authoring area).
- `quartz/`: Core site generator source (CLI, build pipeline, plugins, components, styles).
- `public/`: Static assets copied through to the output (images, favicons, etc.).
- `docs/`: Documentation content and setup guides.
- Config: `quartz.config.ts` and `quartz.layout.ts` control site behavior and layout.

## Build, Test, and Development Commands
- `npm run quartz`: Run the Quartz CLI (e.g., `npx quartz build --serve`).
- `npm run docs`: Build docs and serve locally from `docs/`.
- `npm run check`: Typecheck and run Prettier in check mode.
- `npm run format`: Auto-format the repo with Prettier.
- `npm test`: Run the Node test suite via `tsx --test`.
- `npm run clean`: Remove macOS `._*` files.

## Coding Style & Naming Conventions
- Language: TypeScript, ESM (`"type": "module"`).
- Formatting: Prettier (default settings). Run `npm run format` before PRs.
- Naming: Prefer descriptive camelCase for JS/TS, PascalCase for components, and kebab-case for content file names (e.g., `note-with-spaces.md`).

## Testing Guidelines
- Framework: Node’s built-in `node:test` executed through `tsx`.
- Location: Tests live alongside source in `quartz/**` as `*.test.ts`.
- Run all tests with `npm test` before submitting changes.

## Commit & Pull Request Guidelines
- Commit messages in this repo are short, imperative, and lowercase (e.g., “update branding for quartz”).
- PRs should include: a brief summary, testing performed, and screenshots for UI changes.
- Link related issues when applicable.

## Visual Style Guidelines (Immersive Dark Glass)
- The visual foundation lives in `visual-guideline.md`. Follow it for all UI changes.
- Vibe: futuristic, premium, deep‑space; avoid flat black backgrounds.
- Use deep blue/indigo gradients for backgrounds and glass panels with heavy blur.
- Accents: electric blue for CTAs/active states; headings in pure white; body text in cool blue‑gray.
- Favor glass borders (gradient edge lighting) and soft glows over solid borders.

## Configuration Tips
- Node version: `>=22`; npm: `>=10.9.2` (see `package.json`).
- Content routing and layout are controlled in `quartz.config.ts` and `quartz.layout.ts`.
