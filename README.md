# Bedrock Server Notes

Praxis-Notizen für **Minecraft Bedrock Dedicated Server (BDS)** auf Ubuntu/Mint: Installation, Ordnerstruktur, `server.properties`, Allowlist/Permissions, Ports/NAT/IPv6, systemd-Service, Backups, Updates & typische Fehlerbilder. (Für AMP-Nutzer gibt’s ein eigenes Repo: **amp-notes**.)

**Inhalt:**  
[Quickstart](#quickstart) · [Download & Installation](#install) · [User & Pfade](#paths) · [systemd-Service](#systemd) · [server.properties (Beispiel)](#properties) · [Allowlist & Permissions](#allowlist) · [Netzwerk/Ports/IPv6](#network) · [Konsole & Befehle](#console) · [Backups & Restore](#backups) · [Updates](#updates) · [Einzeiler](#oneliners) · [Troubleshooting](#troubleshooting)

---

<a id="quickstart"></a>
## 🚀 Quickstart

```bash
# Abhängigkeiten & Tools
sudo apt update
sudo apt install -y unzip curl jq ufw

# Technik-User & Zielpfad
sudo adduser --system --home /opt/bedrock --group bedrock
sudo mkdir -p /opt/bedrock && sudo chown -R bedrock:bedrock /opt/bedrock

# (Schneller Download-Helper: lädt die neueste Linux-ZIP von der Minecraft-Seite)
sudo -u bedrock bash -lc '
  cd /opt/bedrock
  curl -fsSL https://www.minecraft.net/en-us/download/server/bedrock \
  | grep -oE "https://.+/bedrock-server-.+bin-linux.+\.zip" \
  | head -n1 \
  | xargs -I{} curl -fLo bedrock-server.zip "{}"
  unzip -o bedrock-server.zip
'
```

> Hinweis: Der Download-Link auf minecraft.net ändert sich regelmäßig – der obige Einzeiler parst die Seite dynamisch. Falls er mal bricht, die ZIP manuell von der Seite holen und nach `/opt/bedrock` kopieren.

---

<a id="paths"></a>
## 📁 User & Pfade (Ordnerstruktur)

```bash
# Besitzer & Rechte sicherstellen
sudo chown -R bedrock:bedrock /opt/bedrock
sudo chmod -R 750 /opt/bedrock

# Wichtige Dateien/Ordner
ls -1 /opt/bedrock
# bedrock_server
# start.sh
# server.properties
# allowlist.json          (früher: whitelist.json)
# permissions.json
# worlds/                 (Weltdaten)
```

---

<a id="systemd"></a>
## 🧩 systemd-Service (autostartfähig)

```ini
# /etc/systemd/system/bedrock.service
[Unit]
Description=Minecraft Bedrock Dedicated Server
Wants=network-online.target
After=network-online.target

[Service]
User=bedrock
WorkingDirectory=/opt/bedrock
# BDS braucht LD_LIBRARY_PATH=.
ExecStart=/bin/bash -lc 'LD_LIBRARY_PATH=. ./bedrock_server'
Restart=always
RestartSec=5
# einfache Härtung
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full
ProtectHome=true
ReadWritePaths=/opt/bedrock

[Install]
WantedBy=multi-user.target
```

Aktivieren/Starten & Logs ansehen:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now bedrock
sudo systemctl status bedrock
journalctl -u bedrock -e -f
```

---

<a id="properties"></a>
## ⚙️ `server.properties` (Beispiel & Hinweise)

```properties
# /opt/bedrock/server.properties (Auszug, anpassen!)
server-name=My Bedrock Server
gamemode=survival
difficulty=normal
allow-cheats=false
max-players=10
online-mode=true           # XBL-Auth: für Konsolen-/Mobile-Crossplay nötig
allow-list=false           # true = nur Spieler in allowlist.json
server-port=19132          # IPv4-UDP
server-portv6=19132        # IPv6-UDP (gleich wie v4 setzen für öffentliche Erreichbarkeit)
view-distance=12
tick-distance=4
player-idle-timeout=0
texturepack-required=false
```

**Wichtig:**
- `online-mode=true` lassen, wenn **Xbox/PS/Switch/Android/iOS** joinen sollen (Xbox Live Auth).  
- `server-portv6=19132` setzen, wenn du IPv6 öffentlich nutzt (empfohlen; vermeidet „IPv4-only“ Probleme).  
- Nach Änderungen: `sudo systemctl restart bedrock`.

---

<a id="allowlist"></a>
## 👥 Allowlist & Permissions (Operator)

**Allowlist aktivieren (optional):**
```properties
# server.properties
allow-list=true
```

**`allowlist.json` (Beispiel):**
```json
[
  { "name": "YourGamertag", "xuid": "253327xxxxxxx", "ignoresPlayerLimit": false }
]
```

**`permissions.json` (Operator-Rechte):**
```json
[
  { "permission": "operator", "xuid": "253327xxxxxxx" }
]
```

**XUID bekommen:**
- Spieler einmal joinen lassen → BDS zeigt XUID in der Konsole/Logs an.  
- Alternativ externe XUID-Lookup-Tools (Gamertag → XUID).

> Rollen: `visitor` · `member` · `operator`

---

<a id="network"></a>
## 🌐 Netzwerk / Ports / IPv6

```bash
# UFW: Bedrock-Port öffnen (UDP, v4/v6)
sudo ufw allow 19132/udp
sudo ufw status verbose

# Router/NAT (IPv4): Portweiterleitung 19132/udp → Server (LAN-IP)
# Öffentliche IPv6: AAAA-DNS setzen, falls Domain vorhanden.
```

**Tipps:**
- **DS-Lite/CGNAT**: IPv4 von außen oft nicht erreichbar → **IPv6** nutzen oder extern hosten/Tunnel.  
- Auf Konsolen ist Custom-Server-Join eingeschränkt – übliche Workarounds sind DNS-Tricks (BedrockConnect) oder Hosting-Anbieter mit passender Integration.  
- Test von extern (Mobile Daten): `nc -uvz <deinedomain> 19132` (oder Online-Portchecker für UDP).

---

<a id="console"></a>
## 🖥️ Konsole & Befehle

Mit systemd siehst du die Ausgabe über `journalctl`. Interaktive Befehle (z. B. `list`, `kick`, `whitelist`/`allowlist`-Kommandos) gibst du am einfachsten ein, wenn du **temporär manuell** startest:

```bash
# Server anhalten
sudo systemctl stop bedrock

# Manuell im Vordergrund (mit Live-Konsole)
sudo -u bedrock bash -lc 'cd /opt/bedrock && LD_LIBRARY_PATH=. ./bedrock_server'
# (Strg+C zum Beenden, danach wieder per systemd starten)
```

Alternativ: BDS in **tmux** laufen lassen (siehe dein Repo `tmux-cheats`) und mit `tmux attach` verbinden.

---

<a id="backups"></a>
## 🔄 Backups & Restore

**Schnelles rsync-Backup (Daten & Welt):**
```bash
sudo mkdir -p /srv/backup/bedrock
sudo rsync -aHAX --delete /opt/bedrock/ /srv/backup/bedrock/latest/
```

**Cron-Skript mit Rotation (täglich, 7 Tage aufbewahren):**
```bash
sudo tee /usr/local/bin/backup_bedrock.sh >/dev/null <<'SH'
#!/usr/bin/env bash
set -euo pipefail
SRC="/opt/bedrock"
DST="/srv/backup/bedrock"
STAMP="$(date +%F_%H-%M-%S)"
DEST="${DST}/${STAMP}"
mkdir -p "$DEST"
rsync -aHAX --delete --info=stats2 "${SRC}/" "${DEST}/"
find "$DST" -maxdepth 1 -type d -name '20*' -mtime +7 -print -exec rm -rf {} \;
SH
sudo chmod +x /usr/local/bin/backup_bedrock.sh
```

```cron
# root: crontab -e
0 3 * * * /usr/bin/flock -n /var/lock/backup_bedrock.lock /usr/local/bin/backup_bedrock.sh >>/var/log/backup_bedrock.log 2>&1
```

**Restore:**
```bash
sudo systemctl stop bedrock
LAST="$(ls -1dt /srv/backup/bedrock/20* | head -n1)"
sudo rsync -aHAX --delete "${LAST}/" "/opt/bedrock/"
sudo chown -R bedrock:bedrock /opt/bedrock
sudo systemctl start bedrock
```

---

<a id="updates"></a>
## 🛠️ Updates (BDS)

```bash
sudo systemctl stop bedrock
sudo -u bedrock bash -lc '
  cd /opt/bedrock
  curl -fsSL https://www.minecraft.net/en-us/download/server/bedrock \
  | grep -oE "https://.+/bedrock-server-.+bin-linux.+\.zip" \
  | head -n1 \
  | xargs -I{} curl -fLo bedrock-server.zip "{}"
  unzip -o bedrock-server.zip
'
sudo systemctl start bedrock
```

> Backups vorher prüfen. Nach großen Updates `server.properties` Diff checken (neue Keys).

---

<a id="oneliners"></a>
## 🧰 Nützliche Einzeiler

```bash
# Prüfen, ob 19132/udp lokal lauscht
sudo ss -u -lpn | grep 19132 || echo "19132/udp nicht in LISTEN"

# Letzte 100 Logzeilen des Services
journalctl -u bedrock -n 100 --no-pager

# Weltgröße & größte Ordner ermitteln
du -h /opt/bedrock/worlds | tail -n1
sudo du -xh /opt/bedrock | sort -h | tail -n 20
```

---

<a id="troubleshooting"></a>
## 🧯 Troubleshooting

- **Freunde kommen nicht drauf:**  
  UFW/Router-Port 19132/udp (v4/v6) prüfen, `server-portv6` gesetzt? DS-Lite/CGNAT? Von extern testen.

- **Konsole zeigt XUID nicht:**  
  Spieler einmal joinen lassen oder Logs breiter ansehen: `journalctl -u bedrock -b | less -S`.

- **„online-mode=false“ gesetzt → Konsolen-Join schlägt fehl:**  
  Für Konsolen **muss** `online-mode=true` sein (Xbox Live Auth).

- **Welt beschädigt:**  
  Restore der `worlds/` aus Backup; notfalls `level.db` prüfen (Bedrock nutzt LevelDB).

- **Service startet nicht:**  
  `systemctl status bedrock -l` & `journalctl -u bedrock -e`.  
  `LD_LIBRARY_PATH` & `WorkingDirectory` korrekt? Rechte `bedrock:bedrock` vorhanden?

---

> **Hinweis:** Werte (Ports, Namen, Pfade) an deine Umgebung anpassen. Für Hosting über AMP siehe dein Repo **amp-notes** (Reverse Proxy, Backups, mehrere Instanzen).