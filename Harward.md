# Hardware
### 1.Library Wire.h
ในการใช้งานการเชื่อมต่อแบบ I2C จะใช้งานผ่านไลบารี่ Wire.h เสมอ โดยเริ่มต้นจะต้องเรียกใช้ Wire.begin() เพื่อกำหนดขาของ SCL, SDA ซึ่งมีรูปแบบการใช้ดังนี้

`void Wire.begin(int sda = -1, int scl = -1,long frequency = 100000);`
* int sda = หมายเลข GPIO ที่ต้องการจะใช้เป็นขา SDA (ค่าเริ่มต้น = -1)
* int scl = หมายเลข GPIO ที่ต้องการจะใช้เป็นขา SCL (ค่าเริ่มต้น = -1)
* long frequency = ความเร็วในการส่งข้อมูล (ค่าเริ่มต้น = 100kHz)

หากไม่มีการกำหนดค่าในพารามิเตอร์ sda และ scl โปรแกรมจะใช้ขาตาม Pinout ซึ่ง ESP32 จะใช้ขา GPIO22 เป็นขา SCL และขา GPIO21 เป็นขา SDA

[![i2c.png](https://i.postimg.cc/153v1J7X/i2c.png)](https://postimg.cc/7bj3gMkr)

### 2.Library SPI.h
เป็นไลบารี่ที่มีการอ้างอิงถึงรีจิสเตอร์และการเชื่อมต่อสายที่ไม่ได้ระบุขาโดยตรง ซึ่ง SPI เป็นบัสสื่อสารอีกตัวหนึ่ง มีความสามารถในการเชื่อมต่ออุปกรณ์หลาย ๆ ตัวเข้าด้วยกันโดยใช้สายเส้นเดียวกัน การทำงานจะใช้สายสัญญาณ 2 เส้นในการรับ-ส่งข้อมูล และมีขาควบคุมการรับ-ส่งข้อมูล การใช้งานจะแบ่งเป็นตัวแม่ (Master) ซึ่งเป็นไมโครคอนโทรลเลอร์ และตัวลูก (Slave) คืออุปกรณ์ที่นำมาต่อเพื่อสื่อสารด้วย
การสื่อสารผ่านบัส SPI มีสายสัญญาณทั้งหมด 4 เส้น คือ
* MOSI = สายที่ใช้ส่งสัญญาณจากตัวแม่ไปยังตัวลูก
* MISO = สายที่ช้รับสัญญาณจากตัวลูก
* SCK = เป็นสายควบคุมจังหวะการรับ–ส่งข้อมูล
* CS = เป็นสายใช้ควบคุมอุปกรณ์ที่ต้องการจะคุยด้วย

### 3.Library OneWire.h
เป็นไลบารี่ที่บรรจุ Source Code คำสั่งสำหรับใช้ติดต่อสื่อสารกับอุปกรณ์จำพวก 1-Wire ไว้ ซึ่ง 1-Wire เป็นการสื่อสารแบบบัสเดี่ยว จุดเด่นคือใช้สายสัญญาณเพียงเส้นเดียวแต่สามารถสื่อสารแบบ 2ทิศทางได้
[![1-wire.png](https://i.postimg.cc/HxPMZdMH/1-wire.png)](https://postimg.cc/YGYjjc8y)

### 4.Library DallasTemperature.h
### 5.Library Adafruit_Sensor.h
### 6.Library Adafruit_BME280.h
### 7.Library Adafruit_GFX.h
### 8.Library Adafruit_SSD1306.h
### 9.Library Microgear.h
### 10.Library TridentTD_LineNotify.h
TridentTD_LineNotify เป็นไลบรารี่สำหรับส่งเตือนเข้า Line Notify โดยสามารถใช้ได้กับ ESP8266 และ ESP32
สามารถส่งได้ทั้ง ข้อความ สติ๊กเกอร์ และ รูปภาพด้วย URL ได้
ความสามารถในการส่ง หากส่งไม่สำเร็จจะพยายามส่งให้ใหม่อัตโนมัติ 3 ครั้ง

`LINE.setToken(.....) //กำหนด Token`

`LINE.notify(.....) //คำสั่งส่งข้อความ`
### 11.Library Ultrasonic.h
เป็นไลบารี่ที่บรรจุ Source Code คำสั่งสำหรับควบคุม Ultrasonic HC-SR04 โดยมีคำสั่งที่ใช้ดังนี้

`Ultrasonic ultrasonic(12,13); //กำหนดตัวแปร และกำหนดค่าพารามิเตอร์ Trig และ Echo ตามลำดับ`

`ultrasonic.read() //ฟังก์ชันในการอ่านค่า หน่วยเป็น CM`

`ultrasonic.read(CM) //ฟังก์ชันในการอ่านค่า หน่วยเป็น CM`

`ultrasonic.read(INC) //ฟังก์ชันในการอ่านค่า หน่วยเป็น inches`

[![71bn1j4-Kz-VL-SX425.jpg](https://i.postimg.cc/tRv51dBH/71bn1j4-Kz-VL-SX425.jpg)](https://postimg.cc/yW99tRqf)

### 12.Library time.h
### 13.Library EEPROM.h
### 14.Library BH1750.h
ไลบารี่นี้ เป็นไลบารี่ที่เก็บคำสั่งในการใช้งานของ BH1750 เอาไว้ โดยมีคำสั่งที่ใช้ดังนี้

`#include <BH1750.h> //อ้างอิง Library`

`BH1750 lightmeter; //กำหนดตัวแปร`

`lightmeter.begin() //ทำการ Set up BH1750`

`lightmeter.readLightLevel() //อ่านค่าแสงโดยค่าที่ได้เป็นค่า lux`

ในการใช้ไลบารี่นี้ จำเป็นจะต้องใช้ไลบารี่ Wire.h ด้วย เพราะเป็นการเชื่อมต่อแบบ I2C โดยมีคำสั่งที่ใช้ดังนี้

`#include <Wire.h> //อ้างอิงถึง Library`

`Wire.begin() //กำหนดขา SDA SCL ถ้าไม่กำหนดค่าอะไรเลย SDA,SCL จะใช้ขาของ Pinout`

[![BH17050.jpg](https://i.postimg.cc/ryDhNY0p/BH17050.jpg)](https://postimg.cc/NLw7gDxh)

