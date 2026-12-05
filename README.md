# my_mini_project

รวมมินิโปรเจกต์ที่ทำระหว่างเรียน ทั้งโปรเจกต์ที่ฝึกทำเองและงานในวิชาเรียน เพื่อฝึกพื้นฐานการออกแบบโค้ดและตรรกะของแต่ละภาษา

## Tech Stack

- **Java**: Java Swing (GUI), OOP, MVC Pattern
- **Python**: File I/O (`csv`), Data Processing
- **Web**: HTML, CSS, Vanilla JavaScript (DOM & Sprite Game)

## จุดเด่น

- แยกโครงสร้างโค้ดตาม MVC Pattern ใน `TemperatureApp/` และ `TemperatureAppPlus/` (`Model`, `View`, `Controller`, `Main`) เพื่อแยกส่วนคำนวณออกจากหน้าตา GUI
- แยกหน้าที่ไฟล์ในโปรเจกต์ Python (`ScoreAnalyzer/`, `restaurant_queue/`) ออกเป็นโมดูลรับข้อมูล, จัดการคิว/คำนวณ, วิเคราะห์ และเก็บสถานะลงไฟล์ CSV
- ทำเกมฝึกพิมพ์คำศัพท์เขียนโค้ด (`TypinngGameIdea/`) ด้วย HTML, CSS และ Vanilla JS พร้อมภาพ Sprite แอนิเมชันตัวละคร

## รายการโปรเจกต์

- **`Factorization.java`**: มินิโปรเจกต์กลุ่มวิชา OOP สำหรับแยกตัวประกอบจำนวนเต็ม ฝึกออกแบบคลาสและจัดวาง UI ด้วย Java Swing
- **`TemperatureApp/`**: โปรแกรมแปลงหน่วยอุณหภูมิ (Celsius, Fahrenheit, Kelvin) ด้วย Java Swing ตามโครงสร้าง MVC
- **`TemperatureAppPlus/`**: ต่อยอดจาก `TemperatureApp` โดยเพิ่มตารางเก็บประวัติการแปลงและอัปเดตข้อมูลบน GUI แบบเรียลไทม์
- **`ScoreAnalyzer/`**: โปรแกรม Python อ่าน/เขียนไฟล์ CSV เพื่อบันทึกคะแนน ตรวจสอบผลผ่าน/ไม่ผ่าน และคำนวณค่าเฉลี่ยรายวิชา
- **`restaurant_queue/`**: โปรแกรม Python จำลองระบบคิวร้านอาหาร (`GetCustomers.py`, `ServeCustomers.py`, `AnalysisMenu.py`) จัดเก็บข้อมูลลูกค้าและประวัติลง CSV
- **`TypinngGameIdea/`**: เกมฝึกพิมพ์คำศัพท์เกี่ยวกับการเขียนโค้ดในรูปแบบเกมยิงซอมบี้ด้วย HTML, CSS และ JavaScript (ทดลองเล่น: https://sanuchasondech.github.io/my_mini_project/TypinngGameIdea/)