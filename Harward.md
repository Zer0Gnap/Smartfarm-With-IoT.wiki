# Hardware
### 1.Library Wire.h
ในการใช้งานการเชื่อมต่อแบบ I2C จะใช้งานผ่านไลบารี่ Wire.h เสมอ โดยเริ่มต้นจะต้องเรียกใช้ Wire.begin() เพื่อกำหนดขาของ SCL, SDA ซึ่งมีรูปแบบการใช้ดังนี้
> `void Wire.begin(int sda = -1, int scl = -1,long frequency = 100000);`
* int sda = หมายเลข GPIO ที่ต้องการจะใช้เป็นขา SDA (ค่าเริ่มต้น = -1)
* int scl = หมายเชข GPIO ที่ต้องการจะใช้เป็นขา SCL (ค่าเริ่มต้น = -1)
* long frequency = ความเร็วในการส่งข้อมูล (ค่าเริ่มต้น = 100kHz)

หากไม่มีการกำหนดค่าในพารามิเตอร์ sda และ scl โปรแกรมจะใช้ขขาตาม Pinout ซึ่ง ESP32 จะใช้ขา GPIO22 เป็นขา SCL และขา GPIO21 เป็นขา SDA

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
### 11.Library Ultrasonic.h
### 12.Library time.h
### 13.Library EEPROM.h
### 14.Library BH1750.h