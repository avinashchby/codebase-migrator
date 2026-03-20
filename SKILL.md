---
name: codebase-migrator
description: >
  Analyze a codebase and execute framework, language, or tooling migrations with phased plans,
  automated codemods, coexistence strategies, test parity verification, and rollback safety.
  Handles CRA to Next.js, Express to Fastify/Hono, REST to GraphQL, Webpack to Vite, Jest to Vitest,
  CSS Modules to Tailwind, class to functional components, Pages to App Router, Vue Options to Composition API,
  JS to TypeScript, CommonJS to ESM, Python 2 to 3, ORM to Drizzle/Prisma, and any similar migration pattern.
---

# Codebase Migrator

## When to Use This Skill

Activate when the user asks to migrate, convert, upgrade, port, or transition a codebase between
frameworks, languages, module systems, routers, ORMs, bundlers, test runners, CSS methodologies,
or component patterns. Also activate when asked to create a migration plan, assess migration risk,
or estimate migration effort.

## Core Principles

1. **Never do a big-bang rewrite.** Incremental migration with coexistence is always safer. A codebase that works at every commit is non-negotiable.
2. **Measure before cutting.** Every migration starts with analysis. Without data on file count, dependency depth, test coverage, and complexity hotspots, a migration plan is guesswork.
3. **Test parity is the exit criterion.** The migration is not done when the code compiles. It is done when every pre-migration test passes against the post-migration code, plus new tests cover migration-specific edge cases.
4. **Automate the boring parts.** Use codemods and AST transforms for repetitive changes. Reserve human attention for semantic decisions that tools cannot make.
5. **Plan the rollback before you start.** Every phase must have a documented way to revert without data loss or broken deploys.

---

## Phase 0: Codebase Analysis

Run this analysis before proposing any migration plan. Report findings to the user before proceeding.

### 0.1 Inventory

Collect these metrics from the existing codebase:

- **File count by extension** — determines scale. A 50-file project and a 2000-file project need different strategies.
- **Lines of code (excluding vendored/generated)** — use `tokei`, `cloc`, or `scc` if available, otherwise count manually.
- **Dependency graph** — identify direct and transitive dependencies that are incompatible with the target. For Node projects, parse `package.json`. For Python, parse `requirements.txt`, `pyproject.toml`, or `setup.py`.
- **Test coverage** — check for existing coverage reports. If none exist, note this as a risk factor. Zero-coverage codebases need a test-writing phase before migration.
- **Complexity hotspots** — files with high cyclomatic complexity or heavy coupling are the hardest to migrate. Flag any file over 500 lines or any function over 50 lines.
- **Build/CI configuration** — catalog all build scripts, CI pipelines, Dockerfiles, and deploy configs that reference the current framework or tooling.

### 0.2 Compatibility Assessment

For each dependency in the project:

1. Check if a compatible version exists for the target framework/language.
2. If not, identify a drop-in replacement or flag it as a manual migration item.
3. Produce a table: `dependency | current version | target compatibility | action needed`.

### 0.3 Risk Classification

Classify the migration into one of three tiers:

| Tier | Criteria | Example |
|------|----------|---------|
| Low | < 100 files, > 80% test coverage, no exotic deps | Jest to Vitest on a small library |
| Medium | 100-500 files, 40-80% coverage, some incompatible deps | CRA to Next.js on a mid-size app |
| High | > 500 files, < 40% coverage, deep framework coupling | Python 2 to 3 on a legacy monolith |

Report the tier to the user with justification. For High-tier migrations, recommend a dedicated branch strategy and suggest splitting into sub-migrations.

---

## Phase 1: Migration Plan Generation

### 1.1 Phased Breakdown

Split every migration into ordered phases. Each phase must be independently deployable. Example for CRA to Next.js:

```
Phase 1: Setup Next.js alongside CRA (dual-boot)
Phase 2: Migrate static pages (no data fetching)
Phase 3: Migrate pages with client-side data fetching
Phase 4: Migrate pages with SSR/SSG data fetching
Phase 5: Migrate routing (react-router → file-based routing)
Phase 6: Migrate API calls to API routes (if applicable)
Phase 7: Remove CRA config, react-scripts, and shims
Phase 8: Cleanup and CI/CD update
```

### 1.2 Coexistence Strategy

The old and new code must coexist during migration. Define how:

