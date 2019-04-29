#### การวางแผนและการออกแบบ

### Smartfarm-With-IoT
##### จุดประสงค์โครงงาน: เพื่ออำนวยความสะดวกแก่ผู้ใช้ สามารถควบคุมตัวแปร(น้ำ อุณหภูมิ แสง)ได้อย่างแม่นยำ
#### **องค์ประกอบ**
* น้ำ
* ปุ๋ย
* อุณหภูมิ ความชื้น ความดัน
* แสง

#### **คุณสมบัติ**
* รดน้ำ-ใส่ปุ๋ยอัตโนมัติ
* เปิดปิดไฟผ่านหน้า Web
* ตั้งค่าตัวแปร(น้ำ อุณหภูมิ แสง)ผ่านLineได้
* Web แสดงค่าและสามารถตั้งค่าตัวแปร(น้ำ อุณหภูมิ แสง)ได้
* แจ้งเตือนผ่านLineอัตโนมัติ(Linebeacon)
* บอกระดับน้ำ 
* อ่านค่าจาก Sensor(น้ำ อุณหภูมิ ความชื้น ความดัน แสง)
* เก็บข้อมูลไว้ในDatabaseทุกๆชั่วโมง

#### **อุปกรณ์**

* ##### Hardware
1. OLED Display
2. DS18B20 (Dallas Temperature Sensor)
3. Capacitive Soil Moisture Sensor v1.2
4. HC-SR04 (Ultrasonic Sensor)
5. BH1750 (Light Sensor)
6. BME280 (Temperature-moisture-pressure Sensor)
7. Hosting
8. Regulator
9. Adapter

* ##### Software
1. arduinoIDE
2. Atom
3. FileZilla
4. Dreamweaver
5. Git
6. SoftwareMySQL

