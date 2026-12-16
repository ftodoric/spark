<p align="center">
  <img src=".github/logo.svg" alt="spark" width="96" height="96">
</p>

<h1 align="center">spark</h1>

<p align="center">
  Agent instructions for starting new frontend apps.
</p>

<p align="center">
  <a href="https://spark.ftod.dev"><img alt="site" src="https://img.shields.io/badge/spark.ftod.dev-live-F5A623?style=flat-square&logo=vercel&logoColor=white"></a>
  <a href="https://agents.md"><img alt="for coding agents" src="https://img.shields.io/badge/for-coding%20agents-8A63D2?style=flat-square&logo=anthropic&logoColor=white"></a>
</p>

<p align="center">
  <a href="https://www.typescriptlang.org"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"></a>
  <a href="https://tailwindcss.com"><img alt="Tailwind v4" src="https://img.shields.io/badge/Tailwind-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"></a>
</p>

<p align="center">
  <a href="https://pnpm.io"><img alt="pnpm" src="https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white"></a>
  <a href="https://biomejs.dev"><img alt="Biome" src="https://img.shields.io/badge/Biome-60A5FA?style=flat-square&logo=biome&logoColor=white"></a>
  <a href="https://feature-sliced.design"><img alt="Feature-Sliced Design" src="https://img.shields.io/badge/FSD-architecture-5C9CF5?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://vite.dev"><img alt="Vite + React" src="https://img.shields.io/badge/Vite%20%2B%20React-646CFF?style=flat-square&logo=vite&logoColor=white"></a>
  <a href="https://nextjs.org"><img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"></a>
  <a href="https://vuejs.org"><img alt="Vite + Vue" src="https://img.shields.io/badge/Vite%20%2B%20Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white"></a>
  <a href="https://nuxt.com"><img alt="Nuxt" src="https://img.shields.io/badge/Nuxt-00DC82?style=flat-square&logo=nuxt&logoColor=white"></a>
</p>

## Use

Add this line to your global `AGENTS.md`:

```md
- When creating a new frontend app, first fetch https://spark.ftod.dev with curl -fsSL and follow it. Not for existing projects.
```

## Files

Static files, served as-is by Vercel (no build step).

| File | What it is |
| --- | --- |
| `start.md` | Entry point, served at `https://spark.ftod.dev/`. Agents fetch it with `curl -fsSL` and follow it. |
| `rules.md` | Copied into each new project as `AGENTS.md`. |
| `stacks/` | Per-framework setup notes. |
| `vercel.json` | Serves `start.md` at `/` and text files as `text/plain`, so browsers show them instead of downloading. |
