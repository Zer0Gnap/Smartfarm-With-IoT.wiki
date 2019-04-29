# การพัฒนาระบบ (Hardware)

**จากการศึกษาข้อมูลเกี่ยวกับ ESP32 แล้ว พบว่าสามารถทำงานได้หลายอย่างและมีประสิทธิภาพ และสิ่งที่ Smartfarm with IOT ได้นำมาใช้ มีดังนี้**

1.Wifi Management
เราเห็นความสำคัญถึงความสะดวกในการเชื่อมต่อ Internet จึงได้ทำ Wifi Management ขึ้นมา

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

2.อ่านค่าเซนเซอร์ BME280
* ในการอ่านค่าเซนเซอร์ เราจำเป็นต้อง include library ดังนี้

[![1556552324572.jpg](https://i.postimg.cc/c1Y0dvMr/1556552324572.jpg)](https://postimg.cc/yWVwPYGH)

* กำหนดขา Pin ที่จะใช้

[![1556552448403.jpg](https://i.postimg.cc/Wb38MkW4/1556552448403.jpg)](https://postimg.cc/MXC1wv8k)

* สามารถเรียกค่าจากเซนเซอร์ได้ดังนี้

[![1556552609294.jpg](https://i.postimg.cc/SKDj7Jty/1556552609294.jpg)](https://postimg.cc/xkN09T27)

***

3.อ่านค่าเซนเซอร์จาก Dallas Temperature
* ในการอ่านค่าเซนเซอร์ Dallas จำเป็นต้อง include library ดังนี้

[![1556552976351.jpg](https://i.postimg.cc/tTsS9nKJ/1556552976351.jpg)](https://postimg.cc/hzqbrvPR)

* กำหนดขา Pin ที่จะใช้

[![1556553208459.jpg](https://i.postimg.cc/DwfRt0wJ/1556553208459.jpg)](https://postimg.cc/7fcBzx7w)

* สามารถรับค่าจากเซนเซอร์ได้ดังนี้

[![1556553507432.jpg](https://i.postimg.cc/Hk4stVPr/1556553507432.jpg)](https://postimg.cc/FYz4rsvv)

***

4.อ่านค่าเซนเซอร์จาก Ultrasonic
* ในการอ่านค่าเซนเซอร์ Ultrasonic จำเป็นต้อง include library ดังนี้

[![1556566275079.jpg](https://i.postimg.cc/C5CkTrBs/1556566275079.jpg)](https://postimg.cc/fSLJYKvV)

*สร้างตัวแปรและกำหนดพารามิเตอร์

[![1556566405752.jpg](https://i.postimg.cc/9Mhf5mGs/1556566405752.jpg)](https://postimg.cc/wtwzDd4k)

* สามารถรับค่าจากเซนเซอร์ได้ดังนี้

[![1556566308430.jpg](https://i.postimg.cc/MpHMdpDD/1556566308430.jpg)](https://postimg.cc/9D3QfVsR)

***

5.การส่งค่าขึ้น Databases
* ทำการ connect host ก่อน

[![1556568935173.jpg](https://i.postimg.cc/Qxfz7fCz/1556568935173.jpg)](https://postimg.cc/nCQTbYvK)

* ทำการสร้าง URL เพื่อส่งข้อมูลขึ้น Database

[![1556569009249.jpg](https://i.postimg.cc/MKHDCqZs/1556569009249.jpg)](https://postimg.cc/6ysnRsvR)

**จาก ESP32**
[![1556568039880.jpg](https://i.postimg.cc/Pxdb2kFQ/1556568039880.jpg)](https://postimg.cc/FfnJHwvY)

**ในฐานข้อมูล Databases**

[![1556569707112.jpg](https://i.postimg.cc/rmpgCrm9/1556569707112.jpg)](https://postimg.cc/1gLpy4Dg)

***

6.หน้าจอ OLED
* การแสดงผลหน้าจอ OLED เป็นส่วนหนึ่งในการแจ้งสถานะ Wifi, สถานะ NETPIT, วัน-เวลา และค่าเซนเซอร์ต่างๆ เขียนโค้ดได้ดังนี้

[![1556565088074.jpg](https://i.postimg.cc/YS08H7x2/1556565088074.jpg)](https://postimg.cc/WDR0GQKx)

ได้ผลลัพธ์ดังนี้

[![IMG-20190430-015058.jpg](https://i.postimg.cc/RCd3ctB8/IMG-20190430-015058.jpg)](https://postimg.cc/Rq3VmNqQ)

_หมายเหตุ : เนื่องจากยังไม่ได้ต่อเซนเซอร์ ทำให้ค่าต่างๆไม่เป็นความจริง_

***
