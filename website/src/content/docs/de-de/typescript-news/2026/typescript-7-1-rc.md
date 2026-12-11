---
title: "TypeScript 7.1 RC ergänzt WebAssembly-Unterstützung"
description: "Der TypeScript 7.1 RC bringt experimentelles WebAssembly, eine Option für dynamische Importe und API-Verbesserungen."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Veröffentlicht:** 2026-12-04

Microsoft veröffentlichte den Release Candidate von TypeScript 7.1 am 4. Dezember 2026. Installation:

```shell
npm install -D typescript@rc
```

## Änderungen

* Das experimentelle Paket `@typescript/typescript-wasip1-wasm` enthält `lib/tsc.wasm` für Browser und WASI-Umgebungen.
* Die neue Option `--disableDynamicImportExtensionRewriting` deaktiviert die Laufzeithilfe zum Umschreiben nichtliteraler dynamischer Importpfade, wenn `--rewriteRelativeImportExtensions` aktiv ist. Entwickler oder Werkzeuge müssen dann die korrekte Auflösung sicherstellen.
* Die native API und Content Mapper wurden verbessert, ebenso Build-Geschwindigkeit und Speicherbedarf.

## Verfügbarkeit

Dies ist ein Release Candidate, keine stabile Version. Vor dem Einsatz die Kompatibilität prüfen.

## Quelle

Offizielle Ankündigung lesen: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
