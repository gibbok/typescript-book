---
title: "TypeScript 7.1 RC får stöd för WebAssembly"
description: "TypeScript 7.1 RC innehåller experimentellt WebAssembly, ett alternativ för dynamiska importer och API-förbättringar."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Publicerad:** 2026-12-04

Microsoft släppte TypeScript 7.1 RC den 4 december 2026. Installera med:

```shell
npm install -D typescript@rc
```

## Nyheter

* Det experimentella paketet `@typescript/typescript-wasip1-wasm` innehåller `lib/tsc.wasm` för webbläsare och WASI-miljöer.
* Det nya alternativet `--disableDynamicImportExtensionRewriting` inaktiverar körningshjälpen för omskrivning av icke-litterala dynamiska importsökvägar när `--rewriteRelativeImportExtensions` är aktiverat. Utvecklare eller verktyg måste då säkerställa att sökvägarna fungerar.
* Det inbyggda API:et och content mappers har förbättrats, liksom bygghastighet och minnesanvändning.

## Tillgänglighet

Detta är en releasekandidat, inte en stabil version. Kontrollera kompatibiliteten före användning.

## Källa

Läs det officiella tillkännagivandet: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
