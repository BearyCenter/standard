# Phase: Discover

**Position in flow:** `START → Discover → Define`

---

## Purpose

หา signal ว่ามีปัญหาอะไร และมันคุ้มค่าที่จะแก้ไหม — ก่อนที่จะลงทุน time ใน design

---

## Trigger

เข้า phase นี้เมื่อมี signal อย่างใดอย่างหนึ่ง:

- [ ] Metric drop หรือ anomaly
- [ ] User complaint / support ticket cluster
- [ ] Business request จาก PM / stakeholder
- [ ] Designer เห็น gap จาก heuristic review หรือ QA
- [ ] Post-launch retro ระบุว่าต้องกลับมาดู
- [ ] Product roadmap item ที่ยังไม่มี brief

---

## Input

- Signal source (link หรือ quote)
- Access to relevant data หรือ research ที่มีอยู่แล้ว

---

## Activities

| Activity | Description | Timebox |
|---|---|---|
| Desk research | ดู data ที่มีอยู่ก่อน — analytics, support tickets, past research | 2-4 ชม. |
| Competitive analysis | ดูว่า pattern ที่ใช้แก้ปัญหานี้ใน product อื่นเป็นอย่างไร | 1-2 ชม. |
| Heuristic review | เดิน flow เองในฐานะ user — จด friction points | 1-2 ชม. |
| User interview / survey | ถ้า signal ยังไม่ชัด — validate กับ user จริง | 2-5 วัน |
| Stakeholder interview | เข้าใจ business constraint และ priority | 30-60 นาที |

> ไม่จำเป็นต้องทำทุก activity — เลือกตามความชัดเจนของ signal

---

## Output

- `problem-brief.md` — กรอกครบ Section 1-3 อย่างน้อย
- Summary ของ evidence ที่รวบรวมได้

---

## Gate to Define

- [ ] Problem statement เขียนแล้ว: "Users ไม่สามารถ X เพราะ Y ส่งผลให้ Z"
- [ ] มี evidence อย่างน้อย 1 ข้อ (data / quote / observation)
- [ ] Success metric เบื้องต้นกำหนดได้แล้ว
- [ ] Out of scope ระบุแล้ว
- [ ] PM หรือ Lead acknowledge brief แล้ว

---

## Owner

| Role | Responsibility |
|---|---|
| Level 1 (Team) | Execute research activities, เขียน problem-brief |
| Level 2 (Master) | Validate framing — problem statement specific พอไหม, scope reasonable ไหม |

---

## Timebox

| Track | Timebox |
|---|---|
| Product | 1-3 วัน (ถ้า signal ชัดพออาจสั้นกว่า) |
| Project | ตาม SOW — มักกำหนดเป็น discovery sprint |

---

## Common Mistakes

- เริ่ม design ก่อนที่ problem statement จะ specific
- ทำ research มากเกินไปจนไม่ได้ design
- ข้าม phase นี้เพราะ PM "รู้คำตอบแล้ว"
- ไม่ระบุ out of scope — ทำให้ scope creep ทีหลัง
