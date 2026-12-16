# spark: start a new frontend app

> For people: this file is instructions for coding agents. To use it, add this line to your global AGENTS.md:
> `` - When creating a new frontend app (SPA or SSR), first run `curl -fsSL https://spark.ftod.dev` and follow its instructions. Skip for existing apps. ``

You are setting up a new frontend app. Follow these steps in order. Do not use this for existing projects.

Fetch every file below with `curl -fsSL https://spark.ftod.dev/<path>`. Read raw content; don't summarize it.

## 1. Ask

Ask the user, in one message:

- What is the app, and who uses it?
- Does it need SEO or public, crawlable pages?
- Does it need its own server code (API routes, per-request data, secrets, webhooks)?
- Is it mostly behind a login (dashboard, internal tool)?
- How interactive is it: app-like UI and animation, or a few mostly static pages?
- Is it a DOM web app? Canvas, React Native or watch apps are out of scope: say so and stop.

## 2. Pick a stack

Take the first row that fits.

| Need | Stack | Guide |
| --- | --- | --- |
| User named a framework | That framework | Its guide in `stacks/`. No guide: say so and stop. |
| Own server code: API routes, per-request data, secrets, webhooks, ISR | Next.js | `stacks/next.md` |
| Mostly behind a login, no SEO | React + Vite | `stacks/vite-react.md` |
| SEO, with rich interactivity or an app area | Next.js | `stacks/next.md` |
| SEO, mostly content | Astro | `stacks/astro.md` |
| Rich interactivity, no SEO | React + Vite | `stacks/vite-react.md` |
| A few pages, little JavaScript | Vanilla TypeScript | `stacks/vanilla.md` |

Auth or a database through Firebase or Supabase is not own server code. Explain the pick in one or two sentences and wait for the user's OK before scaffolding.

## 3. Scaffold

Read the stack guide. Scaffold with the framework's official CLI using pnpm. Check the framework's current docs for CLI flags; don't rely on memory.

## 4. Set up tooling

Below is what we want, not exact config. Skip what the stack guide says to skip. Apply it on top of what the CLI generated and keep the CLI's other defaults. Look up current option names in each tool's docs.

TypeScript (for Vite, the app tsconfig):

- `strict`, `noUncheckedIndexedAccess`, `noImplicitOverride`, `noFallthroughCasesInSwitch`.
- `@/*` alias to `./src/*`.

Biome, replacing any ESLint or Prettier the CLI added (remove their packages and files):

- Respects `.gitignore`, ignores unknown file types.
- Formatter: 2 spaces, line width 100. Organize imports on.
- Recommended rules, plus these as errors:
  - no explicit `any`
  - no barrel files and no `export *`, except in `src/**/index.ts`
  - no default exports, except config files and what the stack guide lists
  - kebab-case, ASCII-only file names (folders follow the same case; `rules.md` covers them)
  - naming convention
  - importing `framer-motion` is blocked, with a message to use the motion package

Steiger: the FSD plugin's recommended preset.

Tailwind v4: global CSS is `@import "tailwindcss";` plus an empty `@theme {}` block. No `tailwind.config` file.

Install with pnpm: `@biomejs/biome`, `steiger`, `@feature-sliced/steiger-plugin`, Tailwind v4 and its framework plugin, and the motion package for the stack. Add scripts: `lint` (`biome check .`), `format` (`biome format --write .`), `typecheck`, `lint:fsd` (`steiger ./src`).

## 5. Write project rules

Fetch `rules.md`. Save it as `AGENTS.md` in the project root. Fill in the Project section with the stack and commands. Add `CLAUDE.md` containing only `@AGENTS.md`.

## 6. Verify

Run `pnpm lint`, `pnpm typecheck`, `pnpm lint:fsd` (unless the stack skips it) and `pnpm build`. All must pass. Fix config, not rules. If a rule can't work with the stack, tell the user instead of silently dropping it.

Then remove the CLI's demo content (sample components, logos, demo CSS) and leave an empty starting page.
