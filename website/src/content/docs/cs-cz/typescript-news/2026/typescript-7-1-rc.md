---
title: "TypeScript 7.1 RC přidává podporu WebAssembly"
description: "Kandidát na vydání TypeScriptu 7.1 přináší experimentální WebAssembly, přepínač pro dynamické importy a vylepšení API."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Publikováno:** 2026-12-04

Microsoft vydal kandidáta na vydání TypeScriptu 7.1 dne 4. prosince 2026. Instalace:

```shell
npm install -D typescript@rc
```

## Co se změnilo

* Experimentální balíček `@typescript/typescript-wasip1-wasm` obsahuje `lib/tsc.wasm` pro prohlížeče a prostředí WASI.
* Nová volba `--disableDynamicImportExtensionRewriting` vypíná pomocnou runtime funkci pro přepisování neliterálních cest dynamických importů při zapnuté volbě `--rewriteRelativeImportExtensions`. Správné rozlišení cest pak musí zajistit vývojář nebo nástroj.
* Nativní API a integrace content mapperů byly vylepšeny spolu s rychlostí sestavení a spotřebou paměti.

## Dostupnost

Jde o kandidáta na vydání, nikoli stabilní verzi. Před nasazením ověřte kompatibilitu.

## Zdroj

Oficiální oznámení: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
