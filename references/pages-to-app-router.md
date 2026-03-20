# Next.js Pages Router to App Router Migration Reference

## Why Migrate

App Router (introduced in Next.js 13.4) supports React Server Components, nested layouts, streaming SSR, parallel routes, and intercepting routes. Pages Router still works and is maintained, but new features (server actions, partial prerendering) are App Router only.

## Key Architectural Difference

Pages Router: every component is a Client Component by default. Data fetching uses `getServerSideProps`, `getStaticProps`, `getInitialProps`.

App Router: every component is a Server Component by default. Data fetching happens directly in the component with `async/await`. Client interactivity requires the `'use client'` directive.

## File Structure Mapping

| Pages Router | App Router |
|-------------|------------|
| `pages/index.tsx` | `app/page.tsx` |
| `pages/about.tsx` | `app/about/page.tsx` |
| `pages/users/[id].tsx` | `app/users/[id]/page.tsx` |
| `pages/blog/[...slug].tsx` | `app/blog/[...slug]/page.tsx` |
| `pages/_app.tsx` | `app/layout.tsx` (root layout) |
| `pages/_document.tsx` | `app/layout.tsx` (html/body tags) |
| `pages/404.tsx` | `app/not-found.tsx` |
| `pages/_error.tsx` | `app/error.tsx` |
| `pages/api/users.ts` | `app/api/users/route.ts` |

## Data Fetching Migration

### getServerSideProps → Server Component

```tsx
// Before (Pages Router)
export async function getServerSideProps(context) {
  const res = await fetch(`https://api.example.com/user/${context.params.id}`);
  const user = await res.json();
  return { props: { user } };
}
export default function UserPage({ user }) {
  return <div>{user.name}</div>;
}

// After (App Router)
export default async function UserPage({ params }: { params: { id: string } }) {
  const res = await fetch(`https://api.example.com/user/${params.id}`, {
    cache: 'no-store',  // equivalent to getServerSideProps (fresh every request)
  });
  const user = await res.json();
  return <div>{user.name}</div>;
}
```

### getStaticProps → Server Component with cache

```tsx
// Before
export async function getStaticProps() {
  const posts = await getPosts();
  return { props: { posts }, revalidate: 60 };
}

// After
export default async function PostsPage() {
  const posts = await getPosts();  // cached by default (equivalent to getStaticProps)
  return <PostList posts={posts} />;
}

// To match revalidate: 60
export const revalidate = 60;
```

### getStaticPaths → generateStaticParams

```tsx
// Before
export async function getStaticPaths() {
  const posts = await getPosts();
  return {
    paths: posts.map(p => ({ params: { slug: p.slug } })),
    fallback: 'blocking',
  };
}

// After
export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map(p => ({ slug: p.slug }));
}
export const dynamicParams = true;  // equivalent to fallback: 'blocking'
```

## API Routes Migration

```tsx
// Before: pages/api/users.ts
import type { NextApiRequest, NextApiResponse } from 'next';
export default function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method === 'GET') {
    res.status(200).json({ users: [] });
  } else if (req.method === 'POST') {
    const body = req.body;
    res.status(201).json({ id: '1', ...body });
  }
}

// After: app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server';
export async function GET() {
  return NextResponse.json({ users: [] });
}
export async function POST(request: NextRequest) {
  const body = await request.json();
  return NextResponse.json({ id: '1', ...body }, { status: 201 });
}
```

## Layout Migration

### _app.tsx → Root Layout

```tsx
// Before: pages/_app.tsx
function MyApp({ Component, pageProps }) {
  return (
    <AuthProvider>
      <ThemeProvider>
        <Navbar />
        <Component {...pageProps} />
        <Footer />
      </ThemeProvider>
    </AuthProvider>
  );
}

// After: app/layout.tsx
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <AuthProvider>
          <ThemeProvider>
            <Navbar />
            {children}
            <Footer />
          </ThemeProvider>
        </AuthProvider>
      </body>
    </html>
  );
}
```

Note: `AuthProvider` and `ThemeProvider` likely use context/state, so they need `'use client'`. Extract them to a `Providers` client component.

## Client Components

Any component that uses `useState`, `useEffect`, `useContext`, event handlers, or browser APIs must have `'use client'` at the top of the file. This is the most common change needed.

Push `'use client'` as deep as possible in the component tree. Keep pages and layouts as Server Components. Only the interactive leaf components need to be Client Components.

## Middleware

Pages Router middleware (`pages/_middleware.ts`) and App Router middleware (`middleware.ts` at project root) have the same API. Move the file and verify matching behavior.

## Coexistence

Pages Router and App Router can coexist in the same Next.js project. Routes in `app/` take precedence over `pages/`. Migrate one route at a time:

1. Create the App Router version in `app/route-name/page.tsx`.
2. Test it.
3. Delete the Pages Router version in `pages/route-name.tsx`.

## Common Gotchas

- **`useRouter` import changes.** Pages Router: `import { useRouter } from 'next/router'`. App Router: `import { useRouter } from 'next/navigation'`. The API differs — `router.query` is gone (use `useSearchParams()` and `useParams()` separately).
- **`<Head>` component is gone.** Use `export const metadata` (static) or `export async function generateMetadata()` (dynamic) in page/layout files instead.
- **Server Components cannot use hooks.** Any component with `useState`, `useEffect`, etc. must be a Client Component.
- **Cookies and headers.** Use `cookies()` and `headers()` from `next/headers` in Server Components instead of accessing the request object.
- **Redirects in server components.** Use `redirect()` from `next/navigation` instead of `res.redirect()` or router-based redirects.
