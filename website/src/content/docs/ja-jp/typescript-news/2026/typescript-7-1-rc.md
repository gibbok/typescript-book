---
title: "TypeScript 7.1 RC が WebAssembly 対応を追加"
description: "TypeScript 7.1 RC では実験的な WebAssembly 対応、動的インポートのオプション、API の改善が追加されました。"
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**公開日:** 2026-12-04

Microsoft は 2026 年 12 月 4 日に TypeScript 7.1 のリリース候補版を公開しました。インストール方法：

```shell
npm install -D typescript@rc
```

## 変更点

* 実験的な `@typescript/typescript-wasip1-wasm` パッケージには、ブラウザーと WASI 環境向けの `lib/tsc.wasm` が含まれます。
* 新しい `--disableDynamicImportExtensionRewriting` オプションは、`--rewriteRelativeImportExtensions` が有効な場合に、リテラルではない動的インポートのパスを書き換えるランタイムヘルパーを無効にします。パスの解決は開発者やツールが保証する必要があります。
* ネイティブ API と content mapper の改善に加え、ビルド速度とメモリ使用量も最適化されました。

## 提供状況

これは安定版ではなくリリース候補版です。導入前に互換性を確認してください。

## 出典

公式発表を読む: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
