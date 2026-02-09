# Tanstack start dev server fails to start when debugger attached in Webstorm

## Environment

- WebStorm (2025.3.2 Build #WS-253.30387.83)
- Node.js v24.11.1 (Windows 11 Pro x86_64)
- Vite 7.3.1 (TanStack Start)

## Current behavior

1. Run `pnpm dev` with WebStorm debugger attached
2. Console reports ready, but all HTTP requests return **503 "Node env runner worker is unavailable"**
4. No errors, no crashes in the console but the web app does not load properly

## Expected behavior

http://localhost:3000 to return code 200 with website loaded
Using vscode to attach a debugger to `pnpm dev` works as expected

## Reproduction

```bash
git clone https://github.com/lionelhorn/tanstack-start-webstorm-repro
cd start-basic
pnpm install
```

1. Open in WebStorm
2. Create a run configuration for `pnpm dev` with debugger attached
3. Run with debugger → open `http://localhost:3000` → **503** with "Node env runner worker is unavailable"
4. Run without debugger → pages load normally
