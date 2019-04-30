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