- **Dual-boot (framework migrations):** Run both frameworks simultaneously. For CRA to Next.js, serve the Next.js app at the root and proxy unfinished routes to the CRA dev server. For Express to Fastify, mount Express routes as a Fastify plugin via `@fastify/express` during transition.
- **Incremental typing (JS to TS):** Rename `.js` to `.ts` file-by-file. Configure `tsconfig.json` with `allowJs: true` and `strict: false` initially. Tighten strictness after full conversion.
- **Module interop (CJS to ESM):** Use `type: "module"` in `package.json` and convert files incrementally. Use dynamic `import()` for CJS modules that cannot convert yet. Alternatively, use `.mjs` extension for converted files to avoid flipping the whole project at once.
- **Adapter pattern (ORM migrations):** Introduce a repository abstraction layer. New code writes queries through the new ORM. Old code continues through the old ORM. Both hit the same database. Migrate one entity/table at a time.

### 1.3 Automated Codemods

Identify which changes can be automated. Use these tools:

| Migration | Tool | Command Example |
|-----------|------|-----------------|
| Class to functional components | `react-codemod` | `npx react-codemod React-Component-to-FC src/` |
| CJS to ESM | `cjs-to-es6` or custom jscodeshift | `npx jscodeshift -t cjs-to-esm.js src/` |
| Jest to Vitest | `jest-to-vitest-codemod` | `npx jest-to-vitest src/` |
| Vue Options to Composition | `vue-codemod` | `npx vue-codemod src/ -t composition-api` |
| Python 2 to 3 | `2to3` (stdlib) | `2to3 -w src/` |
| CSS Modules to Tailwind | No reliable codemod — manual | See references/css-to-tailwind.md |

When no codemod exists, write a custom AST transform using `jscodeshift` (JS/TS), `lib2to3` (Python), or `ts-morph` (TypeScript). Prefer AST transforms over regex because regex breaks on edge cases like multi-line expressions, comments, and string literals.

### 1.4 Manual Intervention Points

Flag these explicitly in the plan. Common manual items:

- Business logic that changes semantics during migration (e.g., SSR data fetching replaces client-side `useEffect` calls — the timing and caching behavior changes).
- Third-party library replacements that have different APIs (not just renamed functions).
- Database schema changes required by ORM migration (Drizzle and Prisma have different migration file formats).
- Environment variable naming changes (e.g., CRA's `REACT_APP_` prefix vs Next.js's `NEXT_PUBLIC_`).
- Authentication/middleware patterns that differ between frameworks (Express middleware chain vs Fastify hook lifecycle vs Hono middleware).

---

## Phase 2: Execution

### 2.1 Branch Strategy

- Create a long-lived `migrate/<target>` branch from main.
- Each phase gets its own PR merged into the migration branch.
- Rebase the migration branch onto main regularly (at least weekly on active repos) to avoid drift.
- Merge the migration branch to main only after all phases complete and tests pass.

Why a long-lived branch instead of feature flags: framework migrations change build configuration, file structure, and dependency trees. Feature flags cannot toggle these. A branch provides clean isolation.

### 2.2 Execution Order

Process files in this order for maximum safety:

1. **Leaf modules first** — utilities, helpers, constants. These have no internal dependents, so breaking them is low-risk.
2. **Shared components/modules second** — UI components, service layers, hooks. Test each after conversion.
3. **Page/route-level modules third** — these compose the shared modules. Converting them validates that the shared layer works.
4. **Entry points and configuration last** — `index.js`, `app.js`, build config, CI config. Changing these affects everything, so save them for when all internal code is converted.

### 2.3 Per-File Migration Checklist

For each file being migrated:

1. Run existing tests to confirm they pass before touching the file.
2. Apply codemod or manual transformation.
3. Fix any type errors or lint errors introduced.
4. Run existing tests again. If any fail, fix the migration — never fix the test to match broken behavior.
5. Add migration-specific tests if the transformation changed behavior (e.g., SSR vs CSR data loading).
6. Commit with a conventional commit message: `refactor(migrate): convert UserProfile from class to functional component`.

---

## Phase 3: Test Parity Verification

### 3.1 Pre-Migration Test Snapshot

Before starting execution, record:

- Total test count (unit, integration, e2e).
- Pass/fail counts.
- Coverage percentage by file and by line.
- Performance benchmarks for critical paths (response times, render times).

Store this as a `migration-baseline.json` in the migration branch root.

### 3.2 Post-Migration Verification

After all phases complete:

1. Run the full test suite. Every pre-migration test must pass (unless intentionally deleted with documented justification).
2. Compare coverage. Post-migration coverage must be >= pre-migration coverage.
3. Run performance benchmarks. Flag any regression > 10% for review.
4. Run a smoke test against the deployed staging environment if one exists.

### 3.3 New Tests for Migration-Specific Behavior

Add tests for:

- SSR/SSG behavior if migrating to Next.js (page renders correctly on server).
- Type safety if migrating to TypeScript (generic functions preserve types, union types narrow correctly).
- Module resolution if migrating to ESM (dynamic imports resolve, tree-shaking works).
- Query correctness if migrating ORMs (generated SQL matches expected output for critical queries).

