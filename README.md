# VMDesk

Ein kleines Betriebssystem für Thin Clients. Es startet, weckt bei Bedarf eine Windows-VM auf Proxmox und verbindet sich
per RDP damit, mit eigener Oberfläche für alles, was am Gerät selbst passiert. Gebaut für ein privates Gerät
(IGEL TC215B, 1920×1080, 2 GB RAM, 4 GB Speicher, 64-Bit-UEFI), ohne Gewähr.

![Desktop mit Karten](bilder/desktop.png)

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

| Schnellmenü | Startmenü |
|---|---|
| ![Schnellmenü über der Windows-Sitzung](bilder/schnellmenue.png) | ![Startmenü](bilder/startmenue.png) |
| **Bluetooth** | **Installations-Stick** |
| ![Bluetooth-Seite mit Ton und Mikrofon](bilder/bluetooth.png) | ![Oberfläche beim Start vom Stick](bilder/installer.png) |

Die Aufnahmen stammen aus einer Testumgebung; Geräte und Namen darin sind Beispiele.

## Installieren

Der Ablauf: Windows-VM vorbereiten, Proxmox-Zugang anlegen, System vom Stick installieren, Zugangsdaten einlesen.

### Was du brauchst

| | |
|---|---|
| Gerät | 64-Bit-PC mit UEFI, mindestens 2 GB Arbeitsspeicher, interner Speicher ab 4 GB (SATA, NVMe oder eMMC) |
| BIOS | UEFI-Start, **Secure Boot aus**, Start vom USB-Stick erlaubt |
| Server | Proxmox VE mit einer Windows-VM |
| Windows | Edition **Pro** oder höher (Home nimmt keine RDP-Verbindungen an) |
| Stick | ein USB-Stick für das ISO; für die Zugangsdaten derselbe oder ein zweiter |

Getestet ist VMDesk nur auf dem IGEL TC215B. Andere Geräte können funktionieren, versprochen ist es nicht.

### 1. Die Windows-VM vorbereiten

- Einstellungen → System → Remotedesktop **einschalten**. Das Konto, mit dem du dich verbindest, braucht ein Passwort
  und muss Remotedesktop benutzen dürfen (ein Administratorkonto darf es von selbst).
- Der VM eine **feste IP-Adresse** geben, zum Beispiel als Reservierung im Router.
- Einstellungen → System → Netzbetrieb → Standby: **Nie**. Sonst schläft Windows ein, während du davorsitzt.
- Empfohlen: den **QEMU-Gastagenten** installieren und in Proxmox bei der VM einschalten, dann klappt das Herunterfahren
  zuverlässig.
- Ist in Proxmox die Firewall für die VM an: eingehend TCP 3389 aus dem Heimnetz erlauben.

### 2. ISO laden und prüfen

Das neueste ISO und die zugehörige `.sha256`-Datei aus den [Releases](../../releases) laden und die Prüfsumme
vergleichen:

```powershell
certutil -hashfile vmdesk-<Version>.iso SHA256
```

Die ausgegebene Zeile muss mit dem Inhalt der `.sha256`-Datei übereinstimmen.

### 3. Den Stick vorbereiten

