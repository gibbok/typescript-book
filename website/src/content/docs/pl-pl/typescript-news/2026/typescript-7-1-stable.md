---
title: "TypeScript 7.1 jest już stabilny"
description: "TypeScript 7.1 wprowadza ES2026, modułowe API, mapowanie treści i eksperymentalny WebAssembly."
lastUpdated: 2026-12-17
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-17'
---

**Opublikowano:** 2026-12-17

Microsoft wydał stabilną wersję TypeScript 7.1 17 grudnia 2026 r. Instalacja:

```shell
npm install -D typescript
```

## Co się zmieniło

* TypeScript 7.1 obsługuje `es2026` jako stabilną opcję `--target` i `--lib`.
* Nowe modułowe API i mechanizmy mapowania treści usprawniają integrację narzędzi z plikami zawierającymi osadzony TypeScript lub JavaScript.
* Eksperymentalny pakiet `@typescript/typescript-wasip1-wasm` obsługuje przeglądarki i środowiska WASI. Wydanie zawiera również optymalizacje wydajności i pamięci.

Wersja stabilna następuje po becie i RC. Przed aktualizacją sprawdź zgodność narzędzi.

## Źródło

Przeczytaj oficjalne ogłoszenie: [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/).
