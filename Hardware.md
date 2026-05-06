# Hardware

## The BW16 Module

The **BW16** is a low-cost WiFi+BLE module built around the **Realtek RTL8720DN** chip:

| Spec | Value |
|------|-------|
| MCU | Dual-core Cortex-M33 + Cortex-M23 |
| RAM | ~256 KB usable |
| Flash | 2 MB |
| WiFi | 802.11 b/g/n (2.4 GHz) + 802.11 a/n/ac (5 GHz) |
| BLE | 5.0 |
| Antenna | PCB trace + U.FL/IPEX connector pad |

The CLI Edition uses **only** the WiFi radio. BLE is not initialised.

---

## LED Status

The onboard RGB LED indicates state:

| Colour | Pattern | Meaning |
|--------|---------|---------|
| 🔵 Blue | Slow pulse | Idle |
| 🟢 Green | Blink | Scanning |
| 🔴 Red | Blink | Attack running |
| 🟡 Yellow | Flicker | Frame TX activity |

The LED is **common-anode**, so the firmware drives it active-LOW. Pin map:

| Colour | Pin | PA |
|--------|-----|-----|
| Red | D12 | PA_12 |
| Green | D10 | PA_14 |
| Blue | D11 | PA_13 |

---

## Antenna

### Default PCB Antenna

Adequate for ~10–15 m line-of-sight. Sufficient for testing your own home network.

### External Antenna (Recommended Upgrade)

The BW16 has a U.FL/IPEX connector pad next to the PCB antenna. To use an external antenna:

1. Remove the **0Ω resistor** between the chip and the PCB antenna trace.
2. Solder a 0Ω resistor to the **U.FL pad path** instead.
3. Solder a U.FL connector.
4. Plug in any **3–5 dBi dual-band omni** with a U.FL → RP-SMA pigtail.

**Antenna gain guide:**

| dBi | Use case |
|-----|----------|
| 3 dBi | Sweet spot — balanced 2.4 + 5 GHz, doesn't kill vertical coverage |
| 5–6 dBi | More 2.4 GHz range, narrower vertical pattern |
| >7 dBi omni | Pancake-flat radiation pattern — only good if everyone's at antenna height |
| 9–12 dBi directional (Yagi/panel) | Single-target work in one direction |

Most use cases: pick a **3 dBi dual-band rubber duck**.

---

## Power

The BW16 runs at **3.3 V**. Most dev boards have an onboard regulator that accepts 5 V over USB.

Typical current draw:

| State | Current |
|-------|---------|
| Idle | ~80 mA |
| Scanning | ~120 mA |
| Attack (high TX rate) | ~150–200 mA |

A standard USB port supplies enough current. For battery-powered builds, use a 1S LiPo with a 3.3 V LDO and aim for at least 500 mAh.

---

## Damaged Antenna?

If the PCB antenna is physically damaged:

1. **Best fix:** Solder a U.FL connector and use an external antenna.
2. **Quick fix:** Solder a 31 mm (¼ wave for 2.4 GHz) wire directly to the chip's RF feed point.
3. **Easiest fix:** Replace the BW16 module — they're $3–5.

The antenna is a dedicated RF trace and **cannot** be rerouted to a GPIO pin.

---

## Pin Reference

(For reference — the CLI Edition only uses the LED pins.)

| Pin | PA / PB |
|-----|---------|
| D0 | PA_7 (USB Serial TX) |
| D1 | PA_8 (USB Serial RX) |
| D2 | PA_27 (SWD DATA) |
| D3 | PA_30 |
| D4 | PB_1 |
| D5 | PB_2 |
| D6 | PB_3 (SWD CLK) |
| D7 | PA_25 (I²C SCL) |
| D8 | PA_26 (I²C SDA) |
| D9 | PA_15 |
| D10 | PA_14 (LED Green) |
| D11 | PA_13 (LED Blue) |
| D12 | PA_12 (LED Red) |