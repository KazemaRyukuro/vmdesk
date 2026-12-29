# VMDesk

Ein kleines Betriebssystem für Thin Clients. Es startet, weckt bei Bedarf eine Windows-VM auf Proxmox und verbindet sich
per RDP damit, mit eigener Oberfläche für alles, was am Gerät selbst passiert. Gebaut für ein privates Gerät
(IGEL TC215B, 1920×1080, 2 GB RAM, 4 GB Speicher, 64-Bit-UEFI), ohne Gewähr.

![Schnellmenü über der Windows-Sitzung](bilder/schnellmenue.png)

Hier liegen die **Installations-ISOs** unter [Releases](../../releases), jeweils mit Änderungsliste und Prüfsumme.

## Was es kann

- Windows-VM starten, verbinden, bei Abbruch von selbst wieder verbinden; schaltet sich mit der VM ab
- Ton, Mikrofon, Zwischenablage, USB-Sticks und der serielle Anschluss in Windows
- Bluetooth-Geräte koppeln, auch als Ton- und Mikrofonausgabe
- Zwei Bildschirme
- Schnellmenü über der Windows-Sitzung, Einstellungen, Task-Manager, Protokolle, Anleitung
- Admin-PIN mit Sicherheitsfragen, Sperrbildschirm
- Signierte Updates, die das Gerät selbst findet

## So sieht es aus

| Desktop | Startmenü |
|---|---|
| ![Desktop mit Karten](bilder/desktop.png) | ![Startmenü](bilder/startmenue.png) |
| **Bluetooth** | **Installations-Stick** |
| ![Bluetooth-Seite mit Ton und Mikrofon](bilder/bluetooth.png) | ![Oberfläche beim Start vom Stick](bilder/installer.png) |

Die Aufnahmen stammen aus einer Testumgebung; Geräte und Namen darin sind Beispiele.

## Installieren

1. Das neueste ISO aus den Releases laden und die Prüfsumme vergleichen:

   ```
   certutil -hashfile vmdesk-<Version>.iso SHA256
   ```

2. Auf einen USB-Stick bringen, zum Beispiel mit [Ventoy](https://www.ventoy.net) (Datei einfach daraufkopieren).
3. Das Gerät im BIOS vom Stick starten. Es erscheint die Oberfläche des Sticks: **Installieren**, **Reparieren**
   (System neu aufspielen, Daten bleiben), **WLAN**, **Zugangsdaten** und **PIN vergessen**. Als Rückfall gibt es ein
   Textmenü auf `Strg+Alt+F1`.

**Installieren löscht den internen Speicher des Geräts vollständig.**

## Zugangsdaten

Das ISO enthält keine. Das Gerät liest sie aus der Datei `vmdesk-config.txt` im Hauptordner eines USB-Sticks:

```
PROXMOX_HOST=proxmox.example.com
PROXMOX_PORT=
PROXMOX_NODE=pve
PROXMOX_VMID=100
PROXMOX_TOKEN_ID=benutzer@pve!geraet
PROXMOX_TOKEN_SECRET=
PROXMOX_CERT_SHA256=
RDP_HOST=192.168.0.10
RDP_PORT=3389
RDP_USER=
RDP_PASSWORD=
RDP_DOMAIN=
ADMIN_PIN=
WLAN_SSID=
WLAN_PASSWORD=
```

Ein Proxmox-Token mit möglichst wenig Rechten anlegen (Status lesen, VM starten). Die Datei nach dem Einlesen vom
Stick löschen.

## Updates

Ein installiertes VMDesk braucht kein neues ISO. Es prüft bei jedem Start, ob es im Repository
[vmdesk-update](https://github.com/KazemaRyukuro/vmdesk-update) ein neueres Update-Paket gibt, und installiert es erst,
wenn man unter „Updates“ darauf tippt.

## Woraus es besteht

VMDesk baut auf Debian 13 („trixie“) auf und verwendet dessen Pakete unverändert, unter anderem den Linux-Kernel,
Wayfire und Qt; der RDP-Client FreeRDP kommt aus `trixie-backports`. Dazu Firmware aus dem Debian-Bereich
`non-free-firmware`. Für jedes dieser Pakete gelten seine eigenen Lizenzen; die Lizenztexte liegen im System unter
`/usr/share/doc/<Paket>/copyright`. Die Quelltexte gibt es bei Debian: <https://sources.debian.org> und, für ältere
Stände, <https://snapshot.debian.org>.

VMDesk steht in keiner Verbindung zu Proxmox, Microsoft oder einem Hersteller von Thin Clients.
