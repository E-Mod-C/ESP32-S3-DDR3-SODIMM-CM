# ESP32-S3 DDR3 SO-DIMM Compute Module (`An EMod Creation`)

A compact, laptop-RAM form-factor (**204-pin DDR3 SO-DIMM**, `67.6 mm × 30 mm`, `1.0 mm` PCB thickness) compute module powered by the **ESP32-S3-WROOM-1**. Designed to slot into inexpensive off-the-shelf `204-pin DDR3 SO-DIMM` sockets on custom carrier or breakout boards, it integrates native USB-C programming, an **ATECC608B** hardware cryptographic secure element, onboard `3.3V` regulation, and cleanly broken-out power and GPIO rails along the edge connector.

> ⚠️ **Hardware Safety Notice:** This board uses the mechanical form factor of a **204-pin DDR3 SO-DIMM** (`1.0 mm` thickness) for custom modular carrier boards. **Do NOT insert this module into a live laptop or PC motherboard RAM slot**, as motherboard DIMM slots supply incompatible voltages (`1.5V`/`1.35V` `VDD`, `VTT`, `VREF`) that will permanently damage the ESP32-S3.

---

## ✨ Key Features

- **Microcontroller:** `ESP32-S3-WROOM-1` (Dual-core Xtensa LX7 @ 240 MHz, Wi-Fi 802.11 b/g/n + Bluetooth 5 LE)
- **Hardware Security:** `ATECC608B` Cryptographic Co-Processor over I²C (`SDA` / `SCL`) for hardware key storage and TLS authentication
- **Edge Interface:** Standard **204-pin DDR3 SO-DIMM** gold edge-finger interface (`67.6 mm × 30 mm`, `0.6 mm` pin pitch)
- **Power & USB:** Top-edge **USB-C** (`16-pin`) port for native USB-JTAG/Serial flashing and `5V` power input, stepped down via an onboard **`LD1117-3.3`** LDO regulator
- **User Controls & Status:** Dedicated tactile **`BOOT` (`GPIO0`)** and **`RST` (`EN`)** pushbuttons, onboard power/status LEDs, and labeled silkscreen test pads (`5v`, `3.3v`, `TX`, `RX`, `SDA`, `SCL`)

---

## 🔌 204-Pin DDR3 SO-DIMM Pinout (`Conn1A`: Pins `1–72`)

On the **204-pin DDR3 SO-DIMM** edge connector:
- **Odd Pins (`1, 3, 5 ... 71`)** are located on the **Front / Top Layer (`F.Cu`)** (component side).
- **Even Pins (`2, 4, 6 ... 72`)** are located on the **Back / Bottom Layer (`B.Cu`)**.
- **Pins `73–204` (`Conn1B` & `Conn1C`)** are left unconnected (`NC`) for carrier board mechanical stability and future expansion.

### Front Side — `F.Cu` Odd Pins (`1–53`)

| Pin | Net / Signal | Function / Notes |
| :--- | :--- | :--- |
| **1, 3, 5, 7, 9, 11, 13, 15, 17, 19** | `GND` | Main ground return bank (front side) |
| **21** | `GPIO4` | General Purpose I/O / ADC1_CH3 |
| **23** | `GPIO5` | General Purpose I/O / ADC1_CH4 |
| **25** | `GPIO6` | General Purpose I/O / ADC1_CH5 |
| **27** | `GPIO7` | General Purpose I/O / ADC1_CH6 |
| **29** | `GPIO15` | General Purpose I/O / XTAL_32K_P |
| **31** | `GPIO16` | General Purpose I/O / XTAL_32K_N |
| **33** | `GPIO17` | General Purpose I/O / ADC2_CH6 |
| **35** | `GPIO18` | General Purpose I/O / ADC2_CH7 |
| **37** | `GPIO8` | General Purpose I/O / ADC1_CH7 |
| **39** | `GPIO9` | General Purpose I/O / ADC1_CH8 |
| **41** | `GPIO10` | General Purpose I/O / SPI CS (`FSPICS0`) |
| **43** | `GPIO45` | General Purpose I/O *(Strapping pin — keep LOW/floating at boot)* |
| **45** | `GPIO46` | General Purpose I/O *(Strapping pin — keep LOW/floating at boot)* |
| **47** | `GPIO38` | General Purpose I/O |
| **49** | `GPIO39` | General Purpose I/O / MTCK |
| **51** | `+3.3V` (`LED 1 (3.3v)`) | Regulated `3.3V` power rail |
| **53** | `EN` | Chip Enable / Active-Low Hardware Reset |
| **55–71** *(Odd)* | `NC` | Unconnected (`No-Connect`) |

