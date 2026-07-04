# แผนการเรียน Web Development → Full-stack Developer

> ตกลงร่วมกันเมื่อ 4 ก.ค. 2026 · เป้าหมาย: **ได้งาน Full-stack Developer** · เวลาเรียน 10–15 ชม./สัปดาห์ · ระยะเวลาประมาณ **12–14 เดือน** (ปรับตามความเร็วจริงหลัง 2–3 สัปดาห์แรก)

## Stack ที่เลือกแล้ว (ไม่ต้องลังเลอีก)

| ส่วน | เครื่องมือ | เหตุผลสั้นๆ |
|---|---|---|
| Frontend | **React + TypeScript** | ตำแหน่งงานเยอะสุด ต่อยอด Next.js ได้ |
| Backend | **Node.js + Express + TypeScript** | ภาษาเดียวทั้ง stack ประหยัดเวลาหลายเดือน |
| Database | **PostgreSQL** | มาตรฐานอุตสาหกรรมปัจจุบัน |
| Vue | optional หลังพร้อมสมัครงานแล้วเท่านั้น | |

อ้างอิง: roadmap.sh — [full-stack](https://roadmap.sh/full-stack), [frontend](https://roadmap.sh/frontend), [backend](https://roadmap.sh/backend), [html](https://roadmap.sh/html), [css](https://roadmap.sh/css), [javascript](https://roadmap.sh/javascript), [typescript](https://roadmap.sh/typescript), [react](https://roadmap.sh/react), [nodejs](https://roadmap.sh/nodejs), [sql](https://roadmap.sh/sql), [vue](https://roadmap.sh/vue)

## กติกาการเรียน (สำคัญที่สุดในไฟล์นี้)

1. **โค้ดแบบฝึกหัดและโปรเจกต์ทั้งหมด นักเรียนเขียนเอง 100%** — ครู (Claude) อธิบาย โชว์ตัวอย่างประกอบบทเรียน ตั้งโจทย์ review และให้ hint ทีละขั้น แต่**ไม่เขียนเฉลยให้** ติดนานแค่ไหนก็ให้ hint เพิ่มทีละนิด
2. **ภาษา**: อธิบายเป็นไทย ศัพท์เทคนิคคงเป็นอังกฤษ (closure, middleware, ...) เพื่อให้อ่าน docs จริงและสัมภาษณ์งานได้
3. **จังหวะต่อสัปดาห์**: ~3 sessions — 2 sessions เรียน+แบบฝึกหัด, 1 session ทำโปรเจกต์ + quiz ทวนท้ายสัปดาห์
4. **กติกาสัปดาห์ที่หายไป**: ป่วย/ยุ่ง/เบื่อ หลุดได้ ไม่มีหนี้ต้องชดเชยย้อนหลัง กลับมาแล้ว**ต่อจากจุดเดิมทันที** ห้ามรู้สึกผิดจนเลิก — ความสม่ำเสมอระยะยาวชนะความเข้มข้นระยะสั้น
5. **ทุกโปรเจกต์ push ขึ้น GitHub พร้อม README ดีๆ ตั้งแต่เฟส 1** — GitHub profile คือ resume ที่สะสมมาตลอดทาง ไม่ใช่สิ่งที่มาเร่งทำตอนเฟส 5
6. **จบเฟสมีสอบปากเปล่า** — ครู grill เหมือนสัมภาษณ์งานจริง ผ่านแล้วค่อยขึ้นเฟสถัดไป
7. **วางแผนละเอียดทีละเฟส** — เฟสถัดไปจะถูกวางรายละเอียดเมื่อใกล้จบเฟสปัจจุบัน เพื่อปรับตามความเร็วจริง

## โครงหลักสูตร 6 เฟส

### เฟส 0 — Setup + How the Web Works (สัปดาห์ 1) ← อยู่ตรงนี้
เครื่องมือติดตั้งครบแล้ว (Node v26, git, VS Code) เหลือ: ตั้งค่า git identity, สมัคร/ผูก GitHub, เข้าใจภาพใหญ่ว่าเว็บทำงานยังไง (URL → DNS → HTTP → server → browser render)
**ผลลัพธ์**: อธิบายได้ว่าเกิดอะไรขึ้นบ้างตั้งแต่พิมพ์ URL จนเห็นหน้าเว็บ + repo แรกบน GitHub

### เฟส 1 — HTML + CSS (เดือน 1–2)
Semantic HTML, forms, accessibility พื้นฐาน → CSS box model, Flexbox, Grid, responsive design, พื้นฐาน animation
**โปรเจกต์**: เว็บ portfolio ส่วนตัว responsive, deploy จริง (GitHub Pages/Netlify) — จะเป็นหน้าบ้านตอนสมัครงาน

### เฟส 2 — JavaScript → TypeScript (เดือน 3–5)
JS ลงลึก: types/scope/closure, DOM manipulation, events, async (callbacks → promises → async/await), fetch, ES modules, error handling → แล้วเรียน TypeScript: type system, interfaces, generics พื้นฐาน, การ migrate โค้ด JS เดิม
**โปรเจกต์**: app ที่ดึงข้อมูลจาก public API จริงด้วย vanilla JS → migrate เป็น TS

### เฟส 3 — React (เดือน 6–8)
Components, JSX, props/state, hooks (useState/useEffect/custom hooks), controlled forms, React Router, data fetching + loading/error states, state management เท่าที่จำเป็น — เขียนด้วย TypeScript ทั้งหมด
**โปรเจกต์**: **Job Application Tracker** (Kanban SPA) — ใช้ตามงานที่สมัครจริงได้ด้วย

### เฟส 4 — Node/Express + PostgreSQL (เดือน 9–11)
HTTP server, Express routing/middleware, REST API design, validation, auth (sessions + JWT), SQL จริงจัง: schema design, joins, indexes, transactions, ORM (Prisma หรือ query builder) + เชื่อม frontend-backend, CORS, environment config
**โปรเจกต์**: สร้าง API + database ให้ Tracker จากเฟส 3 → กลายเป็น full-stack app ตัวแรก

### เฟส 5 — Capstone + หางาน (เดือน 12–14)
SaaS-style app ตัวใหม่ตั้งแต่ศูนย์: auth, payment sandbox (Stripe test mode), testing (Vitest + Playwright เบื้องต้น), Docker พื้นฐาน, deploy (Render/Railway/Vercel), CI เบื้องต้น
**ควบคู่**: ขัด portfolio + resume, ซ้อมสัมภาษณ์ (ครู grill), **เริ่มยื่นสมัครงานตั้งแต่ต้นเฟส ไม่รอพร้อม 100%**

## โครงสร้าง repo

```
PLAN.md            ← ไฟล์นี้
PROGRESS.md        ← ติดตามความคืบหน้า อัปเดตทุก session
phase-0/           ← บทเรียน + แบบฝึกหัดของแต่ละเฟส
phase-1/ ...
projects/          ← โปรเจกต์จริง (แต่ละตัวจะแยกเป็น repo ของตัวเองบน GitHub ภายหลัง)
```
