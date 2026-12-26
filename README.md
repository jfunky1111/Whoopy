# Whoopy

1S ESP32 brushed micro quadcopter where the 97 x 97 mm PCB is both the flight controller and the structural frame.
<img width="755" height="557" alt="image" src="https://github.com/user-attachments/assets/49b25dd7-9c43-4291-b5dd-f792570ed3cd" />

## Why I Made This
Every previous drone I tried building ended up too heavy to get off the ground. By combining the flight controller and X-frame into a single 1.2 mm PCB and using 3D-printed 3-pin motor holders, Whoopy cuts out redundant frame weight while keeping all components easy to solder.

## Hardware Specs
- MCU: ESP32-PICO-MINI-02-N8R2 (Wi-Fi / ESP-NOW)
- IMU: MPU-6050 (I2C @ 0x68)
- Regulator: ME6211C33M5G-N (3.3V, 500mA LDO)
- Motor Drivers: 4x AO3400A MOSFETs + 4x B5819W Schottky diodes
- Motors & Props: 4x 8520 coreless brushed motors + 75 mm CW/CCW propellers
- PCB Frame: 2-layer FR-4, 97 x 97 mm, 1.2 mm thickness, 7.2 mm arm width, LeadFree HASL
- Firmware: Flix (okalachev/flix) via Arduino IDE

