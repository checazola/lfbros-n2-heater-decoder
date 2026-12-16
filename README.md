# LF Bros N2 Diesel Heater Decoder

An ESP32-S3 that listens to the single-wire bus between an **LF Bros N2 diesel heater's LCD panel and its controller**, decodes every message, and turns it into **Home Assistant** sensors through ESPHome: status, error codes, setpoint, operating mode and power level, fan speed, fuel pump rate, fuel consumption, glow plug, flame and more.

It is **listen-only**: the board has no transmit line on the heater bus, so it cannot interfere with the heater. The stock panel stays installed and keeps full control. Optional 433 MHz RF control can be added by replaying the heater's own remote (see [RF control](#rf-control-optional)).

The full protocol, decoded from live captures, is documented in **[docs/protocol.md](docs/protocol.md)**.

---

## What you get in Home Assistant

| Entity | Meaning |
|---|---|
| **Heater Status** | Off / Priming / Starting / Running / Cooling down / Error Ex |
| **Heater Error** | None, or e.g. "E1 - Starting failure" |
| **Heater Mode** | Variable frequency / Power |
| **Heater Setpoint** | Setpoint the panel sends (Variable Frequency mode) |
| **Power Target / Power Level** | Power-mode fan target in RPM, and the level shown on the screen (e.g. 4.7) |
| **Panel Temperature** | Temperature measured by the panel |
| **Heater On, Glow Plug, Fuel Pump, Fan, Flame** | Status bits from the controller |
| **Fuel Pump Rate** | Pump frequency, Hz |
| **Fan Speed** | Fan RPM |
| **Supply Voltage** | Battery/PSU voltage (the panel only asks for it during startup) |
| **Fuel Consumption / Fuel Used** | Estimated L/h and total liters (pump Hz × ~0.022 ml per stroke) |
| **Run Time** | Controller's total run time counter |
| **Run State Code, Status Bits, Other Registers, Panel Command, packet counters** | Diagnostics for further decoding |
| **Raw Bus Logging** | Switch: logs every packet in hex |

Example Home Assistant automations and scripts are in [`homeassistant/`](homeassistant): CO-triggered shutoff with confirmation, error alerts, RF setpoint up/down, and an estimated fuel tank gauge.

---

## Hardware

| Part | Notes |
|---|---|
| **ESP32-S3 DevKitC-1** (or similar) | Any ESP32 with a free UART RX pin works; adjust the board in the YAML |
| **BSS138 bidirectional level shifter** (4-channel module) | The heater bus is 5 V, the ESP32 is 3.3 V. Only one channel is used |
| **Reliable 5 V USB power supply** | A weak supply caused random reboots in testing |
| Optional: **SYN115 433 MHz ASK transmitter** + 17.3 cm wire antenna | For RF control |
| Optional: protoboard and 3D-printed case | Case files in [`case/`](case) (base 96 × 60 × 36 mm with snap lid, sized for a 52 × 88.8 mm protoboard) |

## Wiring

### Heater bus tap (listen-only)

| Level shifter pin | Connects to |
|---|---|
| **LV** | ESP32 **3V3** |
| **HV** | ESP32 **5V / VBUS** |
| **GND** | ESP32 **GND** *and* the heater's ground wire (common ground) |
| **HV1** | Heater **data wire** between panel and controller, tapped, not cut |
| **LV1** | ESP32 **GPIO4** (UART RX) |

> **Warning:** never connect the heater's 12 V supply wire to the level shifter or the ESP32. Only the data wire and ground are tapped. Identify the wires with a meter or scope first: the data line idles at 5 V and shows 9600-baud serial bursts while the heater runs. The bus is silent when the heater is fully off.

### Optional 433 MHz transmitter

| SYN115 pin | ESP32-S3 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| DATA | GPIO5 |
| ANT | 17.3 cm straight wire |

SYN115 boards differ in pin order; go by the silkscreen.

---

## Software setup

1. Copy [`esphome/heater-decoder.yaml`](esphome/heater-decoder.yaml) into your ESPHome folder.
2. Copy [`esphome/secrets.example.yaml`](esphome/secrets.example.yaml) to `secrets.yaml` (or add the keys to your existing one) and fill in your Wi-Fi, API key and passwords.
3. Install it on the ESP32. The first install is over USB; later ones can be over Wi-Fi.
4. Home Assistant discovers the device. Start the heater and the sensors fill in within a few seconds.

How the parser works: a 10 ms interval reads the UART, syncs on a start byte (`A5` from the panel, `A0` from the controller), checks each packet's CRC-8/MAXIM, remembers which register the panel asked for, and decodes the controller's reply as that register. After 10 s with no valid packet it reports **Off**, because the panel stops talking when the heater is off.

---

## RF control (optional)

The decoder never writes to the heater bus. To switch the heater on/off and change the setpoint from Home Assistant, the decoder can replay the **heater's own 433 MHz remote** through a SYN115 transmitter, and the decoder's sensors then confirm that the command worked (for example, Heater Status changing to *Cooling down* after RF Off).

**No RF codes are included.** Each remote has its own codes, and you can keep using your remote as-is. To add HA control:

1. **Capture your remote's codes.** A **Flipper Zero** works well: Sub-GHz → Read RAW at 433.92 MHz, press each remote button, save. The `.sub` file's `RAW_Data` lines are the mark/space timings in µs that ESPHome needs. An RTL-SDR or an ESPHome `remote_receiver` with a 433 MHz receiver module also work.
2. Paste each code into the `code: [ ]` lists in the RF section at the end of the YAML, and uncomment that section.
3. Use the scripts in [`homeassistant/scripts.yaml`](homeassistant/scripts.yaml) for + / −.

Behavior found while testing:

- **+ / − need a double press.** The first press only wakes the panel; the second changes the setpoint. The scripts press twice, 1.2 s apart.
- The RF receiver is in the panel, so RF changes show up on the bus like panel button presses.
- RF On does nothing while the heater is already running, and the operating mode (Variable Frequency / Power) can only be changed at the panel.

---

## Protocol summary

Full details: **[docs/protocol.md](docs/protocol.md)**.

- One wire, 5 V, **9600 baud 8N1**, half-duplex. The panel is the master; the controller only answers.
- Packet: `[A5|A0] cmd 00 len data… CRC`, CRC-8/MAXIM over all previous bytes.
- The panel polls registers (`A5 30 00 01 <reg>`) and sends the setpoint (Variable Frequency mode) or a fan-speed target (Power mode) every ~2 s.
- Decoded registers include error code, run state, pump Hz, fan RPM, supply voltage, run time and status bits.

## Safety

- This project only **listens** to the heater bus. Writing to the bus is untested and could make the controller misbehave.
- The CO automation example is a convenience, **not a substitute for a certified CO alarm**. Install the heater according to its manual, with the exhaust outside.
- You work on your own heater at your own risk.

## Status / open items

- Registers `03` and `10` are not decoded yet.
- The fuel factor (~0.022 ml per pump stroke) comes from register `05`. One refill check matched within about 1% (2.43 L counted vs 2.4 L added); more fill-to-fill checks are welcome.
- Tested on one LF Bros N2. Other heaters that use the same panel and controller may work; reports are welcome.

---

## License

- **Code** (`esphome/`, `homeassistant/`): [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/)
- **Documentation and designs** (`docs/`, `case/`, this README): [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)

Free for personal and non-commercial use. **For commercial use or licensing, contact [checazola](https://github.com/checazola) on GitHub.**

Copyright © 2026 checazola (github.com/checazola). "LF Bros" is used only to describe compatibility; this project is not affiliated with or endorsed by the heater's manufacturer.
