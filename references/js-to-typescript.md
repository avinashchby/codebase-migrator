# JavaScript to TypeScript Migration Reference

## Why Migrate

TypeScript catches type errors at compile time, provides IDE autocompletion and refactoring support, and serves as living documentation for function signatures and data shapes. Incremental adoption means zero risk of a big-bang rewrite.

## Strategy: Incremental, Strict-Last

Never convert the entire codebase at once. Rename files one by one from `.js` to `.ts` (or `.jsx` to `.tsx`). Start permissive, tighten strictness as coverage increases.

## Phase 1: Setup

### 1.1 Install TypeScript

```bash
npm install -D typescript @types/node
# For React projects:
npm install -D @types/react @types/react-dom
```

### 1.2 Create tsconfig.json

Start permissive to avoid fixing thousands of errors before migration even begins:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "outDir": "dist",
    "rootDir": "src",
    "allowJs": true,
    "checkJs": false,
    "strict": false,
    "noEmit": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true
  },
  "include": ["src"]
}
```

Why `strict: false` initially: `strict` enables `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, and others. Enabling them all at once on a JS codebase produces hundreds of errors. Migrate first, then enable strict checks one at a time.

### 1.3 Verify Build

Ensure the project still builds with `allowJs: true`. No files are renamed yet. This step validates that the TypeScript compiler does not break anything.

## Phase 2: File-by-File Conversion

### Conversion Order

1. **Type definition files** — create `types/` directory with shared interfaces and types used across the codebase. This lets other files reference types before they are fully converted.
2. **Utility/helper files** — small, pure functions with clear inputs and outputs. Easiest to type.
3. **Data layer** — API clients, database queries, data models. Type the data shapes that flow through the app.
4. **Components/handlers** — UI components (React, Vue) or route handlers (Express, Fastify). These consume the typed data layer.
5. **Entry points** — `index.ts`, `app.ts`, `server.ts`.

### Per-File Process

1. Rename `file.js` to `file.ts` (or `.tsx` if it contains JSX).
2. Fix immediate compile errors (usually import paths and missing type annotations).
3. Add type annotations to function parameters and return types. Use `any` as a temporary escape hatch — mark it with `// TODO: type this` for later cleanup.
4. Add interfaces for object shapes.
5. Run `tsc --noEmit` to verify no errors.
6. Commit.

### Common Patterns

**Function parameters:**
```typescript
// Before
function calculateTotal(items, taxRate) {
  return items.reduce((sum, item) => sum + item.price, 0) * (1 + taxRate);
}

// After
interface LineItem { id: string; name: string; price: number; quantity: number; }
function calculateTotal(items: LineItem[], taxRate: number): number {
  return items.reduce((sum, item) => sum + item.price, 0) * (1 + taxRate);
}
```

**API response types:**
```typescript
// Define types for API responses
interface ApiResponse<T> { data: T; meta: { total: number; page: number; }; }
interface User { id: string; name: string; email: string; role: 'admin' | 'user'; }

async function getUsers(): Promise<ApiResponse<User[]>> {
  const res = await fetch('/api/users');
  return res.json();
}
```

**React components:**
```typescript
interface UserCardProps {
  user: User;
  onSelect: (userId: string) => void;
  isHighlighted?: boolean;  // optional prop
}

function UserCard({ user, onSelect, isHighlighted = false }: UserCardProps) {
  return (
    <div className={isHighlighted ? 'highlighted' : ''} onClick={() => onSelect(user.id)}>
      {user.name}
    </div>
  );
}
```

## Phase 3: Tighten Strictness

After all files are converted to `.ts`/`.tsx`, enable strict options one at a time. Fix errors after each option before enabling the next:

1. `"noImplicitAny": true` — forces explicit types on all parameters. This produces the most errors. Replace `any` with actual types.
2. `"strictNullChecks": true` — catches null/undefined access. Add null checks or use optional chaining.
3. `"strictFunctionTypes": true` — enforces contravariant parameter checking. Rarely breaks code.
4. `"noUncheckedIndexedAccess": true` — array/object index access returns `T | undefined`. Add existence checks.
5. `"strict": true` — enables all remaining strict options.

## Third-Party Libraries Without Types

Three options, in order of preference:

1. **Check DefinitelyTyped:** `npm install -D @types/library-name`. Covers most popular packages.
2. **Create a declaration file:** Add `src/types/library-name.d.ts`:
   ```typescript
   declare module 'library-name' {
     export function doThing(input: string): Promise<Result>;
   }
   ```
3. **Escape hatch:** Add `declare module 'library-name';` to accept `any` types. Use this only temporarily.

## Common Gotchas

- **`allowJs: true` is essential during migration.** Without it, TypeScript cannot import JS files and the build breaks immediately.
- **Import extensions:** Some bundlers require explicit `.js` extensions in imports even for `.ts` files (notably in ESM Node.js). Check your bundler/runtime config.
- **Enum vs union type:** Prefer union types (`type Status = 'active' | 'inactive'`) over enums for most cases. Enums generate runtime code and have surprising behavior with reverse mapping.
- **Type assertions (`as`):** Use sparingly. `as unknown as TargetType` is a code smell — it usually means the types are wrong. Fix the types instead.
- **`any` contagion:** One `any` infects everything it touches. Track `any` usage with `// TODO` comments and eliminate them in the strictness-tightening phase.
