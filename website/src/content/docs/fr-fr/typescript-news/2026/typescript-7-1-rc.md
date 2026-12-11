---
title: "TypeScript 7.1 RC ajoute la prise en charge de WebAssembly"
description: "La RC de TypeScript 7.1 apporte WebAssembly expérimental, une option pour les imports dynamiques et des améliorations des API."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Publié:** 2026-12-04

Microsoft a publié la version candidate de TypeScript 7.1 le 4 décembre 2026. Installation :

```shell
npm install -D typescript@rc
```

## Nouveautés

* Le paquet expérimental `@typescript/typescript-wasip1-wasm` contient `lib/tsc.wasm` pour les navigateurs et les environnements WASI.
* La nouvelle option `--disableDynamicImportExtensionRewriting` désactive l'assistant d'exécution qui réécrit les chemins des imports dynamiques non littéraux lorsque `--rewriteRelativeImportExtensions` est activé. Les développeurs ou les outils doivent alors garantir la résolution des chemins.
* Les API natives et les content mappers ont été améliorés, ainsi que la vitesse de compilation et l'utilisation de la mémoire.

## Disponibilité

Il s'agit d'une version candidate, pas d'une version stable. Vérifiez la compatibilité avant adoption.

## Source

Lire l'annonce officielle: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
