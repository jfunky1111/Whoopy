# Whoopy

1S ESP32 brushed micro quadcopter where the 97 x 97 mm PCB is both the flight controller and the structural frame.
<img width="1473" height="831" alt="image" src="https://github.com/user-attachments/assets/ca7fd4d1-729d-4cab-9604-d1ec8d8818eb" />

## Hardware Specs
- MCU: ESP32-PICO-MINI-02-N8R2 (Wi-Fi / ESP-NOW)
- IMU: MPU-6050 (I2C @ 0x68)
- Regulator: ME6211C33M5G-N (3.3V, 500mA LDO)
- Motor Drivers: 4x AO3400A MOSFETs + 4x B5819W Schottky diodes
- Motors & Props: 4x 8520 coreless brushed motors + 75 mm CW/CCW propellers
- PCB Frame: 2-layer FR-4, 97 x 97 mm, 1.2 mm thickness, 7.2 mm arm width, LeadFree HASL
- Firmware: Flix (okalachev/flix) via Arduino IDE

## Weight & Thrust
- PCB Frame: ~9.5 g
- 4x 8520 Motors (5.0 g each): ~20.0 g
- 4x 75 mm Props: ~2.0 g
- SMD Electronics + Wires: ~3.0 g
- 1S 3.7V 500mAh LiPo: ~13.0 g
- Total All-Up Weight: ~47.5 g
- Max Combined Thrust: ~110 g - 130 g (~2.5:1 thrust-to-weight)

## Pinout (ESP32-PICO-MINI-02-N8R2)
- IO21 (Pin 35): I2C SDA (4.7k pull-up to 3V3)
- IO22 (Pin 34): I2C SCL (4.7k pull-up to 3V3)
- IO13 (Pin 20): Motor 1 PWM (100R series + 10k pull-down)
- IO14 (Pin 18): Motor 2 PWM (100R series + 10k pull-down)
- IO26 (Pin 16): Motor 3 PWM (100R series + 10k pull-down)
- IO27 (Pin 17): Motor 4 PWM (100R series + 10k pull-down)
- TXD0 / RXD0 (Pins 31 / 30): External 3.3V UART programming pads
- IO0 (Pin 23): Boot mode pad (10k pull-up + solder jumper to GND)
<img width="1466" height="896" alt="image" src="https://github.com/user-attachments/assets/1c742759-8853-4a42-95f1-012c121ebc6b" />

## BOM
- 5x Custom X-Frame PCBs (JLCPCB, 1.2 mm LeadFree HASL): $8.60 (incl. shipping)
- SMD Components (LCSC, ESP32-PICO-MINI-02-N8R2 + passives/MOSFETs/diodes/LDO): $25.54 (incl. shipping)
- Hobbypower 8520 Motors + 75 mm Props (Amazon ASIN B076M7G24G): ~$14.00
- MPU-6050 IMU: $0.00 (harvested from existing breakout board)
- Total: ~$48.14
