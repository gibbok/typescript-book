---
title: "TypeScript 7.1 RC добавляет поддержку WebAssembly"
description: "TypeScript 7.1 RC включает экспериментальный WebAssembly, настройку динамического импорта и улучшения API."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Опубликовано:** 2026-12-04

Microsoft выпустила релиз-кандидат TypeScript 7.1 4 декабря 2026 года. Установка:

```shell
npm install -D typescript@rc
```

## Что изменилось

* Экспериментальный пакет `@typescript/typescript-wasip1-wasm` содержит `lib/tsc.wasm` для браузеров и сред WASI.
* Новый параметр `--disableDynamicImportExtensionRewriting` отключает вспомогательный код времени выполнения для переписывания нелитеральных путей динамического импорта при включённом `--rewriteRelativeImportExtensions`. Разработчики или инструменты должны самостоятельно обеспечить правильное разрешение путей.
* Улучшены нативный API и content mapper, а также скорость сборки и использование памяти.

## Доступность

Это релиз-кандидат, а не стабильная версия. Перед использованием проверьте совместимость.

## Источник

Читать официальное объявление: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
