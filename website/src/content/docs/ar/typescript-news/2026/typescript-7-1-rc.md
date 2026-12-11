---
title: "TypeScript 7.1 RC يضيف دعم WebAssembly"
description: "يتضمن الإصدار المرشح من TypeScript 7.1 دعم WebAssembly التجريبي وخيارًا للاستيراد الديناميكي وتحسينات API."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**تاريخ النشر:** 2026-12-04

أصدرت Microsoft النسخة المرشحة من TypeScript 7.1 في 4 ديسمبر 2026. للتثبيت:

```shell
npm install -D typescript@rc
```

## ما الجديد

* تتضمن الحزمة التجريبية `@typescript/typescript-wasip1-wasm` الملف `lib/tsc.wasm` للمتصفحات وبيئات WASI.
* يعطّل الخيار الجديد `--disableDynamicImportExtensionRewriting` المساعد البرمجي لإعادة كتابة مسارات الاستيراد الديناميكي غير الحرفية عند تفعيل `--rewriteRelativeImportExtensions`. ويصبح المطورون أو الأدوات مسؤولين عن ضمان صحة المسارات.
* شهدت API الأصلية وcontent mapper تحسينات، إلى جانب تحسين سرعة البناء واستهلاك الذاكرة.

## التوفر

هذه نسخة مرشحة وليست إصدارًا مستقرًا. تحقق من التوافق قبل اعتمادها.

## المصدر

اقرأ الإعلان الرسمي: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
