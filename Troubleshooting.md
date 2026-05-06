# Troubleshooting

Common issues and how to fix them.

---

## Flashing

### "Failed to connect" / upload error

- Hold **BOOT**, press **RESET**, release **BOOT** → puts chip in download mode.
- Try a different USB cable (some are charge-only).
- Confirm the right COM port in **Tools → Port**.
- Confirm the board is set to **AmebaD → RTL8720DN [BW16]**.

### Compile error: missing function `wifi_change_channel_plan`

The AmebaD SDK version is too old. Upgrade to **3.1.7+** in Boards Manager.

---

## Serial / CLI

### Garbled text on serial

Set the Serial Monitor to **115200 baud** with **Newline** line ending.

### `$` prompt missing, no output

Check that `CLI_ENABLED` and `CLI_ECHO` are `true` in `config.h`. Press **RESET** to re-trigger setup.

### `[!] Unknown cmd. Type 'help'.`

Typo or wrong alias. Run `help` for the full list. Commands are case-insensitive.

---

## Scanning

### `sc ap` returns no APs

- Make sure you waited the full duration (default 15 s).
- Try `sc ap -t 30000` (30 s) for sparse environments.
- Confirm the channel plan is loaded: the firmware calls `wifi_change_channel_plan(0x25)` automatically — but if it failed, only 2.4 GHz APs will appear.

### 5 GHz APs not appearing

- Run `sc ap -b 5 -t 30000` to force 5 GHz scan.
- Some 5 GHz APs use DFS channels (52–144) which the BW16 may scan slowly.

### Stations show empty

- Run `sc st` (or `sc all`) — `sc ap` does not capture stations.
- Stations only appear when they actively transmit. Some idle clients can take a minute to show up.
- Try `sc sniff -t 60000` for passive capture.

---

## Attacks

### Deauth doesn't disconnect target

- **802.11w / PMF** — Modern phones and laptops negotiating PMF with their AP are immune. Older devices and IoT remain vulnerable.
- **Wrong channel** — Confirm with `i` that the firmware is on the AP's channel.
- **Wrong target MAC** — Re-scan and re-select; MAC may have rotated.
- **Range** — If the target is too far from the deauther, frames don't reach.

### 5 GHz deauth not working

The radio needs settling time after switching between 2.4 and 5 GHz bands. The firmware adds a 5 ms delay automatically — if you've modified that, restore it.

### Beacon flood — only one fake AP visible per name

Devices merge identical SSIDs in their WiFi list. Use `-fill <N>` to append unique hidden bytes:

```
add ssid "Evil" -fill 60
```

### Attack running but no packets sent

Check `i` — `attack: running` and a non-zero `pkt rate`. If rate is zero, you have no targets selected (`sel ap N` first) or no SSIDs in the list (for `-b`/`-p`).

---

## Hardware

### Damaged PCB antenna

Solder a U.FL connector and use an external antenna. See [[Hardware]].

### LED not lighting

Pins are common-anode and active-LOW. If you've swapped the BW16 for a different revision, double-check the LED pin map in `config.h`.

### Board overheats

The BW16 gets warm under sustained TX. This is normal. If it's hot to touch:
- Reduce attack duration with `-t <seconds>`
- Improve airflow around the module
- Lower beacon interval if you're not getting useful results from short ones

---

## Settings

### Settings don't persist after reboot

Run `settings save` after every `set` command. Otherwise changes are RAM-only.

### Want to start fresh

```
$ settings reset
$ reboot
```

---

## Still stuck?

Open an issue on GitHub with:

1. Output of `i`
2. The exact command sequence you ran
3. The output / error text
4. SDK version (Tools → Board → Boards Manager → Realtek Ameba Boards version)