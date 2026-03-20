# CRA to Next.js Migration Reference

## Why Migrate

Create React App is unmaintained (last release: April 2022). Next.js provides SSR/SSG, file-based routing, API routes, and built-in optimization. CRA projects accumulate workarounds (craco, react-app-rewired) that Next.js handles natively.

## Prerequisites

- Node.js 18+ (Next.js 14+ requirement)
- Audit all `react-scripts` ejected or overridden configs — these must be replicated in `next.config.js`

## Phase-by-Phase Procedure

### Phase 1: Dual-Boot Setup

1. Install Next.js alongside CRA:
   ```bash
   npm install next react react-dom
   ```
2. Create `next.config.js` at the project root.
3. Create an `app/` directory (App Router) or `pages/` directory (Pages Router — use only if migrating to Pages Router first, then to App Router later).
4. Add Next.js scripts to `package.json`:
   ```json
   {
     "scripts": {
       "dev:cra": "react-scripts start",
       "dev:next": "next dev -p 3001",
       "build:cra": "react-scripts build",
       "build:next": "next build"
     }
   }
   ```
5. Run both dev servers simultaneously during migration. Verify Next.js boots with a single test page.

### Phase 2: Migrate Static Pages

Move pages that have no data fetching first. For each page:

1. Create the corresponding file in `app/<route>/page.tsx`.
2. Move the JSX from the CRA component. Remove `react-router-dom` imports.
3. Convert `<Link to="/path">` to `<Link href="/path">` (import from `next/link`).
4. Convert `<img>` to `<Image>` where appropriate (import from `next/image`).
5. Test the page at the Next.js dev server URL.

### Phase 3: Migrate Data-Fetching Pages

For pages using `useEffect` + `fetch` for data:

- **If data can be fetched at build time:** Convert to a Server Component with `async` function and direct `fetch()` in the component body.
- **If data must be fresh on every request:** Use `fetch()` with `{ cache: 'no-store' }` in a Server Component, or keep as a Client Component with `'use client'` directive.
- **If data depends on user interaction:** Keep as a Client Component. Move the data-fetching logic to a custom hook or server action.

### Phase 4: Migrate Routing

CRA routing patterns and their Next.js equivalents:

| CRA Pattern | Next.js Equivalent |
|-------------|-------------------|
| `<Route path="/users/:id">` | `app/users/[id]/page.tsx` |
| `<Route path="/docs/*">` | `app/docs/[...slug]/page.tsx` |
| `<Navigate to="/new">` | `redirect('/new')` in server component or `useRouter().push('/new')` in client |
| `<Outlet>` (nested routes) | `layout.tsx` with `{children}` |
| Route guards (auth check) | Middleware (`middleware.ts`) or layout-level auth check |
| `useParams()` | `params` prop in page/layout or `useParams()` from `next/navigation` |
| `useSearchParams()` | `useSearchParams()` from `next/navigation` |
| `useNavigate()` | `useRouter()` from `next/navigation` |

### Phase 5: Environment Variables

CRA exposes env vars with `REACT_APP_` prefix. Next.js uses `NEXT_PUBLIC_` for client-side vars.

1. Rename all `REACT_APP_*` vars to `NEXT_PUBLIC_*` in `.env` files.
2. Search the entire codebase for `process.env.REACT_APP_` and replace with `process.env.NEXT_PUBLIC_`.
3. Server-only vars (API keys, secrets) should NOT have the `NEXT_PUBLIC_` prefix — they are available in Server Components and API routes without any prefix.

### Phase 6: Remove CRA

```bash
npm uninstall react-scripts react-app-polyfill
rm -rf public/index.html  # Next.js generates its own HTML
```

Remove from `package.json`:
- `"homepage"` field
- `"browserslist"` (configure in `.browserslistrc` if needed)
- Any `craco` or `react-app-rewired` config

## Common Gotchas

- **CSS Modules:** CRA uses `*.module.css` by convention. Next.js supports this natively — no changes needed.
- **SVG imports:** CRA allows `import Logo from './logo.svg'` as a React component via webpack loader. Next.js does not. Install `@svgr/webpack` and configure in `next.config.js`, or convert SVGs to components manually.
- **Public folder:** CRA serves `public/` at root. Next.js does the same. Files transfer directly, but `%PUBLIC_URL%` references in `public/index.html` must be removed (Next.js handles this).
- **Proxy:** CRA's `"proxy"` field in `package.json` does not work in Next.js. Use `rewrites` in `next.config.js` instead.
- **Jest config:** If tests import from `react-scripts/config`, those imports break after removal. Migrate test config to standalone Jest or Vitest config.
