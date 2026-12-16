# Vanilla TypeScript

## Scaffold

`pnpm create vite@latest <name> --template vanilla-ts`. Check current templates with the Vite docs.

## Layout

- HTML pages sit in the project root. Each extra page is a Vite build input: check the docs for the current multi-page option.
- Scripts and global CSS live in `src/`. No FSD layers.
- Set the `@` alias in `vite.config.ts` as well as in `tsconfig.json`.

## Tailwind

`pnpm add tailwindcss @tailwindcss/vite`, add the plugin to `vite.config.ts`, import the global CSS in the entry script.

## Overrides

Turn off `style/noDefaultExport` for `*.config.ts`.

## Skips

FSD, Steiger and the motion package: there is nothing to slice. Leave out `steiger`, its plugin, the `lint:fsd` script and the motion install. In `AGENTS.md`, drop the Architecture section and the motion lines.
