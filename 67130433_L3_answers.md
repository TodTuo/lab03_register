# Lab L3 · Answers

ชื่อ-สกุล: ภูวนนท์ หะยะมิน  
รหัสนักศึกษา: 67130433  
ลิงก์ Git Repository:(https://github.com/TodTuo/lab03_register.git)

## Q1 · Requirement → โค้ด

เลือก AC3 เรื่อง Student ID ในไฟล์ `validators.dart` ฟังก์ชัน `validateStudentId()` มีการตรวจตามลำดับดังนี้

- `if (text.isEmpty) return 'Required';` ตรวจว่าผู้ใช้เว้นว่างหรือไม่
- `if (!_digits.hasMatch(text)) return 'Digits only';` ตรวจว่ามีเฉพาะตัวเลขหรือไม่
- `if (text.length < 7 || text.length > 10) return 'Must be 7–10 digits';` ตรวจว่าความยาวอยู่ระหว่าง 7–10 หลักหรือไม่

Test ที่ตรวจ AC3 ได้แก่
- `AC3: student ID with a letter is Digits only`
- `AC3: 6 and 11 digits are rejected, 7 and 10 are OK`
- ใน Widget Test คือ `AC3: student ID errors`

ถ้า requirement เปลี่ยนเป็น “รหัส 8 หลักพอดี” ต้องแก้เงื่อนไขความยาวใน `validateStudentId()` จากการตรวจ `< 7 || > 10` เป็น `text.length != 8` และแก้ข้อความ error ให้ตรงกับข้อกำหนดใหม่ จากนั้นแก้ Unit Test ให้กรณี 8 หลักผ่าน และกรณี 7 กับ 9 หลักไม่ผ่าน

## Q2 · Event flow

เมื่อผู้ใช้กดปุ่ม Register ปุ่มจะเรียก `_register()` จากนั้น `_formKey.currentState!.validate()` จะสั่งตรวจ validator ของ TextFormField ทั้ง 4 ช่อง ถ้าข้อมูลไม่ถูกต้อง ฟังก์ชันจะ `return` ทันที จึงไม่เพิ่มตัวนับและไม่แสดง SnackBar

ถ้าข้อมูลถูกต้อง ระบบจะนำ Name และ Student ID มา `trim()` เพื่อตัดช่องว่างหัวท้าย แล้วเรียก `setState(() => _count++)` เพื่อเพิ่มจำนวนผู้ลงทะเบียนและให้ Flutter rebuild หน้าจอ ต่อมาจะแสดง SnackBar ผ่าน `ScaffoldMessenger.of(context).showSnackBar(...)` และล้าง controller ทั้ง 4 ช่องด้วย `clear()`

ต้องใช้ `setState` กับ `_count++` เพราะ `_count` เป็น state ที่นำไปแสดงบนหน้าจอในข้อความ `Registered: $_count` จึงต้องแจ้ง Flutter ให้วาดส่วนที่เกี่ยวข้องใหม่ ส่วน SnackBar เป็นการแสดง UI ผ่าน `ScaffoldMessenger` โดยตรง ไม่ได้เปลี่ยนค่าตัวแปร state ที่ใช้ build หน้าจอ จึงไม่ต้องครอบด้วย `setState`

## Q3 · ลำดับการตรวจและค่าขอบ

`validateStudentId()` ตรวจว่างก่อนเพื่อให้ช่องที่ไม่มีข้อมูลแสดง `Required` จากนั้นตรวจรูปแบบตัวเลขเพื่อให้ข้อมูลที่มีตัวอักษรหรืออักขระอื่นแสดง `Digits only` แล้วจึงตรวจความยาวเพื่อแสดง `Must be 7–10 digits` ตามปัญหาที่พบ การเรียงลำดับนี้ทำให้ผู้ใช้เห็นข้อผิดพลาดที่ตรงกับสาเหตุและไม่แสดงข้อความความยาวก่อนที่ข้อมูลจะเป็นตัวเลข

ค่าขอบที่ทดสอบของ Year คือ 0 และ 1 ที่ขอบล่าง โดย 0 ต้องไม่ผ่านและ 1 ต้องผ่าน ส่วนขอบบนคือ 8 และ 9 โดย 8 ต้องผ่านและ 9 ต้องไม่ผ่าน เพื่อทดสอบค่าที่อยู่ติดกับขอบเขตทั้งสองด้าน

ค่าขอบของ Student ID คือ 6 และ 7 หลักที่ขอบล่าง โดย 6 ต้องไม่ผ่านและ 7 ต้องผ่าน ส่วนขอบบนคือ 10 และ 11 หลัก โดย 10 ต้องผ่านและ 11 ต้องไม่ผ่าน นอกจากนี้ทดสอบ `66a2345` เพื่อยืนยันว่าหากมีตัวอักษรต้องแสดง `Digits only`

## ตารางทดสอบ AC1–AC6

> ให้กรอกคอลัมน์ “ผลจริง” หลังทดลองบน Emulator/อุปกรณ์จริงแล้วเท่านั้น ไม่ควรใส่ผลผ่านหากยังไม่ได้ทดสอบ

| AC | Input / การกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| AC1 | ทุกช่องว่าง แล้วกด Register | แสดง `Required` ครบ 4 ช่อง ไม่มี SnackBar และตัวนับเป็น 0 | รอทดสอบจริง |
| AC2 | Name เป็น `  Nok  ` และช่องอื่นถูกต้อง | SnackBar แสดง `Registered: Nok (6612345)` โดยตัดช่องว่างหัวท้าย | รอทดสอบจริง |
| AC3 | Student ID เป็น `66a2345` | แสดง `Digits only` | รอทดสอบจริง |
| AC3 | Student ID เป็น `661234` (6 หลัก) | แสดง `Must be 7–10 digits` | รอทดสอบจริง |
| AC4 | Email เป็น `nok@mail` | แสดง `Invalid email` | รอทดสอบจริง |
| AC5 | Year เป็น 0 และ 9 | ทั้งสองค่าต้องแสดง `Must be 1–8` | รอทดสอบจริง |
| AC5 | Year เป็น 1 และ 8 | ทั้งสองค่าผ่าน ไม่มีข้อความ error | รอทดสอบจริง |
| AC6 | กรอกข้อมูลถูกทุกช่องแล้วกด Register | แสดง SnackBar `Registered: Nok (6612345)` ช่องกรอกถูกล้าง และตัวนับเป็น `Registered: 1` | รอทดสอบจริง |

## การใช้ AI

ใช้ ChatGPT ช่วยทำความเข้าใจ Acceptance Criteria AC1–AC6 อธิบายลำดับการทำงานของ Flutter Form และช่วยร่าง/ตรวจสอบโค้ดใน `main.dart`, `validators.dart` 
