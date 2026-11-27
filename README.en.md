<p align="center"><img src="images/icon.png" width="128" alt="LanAnalyser"></p>

<h1 align="center">LanAnalyser</h1>

<p align="center">Network scanner for the Mac: find, identify and keep an eye on your devices.</p>

<p align="center">
  <b>macOS 14+</b> · <b>SwiftUI</b> · Mac App Store (coming soon) · <a href="README.md">Deutsch</a>
</p>

<p align="center"><img src="images/screenshot.png" alt="LanAnalyser with sample data"></p>

---

LanAnalyser scans a local network and lists every device with name, vendor, model, system and open ports. Devices that drop out briefly stay in the list until they return. The scan runs locally on your Mac.

## Installation

> **Mac App Store:** link to follow once the app is approved.

Requires macOS 14 or later. On first launch macOS asks for local network permission.

## Features

| | |
|---|---|
| **Discover** | ICMP ping and ARP, several networks at once, including routed ones (e.g. over VPN) |
| **Identify** | Names from DNS, mDNS and NetBIOS · vendor from the IEEE list · model and system from HTTP, IPP, SSDP, Bonjour, Apple model identifier, SSH banner and TTL |
| **Watch** | Live mode with a notification for new devices · devices are remembered for 7 days (greyed, "last seen") |
| **Organize** | Your own names and comments · filters by type, system and vendor · search |
| **Check** | Port presets (Web, Remote, All) · Wake-on-LAN |
| **Export** | CSV and JSON |

## Screenshots

<img src="images/uebersicht-dunkel.png" alt="Overview with detail pane: identity, reachability and open ports of a NAS">
<sub>Overview with detail pane: identity, reachability and open ports of a NAS</sub>

<img src="images/filter-dunkel.png" alt="Sidebar filter: servers only, a dropped-out device stays greyed">
<sub>Sidebar filter: servers only, a dropped-out device stays greyed</sub>

<img src="images/geraet-drucker.png" alt="Printer with detected services (HTTP, HTTPS, IPP, raw printing)">
<sub>Printer with detected services (HTTP, HTTPS, IPP, raw printing)</sub>

All screenshots show sample data.

## Good to know

- **No per-vendor special cases.** Detection relies on general protocols. What cannot be determined stays blank instead of guessed.
- **Dropouts stay visible.** A device that misses a pass turns grey and keeps its name, model and note.
- **Several networks, including routed ones.** Extra ranges can be added by hand and are scanned too.
- **Languages:** Deutsch, English, Français.

## Support

Please report bugs and requests as an [issue](../../issues).
