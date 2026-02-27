
### **ผังขา (Pin Map) ของบอร์ดไมโครคอนโทรลเลอร์ Wi-Fi LoRa 32 โดยแสดง**

<img width="1000" height="660" alt="image" src="https://github.com/user-attachments/assets/b2329bac-8eb4-4a00-935e-9f03c84f56c7" />


## ** ด้านซ้ายและขวาของบอร์ดมี Header สองฝั่ง คือ Header J3 (ซ้าย) และ Header J2 (ขวา)**

คำอธิบายสัญลักษณ์สี (Legend มุมขวาบน)

## ** ภาพมีกรอบอธิบายสีเพื่อบอกชนิดของขา:**

> 🔴 Power : ขาไฟ (3V3, 5V, Vext)

> ⚫ GND : กราวด์

> 🟣 GPIO : ขาอินพุต/เอาต์พุตทั่วไป

> 🟢 ADC / DAC : ขาอ่านสัญญาณอนาล็อก

> 🔵 Serial / SPI / I2C : ขาสื่อสาร

> ⚪ Other / Connected : ขาที่เชื่อมต่อวงจรภายใน

> 🟡 ลูกศรขึ้นลง : ขาที่มี Pull-up / Pull-down

## ส่วนกลาง: ตัวบอร์ด

> เป็นบอร์ด Wi-Fi LoRa 32

> ด้านบนมี เสาอากาศ LoRa

> ตรงกลางมี จอ OLED ขนาดเล็ก

> ด้านล่างมีพอร์ต USB

> ชิปหลักเป็นตระกูล ESP32

> มีชิป CP2102 สำหรับ USB-to-Serial

## **ด้านซ้าย: Header J3**

> เรียงขาจาก ล่างขึ้นบน (Pin 1 → 18)

> กลุ่มไฟและกราวด์

> Pin 1 : GND

> Pin 2–3 : 3V3 (ไฟ 3.3V)

> GPIO และ ADC

> GPIO1 – GPIO7

> หลายขาเป็น ADC1_CH0 ถึง ADC1_CH6

> รองรับ Touch Sensor (TOUCH0–TOUCH5)

> มีขา VBAT Read สำหรับอ่านแรงดันแบตเตอรี่

> SPI ภายใน

> GPIO37–GPIO46

> ทำหน้าที่เป็น

> FSPIWP

> SPIDQS

> FSPIQ

> SPIDS

> กลุ่มนี้เกี่ยวข้องกับ Flash / PSRAM

# **ฝั่ง J3 เน้นไปที่ ADC, Touch, และ SPI ภายใน**

## ด้านขวา: Header J2

> เรียงขาจาก ล่างขึ้นบน (Pin 1 → 18)

> กลุ่มไฟ

> Pin 1 : GND

> Pin 2 : 5V

> Pin 3–4 : Vext (ไฟเลี้ยงอุปกรณ์ภายนอก)

> Serial / USB

> U0RXD / U0TXD (Serial หลัก)

> เชื่อมกับ CP2102_RX / CP2102_TX

> ใช้สำหรับ Upload โปรแกรมและ Debug

> GPIO และ SPI

> GPIO0, GPIO33–GPIO48

> มีขา SPIIO4 – SPIIO7

> FSPIHD / FSPICS0 / FSPID / FSPICLK

## ปุ่มและสัญญาณพิเศษ

> RST_SW (ปุ่มรีเซต)

> USER_SW (ปุ่มผู้ใช้)

> LED_Write

> Vext Ctrl (ควบคุมไฟ Vext)

กล่องย่อยด้านขวา: โมดูลเฉพาะ
🟩 LoRa

## แสดงการเชื่อมต่อโมดูล LoRa ภายใน

> GPIO8 → LoRa_NSS

> GPIO9 → LoRa_SCK

> GPIO10 → LoRa_MOSI

> GPIO11 → LoRa_MISO

> GPIO12 → LoRa_RST

> GPIO13 → LoRa_BUSY

> GPIO14 → DIO1

ใช้ SPI + ขาควบคุมเฉพาะของ LoRa

🟩 OLED

## การเชื่อมต่อจอ OLED บนบอร์ด

> GPIO17 → OLED_SDA

> GPIO18 → OLED_SCL

> ใช้ I2C