---

## Phase 4: Rollback Strategy

### 4.1 Per-Phase Rollback

Every phase PR must be revertable via `git revert` without breaking the build. Achieve this by:

- Keeping coexistence intact until the final cleanup phase. If Phase 3 is reverted, Phases 1-2 still work because the old code paths remain.
- Never deleting old code until the final cleanup phase. Mark it as deprecated with comments instead.
- Using feature flags or environment variables to toggle between old and new code paths where possible (within a single framework — not across frameworks).

### 4.2 Full Rollback

If the entire migration must be abandoned:

1. Revert the migration branch merge (if it was merged to main).
2. Re-run the full test suite on main to confirm integrity.
3. Redeploy from main.
4. Document what failed and why in a post-mortem.

### 4.3 Data Migration Rollback

If the migration involved database schema changes (common with ORM migrations):

- Generate a down-migration before running the up-migration. For Drizzle, use `drizzle-kit generate` and verify the down SQL. For Prisma, keep the previous `schema.prisma` and migration files.
- Test the down-migration on a staging database before running up-migration in production.
- Never drop columns or tables in the up-migration. Add new columns, backfill, verify, then drop old columns in a separate migration after the codebase migration is complete.

---

## Phase 5: Post-Migration Cleanup

### 5.1 Dependency Cleanup

Remove all dependencies that belong exclusively to the old framework/tooling:

```bash
# Example: after CRA to Next.js
npm uninstall react-scripts react-app-polyfill customize-cra
# Example: after Jest to Vitest
npm uninstall jest babel-jest ts-jest @types/jest
```

Run `npx depcheck` (Node) or `pip-extra-reqs` (Python) to find orphaned dependencies the manual list missed.

### 5.2 Dead Code Removal

After removing old dependencies, search for:

- Imports from deleted packages (build will catch these).
- Adapter/shim code written for coexistence (search for comments like `// MIGRATION:` or `# MIGRATION:`).
- Configuration files for the old tool (`jest.config.js`, `webpack.config.js`, `.babelrc`, `craco.config.js`).
- Environment variables with old prefixes (`REACT_APP_`).

### 5.3 CI/CD Updates

Update every pipeline to use the new tooling:

- Replace test runner commands (`jest` to `vitest`, `pytest` with updated fixtures).
- Replace build commands (`react-scripts build` to `next build`).
- Update Docker base images if the language version changed.
- Update caching keys if the package manager or lock file format changed.
- Remove any CI steps that existed only to support coexistence.

### 5.4 Documentation Updates

- Update the README to reflect the new framework/tooling.
- Update CONTRIBUTING.md with new development setup instructions.
- Update any architecture decision records (ADRs) to document the migration and its rationale.
- Update API docs if endpoints, response formats, or auth patterns changed.

---

## Framework-Specific Migration References

Detailed procedures for each supported migration path are in the `references/` directory.
Each reference file covers the specific gotchas, codemods, and verification steps for that path.

| Migration Path | Reference File |
|---------------|----------------|
| CRA to Next.js | `references/cra-to-nextjs.md` |
| Express to Fastify/Hono | `references/express-to-fastify-hono.md` |
| REST to GraphQL | `references/rest-to-graphql.md` |
| Webpack to Vite | `references/webpack-to-vite.md` |
| Jest to Vitest | `references/jest-to-vitest.md` |
| CSS Modules to Tailwind | `references/css-to-tailwind.md` |
| Class to Functional Components | `references/class-to-functional.md` |
| Pages to App Router (Next.js) | `references/pages-to-app-router.md` |
| Vue Options to Composition API | `references/vue-options-to-composition.md` |
| JS to TypeScript | `references/js-to-typescript.md` |
| CommonJS to ESM | `references/cjs-to-esm.md` |
| Python 2 to 3 | `references/python2-to-3.md` |
| ORM to Drizzle/Prisma | `references/orm-to-drizzle-prisma.md` |

---

## Decision Framework: When NOT to Migrate

Recommend against migration when:

- **The project is in maintenance mode** with no new features planned. Migration cost has no payoff.
- **Test coverage is below 20%** and there is no budget to write tests first. Migrating without tests is flying blind.
- **The team has no experience** with the target framework and no time to learn. A migration is not a training exercise.
- **The current framework is not end-of-life** and the pain points are minor. "Newer" is not a sufficient reason.
- **A full rewrite is cheaper** — if the codebase is small (< 30 files) and poorly structured, starting fresh with the new framework and porting logic may be faster than incremental migration.

State the recommendation clearly and let the user decide. Never silently skip a migration the user requested — explain the risks and proceed if they confirm.
