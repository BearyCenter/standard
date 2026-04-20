# Phase: Define

**Position in flow:** `Discover → Define → Design`

---

## Purpose

แปลง problem ที่เข้าใจแล้วให้กลายเป็น scope ที่ชัด, metric ที่วัดได้, และ direction ที่ทีมทำงานได้ — ก่อนที่จะเริ่ม design solution

---

## Trigger

- `problem-brief.md` ผ่าน gate ของ Discover phase แล้ว

---

## Input

- `problem-brief.md` (approved)
- Access to user data, persona, journey map ที่มีอยู่
- Tech constraint จาก engineering

---

## Activities

| Activity | Description | Owner |
|---|---|---|
| User journey mapping | map ว่า user ทำอะไรตั้งแต่ต้นจนจบ — หา friction point | L1 |
| Jobs to be done | ระบุว่า user "hire" product นี้ทำอะไร | L1 + PM |
| Success metric definition | ตกลง metric ที่วัด success ร่วมกับ PM | L1 + PM |
| Constraint mapping | รวบรวม tech, business, time constraint ทั้งหมด | L1 + Eng |
| Scope negotiation | agree ว่าอะไร in / out ของ sprint / project นี้ | L2 facilitate |
| Direction setting | เขียน design direction 1-2 ประโยค ที่ทีมใช้เป็น north star | L2 |

---

## Output

- Scope document (อัปเดตใน `problem-brief.md` Section 3)
- Acceptance criteria — วัดได้ว่า "done" คืออะไร
- Design direction statement: `[ชื่อ feature] ควรทำให้ user รู้สึก X และทำ Y ได้ง่ายขึ้น โดยไม่ต้อง Z`
- Metric baseline (ถ้าวัดได้)

---

## Gate to Design

- [ ] Scope in/out agree แล้วทุกฝ่าย (Design + PM + Eng)
- [ ] Success metric กำหนดแล้วและวัดได้
- [ ] Acceptance criteria เขียนแล้ว
- [ ] Design direction statement มีแล้ว
- [ ] Tech constraint documented

---

## Owner

| Role | Responsibility |
|---|---|
| Level 1 (Team) | Prepare journey map, list constraints, draft scope |
| Level 2 (Master) | Facilitate alignment session, resolve scope conflict, approve direction |

---

## Timebox

| Track | Timebox |
|---|---|
| Product | 1-2 วัน (อาจรวมกับ Discover ถ้า signal ชัด) |
| Project | 1-3 วัน หรือตาม project plan |

---

## Common Mistakes

- ข้าม phase นี้แล้วไป design เลย — ผลคือ design ที่ต้อง rework เพราะ scope ไม่ตรง
- Define metric แบบ vague — "เพิ่ม engagement" ไม่ใช่ metric, "เพิ่ม DAU 10%" คือ metric
- ไม่ loop eng เข้ามา — constraint ที่ไม่รู้จะทำให้ design ที่ทำมา implement ไม่ได้
- Lead ไม่ facilitate — ปล่อยให้ scope ลอยแล้วทีมทำงานบน assumption ต่างกัน
