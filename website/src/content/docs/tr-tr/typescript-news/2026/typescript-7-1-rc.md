---
title: "TypeScript 7.1 RC, WebAssembly desteği ekliyor"
description: "TypeScript 7.1 RC deneysel WebAssembly, dinamik içe aktarma seçeneği ve API iyileştirmeleri sunuyor."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Yayımlandı:** 2026-12-04

Microsoft, TypeScript 7.1 sürüm adayını 4 Aralık 2026 tarihinde yayımladı. Kurulum:

```shell
npm install -D typescript@rc
```

## Neler değişti

* Deneysel `@typescript/typescript-wasip1-wasm` paketi, tarayıcılar ve WASI ortamları için `lib/tsc.wasm` içeriyor.
* Yeni `--disableDynamicImportExtensionRewriting` seçeneği, `--rewriteRelativeImportExtensions` etkinken sabit olmayan dinamik içe aktarma yollarını yeniden yazan çalışma zamanı yardımcısını devre dışı bırakır. Bu durumda yolların doğru çözülmesini geliştiriciler veya araçlar sağlamalıdır.
* Yerel API ve content mapper entegrasyonları ile derleme hızı ve bellek kullanımı iyileştirildi.

## Kullanılabilirlik

Bu kararlı sürüm değil, sürüm adayıdır. Kullanmadan önce uyumluluğu kontrol edin.

## Kaynak

Resmî duyuruyu okuyun: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
