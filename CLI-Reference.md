# CLI Reference

Every command supports a **short alias** and a **long form**. Both work identically.

| Long | Short | Purpose |
|------|-------|---------|
| `scan` | `sc` | Scan APs / stations / sniff |
| `list` / `show` | `ls` | List APs, stations, SSIDs |
| `select` | `sel` | Select target |
| `deselect` | `dsel` | Deselect target |
| `attack` | `atk` | Start attack |
| `add` | `add` | Add SSID to list |
| `remove` | `rm` | Remove SSID |
| `send` | `tx` | Send manual frame |
| `info` | `i` | Print status |
| `clear` | `clr` | Clear terminal |
| `stop` | `stop` | Stop scan/attack |
| `help` | `help` | Show command reference |

---

## Scan

```
sc ap                        Scan APs (default 15s)
sc st                        Scan stations
sc all                       Scan APs + stations
sc sniff                     Passive packet sniffer
sc ap -t 30000               Scan for 30 seconds
sc ap -b 5                   5 GHz only
sc ap -b 2.4                 2.4 GHz only
sc ap -b both                Both bands (default)
sc ap -ch 6                  Fixed channel 6
```

| Flag | Description |
|------|-------------|
| `-t <ms>` | Duration in milliseconds |
| `-b <band>` | `2.4`, `5`, or `both` |
| `-ch <n>` | Lock to a single channel (disables hopping) |

---

## List

```
ls                           List all (APs + stations + SSIDs)
ls ap                        APs only
ls st                        Stations only
ls ssid                      SSID list only
```

**AP table columns:** `# BSSID CH RSSI ENC BAND SEL SSID`
**Station table columns:** `# MAC CH AP PKTS SEL`
**SSID table columns:** `# SSID ENC`

---

## Select / Deselect

```
sel ap 0                     Select AP #0
sel ap all                   Select all APs
sel st 2                     Select station #2
sel st all                   Select all stations
dsel ap 0                    Deselect AP #0
dsel ap all                  Deselect all APs
```

Selection state is shown by `*` in the list output and persists until cleared or `reboot`.

---

## Attack

```
atk -d                       Deauth selected APs/stations
atk -da                      Broadcast deauth all clients on selected APs
atk -b                       Beacon flood (uses SSID list)
atk -p                       Probe flood (uses SSID list)
atk -d -b                    Combined deauth + beacon
atk -d -t 30                 Deauth for 30 seconds, then auto-stop
atk                          Print attack status JSON
stop                         Stop attack
```

| Flag | Description |
|------|-------------|
| `-d` | Targeted deauth |
| `-da` | Broadcast deauth |
| `-b` | Beacon flood |
| `-p` | Probe flood |
| `-t <s>` | Auto-stop after N seconds |

Multiple flags combine — e.g. `atk -d -da -b -p` runs all four.

---

## SSID Management

```
add ssid "MyNet"             Add open SSID
add ssid "MyNet" -wpa2       Add WPA2 SSID
add ssid -rand               Add 10 random SSIDs
add ssid -rand 50            Add N random SSIDs
add ssid "Evil" -fill 60     Fill list with 60 copies of "Evil"
add ssid -clone              Clone SSIDs from selected APs
add ssid -clone 0            Clone AP #0's SSID
add ssid -clone 0 -fill 60   Clone AP #0, fill with 60 copies
rm ssid 2                    Remove SSID #2
rm ssid all                  Remove all SSIDs
```

**`-fill <N>`** appends a unique non-printable byte to each copy so duplicate-named SSIDs appear as separate networks on phones/laptops.

Limit: 60 SSIDs total.

---

## Manual Frame Sending

```
tx deauth <apMAC> <stMAC> <reason> <ch>
tx beacon <srcMAC> "<ssid>" <ch> [-wpa2]
tx probe  <srcMAC> "<ssid>" <ch>
```

Examples:

```
tx deauth AA:BB:CC:DD:EE:FF 11:22:33:44:55:66 1 6
tx beacon AA:BB:CC:DD:EE:FF "FakeNet" 6 -wpa2
tx probe  DE:AD:BE:EF:00:01 "Hidden" 36
```

---

## Settings

```
get                          Print all settings as JSON
set <key> <value>            Set a setting
settings save                Persist to flash
settings reset               Reset to defaults
```

Common keys:

| Key | Default | Description |
|-----|---------|-------------|
| `deauth_reason` | `1` | 802.11 reason code |
| `channel` | `6` | AP channel |
| `beacon_interval` | `100ms` | Beacon TX interval |

---

## Utility

```
i                            Status — version, channel, band, counts
clr                          ANSI clear screen
reboot                       Reboot the board
help                         Full help
chicken                      🐔
```

See [[Use-Cases]] for example workflows.