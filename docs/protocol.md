# LF Bros N2 Diesel Heater – Panel ↔ Controller Communication Protocol

Decoded December 2026 from live captures with the Heater Decoder (ESP32-S3, listen-only). Values marked *(inferred)* are interpretations that fit all captured data but are not confirmed by documentation.

## 1. Physical layer

| Item | Value |
|---|---|
| Wiring | One data wire shared by the panel and the controller, plus ground |
| Voltage | 5 V logic, idle high |
| Serial format | 9600 baud, 8 data bits, no parity, 1 stop bit (8N1); bit time ≈ 104 µs |
| Direction | Half-duplex, master/slave |
| Master | The LCD panel. The controller only transmits to answer a panel request |
| Activity | Continuous polling while the heater is starting, running or cooling down (one full register cycle every ≈ 0.3–0.5 s). When the heater is fully off the panel sleeps and the bus is silent |

## 2. Packet format

Every packet, in both directions, has the same structure:

| Byte | Field | Description |
|---|---|---|
| 0 | Start | A5 = sent by the panel, A0 = sent by the controller |
| 1 | Command | Panel: 01, 20 or 30. Controller replies: always 00 |
| 2 | Reserved | Always 00 |
| 3 | Length | Number of data bytes that follow (n) |
| 4 … 3+n | Data | n bytes |
| 4+n | CRC | CRC-8/MAXIM over bytes 0 … 3+n |

Total packet length = 5 + n bytes.

### Check byte (CRC-8/MAXIM, Dallas 1-Wire)

| Parameter | Value |
|---|---|
| Polynomial | 0x31 (reflected form 0x8C) |
| Initial value | 0x00 |
| Input / output reflected | Yes / Yes |
| Final XOR | 0x00 |
| Covers | Every byte before the CRC, starting with the start byte |

Verified against more than 4,000 captured packets with no failures.

Reference implementation (C):

```c
uint8_t crc8_maxim(const uint8_t *p, size_t n) {
  uint8_t crc = 0;
  for (size_t i = 0; i < n; i++) {
    uint8_t x = p[i];
    for (int b = 0; b < 8; b++) {
      uint8_t mix = (crc ^ x) & 0x01;
      crc >>= 1;
      if (mix) crc ^= 0x8C;
      x >>= 1;
    }
  }
  return crc;
}
```

### Number formats

Multi-byte values are little-endian. 4-byte values are either an IEEE-754 single-precision float or an unsigned 32-bit integer, depending on the register (see section 4).

## 3. Panel → controller commands

| Packet (CRC not shown) | Meaning | When it is sent |
|---|---|---|
| A5 30 00 01 rr | Read register rr. The controller answers with A0 00 00 n value | Continuously, cycling through the registers |
| A5 01 00 05 00 ff ff ff ff | Setpoint, °C, as a float | About every 2 s, Variable Frequency mode only |
| A5 01 00 05 01 ff ff ff ff | Power target: fan speed in RPM, as a float. The screen shows it ÷ 1000 (4,700 RPM = "4.7") | About every 2 s, Power mode only |
| A5 20 00 05 00 ff ff ff ff | Panel's own temperature reading, °C, as a float | About every 2 s |
| A5 01 00 02 02 00 | Start mode: normal start | Just before ON |
| A5 01 00 02 02 01 | Start mode: priming (fast fuel fill) | Just before ON |
| A5 01 00 02 03 01 | Power ON | Once when the heater is switched on |
| A5 01 00 02 03 00 | Power OFF | About every 2 s for the whole cool-down |

Notes:

- Command 01 carries "settings": the first data byte selects the item (00 = setpoint, 01 = power-mode fan target, 02 = start mode, 03 = power on/off).
- The panel sends the resulting setpoint value, not button presses. A single button press on the panel or RF remote only wakes the display; a second press changes the setpoint, which appears on the bus within about 2 s.
- Example setpoints: 00 00 C8 41 = 25.0 °C, 00 00 F0 41 = 30.0 °C, 00 00 0C 42 = 35.0 °C.