### Back Side — `B.Cu` Even Pins (`2–72`)

| Pin | Net / Signal | Function / Notes |
| :--- | :--- | :--- |
| **2–22** *(Even)* | `GND` | Main ground return bank (back side) |
| **24** | `NC` | Isolation gap between `GND` and `+5V` |
| **26** | `NC` | Isolation gap between `GND` and `+5V` |
| **28–40** *(Even)* | `+5V` | `5V` USB `VBUS` power rail |
| **42** | `NC` | Isolation gap between `+5V` and `+3.3V` |
| **44–70** *(Even)* | `+3.3V` | Regulated `3.3V` power rail bank |
| **72** | `NC` | End isolation pin |

---

## 🛠️ PCB Stackup & JLCPCB Fabrication Settings

This board is designed as a **4-layer PCB** (`855` routed segments, `0` unrouted connections) sized to standard **DDR3 SO-DIMM** mechanical specifications.

| Parameter | Recommended Setting | Notes |
| :--- | :--- | :--- |
| **Dimensions** | `67.6 mm × 30.0 mm` | Standard 204-pin DDR3 SO-DIMM outline with side latches & key notch |
| **Layers** | **4 Layers** | `F.Cu` (Signals + GND), `In1.Cu` (GND), `In2.Cu` (`+3.3V`), `B.Cu` (Signals + GND) |
| **PCB Thickness** | **`1.0 mm`** | Required mechanical thickness for 204-pin DDR3 SO-DIMM sockets |
| **Base Material** | `FR-4 TG135` | Standard fiberglass substrate |
| **Surface Finish** | `LeadFree HASL` *(or `ENIG`)* | `ENIG` offers flatter gold edge fingers; `LeadFree HASL` works well for prototypes |
| **Solder Mask / Silkscreen** | `Black` / `White` | Matte black solder mask with crisp white silkscreen & custom QR code |
| **RF Keep-Out** | Top-left antenna overhang | Copper pours and traces excluded beneath the `ESP32-S3-WROOM-1` PCB antenna |

---

## 📦 Bill of Materials (BOM)

| Designator | Component | Package / Footprint | Qty | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `U1` | `ESP32-S3-WROOM-1` | Module (`18 × 25.5 mm`) | 1 | Main Wi-Fi / BLE SoC module |
| `U2` | `LD1117-3.3` | `SOT-223` | 1 | `5V` to `3.3V` LDO voltage regulator |
| `U3` | `ATECC608B` | `SOIC-8` | 1 | Hardware cryptographic secure element (`I²C`) |
| `J1` | `USB_C_Receptacle_USB2.0` | `USB-C 16-Pin SMD` | 1 | Native USB-C data (`D+`/`D-`) & `5V` power |
| `Conn1` | `SODIMM_DDR3_EDGE` | `204-Pin Edge Card` | 1 | Mates with `204-pin DDR3 SO-DIMM` socket |
| `SW1, SW2` | Tactile Pushbutton | `SMD 2-Pin` | 2 | `BOOT` (`GPIO0`) and `RST` (`EN`) buttons |
| `R1–R11` | Resistors (`5.1kΩ`, `10kΩ`, `1kΩ`) | `0603` / `0805` SMD | 11 | USB-C `CC1/CC2` (`5.1kΩ`), `EN`/I²C pull-ups (`10kΩ`), LED resistors (`1kΩ`) |
| `C1–C6` | Decoupling Capacitors (`10µF`, `100nF`) | `0603` / `0805` SMD | 6 | Input/output regulator bulk & bypass filtering |
| `D1–D3` | Status LEDs | `0603` / `0805` SMD | 3 | Power (`3.3V`) and user status indicators |

---

## 🔥 Assembly & Carrier Board Notes

1. **Hotplate Reflow:** Apply low-temperature `Sn42/Bi58` (`138°C`) solder paste sparingly (4–5 tiny dots) on `U1`'s central ground pad (`Pad 41`) so excess solder does not lift the module's outer castellated pins.
2. **Matching Carrier Socket:** For your breakout motherboard, use any standard **204-pin DDR3 SO-DIMM receptacle** (e.g., `Conn_DDR3_Socket`) and mirror the exact `1–72` pin mapping above so `F.Cu` odd pins and `B.Cu` even pins align 1-to-1.
3. **Boot Strapping Pins (`GPIO45` & `GPIO46`):** Ensure external peripherals connected to Pins `43` and `45` do not drive them `HIGH` during power-on or reset.

---

*Designed in KiCad 9 • An EMod Creation*