Am einfachsten mit [Ventoy](https://www.ventoy.net): den Stick einmal mit Ventoy einrichten (löscht ihn), danach die
ISO-Datei einfach daraufkopieren.

### 4. Vom Stick starten und installieren

1. Stick einstecken, Gerät einschalten und im Startmenü des BIOS den Stick wählen (die Taste dafür hängt vom Gerät ab,
   meist `F10`, `F11`, `F12` oder `Esc`).
2. Es erscheint **„VMDesk einrichten“**. Für ein Netzkabel ist nichts zu tun, für Funk die Kachel **WLAN** wählen.
3. **Installieren** wählen, den internen Datenträger antippen, **„Ja, alles darauf löschen“** bestätigen und
   **„Löschen und installieren“** drücken.
4. Warten, bis „Fertig“ erscheint. So lange nicht ausschalten und den Stick stecken lassen.
5. Den Stick abziehen und neu starten, oder gleich **„Zugangsdaten übernehmen“** (siehe unten).

**Installieren löscht den internen Speicher des Geräts vollständig.**

Die Stick-Oberfläche kann außerdem **Reparieren** (System neu aufspielen, Einstellungen, Zugangsdaten und PIN bleiben)
und **PIN vergessen** (neue Admin-PIN nach den drei Sicherheitsfragen). Klemmt die Oberfläche, gibt es auf
`Strg+Alt+F1` ein Textmenü mit denselben Funktionen.

## Zugangsdaten

Das ISO enthält keine Zugangsdaten. Du schreibst sie in eine Textdatei, legst sie in den Hauptordner eines USB-Sticks
und lässt das Gerät sie einlesen. Es gibt zwei Dateien:

| Datei | Inhalt | |
|---|---|---|
| `vmdesk-config.txt` | Proxmox, Windows, WLAN, Admin-PIN | nötig |
| `vmdesk-config-admin.txt` | zweiter Proxmox-Token für die VM-Steuerung (Snapshot, Sicherung, hart ausschalten) | freiwillig |

> [!TIP]
> In den Beispielen unten steht $\textcolor{orange}{\texttt{100}}$ für die Nummer deiner VM und
> $\textcolor{teal}{\texttt{pve}}$ für den Namen deines Proxmox-Knotens. Beide vor dem Ausführen durch deine eigenen
> Werte ersetzen.

### A. Proxmox: Benutzer und Token für das Gerät

Das Gerät bekommt einen eigenen Benutzer mit einem eigenen API-Token, der nur diese eine VM starten, herunterfahren und
abfragen darf. In der Proxmox-Oberfläche den Knoten wählen, **Shell** öffnen und nacheinander ausführen (ersetze
$\textcolor{orange}{\texttt{100}}$ und $\textcolor{teal}{\texttt{pve}}$ in den Befehlen weiter unten durch deine
eigenen Werte):

```bash
pveum role add VMDeskClient --privs "VM.PowerMgmt VM.Audit Sys.Audit"
pveum user add vmdesk@pve --comment "VMDesk Thin Client"
pveum user token add vmdesk@pve client --privsep 1
```

Der dritte Befehl zeigt **einmalig** `full-tokenid` (`vmdesk@pve!client`) und `value`. `value` ist das Geheimnis:
gleich in die Datei übernehmen, es lässt sich später nicht mehr anzeigen.

Dann die Rechte zuweisen, jeweils für den Benutzer **und** für den Token:

```bash
pveum acl modify /vms/100 --users vmdesk@pve --roles VMDeskClient
pveum acl modify /vms/100 --tokens 'vmdesk@pve!client' --roles VMDeskClient
pveum acl modify /nodes/pve --users vmdesk@pve --roles VMDeskClient
pveum acl modify /nodes/pve --tokens 'vmdesk@pve!client' --roles VMDeskClient
```

Mit `--privsep 1` darf der Token nur, was Benutzer und Token beide dürfen. Fehlt eine der beiden Zeilen, hat er gar
keine Rechte. Prüfen:

```bash
pveum user token permissions vmdesk@pve client
```

Unter `/vms/100` müssen `VM.PowerMgmt` und `VM.Audit` stehen, unter `/nodes/pve` `Sys.Audit`.

**Freiwillig, für die Speicher-Karte auf dem Desktop:** Leserecht auf die Speicher, die angezeigt werden sollen (hier
`local-lvm`, für weitere Speicher die letzten beiden Zeilen wiederholen):

```bash
pveum role modify VMDeskClient --append 1 --privs "Datastore.Audit"
pveum acl modify /storage/local-lvm --users vmdesk@pve --roles VMDeskClient
pveum acl modify /storage/local-lvm --tokens 'vmdesk@pve!client' --roles VMDeskClient
```

### B. Proxmox: Admin-Token für die VM-Steuerung (freiwillig)

Nur nötig, wenn du am Gerät Snapshots und Sicherungen auslösen oder die VM hart ausschalten willst. Ein zweiter
Benutzer, damit der Token aus Abschnitt A klein bleibt. `local` steht für den Speicher, auf dem die Sicherungen landen
sollen (`pvesm status --content backup` zeigt, welche dafür taugen). Auch hier wieder
$\textcolor{orange}{\texttt{100}}$ und $\textcolor{teal}{\texttt{pve}}$ ersetzen:

```bash
pveum role add VMDeskAdmin --privs "VM.PowerMgmt VM.Audit VM.Snapshot VM.Backup Datastore.AllocateSpace Datastore.Audit Sys.Audit"
pveum user add vmdeskctl@pve --comment "VMDesk VM-Steuerung"
pveum user token add vmdeskctl@pve admin --privsep 1
```

```bash
pveum acl modify /vms/100 --users vmdeskctl@pve --roles VMDeskAdmin
pveum acl modify /vms/100 --tokens 'vmdeskctl@pve!admin' --roles VMDeskAdmin
pveum acl modify /nodes/pve --users vmdeskctl@pve --roles VMDeskAdmin
pveum acl modify /nodes/pve --tokens 'vmdeskctl@pve!admin' --roles VMDeskAdmin
pveum acl modify /storage/local --users vmdeskctl@pve --roles VMDeskAdmin
pveum acl modify /storage/local --tokens 'vmdeskctl@pve!admin' --roles VMDeskAdmin
```

Zurücksetzen auf einen früheren Snapshot und Löschen kann dieser Token nicht.

Soll am Gerät auch **„Ruhezustand“** der VM gehen, braucht er zusätzlich `VM.Config.Disk` auf der VM und Platz auf dem
Speicher, der den Arbeitsspeicher aufnimmt. `VM.Config.Disk` erlaubt auch, die Platten der VM zu ändern, deshalb nur,
wenn du das wirklich willst:

```bash
pveum role modify VMDeskAdmin --append 1 --privs "VM.Config.Disk"
pveum acl modify /storage/local-lvm --users vmdeskctl@pve --roles VMDeskAdmin
pveum acl modify /storage/local-lvm --tokens 'vmdeskctl@pve!admin' --roles VMDeskAdmin
```

### C. Zertifikat von Proxmox

Das Gerät prüft das Zertifikat immer. Zwei Fälle:

- **Gültiges Zertifikat** (zum Beispiel Let's Encrypt, Zugriff über einen Namen): `PROXMOX_CERT_SHA256` leer lassen.
- **Selbst ausgestelltes Zertifikat** (Proxmox ab Werk, Port 8006): den Fingerabdruck eintragen. In der Shell des
  Knotens (gibt es `pveproxy-ssl.pem`, diese Datei statt `pve-ssl.pem` nehmen):

  ```bash
  openssl x509 -in /etc/pve/local/pve-ssl.pem -noout -fingerprint -sha256
  ```

  Von der Ausgabe kommt nur der Teil hinter `=` in die Datei. Wird das Zertifikat später erneuert, muss auch der
  Fingerabdruck neu eingetragen werden.

### D. Die Datei `vmdesk-config.txt`

Mit dem Windows-Editor anlegen und als UTF-8 speichern (Standard). Je Zeile ein `SCHLÜSSEL=Wert`, ohne
Anführungszeichen; Zeilen mit `#` sind Kommentare. Windows blendet Endungen aus, die Datei darf nicht
`vmdesk-config.txt.txt` heißen. `PROXMOX_NODE` und `PROXMOX_VMID` unten sind wieder nur Beispiele
($\textcolor{teal}{\texttt{pve}}$ und $\textcolor{orange}{\texttt{100}}$) – mit den eigenen Werten aus Abschnitt A
füllen.

```ini
# Proxmox
PROXMOX_HOST=192.168.0.2
PROXMOX_PORT=8006
PROXMOX_NODE=pve
PROXMOX_VMID=100
PROXMOX_TOKEN_ID=vmdesk@pve!client
PROXMOX_TOKEN_SECRET=
PROXMOX_CERT_SHA256=

# Windows
RDP_HOST=192.168.0.10
RDP_PORT=3389
RDP_USER=
RDP_DOMAIN=
RDP_PASSWORD=

# WLAN (leer bei Netzkabel)
WLAN_SSID=
WLAN_PASSWORD=

# Absicherung
ADMIN_PIN=
SSH_PUBLIC_KEY=

# Sonstiges (alles darf leer bleiben)
NTP_SERVERS=
TIMEZONE=Europe/Berlin
HOTKEY_MINIMIZE=
UPDATE_URL=
```

**Proxmox**

| Schlüssel | Pflicht | Bedeutung |
|---|---|---|
| `PROXMOX_HOST` | ja | IP-Adresse oder Name des Proxmox-Servers, ohne `https://` |
| `PROXMOX_PORT` | nein | `8006` direkt am Proxmox. Leer bedeutet `443` (Zugriff über einen Reverse-Proxy) |
| `PROXMOX_NODE` | ja | Name des Knotens, wie er links in Proxmox steht |
| `PROXMOX_VMID` | ja | Nummer der Windows-VM, ab 100 |
| `PROXMOX_TOKEN_ID` | ja | `full-tokenid` aus Abschnitt A, Form `benutzer@bereich!name` |
| `PROXMOX_TOKEN_SECRET` | ja | `value` aus Abschnitt A |
| `PROXMOX_CERT_SHA256` | nein | Fingerabdruck aus Abschnitt C (64 Hexzeichen, Doppelpunkte erlaubt) |
| `PROXMOX_CA_FILE` | nein | statt des Fingerabdrucks: Pfad einer eigenen CA-Datei auf dem Gerät |

**Windows**

| Schlüssel | Pflicht | Bedeutung |
|---|---|---|
| `RDP_HOST` | ja | feste IP-Adresse oder Name der Windows-VM |
| `RDP_PORT` | nein | Standard `3389` |
| `RDP_USER` | ja | Anmeldename. Bei einem Microsoft-Konto die E-Mail-Adresse |
| `RDP_DOMAIN` | nein | nur bei einer Active-Directory-Domäne; bei lokalem oder Microsoft-Konto leer lassen |
| `RDP_PASSWORD` | nein | leer = Windows fragt bei jeder Verbindung (empfohlen) |

**Gerät**

| Schlüssel | Pflicht | Bedeutung |
|---|---|---|
| `WLAN_SSID`, `WLAN_PASSWORD` | nein | Funknetz; Passwort 8 bis 63 Zeichen |
| `ADMIN_PIN` | nein, aber **empfohlen** | 4 bis 32 Zeichen, dürfen auch Buchstaben sein. Schützt Einstellungen, Terminal, Textmenü und mehr. Ohne PIN darf jeder am Gerät alles ändern |
| `SSH_PUBLIC_KEY` | nein | öffentlicher Schlüssel für die Fernwartung (weitere als `SSH_PUBLIC_KEY_2` bis `_5`). Anmeldung als `vmdeskadmin`, nur aus dem Heimnetz, **mit vollen Root-Rechten**. Ohne Schlüssel läuft kein SSH |
| `NTP_SERVERS` | nein | Zeitserver, durch Komma getrennt |
| `TIMEZONE` | nein | Standard `Europe/Berlin` |
| `HOTKEY_MINIMIZE` | nein | Tastenkürzel fürs Schnellmenü, Standard `Ctrl+Alt+Home` (Strg+Alt+Pos 1) |
| `UPDATE_URL` | nein | eigene Update-Quelle (Adresse oder Ordner). Leer = die Releases von vmdesk-update |

Die Admin-PIN lässt sich auch später am Gerät setzen. Dort legst du dazu drei Sicherheitsfragen fest, mit denen du sie
zurücksetzen kannst. Steht die PIN nur in der Datei, gibt es diese Fragen noch nicht: einmal am Gerät unter
Einstellungen → Sicherheit nachholen.

### E. Die Datei `vmdesk-config-admin.txt` (freiwillig)

Kommt neben die erste Datei auf den Stick und enthält nur diese drei Zeilen:

```ini
PROXMOX_ADMIN_TOKEN_ID=vmdeskctl@pve!admin
PROXMOX_ADMIN_TOKEN_SECRET=
BACKUP_STORAGE=local
```

`BACKUP_STORAGE` ist der Speicher für „Sicherung jetzt“.

### F. Einlesen

- **Direkt nach der Installation** (Stick-Oberfläche): Stick mit den Dateien einstecken, Kachel **Zugangsdaten** →
  **Jetzt einlesen**, danach neu starten. Nimm dafür am besten einen zweiten Stick: Vom Ventoy-Stick, von dem gerade
  gestartet wurde, lässt sich die Datei unter Umständen nicht lesen.
- **Später am installierten Gerät:** Stick einstecken, `Strg+Alt+F1` drücken, Eintrag **8** „Zugangsdaten vom Stick
  übernehmen“ wählen (bei gesetzter PIN wird sie vorher abgefragt), mit **0** zurück zur Oberfläche.

Das Gerät übernimmt **alles oder nichts**: Ist eine Angabe falsch oder fehlt eine, nennt es die betroffenen Schlüssel
(nie die Werte) und ändert nichts. Danach verbindet es sich von selbst und startet die VM, falls sie aus ist.

### G. Danach

- **Die Dateien vom Stick löschen.** Sie enthalten die Geheimnisse im Klartext.
- Am Gerät liegen Token und ein gespeichertes Windows-Passwort nur für das System lesbar, aber **unverschlüsselt**. Wer
  das Gerät in die Hand bekommt, kann sie auslesen. Deshalb eigene Token mit wenig Rechten verwenden, das
  Windows-Passwort besser nicht speichern und bei Verlust des Geräts die Token in Proxmox löschen.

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
