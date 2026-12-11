---
title: "TypeScript 7.1 RC เพิ่มการรองรับ WebAssembly"
description: "TypeScript 7.1 RC เพิ่ม WebAssembly แบบทดลอง ตัวเลือกสำหรับการนำเข้าแบบไดนามิก และการปรับปรุง API"
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**เผยแพร่:** 2026-12-04

Microsoft เปิดตัว TypeScript 7.1 รุ่นก่อนเผยแพร่จริงเมื่อวันที่ 4 ธันวาคม 2026 ติดตั้งด้วย:

```shell
npm install -D typescript@rc
```

## สิ่งที่เปลี่ยนแปลง

* แพ็กเกจทดลอง `@typescript/typescript-wasip1-wasm` มี `lib/tsc.wasm` สำหรับเบราว์เซอร์และสภาพแวดล้อม WASI
* ตัวเลือกใหม่ `--disableDynamicImportExtensionRewriting` ปิดตัวช่วยขณะรันสำหรับเขียนเส้นทางการนำเข้าแบบไดนามิกที่ไม่ใช่ค่าคงที่ใหม่เมื่อเปิดใช้ `--rewriteRelativeImportExtensions` ผู้พัฒนาหรือเครื่องมือต้องตรวจสอบให้เส้นทางทำงานถูกต้อง
* มีการปรับปรุง API แบบเนทีฟและ content mapper รวมถึงความเร็วในการบิลด์และการใช้หน่วยความจำ

## สถานะ

นี่คือรุ่นก่อนเผยแพร่จริง ไม่ใช่รุ่นเสถียร ควรตรวจสอบความเข้ากันได้ก่อนใช้งาน

## แหล่งข้อมูล

อ่านประกาศอย่างเป็นทางการ: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
