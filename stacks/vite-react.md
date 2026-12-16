# React + Vite

## Scaffold

`pnpm create vite@latest <name> --template react-ts`. Check current templates with the Vite docs.

## Routing

Vite has no router. Use TanStack Router with file-based routing (`@tanstack/router-plugin`). Routes are the framework-owned part, so keep them thin.

## Layout

- `src/app/` holds the entry, providers, router setup and the `routes/` folder. Point the router plugin's `routesDirectory` at `src/app/routes`.
- FSD layers (`widgets`, `features`, `entities`, `shared`) sit next to it in `src/`.
- Set the `@` alias in `vite.config.ts` as well as in `tsconfig.app.json`.

## Tailwind

`pnpm add tailwindcss @tailwindcss/vite`, add the plugin to `vite.config.ts`, import the global CSS in the entry.

## Overrides

Turn off `style/noDefaultExport` for `*.config.ts`. TanStack Router's generated `routeTree.gen.ts` must be ignored by Biome.

## Motion

`pnpm add motion`. Import from `motion/react`.
