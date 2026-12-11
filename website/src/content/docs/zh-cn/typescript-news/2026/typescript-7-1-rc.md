---
title: "TypeScript 7.1 RC 新增 WebAssembly 支持"
description: "TypeScript 7.1 候选版提供实验性 WebAssembly、动态导入选项以及 API 改进。"
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**发布日期:** 2026-12-04

微软于 2026 年 12 月 4 日发布 TypeScript 7.1 候选版。安装命令：

```shell
npm install -D typescript@rc
```

## 更新内容

* 实验性软件包 `@typescript/typescript-wasip1-wasm` 提供适用于浏览器和 WASI 环境的 `lib/tsc.wasm`。
* 启用 `--rewriteRelativeImportExtensions` 时，新选项 `--disableDynamicImportExtensionRewriting` 可禁用重写非字面量动态导入路径的运行时辅助函数。开发者或工具需要自行确保路径正确解析。
* 原生 API 和 content mapper 得到改进，同时优化了构建速度和内存使用。

## 可用性

这是候选版，并非稳定版。采用前请检查兼容性。

## 来源

阅读官方公告: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
