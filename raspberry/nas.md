# Raspberry Pi 5 als Samba-NAS (Windows/Mac-kompatibel)

Aktualisierte Anleitung, Stand 2026, basierend auf Raspberry Pi OS Bookworm/Trixie Lite (64-bit).

## 1. Samba installieren

```bash
sudo apt update
sudo apt install samba samba-common-bin smbclient -y
```

`samba-common-bin` enthält u. a. `smbpasswd` (früher teils separat nötig).

Status prüfen ([smbd](https://www.samba.org/samba/docs/current/man-html/smbd.8.html) und [nmbd](https://www.samba.org/samba/docs/current/man-html/nmbd.8.html)):

```bash
sudo systemctl status smbd
sudo systemctl status nmbd
```

> `service smbd status` funktioniert zwar noch als Wrapper, aber der native Weg ist heute `systemctl`.

## 2. USB-Laufwerk einbinden

Robustere fstab-Zeile mit systemd-Automount statt reiner UUID-Zeile — verhindert, dass der Boot hängt, wenn das Laufwerk mal nicht angeschlossen ist:

```
UUID=<some_uuid>  /media/<somefolder>  ext4  defaults,nofail,x-systemd.automount,x-systemd.device-timeout=10  0  2
```

- `nofail` – Boot bricht nicht ab, falls Laufwerk fehlt
- `x-systemd.automount` – wird erst beim ersten Zugriff eingehängt, beschleunigt den Boot

## 3. Samba konfigurieren

Datei `/etc/samba/smb.conf` bearbeiten.

### Global-Sektion

```ini
[global]
   vfs objects = fruit streams_xattr
   fruit:aapl = yes
```

> Die alte `socket options = TCP_NODELAY IPTOS_LOWDELAY SO_RCVBUF=...`-Zeile ist **obsolet** und bringt seit Samba 4.x nichts mehr — laut Samba-Wiki explizit nicht mehr empfohlen. Einfach weglassen.

### Freigabe anlegen

```ini
[Share]
   path = /media/usb1
   read only = no
   valid users = pi
   vfs objects = catia fruit streams_xattr
   fruit:time machine = yes
```

**Berechtigungshinweis (seit Bookworm neu):** Debian hat die Standard-Rechte für Home-Verzeichnisse verschärft (nur noch der Owner hat Zugriff auf `/home/<user>`). Liegt die Freigabe innerhalb eines Home-Verzeichnisses, zusätzlich:

```ini
   force user = pi
```

sonst gibt es Permission-Fehler, die es früher nicht gab.

### Mac-Kompatibilität / Time Machine

Die `vfs objects = catia fruit streams_xattr` + `fruit:time machine = yes`-Zeilen oben reichen aus, damit macOS die Freigabe direkt als Time-Machine-Ziel erkennt — **ganz ohne Netatalk/AFP**. Netatalk ist in Debian Bookworm nicht mehr enthalten, da Apple AFP komplett zugunsten von SMB aufgegeben hat.

Für automatische Erkennung im Finder / in den Time-Machine-Einstellungen zusätzlich mDNS/Bonjour installieren:

```bash
sudo apt install avahi-daemon -y
```

Ohne `avahi-daemon` taucht die Freigabe nicht automatisch auf, ist aber weiterhin manuell per IP erreichbar.

## 4. Dienste neu starten & Passwort setzen

```bash
sudo systemctl restart smbd nmbd
sudo smbpasswd -a pi
```

## Zusammenfassung der wichtigsten Änderungen ggü. alter Anleitung

| Thema | Früher | Jetzt |
|---|---|---|
| Dienstverwaltung | `service smbd status` | `systemctl status smbd` |
| Socket-Tuning | `socket options = ...` | entfällt, kein Nutzen mehr |
| Mount-Robustheit | reine UUID-Zeile | `nofail` + `x-systemd.automount` |
| Home-Verzeichnis-Rechte | unproblematisch | `force user` oft nötig (Bookworm-Härtung) |
| Mac-Kompatibilität | nicht abgedeckt | `vfs_fruit`-Module + `fruit:time machine = yes` |
| Time-Machine-Backup | Netatalk/AFP nötig | direkt über SMB, kein Netatalk mehr (aus Debian entfernt) |
| Auto-Discovery auf Mac | — | `avahi-daemon` |

## Quellen

- https://www.samba.org/samba/docs/current/man-html/smbd.8.html
- https://www.samba.org/samba/docs/current/man-html/nmbd.8.html
- https://wiki.samba.org/index.php/Configure_Samba_to_Work_Better_with_Mac_OS_X
- https://www.samba.org/samba/docs/current/man-html/vfs_fruit.8.html
- https://wiki.ubuntuusers.de/Externe_Laufwerke_statisch_einbinden/
