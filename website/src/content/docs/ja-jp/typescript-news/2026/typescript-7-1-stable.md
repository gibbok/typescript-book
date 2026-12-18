---
title: "TypeScript 7.1 安定版が公開"
description: "TypeScript 7.1 は ES2026、モジュール型 API、コンテンツマッパー、実験的な WebAssembly をサポートします。"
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

Microsoft は 2026 年 12 月 17 日に TypeScript 7.1 の安定版を公開しました。インストール方法：

```shell
npm install -D typescript
```

## 主な変更点

* TypeScript 7.1 では `es2026` を安定した `--target` と `--lib` のオプションとして利用できます。
* 新しいモジュール型 API とコンテンツマッパーにより、TypeScript や JavaScript を埋め込んだファイルのツール連携が改善されます。
* 実験的な `@typescript/typescript-wasip1-wasm` パッケージはブラウザーと WASI 環境に対応します。性能とメモリ使用量も最適化されました。

安定版はベータ版と RC に続くリリースです。更新前にツールの互換性を確認してください。

## 出典

公式発表を読む: [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/).
