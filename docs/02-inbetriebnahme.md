# 2. Inbetriebnahme

Es gibt zwei Wege: **automatisch mit AWS** (empfohlen, Kapitel 2.0) oder **manuell** in einer beliebigen Cloud (Kapitel 2.1-2.3).

## 2.0 Automatisch mit AWS

```bash
git clone https://github.com/GBS-SG/m346-nextcloud.git && cd m346-nextcloud
aws configure            # nur ausserhalb der AWS-CloudShell nötig (bzw. Learner-Lab-Credentials nach ~/.aws/credentials kopieren)
./scripts/deploy-aws.sh
```

| Schritt | Was `deploy-aws.sh` macht |
|---|---|
| 1 | Default-VPC und ein Default-Subnetz ermitteln |
| 2 | Security Groups `m346-nextcloud-web` (22/80/443 öffentlich, 8888 **nur** von der DB-SG für den apt-Proxy) und `m346-nextcloud-db` (3306 und 22 **nur** von der Web-SG) anlegen |
| 3 | Aktuelles Ubuntu-24.04-Image von Canonical suchen |
| 4 | Zwei freie interne IPs (DB und Web) wählen und `render.sh` mit beiden aufrufen |
| 5 | DB-Server (feste interne IP, **keine** öffentliche IP) und Web-Server (feste interne IP + öffentliche IP) mit Cloud-Init starten |
| 6 | Warten, bis `http://<IP>/` den Installationsassistenten zeigt (max. 15 Min) |
| 7 | URL und Datenbank-Angaben ausgeben |

Optionale Variablen:

| Variable | Standard | Zweck |
|---|---|---|
| `REGION` | aus `aws configure`, sonst `us-east-1` | AWS-Region |
| `KEY_NAME` | leer | Key Pair für SSH, im Learner Lab `vockey` |
| `WEB_TYPE` / `DB_TYPE` | `t3.small` | Instanztypen |

Beispiel: `KEY_NAME=vockey ./scripts/deploy-aws.sh`

Aufräumen: `./scripts/destroy-aws.sh` (beendet alle Instanzen mit Tag `Project=m346-nextcloud`, entfernt die gegenseitigen SG-Regeln und löscht die Security Groups).

> **Hinweis:** Der DB-Server erhält **keine** öffentliche IP (Vorgabe der Lehrperson vom 10.12.2026). Seine Pakete lädt er über `tinyproxy` auf dem Web-Server (Port 8888, nur von der DB-SG erreichbar). MariaDB lauscht nur auf der internen IP.

## 2.1 Netz vorbereiten (manuell)

1. Privates Netz/Subnetz anlegen, z. B. `10.0.1.0/24`.
2. Security Groups:

| Server | Eingehend |
|---|---|
| Web | TCP 22, 80, 443 aus `0.0.0.0/0`, TCP 8888 **nur** vom DB-Server (apt-Proxy) |
| DB | TCP 22 und TCP 3306 **nur** vom Web-Server, keine öffentliche IP |

3. DB-Server und Web-Server mit **fester privater IP** planen, z. B. DB `10.0.1.10` und Web `10.0.1.20`. Die DB-IP steht in der Konfiguration des Web-Servers, die Web-IP braucht der DB-Server für den apt-Proxy.

## 2.2 Cloud-Init-Dateien erzeugen

```bash
git clone <repo-url> && cd <repo>
./scripts/render.sh 10.0.1.0/24 10.0.1.10 10.0.1.20
```

Der dritte Wert (Web-IP) ist wichtig: Ohne ihn ist der apt-Proxy aus, und ein DB-Server ohne öffentliche IP kann keine Pakete installieren.

Ausgabe in `rendered/` (wird nicht eingecheckt):

- `db.user-data.yaml`
- `web.user-data.yaml`
- `secrets.env`

## 2.3 Server starten

1. **DB-Server**: Ubuntu 24.04 LTS, private IP `10.0.1.10`, **keine** öffentliche IP. Inhalt von `db.user-data.yaml` als *User Data / Cloud-Init* einfügen.
2. **Web-Server**: Ubuntu 24.04 LTS, private IP `10.0.1.20` und öffentliche IP, Inhalt von `web.user-data.yaml` als *User Data* einfügen.

Der Web-Server wartet bis zu 10 Minuten auf die Datenbank und der DB-Server bis zu 10 Minuten auf den Proxy, die Reihenfolge ist also nicht kritisch.

### Beispiel mit AWS CLI

```bash
aws ec2 run-instances --image-id <ubuntu-24.04-ami> --instance-type t3.small \
  --subnet-id <subnet> --private-ip-address 10.0.1.10 --no-associate-public-ip-address --security-group-ids <sg-db> \
  --user-data file://rendered/db.user-data.yaml

aws ec2 run-instances --image-id <ubuntu-24.04-ami> --instance-type t3.small \
  --subnet-id <subnet> --private-ip-address 10.0.1.20 --associate-public-ip-address --security-group-ids <sg-web> \
  --user-data file://rendered/web.user-data.yaml
```

## 2.4 Ergebnis prüfen

Nach ca. 3-5 Minuten (Konsole/Systemlog des Web-Servers oder per SSH `cat /root/nextcloud-install-info.txt`):

```
URL (oeffentlich) : http://<IP>/
Assistent erreichbar: JA
DB-Verbindung OK  : JA
Datenbank-Benutzer / -Passwort / -Name / -Host ...
```

URL im Browser öffnen, der Nextcloud-Installationsassistent erscheint. Dort Admin-Konto anlegen, unter «Storage & database» das Datenverzeichnis von `/var/www/nextcloud/data` auf **`/var/nextcloud-data`** ändern und die ausgegebenen Datenbank-Angaben eintragen (Host als `<DB-IP>:3306`).

## 2.5 Fehlersuche

| Symptom | Prüfen |
|---|---|
| Keine Ausgabe auf der Konsole | `sudo cat /var/log/cloud-init-output.log`, `/var/log/nextcloud-project-web.log` |
| `DB-Verbindung OK: NEIN` | Security Group der DB, richtige DB-IP an `render.sh` übergeben, `ufw status` und `ss -ltn` auf dem DB-Server |
| Seite lädt nicht | `systemctl status apache2`, Security Group Port 80 |
| DB-Server `status: error`, apt hängt | Wurde `render.sh` mit der Web-IP (3. Wert) aufgerufen? Auf dem DB-Server `cat /etc/apt/apt.conf.d/90nextcloud-proxy`, auf dem Web-Server `systemctl status tinyproxy`, SG-Regel 8888 von der DB-SG |
| `destroy-aws.sh`: `DependencyViolation` | Die SGs verweisen gegenseitig aufeinander. Ab PR #10 entfernt das Skript die Regeln selbst, sonst von Hand mit `aws ec2 revoke-security-group-ingress` |
| Assistent meldet Datenbankfehler | Host im Assistenten als `<DB-IP>:3306` angeben, Subnetz-Angabe aus `render.sh` mit tatsächlichem Subnetz vergleichen |

## 2.6 Aufräumen

Server in der Cloud-Konsole löschen. Lokal `rm -rf rendered/`.
