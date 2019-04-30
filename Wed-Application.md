## login

หน้าแรกจะเป็นหน้าlogin ให้ผู้ใช้กรอกusernameและpasswordที่มีเพื่อลงชื่อเข้าใช้งาน


<a href='https://postimg.cc/bGfm6wTw' target='_blank'><img src='https://i.postimg.cc/YShTC4LY/1556251789089.jpg' border='0' alt='1556251789089'/></a>


## dashboard

เมื่อloginเข้าสู่ระบบจะเข้ามายังหน้าdashboard ซึ่งเป็นหน้าหลักที่มีไว้เพื่อแสดงค่าต่างๆ ได้แก่ อุณหภูมิอากาศ-น้ำ-ปุ๋ย ความชื้นในดิน ความดัน และ ค่าแสงสว่าง


<a href='https://postimg.cc/8scmmvSb' target='_blank'><img src='https://i.postimg.cc/CMHrYCr9/1556251849374.jpg' border='0' alt='1556251849374'/></a>


***


## Libary
### 1.microgear libary
microgear เป็น client library ของ NETPIE ที่เปลี่ยน web browser ให้เป็น microgear เพื่อสื่อสารกับmicrogear ใน platform อื่นๆ เช่น  arduino, raspberry pi หรือ computer สามารถนำmicrogear libaryไปพัฒนาIOT console หรือ mobile application โดยการเขียนภาษา HTML/JavaScript เพื่อการพัฒนา IOT application   โดย microgear รองรับweb browserดังต่อไปนี้  Chrome,Firefox,Opera,Safari,Internet Explorer,Edge

#### `Microgear.create ( key, secret, [alias] )`  
###### เป็นการสร้าง microgear
* `key` - เป็น key สำหรับ gear ที่จะรัน ใช้ในการอ้างอิงตัวตนของ gear
* `secret` - เป็น secret ของ key ซึ่งจะใช้ประกอบในกระบวนการยืนยันตัวตน
* `alias`  - เป็นการตั้งชื่อเรียก จะใส่ใน`alias` หรือ `setAlias()`ภายหลังก็ได้

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/R0ZRXpck/1556451432466.jpg' border='0' alt='1556451432466'/></a>


#### ```microgear.connect(APPID);``` 
###### การเชื่อมต่อ NETPIE ด้วย microgear
* `APPID` คือ Application เป้าหมายที่microgearจะเชื่อมต่อ


#### ```microgear.publish (topic, message)``` 
###### เป็นการส่งข้อความแบบไม่เจาะจงผู้รับ ซึ่งจะมีแต่ microgear ที่ subscribe topoic นี้เท่านั้น ที่จะได้รับข้อความ
* `topic` string - ชื่อของ topic ที่ต้องการจะส่งข้อความไปถึง
* `message` string|number|object - ข้อความ
#### ```microgear.subscribe (topic)```
###### ใช้subscribe เพื่อรับ message ของ topic ที่สนใจ
* `topic`  -topic ที่สนใจ
#### ```microgear.on (event, callback)``` 
###### การทำงาน microgear จะเป็น Event แล้วจึงไปเรียก function ที่กำหนดไว้
* `event` -ชื่อ Event
* `callback` -เรียก function

### 2.PDO [PHP Data Objects]
เป็น extension ที่สร้างขึ้นเพื่อใช้ในการติดต่อ Database ซึ่งสามารถจัดการ MySQL,SQLite หรือ PostgreSQL ได้ด้วยโค้ดแบบเดียวกัน [uniform method of access] 
#### ```try {$dh = new PDO("mysql:host=$host;dbname=$dbname", $user, $pass); } ``` 
#### ```catch(PDOException $e) {echo $e->getMessage();}``` 

### 3.canvas (javascript)
`<canvas>` -เป็นการวาดออบเจคต์ (ข้อความ รูป กล่องข้อความ) และสามารถตกแต่งออบเจคต์แต่ละตัวได้ใผ่าน CSS (ใส่สีพื้น วาดเส้นขอบ ทำมุมโค้ง) 

### 4.Javascript chart.js

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/sDJcWCyT/1556642044050.jpg' border='0' alt='1556642044050'/></a>

### 5.materialdesignicons
``` <link rel="stylesheet" href="vendors/iconfonts/mdi/css/materialdesignicons.min.css">``` 

