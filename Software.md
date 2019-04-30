# RESTful API
* เราจะทำการติดตั้ง Node.js ก่อนโดยสามารถ Download ได้ที่ https://nodejs.org/en/download/
* ต่อไปจะเป็นการสร้างไฟลล์ package.json เพื่อระบุรายละเอียดของโปรแกรมโดยทำการสร้าง Folder ไว้ที่ที่ต้องการแล้ว command ไปที่ Folder ที่เราสร้าง หลังจากนั้นทำการ init node เพื่อสร้างไฟล์ package.json โดยใช้คำสั่ง `npm init -y`

[![1556562520100.jpg](https://i.postimg.cc/85D8pjXy/1556562520100.jpg)](https://postimg.cc/1gW7M5Q6)


### Express
คือ framework ที่มีความยืดหยุ่นสูง สามารถเอาไปสร้างเว็บไซต์ธรรมดา หรือจะใช้ทำ Single Page Application โดยใช้ Express เป็นตัว API Server เพื่อรับส่งข้อมูลผ่าน RESTFul ก็สามารถทำได้ เราสามารถติดตั้งได้โดยใช้คำสั่ง `npm install express` ในการติดตั้ง

วิธีการ import library

`const express = require('express') //เรียกใช้ express`

### Requests
ใช้ในเรียกการสื่อสารพื้นฐานใน HTTP Protocol เช่น การ GET POST และนอกจากนี้ยังรองรับ HTTPS Protocol เราสามารถติดตั้งได้โดยใช้คำสั่ง    
`npm install requests` ในการติดตั้ง

วิธีการ import library

`const express = require('requests') //เรียกใช้ requests`