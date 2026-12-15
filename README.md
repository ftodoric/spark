# spark

Agent instructions for starting new frontend apps. Static files, served as-is by Vercel (no build step).

- `start.md`: entry point, served at `https://spark.ftod.dev/`. Agents fetch it with `curl -fsSL` and follow it.
- `rules.md`: copied into each new project as `AGENTS.md`.
- `stacks/`: per-framework setup notes.
- `configs/`: reference configs the agent merges into the scaffolded app.
- `vercel.json`: serves `start.md` at `/` and text files as `text/plain`, so browsers show them instead of downloading.
