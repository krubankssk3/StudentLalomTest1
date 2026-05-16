# Template หัวคอลัมน์ Google Sheets

คัดลอกแถวด้านล่างของแต่ละ Sheet ไปวางในแถวที่ 1 ของ Google Sheets ที่ตรงกัน
แต่ละค่าคั่นด้วย Tab (วางในแถวที่ 1 จะแยกคอลัมน์อัตโนมัติ)

## Sheet: Students

```
student_id	prefix	first_name	last_name	grade_level	classroom	parent_phone	parent_line	qr_token	status
```

ตัวอย่างข้อมูล 1 แถว:
```
STD00001	ด.ช.	สมชาย	ใจดี	P1	1/1	0812345678	U1234abcd	(ปล่อยว่าง)	active
```

หมายเหตุ:
- `grade_level`: P1-P6 (ประถม), M1-M3 (มัธยมต้น)
- `qr_token`: ปล่อยว่างได้ ระบบจะ generate ให้
- `status`: active หรือ inactive

## Sheet: Teachers

```
teacher_id	full_name	email	subject
```

ตัวอย่าง:
```
TCH001	ครูสมหญิง รักเรียน	teacher@school.ac.th	คณิตศาสตร์
```

## Sheet: Classes

```
class_id	grade_level	classroom	teacher_id	semester	academic_year
```

ตัวอย่าง:
```
CLS001	P1	1/1	TCH001	1	2568
CLS002	P1	1/2	TCH001	1	2568
```

หนึ่ง Class = นักเรียน 1 ห้อง เรียนวิชาคณิตฯ ใน 1 ภาคเรียน

## Sheet: Sessions

```
session_id	class_id	session_date	period	qr_token	token_expires	status
```

(ตารางนี้ระบบจะเพิ่มข้อมูลให้อัตโนมัติทุกครั้งที่ครูกด "เปิดคาบ")

## Sheet: Attendance

```
attendance_id	session_id	student_id	check_in_time	method	status	note	confidence
```

(ตารางนี้ระบบบันทึกอัตโนมัติเมื่อนักเรียนเช็คชื่อ)

ค่า `method`: `qr` | `face` | `manual`
ค่า `status`: `present` | `late` | `absent`

## Sheet: FaceData

```
face_id	student_id	image_url	embedding	updated_at
```

(ตารางนี้ใช้เก็บข้อมูลใบหน้า ระบบบันทึกอัตโนมัติเมื่อลงทะเบียนใบหน้า)

---

## วิธีตั้งหัวคอลัมน์อย่างรวดเร็ว

หรือใช้ฟังก์ชัน `setupSystem()` ใน `Setup.gs` แล้วระบบจะสร้างหัวคอลัมน์ให้อัตโนมัติ
(ต้องสร้าง Sheet เปล่า 6 sheets ที่มีชื่อตรงตามด้านบนก่อน)
