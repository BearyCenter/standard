# Standard Team — Level 1 (Junior → Senior)

**Purpose:** ส่งงานได้ตรง spec, คุณภาพสม่ำเสมอ, เริ่ม own งานของตัวเองโดยไม่ต้องรอ

---

## Design Quality Rules

| # | Rule | Pass | Fail |
|---|---|---|---|
| Q1 | ทุก screen ต้องมีครบ: default, loading, error, empty, success | ครบทุก state | ขาด state ใดก็ตาม |
| Q2 | ใช้ component และ token จาก design system เท่านั้น | ไม่มี one-off style | สร้าง hardcode color / size ใหม่ |
| Q3 | Responsive behavior ระบุครบทุก breakpoint | มี rule ทุก breakpoint | ไม่มี responsive spec |
| Q4 | Accessibility: contrast ratio ผ่าน WCAG AA, keyboard nav ระบุ | documented | ไม่มี a11y note |
| Q5 | Edge case ครอบคลุม: text ยาวมาก, data = 0, permission จำกัด | มี edge case spec | ไม่มีการระบุ |

---

## Delivery Rules

| # | Rule | Pass | Fail |
|---|---|---|---|
| D1 | Self-review ก่อน share ทุกครั้ง | ผ่าน self-checklist | ส่งงานที่ตัวเองยังไม่พอใจ |
| D2 | File version ชัดเจน: `feature-name_v1`, `v1.1`, `v2` | naming สม่ำเสมอ | มี "final_final", "new_copy" |
| D3 | Handoff มี annotation ครบ — behavior, interaction, transition | dev อ่านแล้วไม่ต้องถาม | annotation ไม่ครบ |
| D4 | Design QA หลัง implement — เปรียบ spec vs. production | ทำ QA ก่อน close | ไม่ได้ทำ QA |
| D5 | Known deviation จาก spec ต้อง document | มี log | deviation ไม่ถูก record |

---

## Collaboration Rules

| # | Rule | Pass | Fail |
|---|---|---|---|
| C1 | Loop dev เข้ามาระหว่าง design phase ไม่ใช่แค่ตอน handoff | dev รู้ direction ก่อน spec เสร็จ | dev เห็น design ครั้งแรกตอน handoff |
| C2 | ตั้งคำถาม requirement ที่ไม่ชัดก่อนลงมือออกแบบ | มี open questions ใน brief | เดาเองแล้วทำ |
| C3 | ตอบ dev questions ภายในวันเดียวกัน | SLA: same day | ปล่อยค้างข้ามวัน |
| C4 | เข้า sprint ceremony — planning, retro, review | เข้าสม่ำเสมอ | ไม่เข้า หรือเข้าแบบ passive |

---

## Ownership Rules *(จุดแยก Mid → Senior)*

| # | Rule | Pass | Fail |
|---|---|---|---|
| O1 | มี design backlog ของตัวเอง — เปิด item เองเมื่อเห็น gap | เปิด item โดยไม่รอ PM | รอ PM assign ทุกชิ้น |
| O2 | รู้ success metric ของทุก feature ที่ตัวเองออกแบบ | บอก metric ได้ทันที | ไม่รู้ว่าวัดจากอะไร |
| O3 | ติดตาม feature หลัง launch — pull metric ใน 7/14/30 วัน | มี measure record | ship แล้วจบ |
| O4 | เขียน problem-brief.md ก่อนเริ่ม design ทุกครั้ง | มี brief ทุกงาน | เริ่ม design จาก requirement ตรง ๆ |

---

## Hard No

- ❌ ออกแบบโดยไม่มี problem statement แม้แต่ 1 บรรทัด
- ❌ Skip edge case เพราะ "ไม่มีเวลา"
- ❌ ให้ engineer interpret design เอง
- ❌ รอ PM assign ทุกชิ้นงาน — Senior ต้องนำบางส่วนได้
- ❌ Deliver งานที่ตัวเองยังไม่ผ่าน self-critique
- ❌ Design ด้วย ego — "งานฉันถูกแล้ว" คือ death of good UX

---

## Mindset

```
Junior  → "ฉันทำตาม spec ให้ถูกต้อง"
Mid     → "ฉันแก้ปัญหาที่ได้รับมาโดยไม่ต้องถามทุกขั้น"
Senior  → "ฉันเห็นปัญหาก่อนถูกบอก และเริ่ม own ผลลัพธ์"
```
