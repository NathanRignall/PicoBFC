# PicoBFC v2 — JLCPCB assembly BOM

Prices and stock were pulled from JLCPCB's parts API on **2026-12-17**. They change daily, so re-check before ordering.
Machine-readable version: [`BOM.csv`](BOM.csv) (priced at the 5-board quantity tier).

## Summary

| | 5 boards | 10 boards |
|---|---|---|
| SMD parts cost per board (with ADXL375) | **$67.33** | **$63.54** |
| SMD parts cost per board (ADXL375 left off) | $47.19 | $44.33 |

Unique part types: **14 basic**, **3 preferred extended**, **24 extended**.

- **Basic** parts are always loaded on JLCPCB's machines, so there is no setup fee.
- **Extended** parts carry a per-order loading fee for each unique part (historically about $3 each, so roughly $72 per order here). Check the current fee on the order page.
- **Preferred extended** parts are exempt from that fee on Economic assembly.

The fee is per order, not per board, so it matters a lot for 5 boards and little for 50.
These figures don't include PCB fabrication, assembly labour, or through-hole parts.

### Biggest costs
1. **ICM-42688-P (C1850418), $22.54.** This is JLCPCB's TDK-branded listing, which is badly overpriced (normally about $5).
   A listing under the brand "TOKMAS" (**C54308212**, $2.82, 3.7k in stock) is about 8× cheaper, but its authenticity can't be verified.
   Other second IMUs: ICM-45686 (C22459454, $8.07, newer TDK part, no Rust crate yet) or ST LSM6DSV32X (C22461202, $3.41, ±32 g, same family as IMU1).
2. **ADXL375 (C662206), $20.14.** Only needed for rockets that exceed ±16 g. Keep the footprint and leave it unpopulated
   when you don't need it (JLCPCB lets you exclude individual parts per order).

## Sensors and their Rust drivers

| Role | Part | Bus | Rust crate |
|---|---|---|---|
| IMU 1 | ST LSM6DSV16X | SPI0 | `lsm6dsv16x-rs` (ST official) |
| IMU 2 | TDK ICM-42688-P | SPI0 | `icm426xx` |
| High-g accelerometer (optional) | ADI ADXL375 ±200 g | I2C0 (addr 0x53) | none, small custom driver |
| Magnetometer | ST LIS2MDL | I2C0 (addr 0x1E) | `lis2mdl-rs` (ST official) |
| Barometer | Bosch BMP581 | I2C0 (addr 0x46/0x47) | `bmp581` / `bmp5` (community) |

## RP2040 pin plan

All 30 RP2040 GPIOs are used on the current board. The plan below frees exactly the two pins needed:

| GPIO | v1 use | v2 use |
|---|---|---|
| 0–3 | SPI0 to data flash IC801 | **SPI0 shared**: data flash + IMU1 + IMU2 |
| 1 | FLASH_CS | FLASH_CS (unchanged) |
| 6 | I2C1_SDA (debug header J2001 pin 4 only) | **IMU1_CS** (10k pull-up) |
| 7 | I2C1_SCL (debug header J2001 pin 2 only) | **IMU2_CS** (10k pull-up) |
| 12/13 | I2C0: BMI160, BMM150, BMP384 | I2C0: ADXL375, LIS2MDL, BMP581 |
| all others | unchanged | unchanged |

Trade-offs:
- The debug header loses its I2C1 pins. UART0, SWD and power on it are unaffected.
- No GPIOs are left for sensor data-ready interrupts. Firmware reads the IMUs' FIFOs on a timer instead, which is a normal approach.
- On I2C at 400 kHz, the ADXL375 is practical up to about 800 Hz output rate.

**Alternative: RP2350B (C42415655, $1.27).** It has 48 GPIOs, which allows separate SPI buses and interrupt lines for every sensor. Its Cortex-M33 has a hardware FPU, which helps with sensor fusion. `embassy-rp` and `rp235x-hal` support it.
The cost is a bigger redesign: QFN-80 package, different power circuit (on-chip switching regulator with its own inductor).

## Full SMD BOM (5-board pricing)

