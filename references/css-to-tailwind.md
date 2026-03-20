# CSS Modules to Tailwind Migration Reference

## Why Migrate

Tailwind eliminates the mapping between component files and CSS files. Styling is colocated with markup, reducing context switching. Utility classes produce smaller CSS bundles via PurgeCSS (built into Tailwind). Design consistency improves because spacing, colors, and typography are constrained to a design token system.

**Do not migrate if:** the project has a mature design system with well-organized CSS Modules, or the team strongly prefers semantic class names. Tailwind is a tradeoff, not a universal upgrade.

## Why No Codemod Exists

CSS Modules to Tailwind is a semantic transformation, not a syntactic one. `.container { display: flex; justify-content: center; padding: 16px; }` maps to `className="flex justify-center p-4"`, but deciding which utility classes to apply requires understanding the design intent, handling responsive breakpoints, and resolving conflicts between composed styles. Automated tools produce poor results because they cannot understand context.

## Strategy: Manual, Component-by-Component

### 1. Install Tailwind

```bash
npm install -D tailwindcss @tailwindcss/vite
```

For Vite, add to `vite.config.ts`:
```typescript
import tailwindcss from '@tailwindcss/vite';
export default defineConfig({
  plugins: [tailwindcss()],
});
```

Add to your main CSS file:
```css
@import "tailwindcss";
```

### 2. Configure Design Tokens

Map existing CSS variables/tokens to Tailwind's config:

```css
/* In your CSS file */
@theme {
  --color-primary: #2563eb;
  --color-secondary: #7c3aed;
  --spacing-page: 2rem;
  --font-heading: 'Inter', sans-serif;
}
```

### 3. Migration Order

1. **Layout components first** — headers, footers, sidebars, page wrappers. These set the visual foundation.
2. **Shared UI components second** — buttons, cards, inputs, modals. These are reused everywhere, so migrating them multiplies the impact.
3. **Page-specific components last** — unique layouts and feature sections.

### 4. Per-Component Process

For each component:

1. Open the component file and its `.module.css` file side by side.
2. For each CSS class, translate properties to Tailwind utilities:
   ```
   .card {
     display: flex;           → flex
     flex-direction: column;  → flex-col
     padding: 1rem;           → p-4
     border-radius: 0.5rem;   → rounded-lg
     box-shadow: 0 1px 3px;   → shadow-sm
     background: white;       → bg-white
   }
   ```
3. Replace `className={styles.card}` with `className="flex flex-col p-4 rounded-lg shadow-sm bg-white"`.
4. Handle responsive styles: `@media (min-width: 768px) { .card { flex-direction: row; } }` becomes `md:flex-row`.
5. Handle hover/focus: `.button:hover { background: #1d4ed8; }` becomes `hover:bg-blue-700`.
6. Handle dark mode: Use `dark:` prefix if the project supports dark mode.
7. Delete the `.module.css` file after all its classes are migrated.

### 5. Complex CSS Patterns

**Animations:**
```css
/* Before */
.fade-in { animation: fadeIn 0.3s ease-in; }
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
```
```html
<!-- After: define keyframes in CSS, use in class -->
<!-- In global CSS: -->
@keyframes fade-in { from { opacity: 0; } to { opacity: 1; } }
<!-- In component: -->
<div className="animate-[fade-in_0.3s_ease-in]">
```

Or define custom animation in the theme config for reuse.

**Pseudo-elements (::before, ::after):**
Tailwind supports `before:` and `after:` prefixes:
```html
<div className="before:content-[''] before:block before:w-4 before:h-4 before:bg-red-500">
```

**Complex selectors (child combinators, nth-child):**
These do not translate well to utilities. Keep them in a global CSS file or use Tailwind's `@apply` sparingly in a CSS file.

### 6. Extracting Repeated Patterns

If the same utility string appears in 3+ places, extract it. Two options:

**Option A: Component abstraction (preferred)**
```tsx
function Badge({ children, variant }: BadgeProps) {
  const styles = {
    success: 'bg-green-100 text-green-800',
    error: 'bg-red-100 text-red-800',
  };
  return <span className={`px-2 py-1 rounded-full text-sm font-medium ${styles[variant]}`}>{children}</span>;
}
```

**Option B: @apply in CSS (use sparingly)**
```css
.btn-primary {
  @apply px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors;
}
```

Prefer Option A because it keeps styles colocated and avoids recreating the CSS Modules pattern inside Tailwind.

## Common Gotchas

- **Specificity conflicts:** During migration, CSS Modules styles and Tailwind utilities may conflict. Tailwind utilities have low specificity. If a CSS Module rule wins, add `!important` via Tailwind's `!` prefix: `!p-4`. Remove these after the CSS Module is deleted.
- **Dynamic class names:** Tailwind's PurgeCSS scans files for complete class strings. Dynamic concatenation like `bg-${color}-500` will be purged. Use complete strings: `color === 'red' ? 'bg-red-500' : 'bg-blue-500'`.
- **CSS variables in Tailwind:** Use `var(--custom-color)` with arbitrary value syntax: `bg-[var(--custom-color)]`.
- **Global styles:** Some CSS Modules projects have a global stylesheet for resets, fonts, and base styles. Keep this file and layer Tailwind's base on top.
