# 3. Testprotokoll

> Dieses Protokoll enthält zwei Testläufe im AWS Academy Learner Lab: [3.1 Testlauf 1](#31-testlauf-1-09122026) und [3.2 Testlauf 2](#32-testlauf-2-15122026-nach-den-korrekturen) nach den Korrekturen sowie einen [3.3 Nachtest](#33-nachtest-von-main-nach-pr-10-und-pr-11-15122026) des finalen Stands von `main`. Passwörter sind auf allen Screenshots geschwärzt. Die Server wurden nach jedem Test mit `scripts/destroy-aws.sh` gelöscht.

## 3.1 Testlauf 1 (09.12.2026)

| Angabe | Wert |
|---|---|
| Testzeitpunkt | 09.12.2026, 15:20–16:48 |
| Testperson(en) | Samiullah Safi |
| Cloud / Region | AWS us-east-1 (Learner Lab), 2 × t3.small |
| Image | Ubuntu 24.04 LTS |
| Nextcloud-Version | Nextcloud Hub 26 Summer (35.0.3), MariaDB 10.11.14, PHP 8.3.6 |
| Repository-Stand (Commit) | `22edb4f` |

### Übersicht Testlauf 1

| ID | Testfall | Ergebnis |
|---|---|---|
| T1 | Cloud-Init läuft auf beiden Servern fehlerfrei durch | NOK (Web), nach erneutem Ausführen OK |
| T2 | Installationsassistent unter `http://<öffentliche IP>/` erreichbar | OK |
| T3 | DB-Server nur intern erreichbar (von aussen kein Zugriff auf 3306) | OK |
| T4 | Verbindung Web zu DB über interne IP funktioniert | OK |
| T5 | Konsole zeigt IP und DB-Angaben | OK |
| T6 | Root-Zugang DB nur mit Passwort (nicht ohne) | OK |
| T7 | Installationsassistent schliesst mit den ausgegebenen DB-Angaben erfolgreich ab | OK |
| T8 | Anmeldung und Datei-Upload in Nextcloud | OK |

---

### T1 Cloud-Init

- **Vorgehen:** Deploy mit `KEY_NAME=vockey ./scripts/deploy-aws.sh`, danach in der CloudShell `web 'cloud-init status --long'` und `db 'cloud-init status --long'`, Log mit `web 'sudo tail -40 /var/log/nextcloud-project-web.log'`.
- **Erwartet:** `status: done`, keine Fehler in `/var/log/cloud-init-output.log`.
- **Ergebnis:** NOK beim ersten Durchlauf. DB-Server: `status: done`, `errors: []`. Web-Server: `status: error`, weil `apt-get install` mit `404 Not Found` (Pakete `libheif` von security.ubuntu.com) abbrach. Das Deploy-Skript meldete deshalb `Assistent erreichbar: NEIN`, der Browser zeigte `ERR_CONNECTION_REFUSED`. Nach manuellem Neustart mit `web 'sudo bash /usr/local/sbin/install-web.sh'` lief die Installation durch: `HTTP-Status: 200`, `Assistent erreichbar: JA`, `DB-Verbindung OK: JA`.
- **Screenshot:**
  ![T1 DB](img/t1-cloud-init.png)
  ![T1 Fehler Status](img/t1-fehler-status.png)
  ![T1 Fehler 404](img/t1-fehler.png)
  ![T1 Browser](img/problem-assistent.png)
  ![T1 nach Neustart](img/t1-nach-neustart.png)
- **Fazit / Massnahmen:** Die Skripte selbst waren korrekt, der Abbruch kam von einem kurzzeitigen Fehler auf dem Ubuntu-Paketserver. Weil ein Fehler bei `apt-get` die ganze Installation stoppt, haben wir eine Wiederholung eingebaut (PR #3: 3 Versuche mit 15 s Pause). Massnahme: Beim nächsten Testlauf prüfen, ob beide Server ohne manuellen Eingriff `status: done` melden.

### T2 Installationsassistent erreichbar

- **Vorgehen:** `http://<öffentliche IP>/` im Browser öffnen.
- **Erwartet:** Der Installationsassistent von Nextcloud wird direkt angezeigt (nicht unter `/nextcloud`).
- **Ergebnis:** OK. Unter `http://3.238.6.233/` erscheint direkt die Seite «Create administration account», ohne `/nextcloud` in der Adresse.
- **Screenshot:** ![T2](img/t2-assistent.png)
- **Fazit / Massnahmen:** Nextcloud ist direkt unter der öffentlichen IP erreichbar, wie im Auftrag verlangt. Keine Massnahme nötig.

### T3 DB von aussen nicht erreichbar

- **Vorgehen:** In der CloudShell (ausserhalb des Netzes) `timeout 5 bash -c "</dev/tcp/$DB_PUB/3306"` auf die öffentliche IP des DB-Servers.
- **Erwartet:** Timeout / filtered / refused.
- **Ergebnis:** OK. Ausgabe `3306 ZU (gut)`. Hinweis: Der DB-Server hatte in diesem Testlauf noch eine öffentliche IP (`32.200.98.225`), der Port war aber durch die Security Group gesperrt.
- **Screenshot:** ![T3](img/t3-db-extern.png)
- **Fazit / Massnahmen:** Der Port 3306 ist von aussen gesperrt, die Security Group wirkt. Die Lehrperson verlangt aber, dass der DB-Server nur eine private IP hat. Massnahme: Deploy so anpassen, dass die DB keine öffentliche IP bekommt und ihre Pakete über einen Proxy auf dem Web-Server lädt (PR #4 und PR #6, `fix/db-private-ip`), danach T3 wiederholen.

### T4 Verbindung Web zu DB

- **Vorgehen:** Auf dem Web-Server `mariadb -h <DB-IP> -u nextcloud -p nextcloud -e 'SELECT 1;'`.
- **Erwartet:** Ausgabe `1`.
- **Ergebnis:** OK. `mariadb -h 172.31.0.128 -u nextcloud -p nextcloud -e 'SELECT 1 AS verbindung_ok;'` gibt `verbindung_ok = 1` zurück.
- **Screenshot:** ![T4](img/t4-db-verbindung.png)
- **Fazit / Massnahmen:** Web- und DB-Server sprechen über die interne IP miteinander, der Nextcloud-Benutzer hat Zugriff auf die Datenbank. Keine Massnahme nötig.

### T5 Konsolenausgabe

- **Vorgehen:** Systemlog/Konsole des Web-Servers bzw. `cat /root/nextcloud-install-info.txt`.
- **Erwartet:** URL, interne IP, DB-Benutzer, DB-Passwort, DB-Name, DB-Host.
- **Ergebnis:** OK. Die Konsole zeigt URL `http://3.238.6.233/`, interne IP `172.31.11.211`, HTTP-Status 200, DB-Benutzer, DB-Passwort (geschwärzt), DB-Name und DB-Host `172.31.0.128:3306`. Das Deploy-Skript gibt die gleichen Angaben am Ende aus.
- **Screenshot:**
  ![T5](img/t5-konsole.png)
  ![T5 Deploy](img/t5-deploy.png)
- **Fazit / Massnahmen:** Alle Angaben für den Installationsassistenten werden in der Konsole und am Ende des Deploy-Skripts angezeigt. Keine Massnahme nötig. Das Passwort muss auf Screenshots immer geschwärzt werden.

### T6 DB-Root nur mit Passwort

- **Vorgehen:** Auf dem DB-Server als normaler Benutzer `mariadb -u root` (soll fehlschlagen), danach `mariadb -u root -p` mit Passwort aus `secrets.env`.
- **Erwartet:** Ohne Passwort Access denied, mit Passwort Erfolg.
- **Ergebnis:** OK. `mariadb -u root` ergibt `ERROR 1698 (28000): Access denied for user 'root'@'localhost'`. Mit `mariadb -u root -p` und dem Passwort aus `secrets.env` ist der Login möglich, `SELECT VERSION();` zeigt `10.11.14-MariaDB`.
- **Screenshot:** ![T6](img/t6-root.png)
- **Fazit / Massnahmen:** Der Root-Zugang ist für normale Benutzer ohne Passwort gesperrt und funktioniert mit dem generierten, zufälligen Passwort (24 Zeichen). Zusätzlich bleibt der Ubuntu-Standard `unix_socket` aktiv: Wer auf dem DB-Server bereits Linux-root ist (`sudo mariadb`), kommt ohne Passwort hinein. Das ist bewusst so (siehe [1.2 Entscheidungen](01-architektur.md#12-entscheidungen)), weil Linux-root den Server ohnehin vollständig kontrolliert. Keine Massnahme nötig.

### T7 Installationsassistent abschliessen

- **Vorgehen:** Admin-Konto anlegen, DB-Angaben aus der Konsole eintragen, Installation starten.
- **Erwartet:** Installation erfolgreich, Nextcloud-Startseite wird angezeigt.
- **Ergebnis:** OK. Admin-Konto `admin`. Das Datenverzeichnis haben wir im Assistenten vom Standardwert `/var/www/nextcloud/data` auf `/var/nextcloud-data` geändert (ausserhalb des Webroots, so wie es die Konsole ausgibt). DB `nextcloud` auf `172.31.0.128:3306`. Nach «Install» und «Skip» bei den empfohlenen Apps erscheint das Dashboard. Die Verwaltungsübersicht zeigt Warnungen: kein HTTPS, PHP 8.3 ist ab Nextcloud 35 veraltet, Maintenance-Window nicht gesetzt, Mimetype-Migrationen verfügbar, fehlende HTTP-Header (`Strict-Transport-Security`) und «Database configuration: 1 database check is failing».
- **Screenshot:**
  ![T7](img/t7-installation.png)
  ![T7 Warnungen](img/t7-warnungen.png)
- **Fazit / Massnahmen:** Die Installation funktioniert mit den ausgegebenen DB-Angaben. Für einen echten Betrieb müssten noch HTTPS (z. B. mit Let's Encrypt) und eine neuere PHP-Version eingerichtet werden. Die Warnung «1 database check is failing» schauen wir beim Testlauf 2 mit «Show the findings» genauer an und dokumentieren die Ursache. Die Installation und der Betrieb sind davon nicht betroffen. Für das Schulprojekt ist HTTPS nicht verlangt.

### T8 Login und Upload

- **Vorgehen:** Mit Admin-Konto anmelden, eine Datei hochladen und wieder öffnen.
- **Erwartet:** Datei erscheint in der Dateiliste und lässt sich öffnen.
- **Ergebnis:** OK. Abmelden und neu anmelden mit `admin` funktioniert. Die Datei `t1-cloud-init.png` (149 KB) wurde hochgeladen, steht in der Dateiliste und öffnet sich in der Vorschau.
- **Screenshot:**
  ![T8](img/t8-upload.png)
  ![T8 geöffnet](img/t8-datei-offen.png)
- **Fazit / Massnahmen:** Anmelden und Dateien hochladen funktioniert, Nextcloud ist damit benutzbar. Keine Massnahme nötig.

---

### Gesamtfazit Testlauf 1

Sieben von acht Tests waren beim ersten Durchlauf erfolgreich: Assistent, Datenbankverbindung, Root-Schutz, Installation und Upload funktionieren wie verlangt. Beim Web-Server brach die Installation wegen eines Fehlers auf dem Ubuntu-Paketserver ab. Das zeigte uns, dass die Skripte robuster werden müssen, deshalb gibt es jetzt eine Wiederholung bei `apt-get`. Ausserdem soll der DB-Server laut Lehrperson nur eine private IP haben. Nach diesen Anpassungen machen wir einen zweiten Testlauf und prüfen besonders T1 und T3.

---

## 3.2 Testlauf 2 (15.12.2026, nach den Korrekturen)

> Zweiter vollständiger Testlauf nach PR #3 (apt-Wiederholung), PR #4 (tinyproxy), PR #6 (DB nur private IP) und PR #7 (kein Passwort in `/etc/motd`). Die Tests wurden auf zwei Learner-Lab-Konten aufgeteilt: Jede Person hat mit demselben Commit selbst deployt und ihre Testfälle durchgeführt. Passwörter sind auf allen Screenshots geschwärzt.

| Angabe | Wert |
|---|---|
| Testzeitpunkt | 15.12.2026, 14:28–15:46 |
| Testperson(en) | Samiullah Safi (T1, T2, T4, T5, T7, T8), Ayan Basalamah (T3, T6) |
| Cloud / Region | AWS us-east-1 (Learner Lab, zwei Konten), je 2 × t3.small |
| Image | Ubuntu 24.04 LTS |
| Nextcloud-Version | Nextcloud 35.0.4, MariaDB 10.11.14, PHP 8.3.6 |
| Repository-Stand (Commit) | `b6f3414` (main, alle PRs #1–#9 gemergt) |

### Übersicht Testlauf 2

| ID | Testfall | Testperson | Zeit | Ergebnis |
|---|---|---|---|---|
| T1 | Cloud-Init läuft auf beiden Servern fehlerfrei durch | Samiullah Safi | 14:39 | OK (ohne manuellen Eingriff) |
| T2 | Installationsassistent unter `http://<öffentliche IP>/` erreichbar | Samiullah Safi | 14:43 | OK |
| T3 | DB-Server hat keine öffentliche IP, 3306 von aussen nicht erreichbar | Ayan Basalamah | 14:46 | OK |
| T4 | Verbindung Web zu DB über interne IP funktioniert | Samiullah Safi | 14:48 | OK |
| T5 | Konsole zeigt IP und DB-Angaben, `/etc/motd` ohne Passwort | Samiullah Safi | 14:50–14:52 | OK |
| T6 | Root-Zugang DB nur mit Passwort (nicht ohne) | Ayan Basalamah | 14:50 | OK |
| T7 | Installationsassistent schliesst erfolgreich ab | Samiullah Safi | 14:57–15:06 | OK (Warnung DB-Check, siehe unten) |
| T8 | Anmeldung und Datei-Upload in Nextcloud | Samiullah Safi | 15:32–15:35 | OK |
| – | Abbau mit `destroy-aws.sh` | Samiullah Safi | 15:37–15:46 | NOK, nach manuellem Eingriff OK |
| – | Abbau mit korrigiertem `destroy-aws.sh` (PR #10) | Ayan Basalamah | 16:44 | OK |

### T1 Cloud-Init (Testlauf 2)

- **Vorgehen:** `git pull` (Commit `b6f3414`), `KEY_NAME=vockey ./scripts/deploy-aws.sh`, danach in der CloudShell `web 'cloud-init status --long'` und `db 'cloud-init status --long'`.
- **Erwartet:** Beide Server `status: done`, **ohne** manuellen Eingriff.
- **Ergebnis:** OK. Das Deploy-Skript meldete direkt `Assistent erreichbar: JA` und `DB-Server ... (172.31.0.81, keine oeffentliche IP)`. Beide Server: `status: done`, `errors: []`. Auch der DB-Server ohne öffentliche IP konnte alle Pakete über den Proxy auf dem Web-Server installieren. Bei Ayan lief der Deploy im zweiten Konto ebenfalls ohne Eingriff durch.
- **Screenshot:**
  ![T5 Deploy Lauf 2](img/t5-deploy-lauf2.png)
  ![T1 Lauf 2](img/t1-cloud-init-lauf2.png)
- **Fazit / Massnahmen:** Das Problem aus Testlauf 1 ist behoben, die Wiederholung bei `apt-get` (PR #3) und der Proxy (PR #4) funktionieren. Keine Massnahme nötig.

### T2 Installationsassistent erreichbar (Testlauf 2)

- **Vorgehen:** `http://100.58.224.119/` im Browser öffnen (Browser-Warnung «unsichere Verbindung» wegen HTTP mit «Continue to site» bestätigt).
- **Erwartet:** Assistent direkt unter `http://<öffentliche IP>/`.
- **Ergebnis:** OK. «Create administration account» erscheint direkt unter der IP, ohne `/nextcloud`.
- **Screenshot:** ![T2 Lauf 2](img/t2-assistent-lauf2.png)
- **Fazit / Massnahmen:** Wie in Testlauf 1. Keine Massnahme nötig.

### T3 DB-Server nur mit privater IP (Testlauf 2)

- **Vorgehen (Ayan Basalamah, eigenes Learner Lab):** In der CloudShell `echo "DB oeffentlich: $DB_PUB"`, dann `timeout 5 bash -c "</dev/tcp/$DB/3306"` (CloudShell ist ausserhalb des VPC) und `db 'cat /etc/apt/apt.conf.d/90nextcloud-proxy'`.
- **Erwartet:** Keine öffentliche IP, Port 3306 von aussen zu, apt nutzt den Proxy auf dem Web-Server.
- **Ergebnis:** OK. `DB oeffentlich: None`, `3306 ZU (gut)`, Proxy-Eintrag `http://172.31.16.63:8888/` (private IP des Web-Servers). Auch bei Samiullah zeigte der Abkürzungs-Block `DB oeffentlich: None`.
- **Screenshot:** ![T3 Lauf 2](img/t3-db-privat-lauf2.png)
- **Fazit / Massnahmen:** Die Vorgabe der Lehrperson (10.12.2026: DB nur private IP) ist erfüllt. Keine Massnahme nötig.

### T4 Verbindung Web zu DB (Testlauf 2)

- **Vorgehen:** Auf dem Web-Server `mariadb -h 172.31.0.81 -u nextcloud -p nextcloud -e 'SELECT 1 AS verbindung_ok;'`.
- **Erwartet:** Ausgabe `1`.
- **Ergebnis:** OK. `verbindung_ok = 1`.
- **Screenshot:** ![T4 Lauf 2](img/t4-db-verbindung-lauf2.png)
- **Fazit / Massnahmen:** Keine Massnahme nötig.

### T5 Konsolenausgabe (Testlauf 2)

- **Vorgehen:** `web 'sudo cat /root/nextcloud-install-info.txt'` und neu `web 'cat /etc/motd'`.
- **Erwartet:** Info-Datei mit URL, IP und allen DB-Angaben; `/etc/motd` **ohne** Passwort.
- **Ergebnis:** OK. Die Info-Datei zeigt URL, interne IP `172.31.0.77`, HTTP 200, Assistent JA, DB-Verbindung JA und alle DB-Angaben (Passwort geschwärzt). `/etc/motd` zeigt nur noch URL und Status und den Hinweis `DB-Angaben (nur root): sudo cat /root/nextcloud-install-info.txt`, **kein Passwort** mehr.
- **Screenshot:**
  ![T5 Konsole Lauf 2](img/t5-konsole-lauf2.png)
  ![T5 motd Lauf 2](img/t5-motd-lauf2.png)
- **Fazit / Massnahmen:** PR #7 wirkt: Das DB-Passwort ist nur noch für root lesbar. Keine Massnahme nötig.

### T6 DB-Root nur mit Passwort (Testlauf 2)

- **Vorgehen (Ayan Basalamah):** Auf dem DB-Server `mariadb -u root`, danach `mariadb -u root -p` mit Passwort aus `secrets.env` und `SELECT VERSION();`.
- **Erwartet:** Ohne Passwort Access denied, mit Passwort Erfolg.
- **Ergebnis:** OK. Ohne Passwort `ERROR 1698 (28000): Access denied for user 'root'@'localhost'`, mit Passwort Login möglich, Version `10.11.14-MariaDB-0ubuntu0.24.04.1`.
- **Screenshot:** ![T6 Lauf 2](img/t6-root-lauf2.png)
- **Fazit / Massnahmen:** Keine Massnahme nötig.

### T7 Installationsassistent abschliessen (Testlauf 2)

- **Vorgehen:** Admin-Konto `admin`, Datenverzeichnis vom Standardwert `/var/www/nextcloud/data` auf `/var/nextcloud-data` geändert, DB-Benutzer `nextcloud`, DB `nextcloud`, Host `172.31.0.81:3306`, «Install». Danach Verwaltung → Übersicht und bei «Database configuration» auf «Show the findings...».
- **Erwartet:** Installation erfolgreich, Ursache der Warnung «1 database check is failing» bekannt.
- **Ergebnis:** OK. Nach der Installation erscheint das Dashboard (Nextcloud 35.0.4). Die Übersicht zeigt die gleichen Warnungen wie in Testlauf 1 (HTTPS, PHP 8.3, Maintenance-Window, Mimetype-Migrationen, HTTP-Header) und «1 database check is failing». Die Datenbank-Prüfung zeigt 3 Findings: zwei Hinweise zum Logging (`slow_query_log` aus, `long_query_time` = 10 s) und **eine Warnung: `innodb_log_file_size` ist 100'663'296 Bytes (96 MB, MariaDB-Standard), empfohlen sind mindestens 128 MB** (Vorschlag `256M`).
- **Screenshot:**
  ![T7 Lauf 2](img/t7-installation-lauf2.png)
  ![T7 Warnungen Lauf 2](img/t7-warnungen-lauf2.png)
  ![T7 DB-Check Lauf 2](img/t7-db-check-lauf2.png)
  ![T7 DB-Check InnoDB Lauf 2](img/t7-db-check2-lauf2.png)
- **Fazit / Massnahmen:** Die Ursache der Warnung ist geklärt. Sie betrifft nur die Geschwindigkeit bei vielen Schreibzugriffen, nicht die Funktion. Massnahme: In `install-db.sh` wird `innodb_log_file_size = 256M` in der MariaDB-Konfiguration ergänzt (Ayan Basalamah, PR #11 `fix/innodb-log`). Die Logging-Hinweise sind für das Projekt nicht nötig.

### T8 Login und Upload (Testlauf 2)

- **Vorgehen:** Dateien → «+ New» → «Upload files» → `t4-db-verbindung-lauf2.png` hochladen und öffnen. Danach abmelden und mit `admin` wieder anmelden.
- **Erwartet:** Datei erscheint in der Dateiliste und lässt sich öffnen.
- **Ergebnis:** OK. Die Datei (16 KB) steht in der Dateiliste und öffnet sich in der Vorschau. Ab- und Anmelden funktioniert.
- **Screenshot:**
  ![T8 Lauf 2](img/t8-upload-lauf2.png)
  ![T8 geöffnet Lauf 2](img/t8-datei-offen-lauf2.png)
- **Fazit / Massnahmen:** Keine Massnahme nötig.

### Abbau mit destroy-aws.sh (Testlauf 2)

- **Vorgehen:** `./scripts/destroy-aws.sh`, danach `rm -rf rendered/` und «End Lab».
- **Erwartet:** Instanzen und beide Security Groups gelöscht, Meldung «Fertig».
- **Ergebnis:** NOK beim ersten Versuch. Die Instanzen wurden beendet, aber das Löschen der DB-Security-Group brach ab: `DependencyViolation ... resource sg-0de5991e9ff55eff4 has a dependent object`. Ursache: Seit PR #6 erlaubt die Web-SG Port 8888 von der DB-SG, und die DB-SG erlaubt 3306/22 von der Web-SG. Die beiden Security Groups verweisen gegenseitig aufeinander, AWS löscht so keine von beiden. Lösung von Hand: Regel mit `aws ec2 revoke-security-group-ingress --group-id <Web-SG> --protocol tcp --port 8888 --source-group <DB-SG>` entfernt (`"Return": true`), danach lief `destroy-aws.sh` bis «Fertig» durch.
- **Screenshot:**
  ![Abbau Fehler](img/destroy-fehler-lauf2.png)
  ![Abbau Fertig](img/destroy-fertig-lauf2.png)
- **Fazit / Massnahmen:** Der Test hat einen Fehler gefunden, den unsere eigene Änderung (PR #6) verursacht hat. Massnahme: `destroy-aws.sh` entfernt jetzt vor dem Löschen alle Regeln mit SG-Verweis (PR #10, `fix/destroy-sg`).

#### Nachtest des korrigierten destroy-aws.sh

- **Vorgehen (Ayan Basalamah, 15.12.2026, 16:44, eigenes Learner Lab):** Im Lab von Ayan waren die Security Groups nach Testlauf 2 wegen des gleichen Fehlers noch vorhanden. `git switch fix/destroy-sg`, dann `./scripts/destroy-aws.sh`.
- **Ergebnis:** OK. Das Skript entfernte 2 SG-Verweise in der DB-SG und 1 in der Web-SG, löschte danach beide Security Groups und meldete «Fertig» ohne Fehler.
- **Screenshot:** ![Abbau Nachtest](img/destroy-fix-test.png)
- **Fazit / Massnahmen:** Der Fix funktioniert in einer echten AWS-Umgebung. Keine weitere Massnahme nötig.

### Gesamtfazit Testlauf 2

Alle acht Testfälle sind OK. Die beiden Probleme aus Testlauf 1 sind behoben: Die Installation läuft ohne manuellen Eingriff durch (T1), und der DB-Server hat nur noch eine private IP (T3), so wie es die Lehrperson verlangt. Zusätzlich ist das DB-Passwort nicht mehr in `/etc/motd` lesbar (T5). Der Deploy hat auf zwei verschiedenen Learner-Lab-Konten funktioniert. Neu gefunden haben wir zwei Punkte: die Warnung zur `innodb_log_file_size` (nur Performance, Fix in `install-db.sh`, PR #11) und einen Fehler beim Abbau, weil sich die Security Groups gegenseitig referenzieren (Fix in `destroy-aws.sh`, PR #10, von Ayan in AWS nachgetestet). Daraus haben wir gelernt, dass auch das Aufräumen ein eigener Testfall sein muss.

## 3.3 Nachtest von main nach PR #10 und PR #11 (15.12.2026)

> Die Fixes aus Testlauf 2 (PR #10 `destroy-aws.sh`, PR #11 `innodb_log_file_size`) wurden mit dem finalen Stand von `main` in einer frischen AWS-Umgebung geprüft.

| Angabe | Wert |
|---|---|
| Testzeitpunkt | 15.12.2026, 20:56–21:14 |
| Testperson | Samiullah Safi |
| Cloud / Region | AWS us-east-1 (Learner Lab), 2 × t3.small, Ubuntu 24.04 LTS |
| Repository-Stand (Commit) | `375a41f` (main, alle PRs #1–#11 gemergt) |

| Schritt | Zeit | Erwartet | Ergebnis |
|---|---|---|---|
| Deploy mit `KEY_NAME=vockey ./scripts/deploy-aws.sh` | 20:57–21:00 | Assistent erreichbar, DB ohne öffentliche IP | OK: `Assistent erreichbar: JA`, DB-Server `172.31.0.68, keine oeffentliche IP`, Abkürzungs-Block zeigt `DB oeffentlich: None` |
| DB-Server: `cloud-init status` und `sudo mariadb -e "SELECT @@innodb_log_file_size;"` | 21:09 | `status: done`, Wert 256 MB | OK: `status: done`, `268435456` (= 256 MB, vorher 100'663'296 = 96 MB) |
| Abbau mit `./scripts/destroy-aws.sh` | 21:13 | Keine `DependencyViolation`, Meldung «Fertig» | OK: 2 SG-Verweise in der DB-SG und 1 in der Web-SG entfernt, beide Security Groups gelöscht, «Fertig» |

**Screenshots:**

![Nachtest Deploy](img/nachtest-deploy.png)
![Nachtest InnoDB](img/nachtest-innodb.png)
![Nachtest Abbau](img/nachtest-destroy.png)

**Fazit / Massnahmen:** Der finale Stand von `main` lässt sich mit einem Befehl bereitstellen und wieder vollständig abbauen. Die Warnung zur `innodb_log_file_size` aus T7 ist behoben, und der Abbau funktioniert jetzt ohne manuellen Eingriff. Keine weitere Massnahme nötig.
