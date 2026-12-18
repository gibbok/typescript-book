---
title: "TypeScript 7.1 è ora stabile"
description: "TypeScript 7.1 introduce il supporto ES2026, API modulari, content mapper e WebAssembly sperimentale."
lastUpdated: 2026-12-17
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-17'
---

**Pubblicato:** 2026-12-17

Microsoft ha rilasciato la versione stabile di TypeScript 7.1 il 17 dicembre 2026. Per installarla:

```shell
npm install -D typescript
```

## Novità

* TypeScript 7.1 supporta `es2026` come opzione stabile per `--target` e `--lib`.
* Le nuove API modulari e i content mapper migliorano l'integrazione degli strumenti con file che incorporano TypeScript o JavaScript.
* Il pacchetto sperimentale `@typescript/typescript-wasip1-wasm` supporta browser e ambienti WASI. La versione include anche ottimizzazioni delle prestazioni e della memoria.

La versione stabile segue la beta e la release candidate. Verifica la compatibilità degli strumenti prima dell'aggiornamento.

## Fonte

Leggi l'annuncio ufficiale: [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/).
