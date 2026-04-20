# Standard Master — Level 2 (Lead → Principal)

**Purpose:** ออกแบบระบบ, process, และ direction ที่ให้ทีมทำงานได้ดีขึ้นในระดับ scale

---

## Strategy & Direction Rules

| # | Rule | Pass | Fail |
|---|---|---|---|
| S1 | แปล business OKR → design principle ที่ทีม act on ได้ | principle มี action ชัด | principle เป็นแค่ statement |
| S2 | กำหนด design direction cross-product โดยไม่ขัดแย้งกัน | direction align ทุก squad | แต่ละ squad ทำต่างกันโดยไม่มี rationale |
| S3 | Align design roadmap กับ product + tech roadmap | มี shared roadmap | design roadmap แยกจาก product |
| S4 | รู้ว่า initiative ไหน invest heavy / fast & good enough | มี decision record | ทุก initiative ได้ effort เท่ากัน |

---

## System & Scale Rules

| # | Rule | Pass | Fail |
|---|---|---|---|
| Y1 | Design system มี token architecture, component governance, versioning | documented และ enforce | ทำแต่ไม่มีใครใช้ หรือไม่มี governance |
| Y2 | รู้ impact ของการเปลี่ยน pattern ต่อ product ทั้งหมด | impact assessment ก่อน change | เปลี่ยนแล้วค่อยดู |
| Y3 | Standard ที่สร้างต้อง self-serve — ทีมใช้ได้โดยไม่ถาม | มี documentation + example | ทีมต้องถามทุกครั้ง |
| Y4 | Measure design system adoption | มี adoption metric | สร้างแล้วไม่วัด |

---

## Team & Process Rules

| # | Rule | Pass | Fail |
|---|---|---|---|
| T1 | ออกแบบ process ให้เหมาะกับ team size และ maturity | process ต่างกันตาม context | ใช้ process เดียวกับทุกทีม |
| T2 | สร้าง critique culture — feedback เป็น norm ไม่ใช่ event | ทีม critique กันเองได้โดยไม่ต้องนัด | ทีมกลัว feedback หรือหลีกเลี่ยง |
| T3 | Mentor ผ่าน pair design และ critique — ไม่ใช่แค่ review งาน | มี mentoring record | สอนแค่ตอนมีปัญหา |
| T4 | รู้ว่าเมื่อไหร่ push back คุณภาพ เมื่อไหร่ let go เพื่อ velocity | มี decision framework | push back หรือ let go ตลอดโดยไม่มีหลักเกณฑ์ |

---

## Stakeholder & Influence Rules

| # | Rule | Pass | Fail |
|---|---|---|---|
| I1 | Present design decision ด้วย business language ต่อ C-level ได้ | พูดด้วย impact, metric, risk | พูดด้วย aesthetic, pattern, UX term อย่างเดียว |
| I2 | Negotiate scope กับ PM / Eng โดยไม่เสีย design quality หลัก | มี documented trade-off | ยอมทุกอย่าง หรือ push back ทุกอย่าง |
| I3 | เป็น voice of user ในห้องที่ไม่มี user อยู่ | อ้างอิง user data / research ได้ | ตัดสินใจจาก assumption อย่างเดียว |
| I4 | สร้าง trust กับ engineering — co-create ไม่ใช่ handoff culture | dev เข้ามาใน design process ตั้งแต่ต้น | dev เห็น design ครั้งแรกตอน handoff |

---

## Hard No

- ❌ Micromanage pixel — ถ้าทำงานแทนทีมได้ทุกอย่าง แปลว่า scale ไม่ได้
- ❌ ใช้ intuition อย่างเดียวในการ push direction — ต้องพูดด้วย data หรือ user insight
- ❌ ปกป้อง process เก่าเพราะ "เคยใช้ได้ผล" — context เปลี่ยน process ต้องเปลี่ยนได้
- ❌ Own design decision ทุกชิ้นคนเดียว — หน้าที่คือสร้าง framework ให้ทีม decide ได้
- ❌ Design culture ที่ทีมกลัว critique — ถ้าไม่มีใคร push back แปลว่ามีปัญหา
- ❌ Strategy ที่ฟังดูดีแต่ทีมทำตามไม่ได้ — good direction ต้อง actionable

---

## Mindset

```
Lead       → "ฉันออกแบบ process ให้ทีมทำงานได้ดีขึ้น"
Principal  → "ฉันกำหนด direction ที่ cross-product และสร้าง culture ที่ยั่งยืน"
```

---

## Success Measure

| Level | วัดจาก |
|---|---|
| Lead | Team velocity, design system adoption rate, ลด design debt |
| Principal | Cross-product alignment, design culture health, business impact ที่ design drive ได้ |
