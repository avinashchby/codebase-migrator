# Webpack to Vite Migration Reference

## Why Migrate

Vite uses native ES modules in development, eliminating the bundling step. Cold start drops from 30-60 seconds (Webpack) to under 1 second. Hot module replacement (HMR) is near-instant regardless of project size. Production builds use Rollup, which produces smaller bundles than Webpack for most projects.

## Prerequisites

- Node.js 18+ (Vite 5+ requirement)
- All source code must be ES module compatible (CJS-only dependencies still work via Vite's pre-bundling with esbuild)

## Step-by-Step

### 1. Install Vite and Framework Plugin

```bash
# React
npm install -D vite @vitejs/plugin-react

# Vue
npm install -D vite @vitejs/plugin-vue

# Svelte
npm install -D vite @sveltejs/vite-plugin-svelte
```

### 2. Create vite.config.ts

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': '/src',  // Match any existing Webpack aliases
    },
  },
  server: {
    port: 3000,
    proxy: {
      '/api': 'http://localhost:8080',  // Match any existing Webpack devServer proxy
    },
  },
});
```

### 3. Move index.html

Webpack uses `public/index.html` as a template (with HtmlWebpackPlugin). Vite uses `index.html` at the project root as the entry point.

1. Move `public/index.html` to the project root.
2. Remove HtmlWebpackPlugin template syntax (`<%= htmlWebpackPlugin.options.title %>`).
3. Add the entry script tag: `<script type="module" src="/src/main.tsx"></script>`.
4. Remove any `%PUBLIC_URL%` references — Vite serves `public/` at root automatically.

### 4. Translate Webpack Config to Vite Config

| Webpack | Vite |
|---------|------|
| `resolve.alias` | `resolve.alias` in `vite.config.ts` |
| `devServer.proxy` | `server.proxy` in `vite.config.ts` |
| `DefinePlugin` for env vars | `define` in `vite.config.ts` (but `import.meta.env` is preferred) |
| `module.rules` (loaders) | Vite handles CSS, JSON, images natively. Custom transforms use plugins. |
| `css-loader` + `style-loader` | Built-in. CSS Modules work with `*.module.css` naming. |
| `sass-loader` | Install `sass` — Vite detects and uses it automatically. |
| `file-loader` / `url-loader` | Built-in. Import assets directly: `import logo from './logo.png'`. |
| `MiniCssExtractPlugin` | Built-in for production builds. |
| `CopyWebpackPlugin` | Files in `public/` are copied automatically. |
| Code splitting via `import()` | Works identically. Rollup handles it in production. |

### 5. Environment Variables

Webpack uses `process.env.NODE_ENV` and custom vars via `DefinePlugin`. Vite uses `import.meta.env`.

1. Rename `REACT_APP_*` vars to `VITE_*` in `.env` files.
2. Replace `process.env.REACT_APP_X` with `import.meta.env.VITE_X` throughout the codebase.
3. Replace `process.env.NODE_ENV` with `import.meta.env.MODE` (or `import.meta.env.DEV` / `import.meta.env.PROD` for boolean checks).

### 6. Remove Webpack

```bash
npm uninstall webpack webpack-cli webpack-dev-server html-webpack-plugin \
  mini-css-extract-plugin css-loader style-loader sass-loader file-loader \
  url-loader babel-loader ts-loader copy-webpack-plugin
rm webpack.config.js webpack.config.prod.js  # or whatever the filenames are
```

## Common Gotchas

- **CommonJS dependencies:** Vite pre-bundles CJS deps with esbuild. Most work automatically. If a CJS dep fails, add it to `optimizeDeps.include` in the Vite config.
- **Global `process.env`:** Some libraries read `process.env.NODE_ENV` at runtime. Add `define: { 'process.env.NODE_ENV': JSON.stringify(mode) }` to `vite.config.ts` for compatibility.
- **require() calls in source code:** Vite does not support `require()`. Convert to `import`. For dynamic requires, use `import.meta.glob()`.
- **Worker files:** Webpack uses `worker-loader`. Vite uses `new Worker(new URL('./worker.js', import.meta.url))`.
- **WASM:** Webpack uses `wasm-loader`. Vite supports WASM via `?init` suffix: `import init from './module.wasm?init'`.
- **CSS @import with ~:** Webpack's `css-loader` resolves `@import '~package/style.css'`. Vite does not need the `~` — remove it.
