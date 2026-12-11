---
title: "TypeScript 7.1 RC bổ sung hỗ trợ WebAssembly"
description: "TypeScript 7.1 RC mang đến WebAssembly thử nghiệm, tùy chọn nhập động và các cải tiến API."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Ngày đăng:** 2026-12-04

Microsoft phát hành bản ứng viên TypeScript 7.1 vào ngày 4 tháng 12 năm 2026. Cài đặt:

```shell
npm install -D typescript@rc
```

## Thay đổi

* Gói thử nghiệm `@typescript/typescript-wasip1-wasm` cung cấp `lib/tsc.wasm` cho trình duyệt và môi trường WASI.
* Tùy chọn mới `--disableDynamicImportExtensionRewriting` tắt trình hỗ trợ thời gian chạy viết lại đường dẫn nhập động không phải chuỗi cố định khi bật `--rewriteRelativeImportExtensions`. Nhà phát triển hoặc công cụ phải đảm bảo đường dẫn được phân giải đúng.
* API gốc và content mapper được cải thiện cùng với tốc độ xây dựng và mức sử dụng bộ nhớ.

## Khả dụng

Đây là bản ứng viên, chưa phải bản ổn định. Hãy kiểm tra tính tương thích trước khi sử dụng.

## Nguồn

Đọc thông báo chính thức: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
