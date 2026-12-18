---
title: "TypeScript 7.1 ya es estable"
description: "TypeScript 7.1 incorpora ES2026, API modulares, mapeadores de contenido y WebAssembly experimental."
lastUpdated: 2026-12-17
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-17'
---

**Published:** 2026-12-17

Microsoft publicó la versión estable de TypeScript 7.1 el 17 de diciembre de 2026. Para instalarla:

```shell
npm install -D typescript
```

## Qué ha cambiado

* TypeScript 7.1 admite `es2026` como opción estable para `--target` y `--lib`.
* Las nuevas API modulares y los mapeadores de contenido mejoran la integración de herramientas con archivos que contienen TypeScript o JavaScript incrustado.
* El paquete experimental `@typescript/typescript-wasip1-wasm` admite navegadores y entornos WASI. La versión también incluye optimizaciones de rendimiento y memoria.

La versión estable sucede a la beta y a la candidata. Comprueba la compatibilidad de tus herramientas antes de actualizar.

## Fuente

Lee el anuncio oficial: [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/).