| Refs | Qty | Part | LCSC | Library | Stock | Unit $ | Per board $ | Footprint change | Notes |
|---|---|---|---|---|---|---|---|---|---|
| U1 | 1 | RP2040 — RP2040 MCU | C2040 | Extended | 71,791 | 1.0799 | 1.08 | No | Keep |
| IC801 | 1 | W25Q128JVPIM — W25Q128JVPIM 16MB data flash (SPI0, now shared with IMUs) | C2441427 | Extended | 15,245 | 2.7615 | 2.76 | No | Swap (same part, new LCSC no.) |
| IC901 | 1 | W25Q128JVPIM — W25Q128JVPIM 16MB boot flash (QSPI) | C2441427 | Extended | 15,245 | 2.7615 | 2.76 | No | Swap (same part, new LCSC no.) |
| Y1701 | 1 | X322512MSB4SI — 12 MHz crystal 3225 | C9002 | Basic | 239,658 | 0.0934 | 0.09 | No | Swap; Re-check load caps C1701/C1702 vs crystal CL |
| C1701 C1702 | 2 | 0402CG270J500NT — 27pF 0402 C0G | C1557 | Extended (preferred) | 330,702 | 0.0018 | 0.00 | No | Swap |
| IMU1 (new) | 1 | LSM6DSV16XTR — ST LSM6DSV16X IMU, SPI0 | C5267406 | Extended | 11,240 | 2.8412 | 2.84 | Yes | New (replaces BMI160); Rust: lsm6dsv16x-rs (ST official) |
| IMU2 (new) | 1 | ICM-42688-P — TDK ICM-42688-P IMU, SPI0 | C1850418 | Extended | 4,078 | 22.5420 | 22.54 | Yes | New; Rust: icm426xx |
| ACC (new, optional) | 1 | ADXL375BCCZ-RL — ADI ADXL375 +/-200g accel, I2C0 | C662206 | Extended | 551 | 20.1399 | 20.14 | Yes | New - optional (can be left unpopulated); No maintained crate - small custom driver |
| MAG (new) | 1 | LIS2MDLTR — ST LIS2MDL magnetometer, I2C0 | C919695 | Extended | 2,877 | 5.4871 | 5.49 | Yes | New (replaces BMM150); Rust: lis2mdl-rs (ST official) |
| BARO (new) | 1 | BMP581 — Bosch BMP581 barometer, I2C0 | C5362283 | Extended | 18,135 | 2.1972 | 2.20 | Yes | New (replaces BMP384); Rust: bmp581 / bmp5 (community) |
| IC101 | 1 | AP62200WU-7 — AP62200WU-7 2A buck (batt -> 5V) | C1323282 | Extended | 11,904 | 0.1660 | 0.17 | No | Keep |
| L101 | 1 | FXL0530-4R7-M — 4.7uH 4.5A molded inductor 5.4x5.2 | C177246 | Extended | 523,219 | 0.1262 | 0.13 | Yes (smaller) | Swap |
| U201 | 1 | NCP1117ST33T3G — NCP1117 3.3V LDO SOT-223 | C26537 | Extended | 127,000 | 0.2012 | 0.20 | No | Keep |
| Q101 Q201 | 2 | AO3401A — AO3401A P-MOSFET SOT-23 | C15127 | Basic | 891,659 | 0.0788 | 0.16 | Q201 only (DFN2015 -> SOT-23) | Swap |
| D201 | 1 | B5819W SL — B5819W Schottky SOD-123 | C8598 | Basic | 1,614,733 | 0.0235 | 0.02 | No | Swap |
| F101 | 1 | MFU1206FF02000P100 — 2A fuse 1206 | C3161095 | Extended | 971 | 1.0149 | 1.01 | No | Keep |
| F401 F411 | 2 | 1206FA-4A — 4A fuse 1206 | C2937379 | Extended | 7,849 | 0.0435 | 0.09 | No | Swap |
| Q401 Q411 | 2 | RQ3E180AJTB — RQ3E180AJTB N-MOSFET HSMT-8 (pyro) | C5443915 | Extended | 2,854 | 0.3508 | 0.70 | No (same HSMT-8, check pinout) | Swap |
| IC1501 | 1 | DRV8220DSGR — DRV8220 motor driver | C3681269 | Extended | 4,364 | 0.6961 | 0.70 | No | Keep |
| LS2101 | 1 | PKMCS0909E4000-R1 — Buzzer 9x9 | C910763 | Extended | 177 | 0.8815 | 0.88 | No | Keep |
| D501 | 1 | XL-5050RGBC-2812B — WS2812B-compatible RGB LED 5050 4-pin | C2843785 | Extended | 278,129 | 0.0549 | 0.05 | Yes (6-pin -> 4-pin) | Swap |
| D111 | 1 | KT-0603R — LED 0603 red (3V3 indicator) | C2286 | Basic | 9,745,800 | 0.0076 | 0.01 | No | Swap (was blue; basic part) |
| D1601 | 1 | KT-0603R — LED 0603 red (battery indicator) | C2286 | Basic | 9,745,800 | 0.0076 | 0.01 | No | Swap |
| J301 | 1 | 10103594-0001LF — Micro-USB B | C428495 | Extended | 22,609 | 0.4375 | 0.44 | No | Keep |
| IC301 | 1 | DRTR5V0U4LP16-TP — DRTR5V0U4LP16 USB ESD | C55807728 | Extended | 107 | 0.1014 | 0.10 | No | Swap (same part, alt maker); Only ~100 in stock; fallback USBLC6-2SC6 C7519 (SOT-23-6, footprint change) |
| S101 | 1 | CL-SB-22B-12T — CL-SB-22B slide switch | C2921665 | Extended | 1,015 | 1.0067 | 1.01 | Check drawing | Swap |
| J1101 | 1 | 1040310811 — microSD socket 104031-0811 | C585350 | Extended | 35,538 | 0.6636 | 0.66 | No | Keep |
| J1401 | 1 | SM06B-GHS-TB(LF)(SN) — JST-GH 6-pin | C133065 | Extended | 32,284 | 0.2593 | 0.26 | No | Keep |
| J1402 | 1 | SM04B-GHS-TB(LF)(SN) — JST-GH 4-pin | C189895 | Extended | 32,528 | 0.3035 | 0.30 | No | Keep |
| 100nF x24 | 24 | CL05B104KB54PNC — 100nF 50V X7R 0402 (all decoupling incl. battery rail) | C307331 | Basic | 19,580,337 | 0.0085 | 0.20 | No | Swap; 22 existing - 6 old-sensor + 8 new-sensor |
| C3 C5 | 2 | CL05A105KA5NQNC — 1uF 25V 0402 | C52923 | Basic | 11,226,057 | 0.0046 | 0.01 | No | Swap |
| C12 C201 C202 | 3 | CL21A106KAYNNNE — 10uF 25V 0805 | C15850 | Basic | 5,137,206 | 0.0220 | 0.07 | No | Swap |
| C102 | 1 | CL31A106KBHNNNE — 10uF 50V 1206 (battery rail) | C13585 | Basic | 3,462,131 | 0.0633 | 0.06 | No | Swap |
| C104 C105 | 2 | CL31A226KAHNNNE — 22uF 25V 1206 | C12891 | Basic | 2,475,906 | 0.0734 | 0.15 | No | Swap |
| LIS2MDL C1 (new) | 1 | CL05B224KO5NNNC — 220nF 0402 (LIS2MDL set/reset cap) | C16772 | Basic | 558,342 | 0.0080 | 0.01 | n/a | New; Confirm value in LIS2MDL datasheet |
| R1 R2 | 2 | RC0402FR-0727R4L — 27.4R 0402 (USB series) | C274349 | Extended | 19,999 | 0.0011 | 0.00 | No | Keep |
| R101 R201 | 2 | 0402WGF1003TCE — 100k 0402 | C25741 | Basic | 12,719,466 | 0.0009 | 0.00 | No | Swap |
| R102 | 1 | 0402WGF5602TCE — 56k 0402 (buck feedback, 5.30V->5.28V) | C25796 | Extended (preferred) | 598,874 | 0.0010 | 0.00 | No | Swap |
| R103 R401 R411 +2 CS pull-ups | 5 | 0402WGF1002TCE — 10k 0402 | C25744 | Basic | 31,773,566 | 0.0009 | 0.00 | No | Swap; +2 new pull-ups on IMU chip-selects |
| R1201 R1202 | 2 | 0402WGF4701TCE — 4.7k 0402 (I2C pull-ups) | C25900 | Basic | 15,503,274 | 0.0012 | 0.00 | No | Swap |
| R402 R412 R701 R711 | 4 | 0402WGF3002TCE — 30k 0402 | C25776 | Extended | 4,957,320 | 0.0011 | 0.00 | No | Keep (cheaper equivalent) |
| R403 R413 R702 R712 | 4 | 0402WGF1503TCE — 150k 0402 | C25755 | Extended (preferred) | 635,509 | 0.0011 | 0.00 | No | Swap |
| R1601 R1611 R1701 R901 | 4 | 0402WGF1001TCE — 1k 0402 | C11702 | Basic | 22,093,861 | 0.0010 | 0.00 | No | Swap |

