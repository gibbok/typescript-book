---
title: "TypeScript 7.1 vyšel ve stabilní verzi"
description: "TypeScript 7.1 přináší ES2026, modulární API, mapování obsahu a experimentální WebAssembly."
lastUpdated: 2026-12-17
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-17'
---

**Publikováno:** 2026-12-17

Microsoft vydal stabilní TypeScript 7.1 dne 17. prosince 2026. Instalace:

```shell
npm install -D typescript
```

## Co se změnilo

* TypeScript 7.1 podporuje `es2026` jako stabilní volbu pro `--target` a `--lib`.
* Nová modulární API a mapování obsahu zlepšují integraci nástrojů pro soubory s vloženým TypeScriptem nebo JavaScriptem.
* Experimentální balíček `@typescript/typescript-wasip1-wasm` podporuje prohlížeče a prostředí WASI. Vydání obsahuje také optimalizace výkonu a paměti.

Stabilní vydání navazuje na beta verzi a RC. Před aktualizací ověřte kompatibilitu nástrojů.

## Zdroj

Přečtěte si oficiální oznámení: [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/).
