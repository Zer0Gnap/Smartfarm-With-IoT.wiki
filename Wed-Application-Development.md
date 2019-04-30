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

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/d1RrrGdz/1556647938019.jpg' border='0' alt='1556647938019'/></a><br /><a href='https://gasstation-nearme.com/mobil'>nearest exxon or mobil station</a><br />

* #### กราฟ

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/SxyxPvDB/1556634804816.jpg' border='0' alt='1556634804816'/></a>

###### -นำค่าที่อ่านได้จากSensor มาสร้างกราฟ

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/RZWDCtR9/1556641765600.jpg' border='0' alt='1556641765600'/></a><br /><a href='https://gasstation-nearme.com/open-24-hours'></a><br />
##### labels: >> กำหนดค่าที่แกน x
##### label: >> ชื่อกราฟ
##### data: >> ข้อมูลที่นำไปสร้างกราฟ
##### backgroundColor:>> สีของกราป(LGB)


* #### ตาราง

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/B6xW4qvM/1556634842518.jpg' border='0' alt='1556634842518'/></a>

###### -นำค่าต่างๆที่อ่านได้จากSensor 6 ชั่วโมงล่าสุดมาเปรียบเทียบกัน

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/8zW57NLY/1556648061857.jpg' border='0' alt='1556648061857'/></a>