#####  Wed Application ใช้ภาษาPHP HTML CSS และJavascript ในการสร้าง และได้ทำการดึง Wed Template มาใช้ 
#####  จากwed: https://elements.envato.com/web-templates/tagged-php
#### โดยมีขั้นตอนดังนี้
1.Config Database เพื่อเชื่อมต่อกับฐานข้อมูลที่สร้างไว้ที่phpmyadmin

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/zDpH1SNP/1556607430613.jpg' border='0' alt='1556607430613'/></a>

จะทำการตั้ง`$host`  `$dbname` `$username` `$password`ให้ตรงกันฐานข้อมูลที่ต้องการเชื่อมต่อ

2.สร้างหน้า login

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/28ZqBpvg/1556607922586.jpg' border='0' alt='1556607922586'/></a>
 
ใช้คำสั่ง `require` เพื่อเรียกใช้ไฟล์ที่config Database ไว้ ในที่นี้ชื่อ config.php

3.Dashboard