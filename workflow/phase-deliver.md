# Phase: Deliver

**Position in flow:** `Design → Deliver → Measure`

---

## Purpose

ให้ design ถูก implement ออกมาตรง intent — ไม่ใช่แค่ส่งไฟล์แล้วจบ แต่ drive implementation จนถึง QA sign-off

---

## Trigger

- `design-spec.md` approved และ dev team พร้อม build

---

## Input

- `design-spec.md` (final, approved)
- Figma file พร้อม annotation
- Prototype (ถ้ามี)
- Open decisions list (ถ้ายังมี — ต้องปิดก่อน dev เริ่ม)

---

## Activities

| Activity | Description | SLA | Owner |
|---|---|---|---|
| Handoff session | Walk dev through spec — behavior, states, edge cases | ก่อน dev เริ่ม | L1 |
| Answer dev questions | ตอบ question เกี่ยวกับ spec | Same day | L1 |
| Design QA | เปรียบ implement vs. spec — visual, interaction, edge case | ก่อน release | L1 |
| Bug triage | แยก visual bug / interaction bug / edge case bug — ระบุ severity | ทันที | L1 |
| Deviation log | Document สิ่งที่ implement ต่างจาก spec และ reason | ทันที | L1 |
| Escalation | ถ้า deviation กระทบ user experience หลัก — escalate ให้ L2 decide | ทันที | L2 |

---

## Output

- Feature implement ตรงกับ spec
- QA sign-off (checklist ใน `design-spec.md`)
- Deviation log (ถ้ามี)
- Release notes สั้น ๆ สำหรับทีม

---

## Gate to Measure

- [ ] QA checklist ใน `design-spec.md` ผ่านทั้งหมด
- [ ] Deviation ทั้งหมด documented และ approved
- [ ] ไม่มี open must-fix bug
- [ ] Feature live บน environment ที่ตกลงกัน

---

## Deviation Severity

| Level | คำอธิบาย | Action |
|---|---|---|
| Minor | Visual ต่างนิดหน่อย ไม่กระทบ function | Document แล้วยอมรับได้ |
| Moderate | Behavior ต่างจาก spec แต่ยังใช้ได้ | ต้องมี reason — L1 approve |
| Major | กระทบ user task หรือ success metric | L2 decide — fix หรือ accept with plan |

---

## Owner

| Role | Responsibility |
|---|---|
| Level 1 (Team) | Handoff, QA, answer questions, log deviations |
| Level 2 (Master) | Escalation judge สำหรับ major deviation |

---

## Common Mistakes

- ส่ง Figma link แล้วคิดว่า handoff เสร็จ — ไม่มี walk-through
- ไม่ทำ Design QA เพราะ "dev ดูแลเอง"
- Minor deviation สะสมจนกลายเป็น design debt โดยไม่ document
- ปล่อย open decisions ค้างจาก Design phase — dev ต้องเดาเอง
- ไม่มี SLA สำหรับตอบ dev — งาน block
