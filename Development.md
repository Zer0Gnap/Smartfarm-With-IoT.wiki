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


***



# Softwaer

# RESTful API
* เราจะทำการติดตั้ง Node.js ก่อนโดยสามารถ Download ได้ที่ https://nodejs.org/en/download/
* ต่อไปจะเป็นการสร้างไฟลล์ package.json เพื่อระบุรายละเอียดของโปรแกรมโดยทำการสร้าง Folder ไว้ที่ที่ต้องการแล้ว command ไปที่ Folder ที่เราสร้าง หลังจากนั้นทำการ init node เพื่อสร้างไฟล์ package.json โดยใช้คำสั่ง `npm init -y`

[![1556562520100.jpg](https://i.postimg.cc/85D8pjXy/1556562520100.jpg)](https://postimg.cc/1gW7M5Q6)


### Express
คือ framework ที่มีความยืดหยุ่นสูง สามารถเอาไปสร้างเว็บไซต์ธรรมดา หรือจะใช้ทำ Single Page Application โดยใช้ Express เป็นตัว API Server เพื่อรับส่งข้อมูลผ่าน RESTFul ก็สามารถทำได้ เราสามารถติดตั้งได้โดยใช้คำสั่ง `npm install express` ในการติดตั้ง Express

วิธีการ import library

`const express = require('express') //เรียกใช้ express`

[![Annotation-2019-04-30-123523.png](https://i.postimg.cc/kgHXj27G/Annotation-2019-04-30-123523.png)](https://postimg.cc/JsbL04DC)

### Requests
ใช้ในเรียกการสื่อสารพื้นฐานใน HTTP Protocol เช่น การ GET POST และนอกจากนี้ยังรองรับ HTTPS Protocol เราสามารถติดตั้งได้โดยใช้คำสั่ง    
`npm install requests  --save` ในการติดตั้ง Requests

วิธีการ import library

`const express = require('requests') //เรียกใช้ requests`

[![Annotation-2019-04-30-123257.png](https://i.postimg.cc/Rhtc0kGQ/Annotation-2019-04-30-123257.png)](https://postimg.cc/4HJKLFDm)

### Body parser
ใช้ในการช่วยถอดรหัส JSON file เนื่องจาก Express นั้น ไม่สามารถตีความ JSON ใน Body ได้เราสามารถติดตั้งได้โดยใช้คำสั่ง    
`npm install body-parser --save` ในการติดตั้ง Body parser

วิธีการ import library

`const express = require('body-parser') //เรียกใช้ body-parser`

[![Annotation-2019-04-30-223447.png](https://i.postimg.cc/t46GzQH6/Annotation-2019-04-30-223447.png)](https://postimg.cc/xX9Z0Z8j)

### Microgear
ใช้ในการสื่อสารระหว่าง MQTT Protocol กับ Node.js เพื่อใช้ในการสื่อสารระหว่าง RESTful API กับ Microcontroller ซึงเป็นบริการของ Netpie ที่เปิดให้ใช้ได้ฟรี เราสมารถดูวิธีใช้งานแบบละเอียดได้จาก https://github.com/netpieio/microgear-nodejs.git ราสามารถติดตั้งได้โดยใช้คำสั่ง    
`npm install microgear --save` ในการติดตั้ง Microgear

วิธีการ import library

`const express = require('microgear') //เรียกใช้ Microgear`

[![Annotation-2019-04-30-224739.png](https://i.postimg.cc/KYB1gHzc/Annotation-2019-04-30-224739.png)](https://postimg.cc/t1RqKDW8)

หลังจากที่เราเตรียมไฟลล์ในการทำ RESTful API เรียบร้อยแล้วต่อไปเราจะไปเตรียม Cloud Server เพื่อใช้ในการ Deploy ไฟลล์ที่ใช้ในการทำ Line bot โดยในที่นี้เราจะเลือกใช้ Heroku
* สามารถสมัครสมาชิก และศึกษาวิธีใช้งานโดยไปที่ https://www.heroku.com/ 

เมื่อเราได้ Cloud Server มาแล้วแต่การ Deploy ไฟลล์ขึ้ไปจะต้องใช้คำสั่ง git เพื่อช่วยในในการ Deploy ค่าไปที่ Server ของ Heroku โดยเราจะต้องติดตั่ง git ลงไปในเครื่องของเราเพื่อที่จะสามารถใช้คำสั่งต่างของ git ได้ 
* ไปที่ https://git-scm.com/ เพื่อทำการติดตั้ง และศึกษษวิธีใช้งาน

ต่อไปจะเป็นการลงทะเบียน channel กับ Line เพื่อสร้าง Line chat bot โดย
* ไปที่ https://developers.line.me 
[![Annotation-2019-05-01-011041.png](https://i.postimg.cc/XNyTSqWt/Annotation-2019-05-01-011041.png)](https://postimg.cc/kDqjWnBy)

หลังจากที่สร้าง  channel เรียบร้อยแล้ว ให้เราสร้างไฟลล์ index.js ขึ้นมาเพื่อยืนยัน Webhook URL กับทาง Line โดยจะต้องใช้เว็บที่ใช้จะต้องเป็น HTTPS เท่านั้นดังนั้นจึงต้อง Deploy ไฟลล์ขั้นไปที่ Heroku โดย code ที่จะใช้ยืนยันจะเป็นการส่งสถาณะ 200 กลับมาเพื่อยืนยันสถาณะว่าสามรถทำงานได้
[![Annotation-2019-05-01-012319.png](https://i.postimg.cc/LsKcNZnH/Annotation-2019-05-01-012319.png)](https://postimg.cc/K1fpYjPV)

[![Annotation-2019-05-01-012429.png](https://i.postimg.cc/j2mg2Gfs/Annotation-2019-05-01-012429.png)](https://postimg.cc/p5QY1ck7)

เมื่อเราทำการสร้างไฟลล์พื้นฐานสำหรับ Line chat bot เรียบร้อยแล้วต่อไปเราจะทำให้สามารถรับข้อความจาผู้ใช้และนำไปประมวลผลเพื่อใช้ในขั้นตอนต่อไปได้
โดยจะอธิบายการทำงานเฉพาะในส่วนที่สำคัญ เมื่อได้รับข้อความจากผู้ใช้ที่ส่งข้อความผ่านทาง Line โปรแกรมจะประมวลผลข้อความเพื่อให้สนองตามที่ผู้ใช้ต้องการ โดยจะมีข้อความ สองรูปแบบคือข้อความที่ Line Beacon ส่งมา กับ ข้อความที่ผู้ใช้เป็นคนพิมพ์เข้ามา

[![Annotation-2019-05-01-014529.png](https://i.postimg.cc/jdpbD163/Annotation-2019-05-01-014529.png)](https://postimg.cc/tYNff2MF)

ในส่วนของ Line Beacon จะมี่สองสถาณะคือผู้ใช้เดินเข้ามาในพื้นที่ที่กำหนดกับเดินออกจากพื้นที่ที่กำหนดโดยโดยจะเทียบคำว่า enter แสดงถึงการที่ผู้ใช้เข้ามาในพื้นที่ที่กำหนด และเมื่อตรงเงื่อนไขก็จะส่งข้อความกลับไปหาผู้ใช้โดยใช้ token ในการระบุผู้ใช้ที่ต้องการส่งถึง

[![Annotation-2019-05-01-015020.png](https://i.postimg.cc/rsgNv7VV/Annotation-2019-05-01-015020.png)](https://postimg.cc/SY299TY3)

ในส่วนการประมวลผลข้อความที่ผู้ใช้พิมพ์เข้ามา โดยจะทำการตัดคำตามต่ำแหน่งเพื่อเทียบว่าควรจะทำอะไรต้อไป เช่น ในส่วนนี้จะทำการตั้งค่าการแจ้งเตือนของอุณหภูมิ และจะทำการส่งข้อความต่อไปให้ MCU เพื่อเปลี่ยนแปลงการตั้งค่าตามที่ผู้ใช้ต้องการ และส่งข้อความกลับไปหาผู้ใช้เพื่อยืนยันว่าเปลี่ยนแปลงการตั้งค่าสำเร็จ

[![Annotation-2019-05-01-015606.png](https://i.postimg.cc/0jHczhLt/Annotation-2019-05-01-015606.png)](https://postimg.cc/gL8v5tcR)

ในส่วนของ Line Notify  จะทำการแจ้งเตือนว่าอุปกรณ์ตัวไหนเชื่อมต่อหรือหลุดการเชื่อมต่อกับ Microgear โดยจะอ่านข้อมูลที่ได้แล้วนำไปส่งต่อผ่าน Line API เพื่อจะแจ้งแตือนใน Line Application ต่อไป

[![Annotation-2019-05-01-015921.png](https://i.postimg.cc/FRwwqdKF/Annotation-2019-05-01-015921.png)](https://postimg.cc/34CL0wpz)

ส่วนขอการรวม package เพื่อส่งการแจ้งเตือนกลับไปที่ผู้ใช้

[![Annotation-2019-05-01-015953.png](https://i.postimg.cc/SKhR0RJr/Annotation-2019-05-01-015953.png)](https://postimg.cc/Mn9qVW0M)

ส่วนของการอ่านค่าเซ็นเซอร์จาก MCU โดยจะใช้ Microgear(MQTT Protocol) เป็นตัวกลางในการเชื่อมต่อโดยจะทำการ subscribe ค่าขอเซ็นเซอร์ที่ต้องการเพื่อนำไปใช้ในขั้นตอนอื่นๆ

[![Annotation-2019-05-01-021112.png](https://i.postimg.cc/26pK7q84/Annotation-2019-05-01-021112.png)](https://postimg.cc/sBcmVgWX)

ในส่วนนี้จะเป็นการแยกข้อความตามหัวข้อที่ได้จากการ subscribe

[![Annotation-2019-05-01-021454.png](https://i.postimg.cc/MpH6hL09/Annotation-2019-05-01-021454.png)](https://postimg.cc/XrM65Qz5)

# Web Service
Web Service จะทำหน้าที่เป็นตัวกลางในการสื่อสารระหว่า MySql server กับ MCU โดยจำใช้  HTTP Protocol ในการสื่อสารในที่นี้จะใช้ภาษา PHP ในการเขียนโปรแกรม โดยจะเริ่มสร้างฐานข้อมูลขึ้นมาตามที่เราต้องการในที่นี้เราจะใช้ phpMyAdmin เป็น DBMS ในการจัการฐานข้อมูล 

[![Annotation-2019-05-01-022621.png](https://i.postimg.cc/4yTcNG4v/Annotation-2019-05-01-022621.png)](https://postimg.cc/R6XhXjHq)

เมื่อเราได้ฐานข้อมูลมาแล้วต่อไปจะเป็นการสร้างตัว Web Service โดยตัวโปรแกรมจะอ่านค่าที่ได้จากการ GET ค่ามาจาก HTTP Protocol และเมื่อได้ค่ามาแล้วจะทำการเพิ่มข้อมูลลงไปในฐานข้อมูลโดยใช้ภาษา SQL ในการจัดการ โดยในรูปตัวอย่างจะเป็นการเก็บค่าต่างๆจากเซ็นเซอร์
เข้าไปไว้ในฐานข้อมูล ซึงถ้าต้องการเพิ่มข้อมูลอื่นลงไปในฐานข้อมูลก็จะใช้รูปแบบในการจัดเก็บแบบนี้

[![Annotation-2019-05-01-023023.png](https://i.postimg.cc/tTfjhRnP/Annotation-2019-05-01-023023.png)](https://postimg.cc/N91Stc4f)



## Wed Application
#####  Wed Application ใช้ภาษาPHP HTML CSS และJavascript ในการสร้าง และได้ทำการดึง Wed Template มาใช้ 
#####  จากwed: https://elements.envato.com/web-templates/tagged-php
#####  Bootstrapdash: https://icons8.com/icons/pack/clothing
###### โดยใช้ Protocol : FTP (File Transfer Protocol) ใช้ในการรับส่งไฟล์ระหว่าง Client และ Server โดยจะมีพอร์ตที่ใช้งานอยู่ 2 พอร์ต คือ พอร์ต 20 ใช้ในการรับส่งไฟล์ ส่วนอีกพอร์ตคือ พอร์ต 21 ใช้ในการควบคุมหรือส่งคำสั่ง FTP
#### โดยมีขั้นตอนดังนี้
### 1.Config Database

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/zDpH1SNP/1556607430613.jpg' border='0' alt='1556607430613'/></a>
<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/VNs05mM1/1556611350752.jpg' border='0' alt='1556611350752'/></a>
* จะทำการสร้างตัวแปร `$host`  `$dbname` `$username` `$password`เพื่อเก็บ ชื่อ,host,username และ password ของฐานข้อมูลที่ต้องการเชื่อมต่อ
* สร้าง Class `PDO` เพื่อใช้ในการติดต่อกับ Database

### 2.สร้างหน้า login

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/28ZqBpvg/1556607922586.jpg' border='0' alt='1556607922586'/></a>

* ใช้คำสั่ง `require` เพื่อเรียกใช้ไฟล์ที่config Database ไว้ ในที่นี้ชื่อ config.php

### 3.Dashboard
* ค่าที่รับจากSensor

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/qRvSK8B6/1556634739038.jpg' border='0' alt='1556634739038'/></a>

###### -แสดงค่าที่ Sensor อ่านได้ แล้วส่งไปเก็บไว้ที่ NETPI โดยใช้ libarry microgear เพื่อดึงค่าจาก NETPI มาแสดง
###### -รูปภาพที่แสดงดึงมาใช้จาก icon8 https://icons8.com/icons/pack/clothing

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/j2rtf7Kn/1556647431262.jpg' border='0' alt='1556647431262'/></a>
 
* #### สภาพอากาศ

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/V6NsNr3D/1556634779696.jpg' border='0' alt='1556634779696'/></a><br /><a href='https://banks-nearme.com/woodforest-bank-near-me'></a><br />

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/d1RrrGdz/1556647938019.jpg' border='0' alt='1556647938019'/></a><br /><a href='https://gasstation-nearme.com/mobil'></a><br />

* #### กราฟ

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/SxyxPvDB/1556634804816.jpg' border='0' alt='1556634804816'/></a>

###### -นำค่าที่อ่านได้จากSensor มาสร้างกราฟ

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/4y8YqfQB/1556657517441.jpg' border='0' alt='1556657517441'/></a>
##### labels: >> กำหนดค่าที่แกน x
##### label: >> ชื่อกราฟ
##### data: >> ข้อมูลที่นำไปสร้างกราฟ
##### backgroundColor:>> สีของกราป(LGB)


* #### ตาราง

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/B6xW4qvM/1556634842518.jpg' border='0' alt='1556634842518'/></a>

###### -นำค่าต่างๆที่อ่านได้จากSensor 6 ชั่วโมงล่าสุดมาเปรียบเทียบกัน

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/8zW57NLY/1556648061857.jpg' border='0' alt='1556648061857'/></a>
