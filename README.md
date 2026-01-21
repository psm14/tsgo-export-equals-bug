# tsgo Bug Reproduction: `export =` with Named Imports

This is a minimal reproduction case for a bug in tsgo where `export =` combined with a named import produces incorrect output that causes a `ReferenceError` at runtime.

## The Bug

When a TypeScript file uses the pattern:
```typescript
import { Foo } from './Foo';
export = Foo;
```

tsgo incorrectly emits:
```javascript
const Foo_1 = require("./Foo");
module.exports = Foo;  // ❌ Foo is not defined!
```

Instead of the correct output:
```javascript
const Foo_1 = require("./Foo");
module.exports = Foo_1.Foo;  // ✓ Correct
```

The bare identifier `Foo` is not defined in scope. It was imported as a property of `Foo_1`.

## Reproduction Steps

```bash
npm install

# Build with tsc (works correctly)
npm run build:tsc

# Build with tsgo (produces incorrect output)
npm run build:tsgo

# Compare the index.js outputs
npm run compare

# Test tsc output (works)
npm run test:tsc

# Test tsgo output (crashes with ReferenceError)
npm run test:tsgo
```
