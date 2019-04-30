# การพัฒนาระบบ (Hardware)

**จากการศึกษาข้อมูลเกี่ยวกับ ESP32 แล้ว พบว่าสามารถทำงานได้หลายอย่างและมีประสิทธิภาพ และสิ่งที่ Smartfarm with IOT ได้นำมาใช้ มีดังนี้**

### 1.Wifi Manager
เราเห็นความสำคัญถึงความสะดวกในการเชื่อมต่อ Internet จึงได้ทำ Wifi Manager ขึ้นมา

[![IMG-20190430-014837.jpg](https://i.postimg.cc/J0FMpMKy/IMG-20190430-014837.jpg)](https://postimg.cc/Fk0MRtMm)

* เริ่มจากตั้งชื่อและรหัสผ่านในโหมด AP

[![Arp-6-638.jpg](https://i.postimg.cc/c1TpTdXD/Arp-6-638.jpg)](https://postimg.cc/QV9YdZL5)

[![Untitled.png](https://i.postimg.cc/j22YyjnJ/Untitled.png)](https://postimg.cc/Kk6W2xNZ)

* สร้างตัวแปรเพื่อรับ SSID และ Password

[![1556550195389.jpg](https://i.postimg.cc/tgw39nqr/1556550195389.jpg)](https://postimg.cc/WDmFn3Jr)

[![1556550904395.jpg](https://i.postimg.cc/x1yj0w9B/1556550904395.jpg)](https://postimg.cc/cvCGh5gc)

* คำการเซตโหมดของ WiFi เป็นโหมด AP + STA, สร้าง IP, สร้างหน้าเว็บ

[![1556550974346.jpg](https://i.postimg.cc/vHGb0Prz/1556550974346.jpg)](https://postimg.cc/qgDPRxZh)

[![1.png](https://i.postimg.cc/0NVwNM8g/1.png)](https://postimg.cc/yJSdQNgn)

* จากฟังก์ชัน MyWeb() เป็นฟังก์ชั้นในการสร้างหน้าเว็บ และค้นหา SSID ที่อยู่บริเวณรอบๆ

[![Untitled1.png](https://i.postimg.cc/Sx0Hxdd9/Untitled1.png)](https://postimg.cc/F7ZTPj2F)

* เมื่อทำการ Login Wifi ESP32 จะรับค่ามาจาก HTML

[![Untitled2.png](https://i.postimg.cc/tg7BpV6f/Untitled2.png)](https://postimg.cc/qtVsGqjX)

***

### 2.การส่งค่าขึ้น Databases
* ทำการ connect host ก่อน

[![1556568935173.jpg](https://i.postimg.cc/Qxfz7fCz/1556568935173.jpg)](https://postimg.cc/nCQTbYvK)

* ทำการสร้าง URL เพื่อส่งข้อมูลขึ้น Database

[![1556569009249.jpg](https://i.postimg.cc/MKHDCqZs/1556569009249.jpg)](https://postimg.cc/6ysnRsvR)

**จาก ESP32**
[![1556568039880.jpg](https://i.postimg.cc/Pxdb2kFQ/1556568039880.jpg)](https://postimg.cc/FfnJHwvY)

**ในฐานข้อมูล Databases**

[![1556569707112.jpg](https://i.postimg.cc/rmpgCrm9/1556569707112.jpg)](https://postimg.cc/1gLpy4Dg)

***

### 3.หน้าจอ OLED
* การแสดงผลหน้าจอ OLED เป็นส่วนหนึ่งในการแจ้งสถานะ Wifi, สถานะ NETPIT, วัน-เวลา และค่าเซนเซอร์ต่างๆ เขียนโค้ดได้ดังนี้

[![1556565088074.jpg](https://i.postimg.cc/YS08H7x2/1556565088074.jpg)](https://postimg.cc/WDR0GQKx)

ได้ผลลัพธ์ดังนี้

[![IMG-20190430-015058.jpg](https://i.postimg.cc/RCd3ctB8/IMG-20190430-015058.jpg)](https://postimg.cc/Rq3VmNqQ)

_หมายเหตุ : เนื่องจากยังไม่ได้ต่อเซนเซอร์ ทำให้ค่าต่างๆไม่เป็นความจริง_

***

### 4.NETPIE
* NETPIE เป็น cloud platform ที่พัฒนาขึ้นเพื่ออำนวยความสะดวกให้เกิดการสื่อสารระหว่างอุปกรณ์
โดยเราต้องกำหนด APPID , KEY , SECRET KEY , ALIAS ของ NETPIE ก่อน

[![1556640996855.jpg](https://i.postimg.cc/7hjdYDWj/1556640996855.jpg)](https://postimg.cc/H84B6GHt)


ทำการสร้าง microgear และเชื่อมต่อ

[![1556641227728.jpg](https://i.postimg.cc/rm7zcRqT/1556641227728.jpg)](https://postimg.cc/qhXpxRtD)

ใน loop() ควรใส่ microgear.loop() เพื่อคงการเชื่อมต่อ และถ้าหลุดการเชื่อมต่อ ให้เชื่อมต่อใหม่อัตโนมัติ

[![1556641397032.jpg](https://i.postimg.cc/2yj9kyGH/1556641397032.jpg)](https://postimg.cc/7GcnXxp7)

ในการส่งค่า publish ควร deley() ขั้น เพื่อให้เวลาในการส่ง

[![1556641774067.jpg](https://i.postimg.cc/jdSq9hHf/1556641774067.jpg)](https://postimg.cc/gr1PL8Bc)

ทำการ subscribe topic ที่เราสนใจ เพื่อให้ทำการ Event เมื่อมี message

[![1556642005401.jpg](https://i.postimg.cc/zGmzB1mC/1556642005401.jpg)](https://postimg.cc/crmy92LC)  