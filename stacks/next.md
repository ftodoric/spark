# Next.js

## Scaffold

`pnpm create next-app@latest` with TypeScript, Tailwind, App Router, no ESLint, no `src/` directory, alias `@/*`. Check current flags with `--help`.

## Layout

- Routes live in `app/` at the project root. FSD layers live in `src/`. Next ignores only `src/app`, so `src/widgets` etc. are safe.
- `@/*` points to `./src/*`, not the project root. Fix the generated alias.
- Global CSS lives at `app/globals.css`.

## Overrides

Next requires default exports in route files. Add a Biome override that turns off `style/noDefaultExport` for:
`app/**/{page,layout,template,loading,error,global-error,not-found,default,route}.tsx`, `app/**/route.ts`, `middleware.ts`, `*.config.{ts,mjs}`.

## Motion

`pnpm add motion`. Import from `motion/react`. Components using it need `"use client"`.
