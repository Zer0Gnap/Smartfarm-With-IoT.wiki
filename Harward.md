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
