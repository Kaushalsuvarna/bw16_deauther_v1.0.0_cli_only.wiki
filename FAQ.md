# FAQ

Quick answers to common questions.

---

### Why doesn't deauth work on my iPhone / new laptop?

They support **802.11w (Protected Management Frames / PMF)**. When the AP also supports PMF, the deauth frame is cryptographically signed — unsigned deauths are silently dropped. There's no firmware-side fix. PMF is the actual answer to deauth attacks.

---

### Does this work on 5 GHz?

Yes. The firmware calls `wifi_change_channel_plan(0x25)` to enable both bands and adds a 5 ms delay on cross-band channel switches.

---

### Can I increase the TX power for more range?

The Realtek SDK exposes `wifi_set_txpower` but it's compiled out (`#if 0`). The chip already runs near the FCC max. **Range gains come from the antenna, not the power setting.** A 3 dBi external antenna helps far more than software tweaks.

---

### How many SSIDs can I beacon-flood at once?

**60.** Hardcoded in `config.h` as `SSID_LIST_MAX`. Increasing it eats RAM proportionally.

---

### Why do my 60 cloned SSIDs show as one entry on my phone?

Phones merge entries with identical SSIDs. The `-fill` flag appends a unique non-printable byte per copy so each is technically different — they show as separate networks.

---

### Can I run this with a battery?

Yes. ~150–200 mA peak current. Use a 1S LiPo + 3.3 V LDO. 500 mAh gives roughly 3 hours of continuous operation.

---

### Is there a web UI?

Not in the CLI Edition. There's a separate **OLED + buttons edition** for on-device control. The web UI was removed because it required exposing a SoftAP, which conflicts with attack channel switching.

---

### Can I script this from a host PC?

Yes. The CLI is line-based over USB serial. Send commands followed by `\n`. Output is printable ASCII. Examples in Python with `pyserial`:

```python
import serial
s = serial.Serial("/dev/ttyUSB0", 115200, timeout=2)
s.write(b"sc ap -t 5000\n")
s.write(b"ls ap\n")
print(s.read(1024).decode())
```

---

### Will sending deauth frames damage my BW16?

No. The chip is designed for sustained TX. It will get warm but stays within thermal limits.

---

### Can the BW16 monitor mode and inject simultaneously?

Yes — that's how the deauth attack works. The firmware uses promiscuous mode for sniffing while injecting frames via `wifi_tx_raw_frame`.

---

### What's the difference between `-d` and `-da`?

- **`-d`** — sends deauth to **specific selected stations** (`sel st N`)
- **`-da`** — sends a **broadcast deauth** (`FF:FF:FF:FF:FF:FF`) on the AP's channel, hitting every client at once

`-da` is louder and more obvious. `-d` is precise but requires you to identify the client first.

---

### Does this leave logs?

The BW16 itself stores nothing about your activity. Settings persist in flash. There's no telemetry.

---

### Why does the AP I'm targeting auto-reconnect clients so fast?

Because that's what 802.11 does. Clients have aggressive reconnect logic. To keep them off, run the attack continuously — that's why the loop sends frames every cycle, not just once.

---

### Why does my scan miss some APs my phone can see?

- Hidden SSIDs only appear after a probe response; some won't show on passive scan.
- Some APs use channel 12, 13 (region-locked) or 5 GHz DFS channels (slow to scan).
- Run `sc ap -t 30000` for a longer dwell.

---

### Is BLE supported?

Not in the CLI Edition firmware. The radio supports BLE 5.0 but it isn't initialised here.

---

### Where can I see the source for the raw frame injection?

`Attack.cpp` — the `sendRawFrame()` function. It uses `wifi_tx_raw_frame()` from the AmebaD SDK along with handcrafted 802.11 management frame templates.

---

See [[Troubleshooting]] for diagnosis steps and [[Legal-and-Ethics]] for legal info.