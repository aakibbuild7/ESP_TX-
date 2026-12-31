# ESP_TX-
ESP32 Based Wireless RC Controller. nRF &amp; ESP-now 


### ESP32 DUAL-MODE TRANSMITTER v7.4

## Project Preview

![ESP32 RC Transmitter](images/esp32-tx.jpg)

Project: ESP32 RC Transmitte
NRF24L01 / ESP-NOW Receiver compatibility: Arduino Nano RX compatible packet format

### Main features

* Phone-like OLED interface

* Encoder-based menu navigation

* 7-channel

* AUX switches (coustom)

* Battery monitoring v&%

* Model memory

* ato Stick calibration

* Servo configuration, angle,min/max,trim

* Channel monitoring bar

* System and device settings


### Required libraries

* RF24 by TMRh20

* Adafruit SSD1306

* Adafruit GFX

### Hardware pin mapping

|Component          | ESP32 GPIO |
------------------- | ---------- 
Left Stick Y (CH1)  | 36        
Left Stick X (CH2)  | 39        
Right Stick Y (CH3) | 34        
Right Stick X (CH4) | 35        
Battery             | 32        
Potentiometer (CH7)| 33        
NRF CE             | 4          
NRF CSN             | 5          
GND                 | GND
VCC                 | 3.3V
CE                  | 4
CSN (CS)            | 5
SCK                 | 18
MOSI                | 23
MISO                | 19
OLED SDA            | 21         
OLED SCL            | 22         
Encoder A/B/SW      | 25/26/27   
AUX1 / AUX2         | 13/14      
Buzzer              | 17         

### Control packet

| Channel | Value             |
| ------- | ----------------- |
| CH1–CH4 | 0–255, center 127 |
| CH5–CH6 | 0 or 1            |
| CH7     | 0–255             |


