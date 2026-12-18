---
title: "TypeScript 7.1 đã có bản ổn định"
description: "TypeScript 7.1 hỗ trợ ES2026, API dạng mô-đun, bộ ánh xạ nội dung và WebAssembly thử nghiệm."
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

Microsoft phát hành TypeScript 7.1 bản ổn định ngày 17 tháng 12 năm 2026. Cài đặt bằng:

```shell
npm install -D typescript
```

## Những thay đổi chính

* TypeScript 7.1 hỗ trợ `es2026` như tùy chọn ổn định cho `--target` và `--lib`.
* API dạng mô-đun và bộ ánh xạ nội dung mới cải thiện khả năng tích hợp công cụ cho tệp chứa TypeScript hoặc JavaScript nhúng.
* Gói thử nghiệm `@typescript/typescript-wasip1-wasm` hỗ trợ trình duyệt và môi trường WASI. Bản phát hành cũng tối ưu hiệu suất và bộ nhớ.

Bản ổn định ra mắt sau beta và RC. Hãy kiểm tra tính tương thích của công cụ trước khi nâng cấp.

## Nguồn

Đọc thông báo chính thức: [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/).
