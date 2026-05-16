# คู่มือติดตั้งระบบ

## ขั้นที่ 1: สร้าง Google Sheets

1. เปิด https://sheets.google.com → สร้าง Spreadsheet ใหม่
2. ตั้งชื่อ "Math Attendance DB" (หรือชื่อที่ต้องการ)
3. สร้าง Sheet 6 sheets ตามนี้ และตั้งหัวคอลัมน์ตาม `SHEETS_TEMPLATE.md`:
   - `Students`
   - `Teachers`
   - `Classes`
   - `Sessions`
   - `Attendance`
   - `FaceData`
4. คัดลอก Spreadsheet ID จาก URL (ส่วนหลัง `/d/` และก่อน `/edit`)
   ตัวอย่าง: `https://docs.google.com/spreadsheets/d/1AbCdEfGh.../edit` → ID คือ `1AbCdEfGh...`

## ขั้นที่ 2: สร้าง Apps Script Project

1. ใน Google Sheets ที่สร้าง: คลิก `Extensions → Apps Script`
2. ตั้งชื่อ project: "Math Attendance"
3. ลบโค้ด `function myFunction(){}` ที่มีอยู่ออก

## ขั้นที่ 3: คัดลอกโค้ดเข้า Apps Script

ใน Apps Script Editor:

1. **ลบไฟล์ `Code.gs` เดิมออก** (คลิกขวา → Delete)
2. สร้างไฟล์ใหม่แต่ละไฟล์ตามนี้ (คลิก `+` ข้าง Files):

   | ชนิด | ชื่อไฟล์ | จากในโฟลเดอร์ |
   |---|---|---|
   | Script | `Config` | `apps-script/Config.gs` |
   | Script | `Database` | `apps-script/Database.gs` |
   | Script | `QRService` | `apps-script/QRService.gs` |
   | Script | `FaceService` | `apps-script/FaceService.gs` |
   | Script | `AttendanceApi` | `apps-script/AttendanceApi.gs` |
   | Script | `Notification` | `apps-script/Notification.gs` |
   | Script | `Setup` | `apps-script/Setup.gs` |
   | HTML | `checkin` | `apps-script/checkin.html` |
   | HTML | `teacher` | `apps-script/teacher.html` |

3. ก๊อปเนื้อหาแต่ละไฟล์ไปแปะ

4. คลิกไฟล์ `appsscript.json` (ถ้าไม่เห็นให้กด ⚙️ Project Settings → ติ๊ก "Show appsscript.json")
   แล้วก๊อปเนื้อหาจาก `apps-script/appsscript.json` ไปแทน

## ขั้นที่ 4: ตั้ง Script Properties

1. ใน Apps Script: คลิก ⚙️ Project Settings (ด้านซ้าย)
2. เลื่อนลงไป "Script Properties" → Add script property
3. เพิ่ม 4 ตัวนี้:

   | Property | ค่า |
   |---|---|
   | `SPREADSHEET_ID` | ID ของ Google Sheet (จากขั้นที่ 1) |
   | `FACE_API_KEY` | `your_api_key:your_api_secret` (จาก Face++) |
   | `FACE_API_URL` | `https://api-us.faceplusplus.com` |
   | `LINE_TOKEN` | Channel Access Token ของ LINE Bot |

   หมายเหตุ: ถ้ายังไม่ใช้ Face/LINE ใส่ค่าว่าง `""` ไปก่อน ระบบจะข้ามไป

## ขั้นที่ 5: รัน setupSystem ครั้งแรก

1. ที่ Editor เปิดไฟล์ `Setup.gs`
2. เลือก function `setupSystem` ที่ dropdown ด้านบน
3. กด Run
4. จะมี popup ขอ permission → กด Allow (ครั้งแรกเท่านั้น)
5. ดู Logs ที่ "Execution log" ด้านล่าง — ถ้าขึ้น "ติดตั้งระบบสำเร็จ" แปลว่าใช้ได้

## ขั้นที่ 6: Deploy เป็น Web App

1. คลิกปุ่ม `Deploy` มุมขวาบน → `New deployment`
2. ที่ icon ⚙️ ข้าง "Select type" → เลือก `Web app`
3. ตั้งค่า:
   - Description: `v1`
   - Execute as: **Me (your email)**
   - Who has access: **Anyone** (เลือก Anyone with Google account ถ้าต้องการบังคับล็อกอิน)
4. คลิก `Deploy`
5. ก๊อป Web App URL ที่ได้ — เก็บไว้ใช้ส่งให้ครู/นักเรียน
   URL จะหน้าตาแบบนี้: `https://script.google.com/macros/s/AKfycbxxxxx.../exec`

## ขั้นที่ 7: ตั้ง Trigger (ไม่บังคับ)

ถ้าอยากให้ระบบส่งสรุปรายสัปดาห์อัตโนมัติ:

1. คลิกไอคอน ⏰ Triggers (ด้านซ้าย)
2. Add Trigger
3. Function: `sendWeeklySummary`
4. Event source: Time-driven
5. Type: Week timer → ทุกวันศุกร์ → 17:00-18:00
6. Save

## ขั้นที่ 8: เชื่อม GitHub

```bash
cd math-attendance
git init
git add .
git commit -m "Initial setup"
git remote add origin https://github.com/yourname/math-attendance.git
git push -u origin main
```

## การอัปเดตโค้ดในอนาคต

```
แก้ที่ Apps Script Editor → ทดสอบจน OK
        ↓
เปิดโฟลเดอร์โปรเจกต์ในเครื่อง
        ↓
ก๊อปโค้ดจาก Apps Script มาแปะทับไฟล์ใน apps-script/
        ↓
git add . && git commit -m "อธิบายการแก้" && git push
```

ถ้าวันใดโค้ดที่ Apps Script เสียหาย/พังขึ้นมา → เปิด GitHub → ดูเวอร์ชันล่าสุดที่ใช้ได้ → ก๊อปกลับไปแปะใน Editor
