# Study Flow Task Manager

Study Flow organizes classwork into tasks, categories, and deadlines and tracks completed assignments. Its demo data and edits live in browser storage. Each browser has its own copy.

## Local development

```bash
bun install --frozen-lockfile
bun run dev
```

## Checks

```bash
bun run build
bun run lint
```

## Project structure

- `src/routes` defines the pages and routing.
- `src/components` contains the UI.
- `src/lib` contains the demo data and application helpers.
- `src/server.ts` handles SSR errors and serves the app through TanStack Start.
