# ESP_TX-
ESP32 Based Wireless RC Controller. nRF &amp; ESP-now 


### ESP32 DUAL-MODE TRANSMITTER v7.4


Project: ESP32 RC Transmitter Version: v7.4 Display: OLED 128×64 Wireless modes: NRF24L01 / ESP-NOW Receiver compatibility: Arduino Nano RX compatible packet format

### Main features

* Phone-like OLED interface

* Encoder-based menu navigation

* Dual joystick control

* 7-channel control support

* AUX switches

* Battery monitoring

* Model memory

* Stick calibration

* Servo configuration

* Channel monitoring

* System and device settings

### Required libraries

* RF24 by TMRh20

* Adafruit SSD1306

* Adafruit GFX

### Hardware pin mapping

| Component           | ESP32 GPIO |
| ------------------- | ---------- |
| Left Stick Y (CH1)  | 36         |
| Left Stick X (CH2)  | 39         |
| Right Stick Y (CH3) | 34         |
| Right Stick X (CH4) | 35         |
| Battery             | 32         |
| Potentiometer (CH7) | 33         |
| NRF CE              | 4          |
| NRF CSN             | 5          |
ठीक है। फिलहाल इसी जानकारी के आधार पर GitHub प्रोजेक्ट की शुरुआती documentation बनाएँगे। अभी कोड में कोई बदलाव नहीं करेंगे।

### ESP32 DUAL-MODE TRANSMITTER v7.4

![#diy #esp32 #nrf24l01 #electronics #iotproject #wirelesscontrol #rctransmitter #servomotors #opensourcehardware #makermovement #arduino #embeddedsystems #hardwaredesign #robotics… | Tushar N | 151 comments](https://images.openai.com/static-rsc-4/YUWxyz9Cg90QSs23JB1aQMYy7Y0WoLctXhMYwrlwCVEGa0TvxQusAHTeaYUZ4pvBcLpfxh_Np6BUByMs6kQCfZZ0a2E8BWcP2CNEu2VDL6CA-Vy9pCWvIylP7-coayXw6ppMMJ_LhcXrJYpYPuhVe-YVl2CZ0Lnat5SmyUyDhE-z49D5TIEW28C8Ft4a0jem?purpose=fullsize)

Project: ESP32 RC Transmitter Version: v7.4 Display: OLED 128×64 Wireless modes: NRF24L01 / ESP-NOW Receiver compatibility: Arduino Nano RX compatible packet format

### Main features

* Phone-like OLED interface

* Encoder-based menu navigation

* Dual joystick control

* 7-channel control support

* AUX switches

* Battery monitoring

* Model memory

* Stick calibration

* Servo configuration

* Channel monitoring

* System and device settings

### Required libraries

* RF24 by TMRh20

* Adafruit SSD1306

* Adafruit GFX

### Hardware pin mapping

| Component           | ESP32 GPIO |
| ------------------- | ---------- |
| Left Stick Y (CH1)  | 36         |
| Left Stick X (CH2)  | 39         |
| Right Stick Y (CH3) | 34         |
| Right Stick X (CH4) | 35         |
| Battery             | 32         |
| Potentiometer (CH7) | 33         |
| NRF CE              | 4          |
| NRF CSN             | 5          |
GND GND
VCC 3.3V
CE GPIO 4
CSN (CS) GPIO 5
SCK GPIO 18
MOSI GPIO 23
MISO GPIO 19
| OLED SDA            | 21         |
| OLED SCL            | 22         |
| Encoder A/B/SW      | 25/26/27   |
| AUX1 / AUX2         | 13/14      |
| Buzzer              | 17         |

### Control packet

| Channel | Value             |
| ------- | ----------------- |
| CH1–CH4 | 0–255, center 127 |
| CH5–CH6 | 0 or 1            |
| CH7     | 0–255             |


