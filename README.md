# VMDesk

Ein kleines Betriebssystem für Thin Clients: Es startet, verbindet sich per RDP mit einer Windows-VM auf Proxmox und
bringt dafür eine eigene Oberfläche mit. Gebaut für ein privates Gerät, ohne Gewähr.

Dieses Repo enthält nur die fertigen Update-Pakete unter **Releases**. Ein installiertes VMDesk prüft bei jedem Start,
ob es ein neueres gibt, und installiert es erst, wenn man unter „Updates“ darauf tippt. Jedes Paket ist signiert; ein
Gerät nimmt nur Pakete mit passender Signatur an.

## Woraus es besteht

VMDesk baut auf Debian 13 („trixie“) auf und verwendet dessen Pakete unverändert, unter anderem den Linux-Kernel,
Wayfire, Qt und FreeRDP, außerdem Firmware aus dem Debian-Bereich `non-free-firmware`. Für jedes dieser Pakete gelten
seine eigenen Lizenzen; die Lizenztexte liegen im System unter `/usr/share/doc/<Paket>/copyright`. Die Quelltexte gibt
es bei Debian: <https://sources.debian.org> und, für ältere Stände, <https://snapshot.debian.org>.

VMDesk steht in keiner Verbindung zu Proxmox, Microsoft oder einem Hersteller von Thin Clients.