### Operating mode (Variable Frequency vs Power)

There is no separate mode command. The panel shows the mode by which setting it repeats every 2 s:

- **Variable Frequency mode:** item 00, the setpoint in °C. The controller adjusts its output to hold the temperature.
- **Power mode:** item 01, a target fan speed in RPM. The screen shows the value ÷ 1000, and each level step is 100 RPM (4.7 / 4.8 / 4.9 = 4,700 / 4,800 / 4,900 RPM).
- When the mode is switched, one item stops and the other starts within about 2 s. Nothing else is sent, and the run state, status bits and registers do not change.
- The controller moves the fan and pump toward the target over 1–3 minutes, but limits it to roughly **1,950 RPM (pump ≈ 2.1 Hz) at the bottom** and **≈ 4,850 RPM (pump ≈ 4.6 Hz) at the top**. Levels above about 4.9 run the same as full power, and the fan settles near, not exactly on, the target.
- The RF remote's On button sends nothing on the bus while the heater runs, so the mode can only be changed from the panel.

Power target examples: 00 E0 92 45 = 4,700 RPM, 00 00 96 45 = 4,800 RPM, 00 20 99 45 = 4,900 RPM.

## 4. Controller registers (replies to A5 30 rr)

Reply format: A0 00 00 n value CRC, where n is 1 or 4.

| Reg | Size | Type | Meaning | Values observed |
|---|---|---|---|---|
| 01 | 4 | — | Constant; probably an ID or configuration word | CB 47 02 FF |
| 03 | 4 | float? | Unknown, read rarely. Not affected by the power level | 00 C0 8F 45 (4,600) |
| 05 | 4 | float | Fuel pump dose per stroke, ml *(inferred; one refill check matched within about 1%)* | 0.022 |
| 09 | 4 | uint32 | Total run time, seconds. Pauses while off; does not reset at each start | 0 → thousands |
| 0B | 1 | uint8 | Error code. FF = no error, otherwise the E-number (01 = E1) | FF, 01 |
| 0C | 4 | uint32 | Run state (see section 6) | 1–13, 23, 24 |
| 0F | 4 | float | Fuel pump frequency, Hz | 0, 1.8 → 4.8, up to 6.4 |
| 10 | 4 | uint32 | Unknown counter. Climbs during long runs; read only occasionally | 00000000, E6460000, 96510000 … |
| 23 | 4 | uint32 | Constant | 0 |
| 24 | 4 | float | Supply voltage, V. Only read during startup | 11.4 – 13.1 |
| 26 | 4 | float | Fan speed, RPM | ≈130 → ≈5,200 |
| 50 | 1 | uint8 | Status bits (see section 5) | 25, 27, 2F, 2E, 0C, 0D, 05, 04, 00 |

Polling behavior:

- In normal operation the panel cycles 0B, 10 (occasionally), 0C, 01, 0F, 05, 26, 09, 23, 50 and 24 (startup only).
- After an error (0B ≠ FF) the panel polls only register 0B.

## 5. Status bits (register 50)

| Bit | Mask | Meaning |
|---|---|---|
| 0 | 0x01 | Glow plug on |
| 1 | 0x02 | Fuel pump on |
| 2 | 0x04 | Fan on |
| 3 | 0x08 | Flame detected / heat exchanger hot |
| 5 | 0x20 | Run requested (set from ON until OFF) |

Examples: 25 = start, glow plug and fan; 2F = ignition (glow, pump, fan, flame); 2E = running; 0D = cool-down with glow-plug burn-off; 04 = fan-only cool-down; 00 = fully off.

## 6. Run states (register 0C)

