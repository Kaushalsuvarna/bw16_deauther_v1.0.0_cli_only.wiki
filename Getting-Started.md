# Getting Started

This guide gets you from a blank BW16 to your first successful deauth in under 10 minutes.

---

## 1. Hardware

You need:

- A **BW16 (RTL8720DN)** module — Ai-Thinker dev board or any breakout
- A **USB-to-Serial adapter** (or a BW16 with onboard USB)
- A USB cable

That's it. No display, no buttons, no extra wiring.

---

## 2. Install Arduino Tooling

1. Install **Arduino IDE** (1.8.x or 2.x).
2. Open **File → Preferences** and add this URL to *Additional Boards Manager URLs*:
   ```
   https://github.com/ambiot/ambd_arduino/raw/master/Arduino_package/package_realtek.com_amebad_index.json
   ```
3. Open **Tools → Board → Boards Manager**, search **Realtek Ameba Boards**, install **3.1.7+**.
4. Select **Tools → Board → AmebaD → RTL8720DN [BW16]**.

---

## 3. Flash the Firmware

1. Clone or download this repo.
2. Open `bw16_deauther/bw16_deauther.ino` in Arduino IDE.
3. Plug the BW16 into USB and select the right COM port.
4. Hit **Upload**. Flashing takes about 30 seconds.

If flashing fails, hold the BOOT button while pressing RESET, then release BOOT — this puts the chip into download mode.

---

## 4. Open the Serial Monitor

- **Baud rate:** `115200`
- **Line ending:** `Newline`

You should see the ASCII-art startup banner and a `$` prompt.

---

## 5. Your First Commands

```
$ help                  # show every command
$ i                     # show firmware version, channel, band
$ sc ap -t 10000        # scan 2.4 GHz + 5 GHz APs for 10 seconds
$ ls ap                 # print AP table
```

Output looks like:

```
 AP  BSSID              CH  RSSI  ENC   BAND  SEL  SSID
 ──  ─────────────────  ──  ────  ────  ────  ───  ────
  0  AA:BB:CC:11:22:33   6   -42  WPA2  2.4    *   MyHomeWiFi
  1  DE:AD:BE:EF:00:01  36   -68  WPA2  5G         Office5G
```

---

## 6. Run a Test Attack

Pick one of your **own** APs (mark it selected, then deauth all clients):

```
$ sel ap 0
$ atk -da
[deauth running, LED red]
$ stop
```

If clients drop and reconnect, it works. ✅

See [[Use-Cases]] for more advanced flows.

---

## Next Steps

- Read [[CLI-Reference]] for the full command list
- Read [[Hardware]] for antenna and LED info
- Read [[Troubleshooting]] if something isn't working