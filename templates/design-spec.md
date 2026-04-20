# Design Spec

> Handoff document สำหรับ dev — ถ้า dev อ่านแล้วยังต้องถาม แปลว่า spec ไม่ครบ

---

## Meta

**Feature name:**
**Version:** `v1.0`
**Date:** `YYYY-MM-DD`
**Designer:**
**Problem brief:** `[link]`
**Figma file:** `[link]`

---

## User Flow

> ลำดับการใช้งานของ user ตั้งแต่ trigger จนจบ task

1.
2.
3.
4.

---

## Screens & States

> ทำซ้ำ section นี้สำหรับแต่ละ screen / component

### Screen: `[ชื่อ]`

| State | Description | Figma Frame |
|---|---|---|
| Default | | |
| Loading | | |
| Empty | | |
| Error | | |
| Success | | |
| Disabled | | |
| Hover / Focus | | |

**Notes:**

---

## Behavior & Interaction

| Element | Trigger | Action | Duration / Easing |
|---|---|---|---|
| | | | |

---

## Responsive Behavior

| Breakpoint | Layout change | Notes |
|---|---|---|
| Mobile (< 768px) | | |
| Tablet (768–1024px) | | |
| Desktop (> 1024px) | | |

---

## Accessibility

- **Contrast ratio:** `[pass/fail AA]`
- **Keyboard navigation:** `[Tab order, Enter/Space behavior]`
- **ARIA labels:** `[ระบุ component ที่ต้องการ]`
- **Focus indicator:** `[ระบุ]`
- **Screen reader behavior:** `[ระบุ]`

---

## Edge Cases

| Scenario | Expected behavior |
|---|---|
| Text ยาวเกิน N characters | |
| Data = 0 / empty state | |
| User ไม่มี permission | |
| Network error / timeout | |
| [เพิ่มเติม] | |

---

## Open Decisions

> สิ่งที่ยัง pending ตอน handoff — ต้องปิดก่อน dev implement

- [ ] `[ระบุ]` — due: `YYYY-MM-DD`
- [ ]

---

## Design QA Checklist

> Dev ใช้ check ก่อน close ticket / Designer ใช้ verify หลัง implement

- [ ] Layout ตรงกับ spec ในทุก breakpoint
- [ ] ทุก state render ถูกต้อง
- [ ] Typography, color, spacing ตรงกับ token
- [ ] Animation / transition ตรงกับ spec
- [ ] Edge case ทดสอบแล้ว
- [ ] Accessibility: keyboard, contrast, ARIA ผ่าน
- [ ] ไม่มี console error ที่เกี่ยวกับ UI
