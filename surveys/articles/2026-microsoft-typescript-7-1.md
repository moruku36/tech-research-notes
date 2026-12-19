**English** | [日本語](2026-microsoft-typescript-7-1.ja.md)

# TypeScript 7.1 APIs, type checks, and emitted imports during upgrades

## Overview

Microsoft announced stable TypeScript 7.1 on December 17, 2026. The release introduces compiler APIs and content mappers for checking embedded code in formats such as Vue components. Two upgrade risks deserve separate tests. Existing generic types can now produce errors, and imports that pass type checking can still fail when the emitted JavaScript runs. [Release announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)

## Six practical points

1. Measure comparable builds. Microsoft reports 16.9–54.2% less elapsed time and 26.6–49.2% lower memory use across five codebases from 7.0 to 7.1 with four default checker threads and `--noEmit`. The roughly tenfold speedup mentioned in the post compares 7 with 6. Measure full CI including emit and bundling separately. [Performance tables](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/#optimizations)
2. Review constraints in distributive conditional types. In the example below, `"red"` belongs to the original union but cannot be assigned to the distributed member `"blue"`. Version 7.1 catches this when checking the type definition. Verify the required constraint in each branch and test the resulting type. [Implementation](https://github.com/microsoft/TypeScript/pull/64237)
3. Exercise dynamic imports from the output directory. With both `--rewriteRelativeImportExtensions` and the new `--disableDynamicImportExtensionRewriting`, static imports and literal `import("./a.ts")` still change to `.js`. The compiler omits the runtime rewrite for `import(path)`, so the caller must supply a path that resolves after emit. [Implementation](https://github.com/microsoft/TypeScript/pull/65289)
4. Check import attributes and file existence separately. Applications can use declarations such as `declare module "*" with { type: "text" }` to type imports by attribute. A match does not guarantee a file exists. Also distinguish stable `es2026` from proposals in `esnext` and verify runtime support. [Release notes](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)
5. Content mappers run external code. Register packages under `contentMappers` in `tsconfig.json`. The CLI ignores them unless given `--runExternalCode`. VS Code requires workspace trust and mapper permission. Review packages before enabling them and verify that CI and the editor flag the same error in embedded code. [Official guide](https://www.typescriptlang.org/docs/handbook/content-mappers/introduction.html)
6. Choose `typescript/sync` or `typescript/async` for tooling. Use snapshots for incremental changes and keep nodes and checkers from different snapshots separate. Explicitly dispose of API instances, programs, and snapshots with `using` or equivalent cleanup to release Go resources. The WebAssembly compiler package for browsers and WASI remains experimental. [API and WebAssembly details](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)

## Sources and verification scope

On December 19, 2026 JST, we checked the announcement, performance tables, and content mapper guide. We ran the following example in a temporary Windows x64 environment with Node.js 26.15.1.

```ts
type Pair<Pool, Choice extends Pool> = [Pool, Choice]
type Spread<Pool, Choice extends Pool> =
  Pool extends Choice ? never : Pair<Pool, Choice>
type Example = Spread<"red" | "blue", "red">
```

- With `tsc --strict --noEmit`, 7.0.2 passed and 7.1.2 reported `TS2344` on the second argument of `Pair<Pool, Choice>`. Changing the false branch to `[Choice] extends [Pool] ? Pair<Pool, Choice> : never` passed both versions. This makes the example resolve to `never`, so check the intended semantics. The 7.1.2 synchronous API confirmed the diagnostic before the change and its absence afterward.
- With 7.1.2, `--target es2026 --module esnext`, and relative extension rewriting enabled, Node.js loaded a module via a variable holding `"./a.ts"`. Disabling dynamic rewriting caused only the variable form to fail with `ERR_MODULE_NOT_FOUND`. In a separate test, a missing Markdown file passed type checking with the matching text attribute and declaration. Omitting the attribute produced `TS2307`.
- We did not reproduce Microsoft’s benchmarks or run individual content mappers, VS Code, or the WebAssembly package.

[Theme index](README.md)
