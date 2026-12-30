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

Laufwerk: `/dev/sda2`, NTFS, Label „Volume“, `PARTUUID=d3d42a5e-b6ee-4f7a-990d-c169d7862fbd`.

Da NTFS kein natives Linux-Dateisystem ist, wird der `ntfs-3g`-Treiber benötigt:

```bash
sudo apt install ntfs-3g -y
```

Robustere fstab-Zeile mit systemd-Automount statt reiner UUID-Zeile — verhindert, dass der Boot hängt, wenn das Laufwerk mal nicht angeschlossen ist. `uid`/`gid` simulieren Linux-Ownership, da NTFS das nicht nativ kennt (sonst gehört alles `root`):

Datei `/etc/fstab` bearbeiten (z. B. `sudo nano /etc/fstab`) und folgende Zeile am Ende ergänzen:

```
PARTUUID=d3d42a5e-b6ee-4f7a-990d-c169d7862fbd  /media/nas1  ntfs-3g  defaults,nofail,x-systemd.automount,x-systemd.device-timeout=10,uid=pi,gid=pi  0  0
```

Mountpoint anlegen und Mount testen, bevor man dem Automount vertraut:

```bash
sudo mkdir -p /media/nas1
sudo mount -a
```

`mount -a` liest `/etc/fstab` neu ein und mountet alle dort eingetragenen, noch nicht eingehängten Laufwerke — schlägt es fehl, meldet es sofort einen Fehler in der fstab-Zeile, statt erst beim nächsten Reboot zu scheitern.

- `nofail` – Boot bricht nicht ab, falls Laufwerk fehlt
- `x-systemd.automount` – wird erst beim ersten Zugriff eingehängt, beschleunigt den Boot
- `uid=pi,gid=pi` – NTFS kennt keine Unix-Rechte, ohne diese Option gehört alles `root`
- Falls das Laufwerk aktuell noch unter `/media/pi/Volume` automatisch eingehängt wird (z. B. per udisks/Desktop-Automount), diesen Automount vorher deaktivieren bzw. Mountpoint-Konflikt vermeiden — bei Raspberry Pi OS Lite ist das i. d. R. kein Problem, da kein Desktop-Automounter läuft

## 3. Samba konfigurieren

Datei `/etc/samba/smb.conf` bearbeiten.

### Global-Sektion

```ini
[global]
   vfs objects = fruit streams_xattr
   fruit:aapl = yes
   server min protocol = SMB3
   server smb encrypt = required
```

- `server min protocol = SMB3` – SMB1 und SMB 2.x werden abgelehnt. Ohne diese Zeile akzeptiert Samba noch SMB 2.0.2, das keine Verschlüsselung kennt; ein Angreifer im Netz könnte die Verbindung darauf herunterhandeln.
- `server smb encrypt = required` – jede Verbindung wird verschlüsselt (bei SMB 3.1.1 mit AES-GCM) und damit auch gegen Manipulation geschützt. Standard ist `default`: Verschlüsselung wird nur *angeboten* und lediglich genutzt, wenn der Client sie verlangt – Dateiinhalte und Dateinamen gingen sonst im Klartext durchs (W)LAN.

Der Pi 5 hat AES-Hardwarebeschleunigung, die Verschlüsselung kostet daher kaum Durchsatz. macOS (inkl. Time Machine), Windows 10/11, Android-Apps auf Basis aktueller SMB-Bibliotheken und Linux (`cifs`, `smbclient`) kommen damit klar. **Alte Geräte** (z. B. ältere Smart-TVs/Mediaplayer, die nur SMB1/2 sprechen) können danach nicht mehr zugreifen – in dem Fall `smb encrypt = required` stattdessen nur in der jeweiligen Freigabe setzen und `server min protocol` weglassen.

> Die alte `socket options = TCP_NODELAY IPTOS_LOWDELAY SO_RCVBUF=...`-Zeile ist **obsolet** und bringt seit Samba 4.x nichts mehr — laut Samba-Wiki explizit nicht mehr empfohlen. Einfach weglassen.

### Freigabe anlegen

```ini
[Share]
   path = /media/nas1
   read only = no
   valid users = pi music
   read list = music
   force user = pi
   force group = pi
   vfs objects = catia fruit streams_xattr
   fruit:time machine = yes
```

**Nur-Lese-Benutzer `music`:** Für Geräte/Apps, die nur Musik abspielen sollen (z. B. Musik-App auf dem Handy), gibt es den eigenen Benutzer `music`. Über `read list` darf er ausschließlich lesen – auch wenn Samba wegen `force user = pi` intern als `pi` auf die Platte zugreift. So kann ein verlorenes Handy bzw. ein dort gespeichertes Passwort weder Dateien noch Time-Machine-Backups verändern oder löschen. `pi` behält Schreibrechte.

**NTFS-Hinweis:** Da NTFS kein natives Unix-Rechtemodell hat, sind `force user`/`force group` hier **zwingend nötig** — sonst simuliert zwar `uid=pi,gid=pi` im Mount die Ownership, aber Samba selbst kennt keine granularen NTFS-ACLs und es kommt sonst leicht zu Schreibrechte-Problemen für andere Samba-User.

**Berechtigungshinweis (seit Bookworm neu, betrifft ext4-Freigaben):** Debian hat zusätzlich die Standard-Rechte für Home-Verzeichnisse verschärft (nur noch der Owner hat Zugriff auf `/home/<user>`). Liegt eine Freigabe innerhalb eines Home-Verzeichnisses, ist auch dort `force user` nötig — bei deinem Setup unter `/media/nas1` nicht relevant.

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

Nur-Lese-Benutzer `music` anlegen (Systembenutzer ohne Home-Verzeichnis und ohne Login-Shell – er existiert nur, weil Samba einen passenden Unix-Benutzer braucht) und Samba-Passwort setzen:

```bash
sudo adduser --system --no-create-home --shell /usr/sbin/nologin music
sudo smbpasswd -a music
```

## 5. Konfiguration prüfen

Syntax und effektive Werte kontrollieren:

```bash
testparm -s 2>/dev/null | grep -Ei "min protocol|smb encrypt|read list|valid users"
```

Während ein Client verbunden ist, zeigt `smbstatus` pro Verbindung Protokollversion und Verschlüsselung – erwartet wird z. B. `SMB3_11` und `AES-128-GCM`:

```bash
sudo smbstatus
```

Test, dass `music` nur lesen darf (Upload muss mit `NT_STATUS_ACCESS_DENIED` scheitern):

```bash
smbclient //localhost/Share -U music -c 'ls; put /etc/hostname schreibtest.txt'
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
| Dateisystem NTFS-Laufwerk | — | `ntfs-3g` + `uid=pi,gid=pi` im Mount + `force user`/`force group` in Samba |
| Protokoll & Verschlüsselung | SMB 2.0.2 erlaubt, Verschlüsselung nur auf Wunsch des Clients | `server min protocol = SMB3` + `server smb encrypt = required` |
| Zugriff für Musik-Apps | voller Schreibzugriff über `pi` | eigener Nur-Lese-Benutzer `music` (`read list`) |

## Quellen

- https://www.samba.org/samba/docs/current/man-html/smbd.8.html
- https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html (`server min protocol`, `server smb encrypt`, `read list`)
- https://www.samba.org/samba/docs/current/man-html/nmbd.8.html
- https://wiki.samba.org/index.php/Configure_Samba_to_Work_Better_with_Mac_OS_X
- https://www.samba.org/samba/docs/current/man-html/vfs_fruit.8.html
- https://wiki.ubuntuusers.de/Externe_Laufwerke_statisch_einbinden/
