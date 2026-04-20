# Phase: Measure

**Position in flow:** `Deliver → Measure → (Discover)`

---

## Purpose

ดูว่า design ที่ ship ไปแก้ปัญหาได้จริงไหม — ปิด loop และสร้าง input สำหรับ iteration ถัดไป

---

## Trigger

- Feature live ครบ N วันหลัง release:
  - **7 วัน** — early signal check
  - **14 วัน** — primary read
  - **30 วัน** — full measure

---

## Input

- Success metric ที่ define ไว้ใน Define phase
- Baseline ก่อน feature launch
- Access to analytics / data tool

---

## Activities

| Activity | Description | Owner |
|---|---|---|
| Pull metric | ดึง metric ที่กำหนดไว้เทียบกับ baseline | L1 |
| Side effect scan | ดูว่ามี metric อื่นที่เปลี่ยนโดยไม่ตั้งใจไหม | L1 |
| User feedback scan | ดู support ticket, review, หรือ user quote หลัง launch | L1 |
| Interpret results | แปลง data เป็น insight — ขยับไหม ทำไม | L2 |
| Decide next | metric ขยับ = iterate, metric ไม่ขยับ = trigger Discover ใหม่ | L2 |
| Retro | กรอก `design-retro.md` | L1 fill, L2 review |
| Backlog update | เปิด backlog item ใหม่จากสิ่งที่เรียนรู้ | L1 |

---

## Output

- Metric report (2-3 bullet points — ไม่ต้องยาว)
- `design-retro.md` (filled)
- New `design-backlog-item.md` (ถ้ามี follow-up)
- Decision: close / iterate / re-discover

---

## Decision Framework

```
Metric ขยับตาม target    → Close loop, document learning
Metric ขยับบางส่วน       → Iterate — เปิด backlog item ที่ specific
Metric ไม่ขยับเลย        → Trigger Discover phase ใหม่ — problem framing อาจผิด
Metric ขยับทางลบ         → Priority bug — escalate ทันที
```

---

## Gate (ปิด loop)

- [ ] Metric pull ครบ 3 checkpoint (7 / 14 / 30 วัน)
- [ ] `design-retro.md` กรอกแล้ว
- [ ] Decision documented: close / iterate / re-discover
- [ ] Design debt ที่เกิดขึ้นเปิด backlog item แล้ว

---

## Owner

| Role | Responsibility |
|---|---|
| Level 1 (Team) | Pull data, scan feedback, fill retro, เปิด backlog item |
| Level 2 (Master) | Interpret results, decide next action, validate decision |

---

## Timebox

| Checkpoint | Action |
|---|---|
| Day 7 | Early signal — anomaly check เท่านั้น |
| Day 14 | Primary read — compare vs. target |
| Day 30 | Full measure — decision point |

---

## Common Mistakes

- Ship แล้วไม่วัด — ไม่รู้ว่า design แก้ปัญหาได้จริงไหม
- วัดแค่ vanity metric — page view เพิ่มไม่ได้แปลว่า problem solved
- ไม่ scan side effect — feature ใหม่อาจ break flow อื่น
- ทำ retro แบบ blame — focus ที่ process ไม่ใช่คน
- ไม่เปิด backlog item จาก learning — insight หายไปใน retro doc
