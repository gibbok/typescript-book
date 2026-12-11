---
title: "TypeScript 7.1 RC añade compatibilidad con WebAssembly"
description: "La RC de TypeScript 7.1 incorpora WebAssembly experimental, una opción para importaciones dinámicas y mejoras en las API."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Publicado:** 2026-12-04

Microsoft publicó la versión candidata de TypeScript 7.1 el 4 de diciembre de 2026. Instalación:

```shell
npm install -D typescript@rc
```

## Novedades

* El paquete experimental `@typescript/typescript-wasip1-wasm` incluye `lib/tsc.wasm` para navegadores y entornos WASI.
* La nueva opción `--disableDynamicImportExtensionRewriting` desactiva el auxiliar de ejecución que reescribe rutas de importaciones dinámicas no literales cuando está habilitada `--rewriteRelativeImportExtensions`. Los desarrolladores o las herramientas deben garantizar que las rutas se resuelvan correctamente.
* Se han mejorado las API nativas y los content mappers, junto con la velocidad de compilación y el uso de memoria.

## Disponibilidad

Es una versión candidata, no estable. Comprueba la compatibilidad antes de adoptarla.

## Fuente

Leer el anuncio oficial: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
