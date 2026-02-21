# Python Concurrency Demo

โครงงานนี้เป็นการทดลองใช้งาน Python Concurrency 3 แบบ ได้แก่

- Thread
- Asyncio
- Process Pool

เพื่อทำความเข้าใจการทำงานของโปรแกรมแบบทำงานพร้อมกัน (Concurrent Programming)

---

## โครงสร้างไฟล์
thread_demo.py
asyncio_demo.py
processpool_demo.py


---

## 1. Thread Demo


thread_demo.py


### การทำงาน

โปรแกรมจำลองการดาวน์โหลดไฟล์หลายไฟล์พร้อมกันโดยใช้ Thread

Thread ทำให้โปรแกรมสามารถทำงานหลายอย่างพร้อมกันได้ เช่น

- โหลดไฟล์
- อ่านข้อมูล
- ติดต่อเครือข่าย

### การรัน


python thread_demo.py


---

## 2. Asyncio Demo


asyncio_demo.py


### การทำงาน

โปรแกรมจำลองการดึงข้อมูลจากเว็บไซต์หลายเว็บไซต์พร้อมกัน

ใช้

- async
- await
- asyncio.gather()

ข้อดีคือโปรแกรมไม่ block

### การรัน


python asyncio_demo.py


---

## 3. Process Pool Demo


processpool_demo.py


### การทำงาน

โปรแกรมคำนวณ factorial หลายค่าโดยใช้ Process Pool

ใช้ CPU หลายตัวพร้อมกัน

เหมาะกับงานคำนวณหนัก เช่น

- AI
- Data processing
- Mathematical calculation

### การรัน


python processpool_demo.py


---

## สรุปความแตกต่าง

| แบบ | ใช้กับงานแบบไหน |
|----|----------------|
| Thread | I/O เช่น โหลดไฟล์ |
| Asyncio | Network |
| Process Pool | คำนวณหนัก |

---