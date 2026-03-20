# Jest to Vitest Migration Reference

## Why Migrate

Vitest uses the same config as Vite (shared `vite.config.ts`), eliminating duplicate build configuration. It runs tests in native ESM, supports TypeScript without `ts-jest`, and provides Jest-compatible APIs. HMR-based watch mode re-runs only affected tests, making the feedback loop significantly faster on large suites.

## Compatibility

Vitest provides Jest-compatible globals (`describe`, `it`, `expect`, `beforeEach`, `afterAll`, etc.). Most Jest tests run in Vitest with zero or minimal changes.

## Step-by-Step

### 1. Install

```bash
npm install -D vitest @vitest/coverage-v8
# If using jsdom for DOM testing:
npm install -D jsdom
# If using happy-dom (faster alternative):
npm install -D happy-dom
```

### 2. Configure

Add to `vite.config.ts` (or create `vitest.config.ts` if not using Vite for builds):

```typescript
/// <reference types="vitest" />
import { defineConfig } from 'vite';

export default defineConfig({
  test: {
    globals: true,            // enables describe/it/expect without imports
    environment: 'jsdom',     // or 'happy-dom' or 'node'
    setupFiles: './src/test/setup.ts',  // match your Jest setupFilesAfterSetup
    coverage: {
      provider: 'v8',
      reporter: ['text', 'lcov'],
    },
    include: ['src/**/*.{test,spec}.{ts,tsx,js,jsx}'],
  },
});
```

### 3. Update tsconfig

Add Vitest types to avoid TypeScript errors on globals:

```json
{
  "compilerOptions": {
    "types": ["vitest/globals"]
  }
}
```

### 4. API Differences

Most Jest APIs work in Vitest. Key differences:

| Jest | Vitest | Notes |
|------|--------|-------|
| `jest.fn()` | `vi.fn()` | Drop-in replacement |
| `jest.mock('module')` | `vi.mock('module')` | Same hoisting behavior |
| `jest.spyOn(obj, 'method')` | `vi.spyOn(obj, 'method')` | Identical API |
| `jest.useFakeTimers()` | `vi.useFakeTimers()` | Identical API |
| `jest.requireActual()` | `vi.importActual()` | Async in Vitest |
| `jest.setTimeout(10000)` | `vi.setConfig({ testTimeout: 10000 })` or per-test `{ timeout: 10000 }` | |
| `@jest/globals` imports | `vitest` imports | Only needed if `globals: false` |
| `moduleNameMapper` in jest.config | `resolve.alias` in vite.config | Uses Vite's resolution |
| `transformIgnorePatterns` | `deps.inline` in test config | Vite pre-bundles deps differently |

### 5. Automated Migration

```bash
# Codemod to replace jest.* with vi.*
npx jscodeshift -t node_modules/jest-to-vitest/transform.js src/
```

If the codemod is unavailable, use find-and-replace:
- `jest.fn(` to `vi.fn(`
- `jest.mock(` to `vi.mock(`
- `jest.spyOn(` to `vi.spyOn(`
- `jest.useFakeTimers()` to `vi.useFakeTimers()`
- `jest.useRealTimers()` to `vi.useRealTimers()`
- `jest.clearAllMocks()` to `vi.clearAllMocks()`
- `jest.resetAllMocks()` to `vi.resetAllMocks()`

### 6. Snapshot Testing

Vitest snapshots are compatible with Jest snapshots. Existing `.snap` files work. Vitest also supports inline snapshots with `toMatchInlineSnapshot()`.

### 7. Update Scripts

```json
{
  "scripts": {
    "test": "vitest",
    "test:ci": "vitest run --coverage",
    "test:watch": "vitest --watch"
  }
}
```

### 8. Remove Jest

```bash
npm uninstall jest babel-jest ts-jest @types/jest jest-environment-jsdom
rm jest.config.js jest.config.ts jest.setup.js babel.config.js  # if babel was only for Jest
```

## Common Gotchas

- **`vi.mock()` hoisting:** Like Jest, `vi.mock()` is hoisted to the top of the file. However, Vitest is stricter about what can be used inside the mock factory — variables declared outside the factory must use `vi.hoisted()`.
- **ESM-only packages:** Jest struggles with ESM-only packages (requires `transformIgnorePatterns` hacks). Vitest handles them natively.
- **CSS imports in tests:** Vitest uses Vite's CSS handling. If tests import CSS modules, they work automatically. For non-module CSS, Vitest returns an empty object by default.
- **`__mocks__` directory:** Vitest supports `__mocks__/` auto-mocking like Jest, but it must be enabled with `vi.mock('module')` — there is no `automock` config equivalent.
