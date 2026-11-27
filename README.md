<p align="center"><img src="images/icon.png" width="128" alt="LanAnalyser"></p>

<h1 align="center">LanAnalyser</h1>

<p align="center">Netzwerk-Scanner für den Mac: Geräte finden, erkennen und im Blick behalten.</p>

<p align="center">
  <b>macOS 14+</b> · <b>SwiftUI</b> · Mac App Store (folgt) · <a href="README.en.md">English</a>
</p>

<p align="center"><img src="images/screenshot.png" alt="LanAnalyser mit Beispieldaten"></p>

---

LanAnalyser scannt ein lokales Netz und listet jedes Gerät mit Name, Hersteller, Modell, System und offenen Ports. Geräte, die kurz ausfallen, bleiben in der Liste, bis sie wiederkommen. Der Scan läuft lokal auf dem Mac.

## Installation

> **Mac App Store:** Link folgt, sobald die App freigegeben ist.

Voraussetzung: macOS 14 oder neuer. Beim ersten Start fragt macOS nach der Berechtigung für das lokale Netzwerk.

## Funktionen

| | |
|---|---|
| **Finden** | ICMP-Ping und ARP, mehrere Netze gleichzeitig, auch geroutet (z. B. über VPN) |
| **Erkennen** | Namen aus DNS, mDNS und NetBIOS · Hersteller aus der IEEE-Liste · Modell und System aus HTTP, IPP, SSDP, Bonjour, Apple-Modellkennung, SSH-Banner und TTL |
| **Beobachten** | Live-Modus mit Benachrichtigung bei neuen Geräten · Geräte bleiben 7 Tage gemerkt (grau, „zuletzt gesehen“) |
| **Ordnen** | Eigene Namen und Kommentare · Filter nach Typ, System und Hersteller · Suche |
| **Prüfen** | Port-Presets (Web, Remote, Alle) · Wake-on-LAN |
| **Exportieren** | CSV und JSON |

## Screenshots

<img src="images/uebersicht-dunkel.png" alt="Übersicht mit Detailbereich: Identität, Erreichbarkeit und offene Ports eines NAS">
<sub>Übersicht mit Detailbereich: Identität, Erreichbarkeit und offene Ports eines NAS</sub>

<img src="images/filter-dunkel.png" alt="Filter in der Seitenleiste: hier nur Server, ein ausgefallenes Gerät bleibt grau">
<sub>Filter in der Seitenleiste: hier nur Server, ein ausgefallenes Gerät bleibt grau</sub>

<img src="images/geraet-drucker.png" alt="Drucker mit erkannten Diensten (HTTP, HTTPS, IPP, Raw-Druck)">
<sub>Drucker mit erkannten Diensten (HTTP, HTTPS, IPP, Raw-Druck)</sub>

All screenshots show sample data.

## Gut zu wissen

- **Keine Sonderregeln pro Hersteller.** Die Erkennung beruht auf allgemeinen Protokollen. Was sich nicht ermitteln lässt, bleibt leer statt geraten.
- **Ausfälle bleiben sichtbar.** Ein Gerät, das einen Durchlauf verpasst, wird grau und behält Name, Modell und Notiz.
- **Mehrere Netze, auch geroutete.** Zusätzliche Bereiche lassen sich von Hand eintragen und werden mitgescannt.
- **Sprachen:** Deutsch, English, Français.

## Support

Fehler und Wünsche bitte als [Issue](../../issues) melden.
