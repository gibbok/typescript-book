---
title: "TypeScript 7.1 вышел в стабильной версии"
description: "TypeScript 7.1 поддерживает ES2026, модульные API, отображение содержимого и экспериментальный WebAssembly."
lastUpdated: 2026-12-17
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-17'
---

**Опубликовано:** 2026-12-17

Microsoft выпустила стабильную версию TypeScript 7.1 17 декабря 2026 года. Установка:

```shell
npm install -D typescript
```

## Что изменилось

* TypeScript 7.1 поддерживает `es2026` как стабильный вариант для `--target` и `--lib`.
* Новые модульные API и механизмы отображения содержимого улучшают интеграцию инструментов с файлами, содержащими встроенный TypeScript или JavaScript.
* Экспериментальный пакет `@typescript/typescript-wasip1-wasm` поддерживает браузеры и среды WASI. Релиз также включает оптимизации производительности и памяти.

Стабильный выпуск следует за бета-версией и RC. Перед обновлением проверьте совместимость инструментов.

## Источник

Прочитать официальное объявление: [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/).
