# Workflow Overview — 5-Phase Design Flow

---

## Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  DISCOVER   │ ──► │   DEFINE    │ ──► │   DESIGN    │ ──► │   DELIVER   │ ──► │   MEASURE   │
│             │     │             │     │             │     │             │     │             │
│ สัญญาณปัญหา │     │ scope+metric│     │ solution    │     │ implement   │     │ ผลลัพธ์จริง │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
       ▲                                                                                 │
       │                                                                                 │
       └─────────────────── Loop back (Product track) ────────────────────────────────┘
```

---

## Phase Summary

| Phase | Input | Output | Gate | Owner |
|---|---|---|---|---|
| Discover | Signal (data, complaint, request) | problem-brief.md draft | Problem statement specific พอ | L1 execute, L2 validate |
| Define | problem-brief approved | Scope + metric + direction | Squad align ก่อนเริ่ม design | L1 + PM + Eng, L2 facilitate |
| Design | Defined scope + design system | design-spec.md + Figma | ผ่าน self + peer critique | L1 primary, L2 quality gate |
| Deliver | Approved spec | Implemented feature + QA sign-off | QA checklist ผ่าน | L1 QA, L2 escalation |
| Measure | Success metric จาก Define | Metric report + retro + new backlog | ปิด loop หรือ trigger Discover ใหม่ | L1 pull data, L2 interpret |

---

## Track Differences

| | Product Track | Project Track |
|---|---|---|
| Flow | Discover → ... → Measure → Discover (loop) | Discover → ... → Deliver (hard stop) |
| Measure phase | Required — trigger next iteration | Required — post-delivery report เท่านั้น |
| Gate strictness | Flexible — iterate fast | Strict — stakeholder sign-off ทุก gate |
| Backlog | Living, continuous | Scoped ตาม SOW |

---

## Level Responsibilities

| Phase | Level 1 (Team) | Level 2 (Master) |
|---|---|---|
| Discover | Execute research, เขียน brief | Validate framing, approve |
| Define | ร่วม workshop, list scope | Facilitate, resolve conflict |
| Design | ออกแบบ, iterate, critique | Quality gate, direction guard |
| Deliver | Handoff, answer questions, QA | Escalation judge, deviation approve |
| Measure | Pull data, fill retro | Interpret results, decide next |

---

## Gate Symbols

```
✓ Gate passed — ไป next phase ได้
⚠ Gate conditional — ไปได้แต่มี open item ต้องปิดใน N วัน
✗ Gate blocked — ต้องกลับแก้ก่อน
```

---

## Files per Phase

| Phase | Template ที่ใช้ |
|---|---|
| Discover | `problem-brief.md` |
| Define | `problem-brief.md` (update), meeting notes |
| Design | `design-spec.md`, `design-critique.md` |
| Deliver | `design-spec.md` (final), QA checklist |
| Measure | `design-retro.md`, `design-backlog-item.md` |
