# แผนการเรียน Web Development → Full-stack Developer

> ตกลงร่วมกันเมื่อ 4 ก.ค. 2026 · ทบทวนใหญ่ (grilling) 7 ก.ค. 2026 · เป้าหมาย: **ได้งาน Full-stack Developer** — ตลาดเป้าหมายยังไม่ฟันธง: ออกแบบให้ตลาดไทยเป็น default, artifact ทุกชิ้น (README/portfolio/resume) เป็นภาษาอังกฤษกันทาง remote ไว้ ฟันธงที่ checkpoint จบเฟส 2 · เวลาเรียน ~20 ชม./สัปดาห์ (4–5 sessions ช่วงที่ยังว่างเป็นหลัก) · ระยะเวลาประมาณ **12–14 เดือน** (คาดว่าหดได้ — ทบทวนหลังเห็นความเร็วจริง 2–3 สัปดาห์แรก)

## Stack ที่เลือกแล้ว (ไม่ต้องลังเลอีก)

| ส่วน | เครื่องมือ | เหตุผลสั้นๆ |
|---|---|---|
| Frontend | **React + TypeScript** | ตำแหน่งงานเยอะสุด ต่อยอด Next.js ได้ |
| Backend | **Node.js + Express + TypeScript** | ภาษาเดียวทั้ง stack ประหยัดเวลาหลายเดือน |
| Database | **PostgreSQL** | มาตรฐานอุตสาหกรรมปัจจุบัน |
| Vue | optional หลังพร้อมสมัครงานแล้วเท่านั้น | |

