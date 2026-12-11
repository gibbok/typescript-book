---
title: "TypeScript 7.1 RC menambahkan dukungan WebAssembly"
description: "TypeScript 7.1 RC menghadirkan WebAssembly eksperimental, opsi impor dinamis, dan peningkatan API."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Diterbitkan:** 2026-12-04

Microsoft merilis kandidat rilis TypeScript 7.1 pada 4 Desember 2026. Instalasi:

```shell
npm install -D typescript@rc
```

## Perubahan

* Paket eksperimental `@typescript/typescript-wasip1-wasm` menyediakan `lib/tsc.wasm` untuk browser dan lingkungan WASI.
* Opsi baru `--disableDynamicImportExtensionRewriting` menonaktifkan bantuan runtime untuk menulis ulang jalur impor dinamis nonliteral saat `--rewriteRelativeImportExtensions` aktif. Pengembang atau alat harus memastikan jalur dapat diselesaikan dengan benar.
* API native dan content mapper disempurnakan, bersama peningkatan kecepatan build dan penggunaan memori.

## Ketersediaan

Ini kandidat rilis, bukan versi stabil. Periksa kompatibilitas sebelum menggunakannya.

## Sumber

Baca pengumuman resmi: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
