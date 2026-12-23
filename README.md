# Whoopy — Ultra-Light 1S ESP32 Micro Quadcopter

An all-in-one (AIO) brushed quadcopter where the **97 × 97 mm PCB is both the flight controller and the structural X-frame**, built for the [Hack Club Throttle](https://hackclub.com) grant.

---

## Hardware & Frame Specifications

| Parameter | Specification |
| :--- | :--- |
| **MCU** | `ESP32-PICO-MINI-02-N8R2` (Dual-core 240 MHz, Wi-Fi / ESP-NOW) |
| **IMU** | `MPU-6050` (6-axis Gyro + Accelerometer over I2C @ `0x68`) |
| **Voltage Regulator** | `ME6211C33M5G-N` (3.3V, 500mA LDO) |
| **Motor Drivers** | 4× `AO3400A` N-Channel MOSFETs + 4× `B5819W` Schottky flyback diodes |
| **Motors & Propellers** | 4× `8520` (8.5 × 20 mm, 53,000 RPM @ 5V, 1 mm shaft) + `75 mm` CW/CCW props |
| **PCB Frame** | 2-layer FR-4, `97 × 97 mm` outer footprint, `1.2 mm` thickness, `7.2 mm` arm width, LeadFree HASL |
| **Firmware** | [Flix (`okalachev/flix`)](https://github.com) — Arduino IDE compatible, ESP-NOW RC control |

---

## Weight & Thrust Budget

| Component | Qty | Est. Weight |
| :--- | :---: | :---: |
| Custom 1.2 mm FR-4 X-Frame PCB | 1 | ~9.5 g |
| `8520` Brushed Coreless Motors (`5.0 g` each) | 4 | ~20.0 g |
| `75 mm` Nylon Propellers (2× CW, 2× CCW) | 4 | ~2.0 g |
| Onboard SMD Electronics + Wires | 1 set | ~3.0 g |
| 1S 3.7V 500mAh 35C+ LiPo Battery | 1 | ~13.0 g |
| **Total All-Up Weight (AUW)** | — | **~47.5 g** |
| **Max Combined Thrust (4× 8520 @ 75mm)** | — | **~110 g – 130 g** |
| **Thrust-to-Weight Ratio** | — | **~2.3 : 1 – 2.7 : 1** |

---

## GPIO Pinout (`ESP32-PICO-MINI-02-N8R2`)

| Function | ESP32 Pin | Pin # | Notes |
| :--- | :---: | :---: | :--- |
| **I2C SDA** | `IO21` | `35` | `MPU-6050` SDA (`4.7kΩ` pull-up to `3V3`) |
| **I2C SCL** | `IO22` | `34` | `MPU-6050` SCL (`4.7kΩ` pull-up to `3V3`) |
| **Motor 1 PWM** | `IO13` | `20` | `100Ω` series + `10kΩ` pull-down to `AO3400A` Gate |
| **Motor 2 PWM** | `IO14` | `18` | `100Ω` series + `10kΩ` pull-down to `AO3400A` Gate |
| **Motor 3 PWM** | `IO26` | `16` | `100Ω` series + `10kΩ` pull-down to `AO3400A` Gate |
| **Motor 4 PWM** | `IO27` | `17` | `100Ω` series + `10kΩ` pull-down to `AO3400A` Gate |
| **UART Flash TX / RX** | `TXD0` / `RXD0` | `31` / `30` | External 3.3V USB-to-TTL programming pads |
| **Boot Mode** | `IO0` | `23` | `10kΩ` pull-up + touch-to-short solder jumper to `GND` |

---

## Bill of Materials (BOM)

| Item | Part / LCSC # | Qty | Vendor | Cost |
| :--- | :--- | :---: | :--- | :---: |
| Custom X-Frame PCBs (`1.2 mm`, LeadFree HASL) | `whoopy_Y22` | 5 | [JLCPCB](https://jlcpcb.com) | \$8.60 *(incl. shipping)* |
| SMD Components (`ESP32-PICO-MINI-02-N8R2`, `AO3400A`, `B5819W`, `ME6211`, `0805` passives) | [LCSC BOM CSV](./bom/lcsc_bom.csv) | 1 lot | [LCSC](https://www.lcsc.com/) | \$25.54 *(incl. shipping)* |
| `8520` Brushed Motors + `75 mm` Propellers | `ASIN: B076M7G24G` | 1 set | [Amazon](https://amazon.com) | ~\$14.00 |
| 6-Axis IMU (`MPU-6050`) | Harvested from GY-521 breakout | 1 | On-hand | \$0.00 |
| **Total Build Cost** | — | — | — | **~\$48.14** |

---

