---
title: "TypeScript 7.1 ออกรุ่นเสถียรแล้ว"
description: "TypeScript 7.1 รองรับ ES2026, API แบบแยกโมดูล, ตัวแมปเนื้อหา และ WebAssembly แบบทดลอง"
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

Microsoft เปิดตัว TypeScript 7.1 รุ่นเสถียรเมื่อวันที่ 17 ธันวาคม 2026 ติดตั้งด้วย:

```shell
npm install -D typescript
```

## มีอะไรเปลี่ยนแปลง

* TypeScript 7.1 รองรับ `es2026` เป็นตัวเลือกเสถียรสำหรับ `--target` และ `--lib`
* API แบบแยกโมดูลและตัวแมปเนื้อหาใหม่ช่วยให้เครื่องมือทำงานกับไฟล์ที่ฝัง TypeScript หรือ JavaScript ได้ดีขึ้น
* แพ็กเกจทดลอง `@typescript/typescript-wasip1-wasm` รองรับเบราว์เซอร์และสภาพแวดล้อม WASI รุ่นนี้ยังปรับปรุงประสิทธิภาพและการใช้หน่วยความจำ

รุ่นเสถียรออกหลัง beta และ RC ตรวจสอบความเข้ากันได้ของเครื่องมือก่อนอัปเกรด

## แหล่งข้อมูล

อ่านประกาศอย่างเป็นทางการ: [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/).
