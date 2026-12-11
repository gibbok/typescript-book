---
title: "TypeScript 7.1 RC dodaje obsługę WebAssembly"
description: "Wersja RC TypeScript 7.1 wprowadza eksperymentalne WebAssembly, opcję importów dynamicznych i ulepszenia API."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Opublikowano:** 2026-12-04

Microsoft udostępnił wersję RC TypeScript 7.1 4 grudnia 2026 r. Instalacja:

```shell
npm install -D typescript@rc
```

## Co się zmieniło

* Eksperymentalny pakiet `@typescript/typescript-wasip1-wasm` zawiera `lib/tsc.wasm` dla przeglądarek i środowisk WASI.
* Nowa opcja `--disableDynamicImportExtensionRewriting` wyłącza funkcję pomocniczą przepisującą nieliteralne ścieżki importów dynamicznych, gdy włączono `--rewriteRelativeImportExtensions`. Programiści lub narzędzia muszą wtedy zapewnić prawidłowe rozwiązywanie ścieżek.
* Ulepszono natywne API i content mappery, a także szybkość kompilacji i zużycie pamięci.

## Dostępność

To wersja RC, a nie stabilna. Przed wdrożeniem sprawdź zgodność.

## Źródło

Przeczytaj oficjalny komunikat: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
