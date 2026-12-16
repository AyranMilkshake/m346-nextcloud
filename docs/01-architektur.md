# 1. Architektur

## 1.1 Überblick

```mermaid
flowchart LR
    U[Benutzer / Browser] -- HTTP 80 --> W
    subgraph Cloud["AWS Default-VPC, Subnetz z. B. 172.31.0.0/20"]
        W["Web-Server<br/>Apache + PHP + Nextcloud<br/>öffentliche IP"]
        D["DB-Server<br/>MariaDB<br/>nur private IP"]
        W -- MySQL 3306, intern --> D
        D -- apt über tinyproxy 8888 --> W
    end
```

*Legende:* Kästen = Server, äusserer Rahmen = privates Netz in AWS, Pfeil = Verbindung in Pfeilrichtung mit Protokoll/Port. Der Benutzer erreicht nur den Web-Server. Der DB-Server ist nur intern erreichbar und holt seine Pakete über den Web-Server.

| Komponente | Server | Zugriff |
|---|---|---|
| Apache 2.4 + PHP + Nextcloud-Archiv | Web-Server | öffentlich Port 80 (443 offen für späteres HTTPS, siehe 1.4), SSH 22; Port 8888 (tinyproxy) nur vom DB-Server |
| MariaDB | DB-Server | keine öffentliche IP; Port 3306 und SSH 22 nur vom Web-Server |

## 1.2 Entscheidungen

| Thema | Entscheidung | Begründung |
|---|---|---|
| Installation | Archiv (`latest.tar.bz2`) nach `/var/www/nextcloud` | Vorgabe: kein Docker, kein Web Installer |
| Integrität | SHA256-Prüfsumme des Archivs wird verglichen | Manipulierte oder defekte Downloads erkennen |
| Document Root | `/var/www/nextcloud` direkt | Aufruf über `http://<IP>/` statt `/nextcloud` (Bewertungskriterium A4) |
| Datenverzeichnis | `/var/nextcloud-data`, ausserhalb des Webroots | Sicherheitsempfehlung von Nextcloud |
| Datenbank | MariaDB auf separatem Server | Vorgabe: getrennte Server |
| DB-Erreichbarkeit | `bind-address` = interne IP, UFW erlaubt 3306 nur vom Web-Subnetz, DB-User nur vom Web-Subnetz | Mehrschichtige Absicherung (Netz, Firewall, Benutzerrechte) |
| Root-Zugang DB | Passwort zusätzlich zu `unix_socket`, Passwort zufällig (24 Zeichen) | Kriterium A4: Root mit sicherem Passwort |
| Passwörter | pro Rendering zufällig, nur in `rendered/` (gitignored) | Keine Secrets im Repository |
| Automatisierung | Cloud-Init führt Bash-Skripte aus | Kriterium A5, funktioniert bei jedem Cloud-Anbieter |
| Bereitstellung AWS | `deploy-aws.sh` mit AWS CLI, Security Group der DB erlaubt nur die Web-SG als Quelle | Ein Befehl genügt (Kriterium A1), Zugriff auf die DB hängt nicht von IP-Bereichen ab |
| Pakete für den DB-Server | DB-Server ohne öffentliche IP, `apt` läuft über tinyproxy auf dem Web-Server (`WEB_IP:8888`) | Vorgabe der Lehrperson (10.12.2026): DB nur mit privater IP; Security Group erlaubt 8888 nur von der DB-SG |
| Datenbank-Konfiguration | `READ-COMMITTED`, `binlog_format=ROW`, `utf8mb4`, `innodb_log_file_size = 256M` | Empfehlungen aus der Nextcloud-Admin-Doku; die InnoDB-Grösse behebt die Warnung aus Testlauf 2 (T7, PR #11) |

## 1.3 Ablauf der Automatisierung

0. Optional: `deploy-aws.sh` übernimmt die Schritte 1-2 und das Starten der Server in AWS.
1. `render.sh` erzeugt zwei `user-data`-Dateien. Diese enthalten die Konfiguration und das jeweilige Install-Skript.
2. Beim ersten Boot schreibt Cloud-Init die Dateien und startet das Skript per `runcmd`.
3. **DB-Server:** MariaDB installieren, an interne IP binden, Datenbank und Benutzer anlegen, Root-Passwort setzen, Firewall aktivieren.
4. **Web-Server:** Apache und PHP-Module installieren, Archiv laden und prüfen, VirtualHost und PHP konfigurieren, Firewall aktivieren, auf die DB warten und die Verbindung testen.
5. Der Web-Server gibt URL, IP und DB-Angaben in der Konsole und in `/root/nextcloud-install-info.txt` (nur root) aus. `/etc/motd` zeigt nur URL und Status, ohne DB-Passwort.

## 1.4 Sicherheit

- Der DB-Server hat keine öffentliche IP. Port 3306 ist weder im Internet noch ausserhalb des Web-Subnetzes erreichbar. Die Security Group der DB erlaubt nur die Web-SG als Quelle.
- Der tinyproxy auf dem Web-Server (Port 8888) ist nur aus dem Subnetz (UFW) und nur von der DB-SG (Security Group) erreichbar.
- Das DB-Passwort für Nextcloud wird bewusst auf der Konsole ausgegeben (Aufgabenstellung). Die Konsole ist deshalb als sensibel zu behandeln.
- Kein HTTPS im Projektumfang. Für produktiven Einsatz: Let's Encrypt (`certbot --apache`) und eine Domain.