## Software
- I used [Flix](https://github.com/okalachev/flix/tree/master/flix) for this project. I changed about 50 lines of setup code to be tailored to my drone's pins and other things. I changed: IMU (imu.ino): Switched from SPI to I2C (imuBus = 1) for the MPU-6050 (imuModel = 3) on pins SDA = 21 and SCL = 22. Motors (motors.ino & config.h): Mapped the 4 PWM outputs to RL = 27, RR = 26, FR = 14, and FL = 13 using standard PWM (ledcAttach / ledcWrite) for the AO3400A MOSFETs. Receiver (flix.ino): Disabled external RC receiver pins (rcRxPin = -1) and enabled ESP-NOW wireless control (wifiMode = W_ESPNOW).

## Weight & Thrust
- PCB Frame: ~9.5 g
- 4x 3D-Printed Motor Holders: ~1.6 g
  See files [here](https://cad.onshape.com/documents/78351662392c4f43be341751/w/55d65e37b9497c4a8cd4cee6/e/c53a7361f1a4450fe89762aa?renderMode=0&uiState=6b2f2071af305d9394ed7fd5), or in this repo
- 4x 8520 Motors (5.0 g each): ~20.0 g
- 4x 75 mm Props: ~2.0 g
- SMD Electronics + Wires: ~3.0 g
- 1S 3.7V 500mAh LiPo: ~11.0 g
- Total All-Up Weight: ~47.1 g
- Max Combined Thrust: ~110 g - 130 g (~2.5:1 thrust-to-weight)
<img width="1049" height="403" alt="image" src="https://github.com/user-attachments/assets/2ee73ba8-dba7-48e0-a677-3bf3a43cfeec" />

## Pinout (ESP32-PICO-MINI-02-N8R2)
- IO21 (Pin 35): I2C SDA (4.7k pull-up to 3V3)
- IO22 (Pin 34): I2C SCL (4.7k pull-up to 3V3)
- IO13 (Pin 20): Motor 1 PWM (100R series + 10k pull-down)
- IO14 (Pin 18): Motor 2 PWM (100R series + 10k pull-down)
- IO26 (Pin 16): Motor 3 PWM (100R series + 10k pull-down)
- IO27 (Pin 17): Motor 4 PWM (100R series + 10k pull-down)
- TXD0 / RXD0 (Pins 31 / 30): External 3.3V UART programming pads
- IO0 (Pin 23): Boot mode pad (10k pull-up + solder jumper to GND)
<img width="1210" height="792" alt="image" src="https://github.com/user-attachments/assets/8cba22b0-c146-40af-83a2-946aa48bd7af" />

## How to Order
1. Upload the Gerber ZIP from whoopy/production to JLCPCB and order with **2 layers**, **1.2 mm thickness**, and **LeadFree HASL** surface finish.
2. Upload bom.csv (or add the Cxxxxx part numbers) to LCSC for the ESP32-PICO-MINI-02-N8R2, AO3400A MOSFETs, B5819W diodes, ME6211 LDO, and 0805 resistors/capacitors.
3. Order the Hobbypower 8520 motor + 75 mm propeller set, 1S 500mAh LiPo batteries, and (if needed) a GY-521 MPU-6050 breakout and 3.3V USB-to-TTL serial adapter from Amazon.
4. 3D-print 4 copies of the 3-pin motor holder from 3d/ in PLA or PETG.

## How to Solder
1. Apply solder paste to the QFN-24 MPU-6050 pads (harvested from a GY-521 breakout) and ESP32-PICO-MINI-02-N8R2 castellated pads, then reflow with a hot-air gun.
2. Hand-solder the ME6211 LDO, 4x AO3400A MOSFETs, 4x B5819W diodes (stripe/cathode toward VBAT), and all 0805 resistors and capacitors (C8 = 100nF on REGOUT, C9 = 2.2nF on CPOUT).
3. Press the 4x 3D-printed motor holders into the 3 mm holes at the arm tips, slide the 8520 motors into the 8.7 mm sleeves, feed the motor wires through the PCB holes, and solder them to the motor pads (+ to VBAT, - to M_NEG).
4. Solder the 1S LiPo battery pigtail to J1 (+ to VBAT, - to GND).

## How to Flash
1. Open flix/flix.ino in the Arduino IDE with the **esp32** board package (ESP32 Dev Module) and **FlixPeriph** library installed.
2. Connect a 3.3V USB-to-TTL adapter to the UART pads (3V3 -> 3V3, GND -> GND, TX -> RXD0, RX -> TXD0).
3. Bridge the BOOT (IO0 to GND) solder jumper with tweezers while powering on the board to enter bootloader mode.
4. Click **Upload** in Arduino IDE, remove the tweezers, and verify motor spin directions over Serial (mfl, mfr, mrl, mrr) with propellers removed.

## BOM
|part                                                                      |qty|unit_price|link                                                                                                    |
|--------------------------------------------------------------------------|---|----------|--------------------------------------------------------------------------------------------------------|
|Custom X-Frame PCB (97x97mm 2-Layer 1.2mm LeadFree HASL) - whoopy_Y22     |5  |1.06      |https://jlcpcb.com/                                                                                     |
|JLCPCB Shipping                                                           |1  |3.3       |https://jlcpcb.com/                                                                                     |
|ESP32-PICO-MINI-02-N8R2 Wi-Fi/BLE MCU Module (C2980306)                   |2  |5.65      |https://www.lcsc.com/product-detail/C2980306.html                                                       |
|ME6211C33M5G-N 3.3V 500mA LDO Regulator SOT-23-5 (C82942)                 |5  |0.08      |https://www.lcsc.com/product-detail/C82942.html                                                         |
|AO3400A N-Channel MOSFET 30V 5.7A SOT-23 (C20917)                         |15 |0.0788    |https://www.lcsc.com/product-detail/C20917.html                                                         |
|B5819W SL Schottky Flyback Diode 40V 1A SOD-123 (C8598)                   |20 |0.0239    |https://www.lcsc.com/product-detail/C8598.html                                                          |
|100uF 6.3V 0805 Ceramic Capacitor (C141660)                               |5  |0.394     |https://www.lcsc.com/product-detail/C141660.html                                                        |
|10uF 25V 0805 Ceramic Capacitor CL21A106KAYNNNE (C15850)                  |20 |0.0222    |https://www.lcsc.com/product-detail/C15850.html                                                         |
|1uF 50V 0805 Ceramic Capacitor CL21B105KBFNNNE (C28323)                   |10 |0.0182    |https://www.lcsc.com/product-detail/C28323.html                                                         |
|100nF 50V 0805 Ceramic Capacitor CC0805KRX7R9BB104 (C49678)               |20 |0.0135    |https://www.lcsc.com/product-detail/C49678.html                                                         |
|2.2nF 50V 0805 Ceramic Capacitor CC0805KRX7R9BB222 (C107146)              |100|0.0088    |https://www.lcsc.com/product-detail/C107146.html                                                        |
|10nF 50V 0805 Ceramic Capacitor CC0805KRX7R9BB103 (C83170)                |100|0.006     |https://www.lcsc.com/product-detail/C83170.html                                                         |
|10k Ohm 1% 0805 Resistor (C17414)                                         |100|0.004     |https://www.lcsc.com/product-detail/C17414.html                                                         |
|4.7k Ohm 1% 0805 Resistor (C17673)                                        |100|0.004     |https://www.lcsc.com/product-detail/C17673.html                                                         |
|100 Ohm 1% 0805 Resistor 0805W8F1000T5E (C17408)                          |100|0.004     |https://www.lcsc.com/product-detail/C17408.html                                                         |
|LCSC Global Direct Standard Line Shipping                                 |1  |9.13      |https://www.lcsc.com/                                                                                   |
|Hobbypower 8520 Coreless Brushed Motor Set + 75mm CW/CCW Propellers       |1  |11.98     |https://www.amazon.com/dp/B076M7G24G                                                                    |
|1S 25C 500MAH 11g batteries                                               |1  |16.99     |https://www.amazon.com/dp/B0DZ6TTT4P?niid=nl_cl_lst_a_1_0&ref_=nl_cl_lst_a_1_0&nrid=6SCA5HNG4ZGS9PX22RDP|
|MPU-6050 6-Axis Accel/Gyro Sensor (Harvested from existing breakout board)|1  |9.99      |https://www.amazon.com/GY-521-Accelerometer-Gyroscope-Converter-Interface/dp/B0HDTWF4XQ/                |
|USB to Serial adapter                                                     |1  |5.99      |https://www.amazon.com/FT232RL-Serial-Adapter-Module-Arduino/dp/B0FHP71BCQ                              |
|Amazon Shipping & Estimated Tax                                           |1  |2.80      |https://www.amazon.com/dp/B076M7G24G                                                                    |