## Not assembled by JLCPCB (hand-solder or pay for through-hole assembly)

| Refs | Part |
|---|---|
| J101, J1501, J401, J411 | 2-pin 3.5 mm screw terminals |
| M601–M604 | 1×3 2.54 mm servo headers |
| J1801, J1901 | 1×2 2.54 mm headers |
| J2001 | 2×5 1.27 mm debug header |
| J901 | 1×2 1.0 mm header |

No part: JP601 (solder jumper), test points, mounting holes. R902 is DNF.

## Changes from v1 that need layout work
- **New footprints:** LSM6DSV16X, ICM-42688-P, ADXL375, LIS2MDL, BMP581 (all new sensors, different pinouts), Q201 (DFN2015 → SOT-23), D501 (6-pin WS2812 → 4-pin WS2812B-type), L101 (10×10 → 5.4×5.2 inductor).
- **Check against datasheet:** RQ3E180AJTB pinout vs RQ3E100BNTB (same HSMT-8 package); CL-SB-22B-12T vs -01T switch drawing; crystal load capacitance vs C1701/C1702; decoupling values for each new sensor (estimated here as 100 nF per supply pin, plus 220 nF on the LIS2MDL C1 pin).
- **Capacitor voltage:** all 100 nF parts are now 50 V (C307331), which covers the battery-rail caps C101, C103 and C1501. In v1, C385888 was a 16 V part, despite the schematic's 25 V part number.
- **Low stock:** IC301 (DRTR5V0U4LP16, C55807728) has about 100 in stock. The fallback is USBLC6-2SC6 (C7519, SOT-23-6, footprint change).
- **Optional extra savings:** NCP1117 → AMS1117-3.3 (C6186, basic, same SOT-223 pinout) saves one extended fee.
