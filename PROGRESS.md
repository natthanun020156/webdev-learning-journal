# ความคืบหน้า

> อัปเดตทุก session — ครูเป็นคน draft ท้าย session แล้วนักเรียนยืนยันก่อน commit · กติกา: หลุดกี่สัปดาห์ก็กลับมาต่อจากจุดเดิม ไม่มีหนี้ย้อนหลัง

**สถานะปัจจุบัน**: เฟส 0 · จบ 0.2 แล้ว → เหลือสอบปากเปล่าจบเฟส 0
**เริ่มเรียน**: 4 ก.ค. 2026

## เฟส 0 — Setup + How the Web Works

- [x] 0.1 How the Web Works — บทเรียน + แบบฝึกหัด
- [x] 0.2 ตั้งค่า git identity + สมัคร/ผูก GitHub + push repo นี้ขึ้น GitHub (public + README อังกฤษสั้นๆ)
- [ ] สอบปากเปล่าจบเฟส 0

## บันทึกประจำ session

| วันที่ | ทำอะไร | ติดตรงไหน / โน้ต |
|---|---|---|
| 2026-07-04 | วางแผนหลักสูตร + สร้าง repo structure | — |
| 2026-07-07 | grilling ทบทวน PLAN ทั้งฉบับ: จังหวะ → 4–5 sessions/สัปดาห์ (~20 ชม.), เพิ่มนโยบาย AI (ADR-0001), testing ย้ายเข้าเฟส 4, ตั้ง checkpoint จบเฟส 2, repo จะเป็น public, นิยาม quiz trigger ใหม่ | ยังไม่ได้เริ่มแบบฝึกหัด 0.1 — session หน้าเปิดไฟล์ lesson-01 ลุยเลย ห้าม meta เพิ่ม |
| 2026-07-08 | เรียน + ทำแบบฝึกหัด 0.1 (How the Web Works) จบ · สัมภาษณ์ปิดบท 4 ข้อผ่าน — เข้าใจ client/server, DNS, GET/POST, status codes, HTML/CSS/JS · ต่อยอดเองถาม layer model จนเข้าใจ TCP→TLS ต้องเรียงชั้น + encapsulation | ค้าง: แก้ข้อ 1 ใน answers-01.md ให้เป็นประโยคเล่าเรื่อง + เติม TLS · จุดที่ต้องระวัง: มักตอบสั้น/เป็นลูกศร ฝึกเล่าเป็นเรื่อง |
| 2026-07-09 | grilling การใช้ roadmap.sh projects → ตกลงเป็นคลังโจทย์ Exercise + โปรเจกต์เสริม (ไม่แทนโปรเจกต์ประจำเฟส) บันทึกกติกาการใช้ลง PLAN.md | session นี้ meta ล้วน · ค้างเดิมยังอยู่: แก้ข้อ 1 ใน answers-01.md + เริ่ม 0.2 (git/GitHub) |
| 2026-07-09 | เรียน+ทำ 0.2 จบ: แก้ข้อ 1 (เล่าเรื่อง+เติม TLS), ตั้ง git identity (เจอ+แก้บั๊กอีเมล gamil→gmail), สร้าง SSH key + ผูก GitHub, เขียน `.gitignore` (กัน .DS_Store) + README อังกฤษ, push repo ขึ้น GitHub public สำเร็จ (repo: natthanun020156/webdev-learning-journal) | นิสัยดี: เช็ก `git status` ก่อน commit · ค้าง: สอบปากเปล่าจบเฟส 0 (session หน้า) |

## คลังคำถามทวน (spaced repetition)

ครูจะเติมคำถามจากบทเรียนเก่าลงตรงนี้ แล้วสุ่มถามทวนท้ายสัปดาห์

- [0.1] เล่าเส้นทางตั้งแต่พิมพ์ URL จน render ให้ครบ (DNS → TCP → TLS → request → response → โหลด resource เพิ่ม)
- [0.1] `404` กับ `500` ต่างกันตรงไหน เป็นความผิดของใคร
- [0.1] ทำไมหน้าเว็บหน้าเดียวถึงยิงหลาย request
- [0.1] TCP กับ TLS ต่างหน้าที่กันยังไง ทำไม TCP ต้องมาก่อน TLS
- [0.2] git กับ GitHub ต่างกันยังไง, push คืออะไร
- [0.2] SSH key: private กับ public key อันไหนแปะ GitHub อันไหนห้ามหลุด เพราะอะไร
- [0.2] ทำไมสร้าง repo บน GitHub ต้อง**ไม่**ติ๊ก "Add a README"
- [0.2] `git add` / `commit` / `push` แต่ละขั้นทำอะไร