| State | Meaning |
|---|---|
| 1 | Off / standby |
| 2 | Start requested |
| 3 | Restart after a failed ignition attempt |
| 5 – 7 | Glow plug pre-heat with slow fan; pump starts at 7 |
| 8 | Ignition; flame detected |
| 9 – 11 | Warm-up, pump and fan ramping up |
| 13 | Running (also held during cool-down; use the status bits to tell them apart) |
| 23 | Priming start: glow plug pre-heat |
| 24 | Priming start: fast fuel fill (pump ≈ 6 Hz for ≈ 34 s) |

## 7. Error codes (register 0B)

| Value | Code | Meaning |
|---|---|---|
| FF | — | No error |
| 00 | E0 | Motherboard failure |
| 01 | E1 | Starting failure (confirmed by running out of fuel) |
| 02 | E2 | Flame went out |
| 03 | E3 | Abnormal voltage |
| 04 | E4 | Premature ignition |
| 06 | E6 | Motherboard sensor failure |
| 07 | E7 | Fuel pump failure |
| 08 | E8 | Fan motor failure |
| 09 | E9 | Glow plug failure |
| 0A | E10 | Body overtemperature |
| 0B | E11 | Sensor failure |
| 0C | E12 | Glow plug open circuit |

Only E1 (value 01) has been observed; the other values assume the register holds the plain E-number, as E1 does.

## 8. Example packets

| Packet | Decoded |
|---|---|
| A5 30 00 01 26 93 | Panel requests register 26 (fan speed) |
| A0 00 00 04 77 BA 04 43 42 | Reply: float 0x4304BA77 = 132.7 RPM |
| A5 30 00 01 0B 4D | Panel requests register 0B (error) |
| A0 00 00 01 FF C2 | Reply: FF = no error |
| A5 01 00 05 00 00 00 F0 41 EF | Setpoint = 30.0 °C |
| A5 01 00 05 01 00 E0 92 45 4F | Power mode target = 4,700 RPM (screen "4.7") |
| A5 20 00 05 00 00 00 50 41 EA | Panel temperature = 13.0 °C |
| A5 01 00 02 02 00 A4 | Start mode: normal |
| A5 01 00 02 03 01 3E | Power ON |
| A5 01 00 02 03 00 60 | Power OFF |
| A5 01 00 02 02 01 FA | Start mode: priming |

## 9. Captured sequences

**Normal start:** 02 00, then 03 01 → state 2 → 5–7 (glow plug, fan ≈ 350 RPM, voltage sags to ≈ 11.6 V) → 8 (pump 1.8 Hz, flame) → 9–11 (pump to ≈ 4.6 Hz, fan to ≈ 5,000 RPM) → 13 Running. About 3–5 minutes.

**Shutdown:** 03 00 repeated every ≈ 2 s → pump off immediately → glow-plug burn-off → flame bit clears after ≈ 45 s → fan stops after ≈ 4½ minutes → status 00, state 1 → panel goes silent.

**Priming start:** 02 01, then 03 01 → state 23 (glow pre-heat, pump off, ≈ 1 min) → state 24 (pump 6.0 Hz, ≈ 34 s) → flame → state 8 → normal warm-up.

**Out of fuel:** pump rises from 4.7 to 6.4 Hz trying to hold the flame → flame lost → controller restarts twice by itself (state 3 → 5 … 10) → register 0B changes FF → 01 (E1) → panel then polls only 0B.

**Power mode:** running in Variable Frequency mode at 20 °C → switched to Power: setpoint packets stop and item-01 packets start at the same rate, first value 4,700 RPM → level changes are sent within about 2 s of the button press → switched back: RPM packets stop and setpoint packets resume. Step test: 5.0 → 1.4 took the fan from ≈ 4,880 to ≈ 1,950 RPM and the pump from 4.6 to 2.1 Hz in about 2 minutes, still running; 1.4 → 5.0 returned to ≈ 4,850 RPM / 4.6 Hz in about 3 minutes.

## 10. Not yet decoded

- Register 03 (read rarely; 00 C0 8F 45, which is 4,600 as a float, possibly an RPM).
- Register 10 (counter; possibly pump strokes or fuel).
- Registers 01 and 23 (constants).
