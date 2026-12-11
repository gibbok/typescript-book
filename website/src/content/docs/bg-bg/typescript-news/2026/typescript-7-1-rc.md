---
title: "TypeScript 7.1 RC добавя поддръжка на WebAssembly"
description: "TypeScript 7.1 RC включва експериментален WebAssembly, опция за динамичен импорт и подобрения в API."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Публикувано:** 2026-12-04

Microsoft пусна кандидата за издание на TypeScript 7.1 на 4 декември 2026 г. Инсталиране:

```shell
npm install -D typescript@rc
```

## Какво е новото

* Експерименталният пакет `@typescript/typescript-wasip1-wasm` съдържа `lib/tsc.wasm` за браузъри и WASI среди.
* Новата опция `--disableDynamicImportExtensionRewriting` изключва помощния код за пренаписване на нелитерални пътища при динамичен импорт, когато е активна `--rewriteRelativeImportExtensions`. Разработчиците или инструментите трябва да осигурят правилното разрешаване на пътищата.
* Подобрени са нативното API и content mapper интеграциите, както и скоростта на компилация и използването на памет.

## Наличност

Това е кандидат за издание, а не стабилна версия. Проверете съвместимостта преди внедряване.

## Източник

Прочетете официалното съобщение: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
