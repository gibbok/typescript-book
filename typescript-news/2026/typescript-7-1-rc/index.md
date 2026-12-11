# TypeScript 7.1 Release Candidate adds WebAssembly support

**Published:** 2026-12-04

Microsoft released the TypeScript 7.1 release candidate on December 4, 2026. Install it with:

```shell
npm install -D typescript@rc
```

## What changed

* The experimental `@typescript/typescript-wasip1-wasm` package provides `lib/tsc.wasm` for browser and WASI environments.
* The new `--disableDynamicImportExtensionRewriting` option disables the runtime helper for rewriting non-literal dynamic import paths when `--rewriteRelativeImportExtensions` is enabled. Developers or tools must then ensure paths resolve correctly.
* The native API and content mapper integrations received refinements, alongside build-speed and memory optimizations.

## Availability

This is a release candidate, not the stable release. Test compatibility before adopting it.

## Source

Read the official announcement: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).