# codebase-migrator

Migrate any codebase — framework, language, bundler, or ORM — with phased plans, automated codemods, coexistence strategies, test parity verification, and rollback safety built in.

![License](https://img.shields.io/badge/license-MIT-blue) ![Agent Compatible](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Gemini%20CLI%20%7C%20Copilot-green)

## What It Does

Migrations fail when they are treated as a single big-bang rewrite. This skill enforces a disciplined, incremental approach: it starts with a mandatory codebase analysis (file inventory, dependency compatibility, risk tier classification), then generates a phased plan where old and new code coexist at every commit. It identifies which changes can be automated via codemods (jscodeshift, `2to3`, vue-codemod, ts-morph) and explicitly flags semantic decisions that require human review. The migration is not considered complete until every pre-migration test passes against the post-migration code, coverage has not regressed, and a rollback path is documented for each phase.

## When to Use This

- You need to migrate from CRA, Express, Webpack, Jest, Vue Options API, or a legacy ORM to a modern equivalent
- You want a migration plan before writing any code — risk assessment, dependency compatibility table, effort estimate
- You are converting a JS codebase to TypeScript or a CommonJS project to ESM incrementally
- You need to move a Next.js project from the Pages Router to the App Router
- You are modernizing a Python 2 codebase that has reached end-of-life
- You want to know whether a migration is even worth doing — the skill has a documented framework for recommending against migration when the cost exceeds the benefit

## Key Features

- **Phase 0 analysis before any plan** — file count, LOC, dependency graph, test coverage, and complexity hotspots reported before touching code
- **Three-tier risk classification** — Low / Medium / High based on file count, coverage, and dependency coupling, with tailored strategy per tier
- **Coexistence-first execution** — dual-boot for framework migrations, `allowJs` for JS-to-TS, adapter pattern for ORM swaps; the codebase always builds
- **Codemod inventory** — maps each migration path to the right tool (`react-codemod`, `jscodeshift`, `jest-to-vitest`, `vue-codemod`, `2to3`) with fallback to custom AST transforms
- **Leaf-first execution order** — utilities migrate before shared components, shared components before pages, entry points last
- **Test parity as exit criterion** — pre-migration baseline snapshot in `migration-baseline.json`, post-migration suite must match or exceed it
- **Per-phase rollback** — old code is deprecated but not deleted until final cleanup; every phase PR is revertable via `git revert`
- **13 framework-specific reference files** — detailed gotchas, codemods, and verification steps for each supported migration path

## Quick Start

### Install (copy to your agent's skills directory)

```bash
# Claude Code
cp -r ~/Claude\ Code\ Skills/codebase-migrator ~/.claude/skills/

# Or symlink for auto-updates
ln -s ~/Claude\ Code\ Skills/codebase-migrator ~/.claude/skills/codebase-migrator
```

### For other agents
```bash
# Cursor
cp -r ~/Claude\ Code\ Skills/codebase-migrator .cursor/skills/

# Codex CLI
cp -r ~/Claude\ Code\ Skills/codebase-migrator .codex/skills/

# Gemini CLI
cp -r ~/Claude\ Code\ Skills/codebase-migrator .gemini/skills/
```

## Usage Examples

```
Analyze this repo and give me a migration plan to move from CRA to Next.js. Include risk tier, dependency compatibility, and a phased breakdown.
```

```
Migrate this Express app to Fastify. Use the coexistence strategy — I want the app deployable after every phase, not just at the end.
```

```
Convert this JavaScript project to TypeScript incrementally. Start with the utility layer and work up to the entry point. Don't enable strict mode until all files are converted.
```

```
We're on Jest + Webpack. I want to move to Vitest + Vite. Give me the migration plan and run the jest-to-vitest codemod on the src/ directory.
```

```
Should we migrate this Python 2 codebase to Python 3? It's 800 files, no test suite, and the team has two weeks. Give me an honest assessment.
```

## Skill Structure

```
codebase-migrator/
├── SKILL.md                          (291 lines — core instructions)
└── references/
    ├── cra-to-nextjs.md              (94 lines — CRA to Next.js: dual-boot setup, env var renaming, routing swap)
    ├── express-to-fastify-hono.md    (138 lines — Express to Fastify/Hono: plugin mounting, hook lifecycle, schema validation)
    ├── rest-to-graphql.md            (96 lines — REST to GraphQL: schema design, resolver mapping, coexistence via gateway)
    ├── webpack-to-vite.md            (97 lines — Webpack to Vite: config translation, CJS interop, plugin equivalents)
    ├── jest-to-vitest.md             (117 lines — Jest to Vitest: codemod, globals config, coverage provider swap)
    ├── css-to-tailwind.md            (132 lines — CSS Modules to Tailwind: no-codemod strategy, design token mapping)
    ├── class-to-functional.md        (125 lines — Class to functional: react-codemod, lifecycle-to-hook mapping)
    ├── pages-to-app-router.md        (178 lines — Pages to App Router: layouts, server components, data fetching patterns)
    ├── vue-options-to-composition.md (157 lines — Vue Options to Composition API: vue-codemod, composables, TypeScript integration)
    ├── js-to-typescript.md           (147 lines — JS to TypeScript: allowJs incremental path, strictness ramp-up)
    ├── cjs-to-esm.md                 (139 lines — CommonJS to ESM: package.json type field, dynamic import interop)
    ├── python2-to-3.md               (144 lines — Python 2 to 3: 2to3 automation, unicode handling, dependency audit)
    └── orm-to-drizzle-prisma.md      (216 lines — ORM to Drizzle/Prisma: repository adapter pattern, schema migration safety)
```

Total: 1,780 lines across 14 files.

## Part of Forge Skills

This skill is part of the [Forge Skills](../README.md) collection — 23 production-grade agent skills for modern development.

## License

MIT
