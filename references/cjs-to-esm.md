# CommonJS to ESM Migration Reference

## Why Migrate

ESM is the JavaScript standard module system. Node.js natively supports it since v12 (unflagged since v14). Benefits: static analysis enables tree-shaking, top-level `await`, consistent module behavior across browser and server, and forward compatibility (new Node.js APIs are ESM-first).

## Two Strategies

### Strategy A: Flip `type: "module"` (recommended for most projects)

Set `"type": "module"` in `package.json`. All `.js` files are now treated as ESM. Any file that must remain CJS uses the `.cjs` extension.

### Strategy B: Incremental `.mjs` (for large projects with many CJS consumers)

Keep `"type": "commonjs"` (default). Rename converted files to `.mjs`. This avoids breaking any file that has not been converted yet.

**Recommendation:** Strategy A for projects you fully control. Strategy B for libraries consumed by others (less disruptive to downstream consumers during transition).

## Syntax Conversion

### Imports

```javascript
// Before (CJS)
const fs = require('fs');
const { join } = require('path');
const config = require('./config');
const pkg = require('../package.json');

// After (ESM)
import fs from 'node:fs';
import { join } from 'node:path';
import config from './config.js';  // extension required in Node.js ESM

// JSON imports require an assertion (Node.js 18+) or createRequire
import pkg from '../package.json' with { type: 'json' };
```

### Exports

```javascript
// Before (CJS)
module.exports = { doThing, doOtherThing };
// or
module.exports = function main() { ... };

// After (ESM)
export { doThing, doOtherThing };
// or
export default function main() { ... }
```

### Dynamic Imports

```javascript
// Before (CJS)
const plugin = require(pluginPath);

// After (ESM)
const plugin = await import(pluginPath);
// Note: dynamic import() returns a module namespace object
// Access the default export: plugin.default
```

### __dirname and __filename

These do not exist in ESM. Replacements:

```javascript
import { fileURLToPath } from 'node:url';
import { dirname } from 'node:path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
```

Or use `import.meta.dirname` (Node.js 21.2+).

## File Extension Requirements

In Node.js ESM, import specifiers must include file extensions:

```javascript
// CJS (works without extension)
const utils = require('./utils');

// ESM (extension required)
import utils from './utils.js';
```

This is the most tedious part of the migration. Automate it:

```bash
# Using a codemod
npx jscodeshift -t cjs-to-es6-transform.js --extensions=js src/
```

Or use a tool like `fix-esm-import-path` to add missing extensions.

## Conditional Exports (for libraries)

If migrating a library, support both CJS and ESM consumers with conditional exports in `package.json`:

```json
{
  "type": "module",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    }
  }
}
```

Build both formats using `tsup`, `unbuild`, or `rollup`.

## Automated Codemod

```bash
# Transform require/module.exports to import/export
npx cjs-to-es6 src/

# Or with jscodeshift
npx jscodeshift -t ./transforms/cjs-to-esm.js src/ --extensions=js,ts
```

## Common Gotchas

- **`require()` is not available in ESM.** If you must use it (e.g., for JSON or dynamic paths), create it:
  ```javascript
  import { createRequire } from 'node:module';
  const require = createRequire(import.meta.url);
  const json = require('./data.json');
  ```
- **Top-level `await`:** Available in ESM modules, not in CJS. If a converted file uses top-level await and is imported by an unconverted CJS file, it breaks. Convert consumers first or avoid top-level await during the transition.
- **Circular dependencies:** CJS handles circular deps by returning a partially populated module object. ESM throws a `ReferenceError` for uninitialized bindings. Circular deps that "worked" in CJS may break in ESM. Fix by restructuring the dependency graph.
- **Jest does not fully support ESM.** If using Jest, either keep `jest.config.cjs` or migrate to Vitest (which is ESM-native). See `references/jest-to-vitest.md`.
- **`module.exports = class Foo` pattern:** Convert to `export default class Foo`. But note that default imports have different behavior — `const Foo = require('./foo')` vs `import Foo from './foo.js'` work the same for default exports, but `require('./foo').Foo` becomes `import { Foo } from './foo.js'` for named exports.
