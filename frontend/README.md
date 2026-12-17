# AIRA Frontend

React 19 + TypeScript + Vite command center for AIRA, the payment recovery platform.

## Scripts

| Command | What it does |
|---------|--------------|
| `npm run dev` | Start the dev server |
| `npm run build` | Type-check and build to `dist/` |
| `npm run typecheck` | Run the TypeScript compiler |
| `npm run lint` | Run Oxlint |
| `npm test` | Run the frontend flow verification script |
| `npm run validate:dataset` | Validate the bundled datasets |

The app talks to the FastAPI backend in `../backend` and falls back to an in-memory data service when the backend is offline. See the [root README](../README.md) for full setup.
