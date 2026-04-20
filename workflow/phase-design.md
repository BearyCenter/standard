# Phase: Design

**Position in flow:** `Define → Design → Deliver`

---

## Purpose

สร้าง solution ที่แก้ปัญหาที่ define ไว้ — ผ่าน exploration, critique, และ iteration จนได้ spec ที่ ready for handoff

---

## Trigger

- Scope, metric, และ direction confirmed จาก Define phase

---

## Input

- `problem-brief.md` (final)
- Design direction statement
- Acceptance criteria
- Design system access (components, tokens)
- Tech constraints list

---

## Activities

| Activity | Description | Owner |
|---|---|---|
| Exploration | สร้าง 2-3 direction ที่ต่างกัน — อย่า lock solution เร็ว | L1 |
| Internal critique | Self-review ตาม checklist ก่อน share ใคร | L1 |
| Dev feasibility check | Loop dev เข้ามาดู direction ก่อน high-fidelity | L1 + Eng |
| Peer critique | ใช้ `design-critique.md` — ขับ session เอง | L1 facilitate, L2 review |
| Iteration | แก้ตาม feedback จาก critique — document decision | L1 |
| Prototype | สร้าง prototype สำหรับ test หรือ stakeholder demo | L1 |
| Accessibility check | Contrast, keyboard, ARIA — ทำในขณะ design ไม่ใช่ทีหลัง | L1 |
| Responsive check | ตรวจทุก breakpoint ก่อน finalize | L1 |
| Quality gate review | L2 review ก่อน approve ไป Deliver | L2 |

---

## Output

- `design-spec.md` (filled ครบทุก section)
- Figma file พร้อม annotation
- Prototype (ถ้าต้องการ)
- `design-critique.md` (record of critique sessions)

---

## Gate to Deliver

- [ ] ครบทุก state: default, loading, error, empty, success, disabled
- [ ] ผ่าน self-critique checklist
- [ ] ผ่าน peer critique — must-change items แก้แล้วทั้งหมด
- [ ] Dev ดู direction แล้วและ feasible
- [ ] Responsive ครบทุก breakpoint
- [ ] Accessibility documented
- [ ] Edge cases ครบ
- [ ] `design-spec.md` เขียนครบ
- [ ] L2 approve (ถ้า feature สำคัญ)

---

## Owner

| Role | Responsibility |
|---|---|
| Level 1 (Team) | Execute design, facilitate critique, iterate |
| Level 2 (Master) | Quality gate — direction ตรงกับ strategy ไหม, pattern ขัดแย้ง system ไหม |

---

## Timebox

> ไม่มี timebox ตายตัว — ขึ้นกับ complexity แต่ควร timeblock ตัวเอง

| Size | Estimate |
|---|---|
| S (simple UI update) | 1-2 วัน |
| M (new flow / feature) | 3-7 วัน |
| L (new product area) | 2-4 สัปดาห์ |

---

## Common Mistakes

- Lock solution ตั้งแต่ exploration ที่ 1 — ไม่ explore alternative
- ทำ high-fidelity ก่อนที่ dev จะ confirm feasibility
- Critique session ที่ไม่มี scope — feedback กลายเป็น opinion war
- ลืม edge cases จนกว่า dev จะถาม
- ไม่ document decision จาก critique — ต้อง revisit ซ้ำ
