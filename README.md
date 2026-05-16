# ระบบเช็คชื่อนักเรียนวิชาคณิตศาสตร์ (Math Attendance)

ระบบเช็คชื่อนักเรียน ป.1 - ม.3 ผ่าน QR Code และ Face Recognition
ใช้ **Google Apps Script** เป็น backend + **Google Sheets** เป็น database

## Workflow การพัฒนา

```
แก้โค้ดที่ Apps Script Editor (ออนไลน์)
        ↓
ทดสอบ + Deploy เป็น Web App
        ↓
ก๊อปโค้ดมาแปะในโฟลเดอร์นี้
        ↓
git commit + git push ขึ้น GitHub (เก็บประวัติ)
```

GitHub ทำหน้าที่แค่ **เก็บ backup และประวัติการแก้** ไม่ได้ run โค้ด
ถ้าโค้ดที่ Apps Script เสียหาย สามารถกลับมาดูใน GitHub แล้วก๊อปกลับไปได้

## โครงสร้างโปรเจกต์

```
math-attendance/
├── README.md
├── SETUP.md              คู่มือติดตั้งทีละขั้น
├── SHEETS_TEMPLATE.md    template หัวคอลัมน์ของแต่ละ Sheet
├── apps-script/          โค้ด Apps Script ทั้งหมด (ก๊อปไปแปะใน Editor)
│   ├── Config.gs
│   ├── Database.gs
│   ├── QRService.gs
│   ├── FaceService.gs
│   ├── AttendanceApi.gs
│   ├── Notification.gs
│   ├── Setup.gs
│   ├── checkin.html
│   ├── teacher.html
│   └── appsscript.json
└── docs/
    └── api-reference.md  รายการ function ทั้งหมด
```

## ขั้นตอนใช้งานคร่าว ๆ

1. สร้าง Google Sheets ใหม่ ตั้งหัวคอลัมน์ตาม `SHEETS_TEMPLATE.md`
2. สร้าง Apps Script project ผูกกับ Sheet (Extensions → Apps Script)
3. ก๊อปไฟล์ใน `apps-script/` ไปแปะใน Editor ทีละไฟล์
4. รัน `setupSystem()` 1 ครั้ง เพื่อตั้งค่าเริ่มต้น
5. Deploy เป็น Web App ได้ URL มา (อธิบายใน SETUP.md)
6. เมื่อแก้โค้ดที่ Apps Script เสร็จ → ก๊อปกลับมาในโฟลเดอร์นี้ → commit ขึ้น GitHub

ดูรายละเอียดใน `SETUP.md`
