# Satta7 Learn — เว็บแอปเรียนรู้เลข ๗ ตัว ๙ ฐาน

เวอร์ชันปัจจุบัน: **v1.0.0 — เกาะ ๑: ดาว ๑–๗, คู่ดาว, ดาวซ้ำ & ดาว ๘–๙**

## ไฟล์ในชุดนี้
- `index.html` — ตัวเว็บแอปหลัก (รองรับคอมพิวเตอร์ แท็บเล็ต มือถือ · โหมดสว่าง/มืด · เก็บความคืบหน้าอัตโนมัติในเครื่อง)
- `manifest.webmanifest` — ไฟล์ตั้งค่า PWA สำหรับกด *Add to Home Screen* บนมือถือ
- `sw.js` — Service Worker แบบ Network-First (อัปเดตเวอร์ชันใหม่ทันทีเมื่อออนไลน์ และเปิดอ่านออฟไลน์ได้)
- `icon.svg` — ไอคอนเว็บแอป
- `.nojekyll` — ปิดการประมวลผล Jekyll บน GitHub Pages เพื่อโหลดเร็วและไม่ติดปัญหาชื่อไฟล์

## วิธีนำขึ้น GitHub Pages (๓ ขั้นตอน)
1. สร้าง Repository ใหม่บน GitHub (เช่น `satta7-learn`) แบบ Public
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `.nojekyll`, `README.md`) ไว้ที่หน้าแรก (root) ของ branch `main`
3. ไปที่ **Settings → Pages → Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` · โฟลเดอร์ `/ (root)` → กด **Save**
   - รอประมาณ ๑–๒ นาที จะได้ลิงก์ `https://<username>.github.io/satta7-learn/`

## วิธีอัปเดตเนื้อหาในอนาคต (เช่น เพิ่มเกาะ ๒–๕)
1. แทนที่ `index.html` (หรือเพิ่มไฟล์ข้อมูลใหม่ในโฟลเดอร์ `data/`)
2. เปลี่ยนเลขเวอร์ชันในบรรทัดแรกของ `sw.js` เช่นจาก `satta7-learn-v1.0.0` เป็น `satta7-learn-v1.1.0` เพื่อให้แคชเก่าถูกล้างอัตโนมัติ
3. Commit & Push — ความคืบหน้าของผู้เรียนที่ปลดล็อกเกาะ ๑ ไปแล้วจะยังอยู่ครบใน `localStorage`
