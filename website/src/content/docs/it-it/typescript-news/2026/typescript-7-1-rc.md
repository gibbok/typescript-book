---
title: "TypeScript 7.1 RC aggiunge il supporto WebAssembly"
description: "La RC di TypeScript 7.1 introduce WebAssembly sperimentale, un'opzione per gli import dinamici e miglioramenti alle API."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Pubblicato:** 2026-12-04

Microsoft ha rilasciato la release candidate di TypeScript 7.1 il 4 dicembre 2026. Per installarla:

```shell
npm install -D typescript@rc
```

## Novità

* Il pacchetto sperimentale `@typescript/typescript-wasip1-wasm` include `lib/tsc.wasm` per browser e ambienti WASI.
* La nuova opzione `--disableDynamicImportExtensionRewriting` disattiva l'helper runtime per riscrivere i percorsi degli import dinamici non letterali quando è attiva `--rewriteRelativeImportExtensions`. Spetta quindi agli sviluppatori o agli strumenti garantire la risoluzione dei percorsi.
* Le API native e i content mapper sono stati perfezionati, insieme alle prestazioni di compilazione e all'uso della memoria.

## Disponibilità

È una release candidate, non la versione stabile. Verificare la compatibilità prima dell'adozione.

## Fonte

Leggi l'annuncio ufficiale: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