อ้างอิง: roadmap.sh — [full-stack](https://roadmap.sh/full-stack), [frontend](https://roadmap.sh/frontend), [backend](https://roadmap.sh/backend), [html](https://roadmap.sh/html), [css](https://roadmap.sh/css), [javascript](https://roadmap.sh/javascript), [typescript](https://roadmap.sh/typescript), [react](https://roadmap.sh/react), [nodejs](https://roadmap.sh/nodejs), [sql](https://roadmap.sh/sql), [vue](https://roadmap.sh/vue)

**คลังโจทย์**: roadmap.sh projects — [frontend](https://roadmap.sh/frontend/projects), [backend](https://roadmap.sh/backend/projects), [html](https://roadmap.sh/html/projects), [css](https://roadmap.sh/css/projects), [nodejs](https://roadmap.sh/nodejs/projects)
กติกาการใช้ (ตกลง 9 ก.ค. 2026): เป็นคลังให้ครูหยิบตั้ง Exercise และโปรเจกต์เสริม optional — **ไม่แทนที่โปรเจกต์ประจำเฟส** · ครูมีอิสระดัด/ย่อ spec ให้พอดีบทเรียน (ถ้าใช้ spec เต็มและงานกินหลาย session ให้นับเป็นโปรเจกต์เสริมตามนิยาม Project ใน `CONTEXT.md`) · จับคู่เฟส: html+css → เฟส 1, frontend → เฟส 2–3, nodejs+backend → เฟส 4 — ยกเว้นโจทย์ Node CLI หยิบมาฝึก JS logic/async ในเฟส 2 ได้ โดยจำกัด Node API เฉพาะที่จำเป็น (เนื้อหา Node จริงจังยังอยู่เฟส 4) · **ห้ามดู community solutions จนกว่าทำเสร็จ + ครู review แล้ว** (ติดให้เดินบันได hint — เจตนารมณ์เดียวกับกติกาข้อ 1–2) หลัง review แนะนำให้เปิดดูเพื่อเทียบแนวทาง · ไม่ submit ขึ้น roadmap.sh (งานอยู่บน GitHub public ตามกติกาข้อ 6) · เลือกโจทย์แบบ just-in-time ตอนวางแผนละเอียดแต่ละเฟส (ตามกติกาข้อ 8)

## กติกาการเรียน (สำคัญที่สุดในไฟล์นี้)

1. **โค้ดแบบฝึกหัดและโปรเจกต์ทั้งหมด นักเรียนเขียนเอง 100%** — ครู (Claude) อธิบาย โชว์ตัวอย่างประกอบบทเรียน ตั้งโจทย์ review และให้ hint ทีละขั้น แต่**ไม่เขียนเฉลยให้** ติดนานแค่ไหนก็ให้ hint เพิ่มทีละนิด
2. **นโยบาย AI — ห้ามจนจบเฟส 4**: ห้ามใช้ AI generate โค้ด และปิด AI autocomplete (Copilot ฯลฯ) ระหว่างทำแบบฝึกหัด/โปรเจกต์ เพราะกล้ามเนื้อพื้นฐานสร้างจากการพิมพ์และ debug เอง และสัมภาษณ์ coding ของ junior ส่วนใหญ่ยังห้ามใช้ AI — ถามแนวคิด/ขอ hint ได้เสมอ, เครื่องมือ scaffold มาตรฐานที่ไม่ใช่ AI (เช่น `npm create vite`) ใช้ได้ · เฟส 5 เปิดโมดูล AI-assisted workflow อย่างเป็นทางการ → เหตุผลเต็มใน [ADR-0001](docs/adr/0001-no-ai-written-code-until-phase-4.md)
3. **ภาษา**: อธิบายเป็นไทย ศัพท์เทคนิคคงเป็นอังกฤษ (closure, middleware, ...) เพื่อให้อ่าน docs จริงและสัมภาษณ์งานได้
4. **จังหวะต่อสัปดาห์**: 4–5 sessions (~20 ชม.) — ~3 sessions เรียน+แบบฝึกหัด, 1–2 sessions โปรเจกต์ · recall quiz เปิด session แรกของสัปดาห์ใหม่ (นิยามใน `CONTEXT.md`) · ตัวเลขนี้อิงช่วงที่ยังว่างเป็นหลัก ถ้าสถานการณ์เปลี่ยน (ได้งาน/ภาระเพิ่ม) ลดเหลือ 3 ได้โดยไม่ถือว่าหลุดแผน
5. **กติกาสัปดาห์ที่หายไป**: ป่วย/ยุ่ง/เบื่อ หลุดได้ ไม่มีหนี้ต้องชดเชยย้อนหลัง กลับมาแล้ว**ต่อจากจุดเดิมทันที** ห้ามรู้สึกผิดจนเลิก — ความสม่ำเสมอระยะยาวชนะความเข้มข้นระยะสั้น
6. **ทุกโปรเจกต์ push ขึ้น GitHub พร้อม README ดีๆ ตั้งแต่เฟส 1** — GitHub profile คือ resume ที่สะสมมาตลอดทาง ไม่ใช่สิ่งที่มาเร่งทำตอนเฟส 5
7. **จบเฟสมีสอบปากเปล่า** — ครู grill เหมือนสัมภาษณ์งานจริง ผ่านแล้วค่อยขึ้นเฟสถัดไป
8. **วางแผนละเอียดทีละเฟส** — เฟสถัดไปจะถูกวางรายละเอียดเมื่อใกล้จบเฟสปัจจุบัน เพื่อปรับตามความเร็วจริง

## โครงหลักสูตร 6 เฟส

### เฟส 0 — Setup + How the Web Works (สัปดาห์ 1) ← อยู่ตรงนี้
เครื่องมือติดตั้งครบแล้ว (Node v26, git, VS Code) เหลือ: ตั้งค่า git identity, สมัคร/ผูก GitHub, เข้าใจภาพใหญ่ว่าเว็บทำงานยังไง (URL → DNS → HTTP → server → browser render) · repo นี้ขึ้น GitHub เป็น **public** พร้อม README ภาษาอังกฤษสั้นๆ อธิบายว่าเป็น learning journal
**ผลลัพธ์**: อธิบายได้ว่าเกิดอะไรขึ้นบ้างตั้งแต่พิมพ์ URL จนเห็นหน้าเว็บ + repo แรกบน GitHub (public)

### เฟส 1 — HTML + CSS (เดือน 1–2)
Semantic HTML, forms, accessibility พื้นฐาน → CSS box model, Flexbox, Grid, responsive design, พื้นฐาน animation
**โปรเจกต์**: เว็บ portfolio ส่วนตัว responsive, deploy จริง (GitHub Pages/Netlify) — จะเป็นหน้าบ้านตอนสมัครงาน

### เฟส 2 — JavaScript → TypeScript (เดือน 3–5)
JS ลงลึก: types/scope/closure, DOM manipulation, events, async (callbacks → promises → async/await), fetch, ES modules, error handling → แล้วเรียน TypeScript: type system, interfaces, generics พื้นฐาน, การ migrate โค้ด JS เดิม
**โปรเจกต์**: app ที่ดึงข้อมูลจาก public API จริงด้วย vanilla JS → migrate เป็น TS
**Checkpoint จบเฟส 2** (นัดสำคัญ): ฟันธงตลาดเป้าหมาย (ไทย / remote ตปท. / freelance) · ตัดสินใจเรื่อง DS&A — ถ้าเล็งบริษัทสาย algorithm ค่อยเติม LeetCode easy 1–2 ข้อ/สัปดาห์ตั้งแต่เฟส 3 · ทบทวน timeline จากความเร็วจริง

### เฟส 3 — React (เดือน 6–8)
Components, JSX, props/state, hooks (useState/useEffect/custom hooks), controlled forms, React Router, data fetching + loading/error states, state management เท่าที่จำเป็น — เขียนด้วย TypeScript ทั้งหมด
**โปรเจกต์**: **Job Application Tracker** (Kanban SPA) — ใช้ตามงานที่สมัครจริงได้ด้วย

### เฟส 4 — Node/Express + PostgreSQL (เดือน 9–11)
HTTP server, Express routing/middleware, REST API design, validation, auth (sessions + JWT) รวมพื้นฐาน security (password hashing, parameterized queries กัน SQL injection), SQL จริงจัง: schema design, joins, indexes, transactions, ORM (Prisma หรือ query builder) + เชื่อม frontend-backend, CORS, environment config · **testing เริ่มที่เฟสนี้**: Vitest — unit tests + integration tests ของ API (จุดเริ่มที่เข้าใจง่ายสุด: input/output ชัด ไม่มี UI)
**โปรเจกต์**: สร้าง API + database ให้ Tracker จากเฟส 3 → กลายเป็น full-stack app ตัวแรก

### เฟส 5 — Capstone + หางาน (เดือน 12–14)
SaaS-style app ตัวใหม่ตั้งแต่ศูนย์: auth, payment sandbox (Stripe test mode), E2E testing ด้วย Playwright (ต่อยอด Vitest จากเฟส 4), Docker พื้นฐาน, deploy (Render/Railway/Vercel), CI เบื้องต้น, **โมดูล AI-assisted workflow** — สิ้นสุดกติกาข้อ 2 ฝึกใช้ AI ช่วยงานแบบมืออาชีพก่อนสมัครงาน · พิจารณา Next.js สำหรับ capstone ตอนวางแผนเฟสนี้
**ควบคู่**: ขัด portfolio + resume, ซ้อมสัมภาษณ์ (ครู grill), **เริ่มยื่นสมัครงานตั้งแต่ต้นเฟส ไม่รอพร้อม 100%**

## โครงสร้าง repo

```
PLAN.md            ← ไฟล์นี้
PROGRESS.md        ← ติดตามความคืบหน้า อัปเดตทุก session
phase-0/           ← บทเรียน + แบบฝึกหัดของแต่ละเฟส
phase-1/ ...
projects/          ← โปรเจกต์จริง (แต่ละตัวจะแยกเป็น repo ของตัวเองบน GitHub ภายหลัง)
```
