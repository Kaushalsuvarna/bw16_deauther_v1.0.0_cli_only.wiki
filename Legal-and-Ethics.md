# Legal and Ethics

> **Read this before running any attack.**

---

## TL;DR

Sending deauthentication frames against networks you do not own — or do not have **explicit written permission** to test — is **illegal in most jurisdictions**. This tool exists for security research. Use it accordingly.

---

## What This Tool Does

This firmware sends 802.11 management frames (deauthentication, beacons, probes) that can:

- Disconnect WiFi clients from access points
- Create fake networks visible to nearby devices
- Spoof probe requests for arbitrary SSIDs

These are **active interference** with a shared radio medium. They are not packet sniffing or passive observation.

---

## Legal Context (Not Legal Advice)

**United States** — Sending deauth frames against networks you don't own may violate the Computer Fraud and Abuse Act (CFAA) and FCC Part 15 rules. The FCC has fined hotels for using deauth frames to block personal hotspots.

**United Kingdom** — Likely a Computer Misuse Act 1990 offence, plus possible Wireless Telegraphy Act issues.

**European Union** — GDPR and national computer-misuse laws apply. Most EU countries treat unauthorised network interference as a criminal offence.

**India, Australia, Canada** — Similar computer-misuse laws apply. Many also have telecommunications regulations covering radio interference.

This is **not legal advice**. Consult a lawyer if you're unsure. The author of this tool is not responsible for how it's used.

---

## Authorised Use

You can lawfully use this tool when:

- ✅ Testing **your own** networks and devices
- ✅ Conducting **paid penetration tests** with a signed Statement of Work or authorisation letter that explicitly covers wireless attacks
- ✅ Participating in **CTF competitions** that allow it
- ✅ Doing **academic research** in a controlled lab (Faraday cage / isolated network)
- ✅ Demonstrating **defensive controls** on a network you administer

You **cannot** lawfully use this tool to:

- ❌ Disrupt your neighbour's WiFi
- ❌ "Test" a coffee shop, airport, or any network you don't operate
- ❌ Force a target to connect to your evil twin
- ❌ Disrupt event venues, conferences, or public spaces

---

## Responsible Research

If you discover a real vulnerability while testing your own equipment:

1. **Document** the issue with technical detail and proof-of-concept.
2. **Contact the vendor** through their security/PSIRT channel — most major vendors have one.
3. **Allow reasonable time** for a fix (usually 90 days) before public disclosure.
4. **Coordinate with the vendor** on disclosure timing.

This protects users and gives the vendor time to patch.

---

## Why 802.11w Exists

Deauth attacks are old. The IEEE published **802.11w (Protected Management Frames / PMF)** in 2009 specifically to cryptographically sign deauth and disassociation frames. Modern WiFi (WPA3 mandatory, WPA2 optional) supports PMF. When PMF is on at both ends, deauth attacks fail.

If you're a network administrator: **enable PMF** on your APs. If you're a developer: **support PMF** in your firmware. This is the long-term answer to deauth.

---

## Disclaimer

This tool is provided "as is", without warranty of any kind. The author and contributors disclaim all liability for damages, legal consequences, or other harm arising from use of this software.

By using this firmware, you acknowledge that:

- You are solely responsible for compliance with all applicable laws in your jurisdiction.
- You will not use this tool against networks or devices you do not own or have explicit written permission to test.
- The author has no control over and assumes no liability for how you use this software.

---

## Reporting Misuse

If you believe this tool is being misused (e.g. someone is attacking your network), document the activity, contact local authorities, and consider reaching out to your network's vendor for forensic support.

---

**Use responsibly. Hack what you own. Disclose what you find.**