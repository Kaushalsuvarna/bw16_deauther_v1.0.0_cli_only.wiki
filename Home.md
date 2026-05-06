Welcome to the bw16_deauther_v1.0.0_cli_only wiki!
# BW16 Deauther — Wiki

Welcome to the **BW16 Deauther (CLI Edition)** wiki.

A terminal-based dual-band WiFi deauther for the **Realtek RTL8720DN (BW16)** module, controlled entirely via serial CLI.

> ⚠️ For **authorised security research only**. See [[Legal-and-Ethics]].

---

## 📖 Pages

| Page | Description |
|------|-------------|
| [[Getting-Started]] | Flash the firmware, open serial, run your first command |
| [[CLI-Reference]] | Every command, flag, and short alias |
| [[Use-Cases]] | Step-by-step flows for common attack scenarios |
| [[Hardware]] | Board specs, LED meanings, antenna upgrade |
| [[Troubleshooting]] | Common issues and fixes |
| [[FAQ]] | Short answers to recurring questions |
| [[Legal-and-Ethics]] | Authorisation, legality, responsible disclosure |

---

## 🔥 Highlights

- **Dual-band** — 2.4 GHz **and** 5 GHz on a single chip
- **Targeted + broadcast deauth** — kick a single client or every client on an AP
- **Beacon & probe flood** — up to 60 SSIDs, with evil-twin cloning
- **Hidden-byte SSID differentiation** — duplicate-named networks appear as separate entries on phones
- **Linux-style CLI** — short aliases (`sc`, `ls`, `sel`, `atk`)
- **Persistent settings** in flash
- **No web server, no exposed SoftAP** — only USB serial

---

## 🚀 Quick Start

```
$ sc ap -t 10000        # scan APs for 10 seconds
$ ls ap                 # list scanned APs
$ sel ap 0              # select AP #0
$ atk -da               # deauth all clients on it
$ stop                  # stop the attack
```

See [[Getting-Started]] for the full walkthrough.