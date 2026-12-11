---
title: "TypeScript 7.1 RC에 WebAssembly 지원 추가"
description: "TypeScript 7.1 RC는 실험적 WebAssembly 지원, 동적 가져오기 옵션 및 API 개선 사항을 제공합니다."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**게시일:** 2026-12-04

Microsoft는 2026년 12월 4일 TypeScript 7.1 릴리스 후보를 공개했습니다. 설치 방법:

```shell
npm install -D typescript@rc
```

## 변경 사항

* 실험적 `@typescript/typescript-wasip1-wasm` 패키지는 브라우저와 WASI 환경을 위한 `lib/tsc.wasm`을 제공합니다.
* 새 `--disableDynamicImportExtensionRewriting` 옵션은 `--rewriteRelativeImportExtensions`가 활성화된 경우 리터럴이 아닌 동적 가져오기 경로를 재작성하는 런타임 도우미를 비활성화합니다. 개발자나 도구가 경로를 올바르게 해석하도록 해야 합니다.
* 네이티브 API와 content mapper가 개선되었으며 빌드 속도와 메모리 사용량도 최적화되었습니다.

## 사용 가능 여부

안정 버전이 아닌 릴리스 후보입니다. 도입 전에 호환성을 확인하세요.

## 출처

공식 발표 읽기: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
