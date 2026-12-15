# 3. Testprotokoll

> Testlauf 1 im AWS Academy Learner Lab. Passwörter sind auf allen Screenshots geschwärzt. Die Server wurden nach dem Test mit `scripts/destroy-aws.sh` gelöscht.

| Angabe | Wert |
|---|---|
| Testzeitpunkt | 09.12.2026, 15:20–16:48 |
| Testperson(en) | Samiullah Safi |
| Cloud / Region | AWS us-east-1 (Learner Lab), 2 × t3.small |
| Image | Ubuntu 24.04 LTS |
| Nextcloud-Version | Nextcloud Hub 26 Summer (35.0.3), MariaDB 10.11.14, PHP 8.3.6 |
| Repository-Stand (Commit) | `22edb4f` |

## Übersicht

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

## T1 Cloud-Init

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

## T2 Installationsassistent erreichbar

- **Vorgehen:** `http://<öffentliche IP>/` im Browser öffnen.
- **Erwartet:** Der Installationsassistent von Nextcloud wird direkt angezeigt (nicht unter `/nextcloud`).
- **Ergebnis:** OK. Unter `http://3.238.6.233/` erscheint direkt die Seite «Create administration account», ohne `/nextcloud` in der Adresse.
- **Screenshot:** ![T2](img/t2-assistent.png)
- **Fazit / Massnahmen:** Nextcloud ist direkt unter der öffentlichen IP erreichbar, wie im Auftrag verlangt. Keine Massnahme nötig.

## T3 DB von aussen nicht erreichbar

- **Vorgehen:** In der CloudShell (ausserhalb des Netzes) `timeout 5 bash -c "</dev/tcp/$DB_PUB/3306"` auf die öffentliche IP des DB-Servers.
- **Erwartet:** Timeout / filtered / refused.
- **Ergebnis:** OK. Ausgabe `3306 ZU (gut)`. Hinweis: Der DB-Server hatte in diesem Testlauf noch eine öffentliche IP (`32.200.98.225`), der Port war aber durch die Security Group gesperrt.
- **Screenshot:** ![T3](img/t3-db-extern.png)
- **Fazit / Massnahmen:** Der Port 3306 ist von aussen gesperrt, die Security Group wirkt. Die Lehrperson verlangt aber, dass der DB-Server nur eine private IP hat. Massnahme: Deploy so anpassen, dass die DB keine öffentliche IP bekommt und ihre Pakete über einen Proxy auf dem Web-Server lädt (PR #4 und PR #6, `fix/db-private-ip`), danach T3 wiederholen.

## T4 Verbindung Web zu DB

- **Vorgehen:** Auf dem Web-Server `mariadb -h <DB-IP> -u nextcloud -p nextcloud -e 'SELECT 1;'`.
- **Erwartet:** Ausgabe `1`.
- **Ergebnis:** OK. `mariadb -h 172.31.0.128 -u nextcloud -p nextcloud -e 'SELECT 1 AS verbindung_ok;'` gibt `verbindung_ok = 1` zurück.
- **Screenshot:** ![T4](img/t4-db-verbindung.png)
- **Fazit / Massnahmen:** Web- und DB-Server sprechen über die interne IP miteinander, der Nextcloud-Benutzer hat Zugriff auf die Datenbank. Keine Massnahme nötig.

## T5 Konsolenausgabe

- **Vorgehen:** Systemlog/Konsole des Web-Servers bzw. `cat /root/nextcloud-install-info.txt`.
- **Erwartet:** URL, interne IP, DB-Benutzer, DB-Passwort, DB-Name, DB-Host.
- **Ergebnis:** OK. Die Konsole zeigt URL `http://3.238.6.233/`, interne IP `172.31.11.211`, HTTP-Status 200, DB-Benutzer, DB-Passwort (geschwärzt), DB-Name und DB-Host `172.31.0.128:3306`. Das Deploy-Skript gibt die gleichen Angaben am Ende aus.
- **Screenshot:**
  ![T5](img/t5-konsole.png)
  ![T5 Deploy](img/t5-deploy.png)
- **Fazit / Massnahmen:** Alle Angaben für den Installationsassistenten werden in der Konsole und am Ende des Deploy-Skripts angezeigt. Keine Massnahme nötig. Das Passwort muss auf Screenshots immer geschwärzt werden.

## T6 DB-Root nur mit Passwort

- **Vorgehen:** Auf dem DB-Server als normaler Benutzer `mariadb -u root` (soll fehlschlagen), danach `mariadb -u root -p` mit Passwort aus `secrets.env`.
- **Erwartet:** Ohne Passwort Access denied, mit Passwort Erfolg.
- **Ergebnis:** OK. `mariadb -u root` ergibt `ERROR 1698 (28000): Access denied for user 'root'@'localhost'`. Mit `mariadb -u root -p` und dem Passwort aus `secrets.env` ist der Login möglich, `SELECT VERSION();` zeigt `10.11.14-MariaDB`.
- **Screenshot:** ![T6](img/t6-root.png)
- **Fazit / Massnahmen:** Der Root-Zugang ist ohne Passwort gesperrt und funktioniert nur mit dem generierten Passwort. Keine Massnahme nötig.

## T7 Installationsassistent abschliessen

- **Vorgehen:** Admin-Konto anlegen, DB-Angaben aus der Konsole eintragen, Installation starten.
- **Erwartet:** Installation erfolgreich, Nextcloud-Startseite wird angezeigt.
- **Ergebnis:** OK. Admin-Konto `admin`. Das Datenverzeichnis haben wir im Assistenten vom Standardwert `/var/www/nextcloud/data` auf `/var/nextcloud-data` geändert (ausserhalb des Webroots, so wie es die Konsole ausgibt). DB `nextcloud` auf `172.31.0.128:3306`. Nach «Install» und «Skip» bei den empfohlenen Apps erscheint das Dashboard. Die Verwaltungsübersicht zeigt Warnungen: kein HTTPS, PHP 8.3 ist ab Nextcloud 35 veraltet, Maintenance-Window nicht gesetzt, Mimetype-Migrationen verfügbar, fehlende HTTP-Header (`Strict-Transport-Security`) und «Database configuration: 1 database check is failing».
- **Screenshot:**
  ![T7](img/t7-installation.png)
  ![T7 Warnungen](img/t7-warnungen.png)
- **Fazit / Massnahmen:** Die Installation funktioniert mit den ausgegebenen DB-Angaben. Für einen echten Betrieb müssten noch HTTPS (z. B. mit Let's Encrypt) und eine neuere PHP-Version eingerichtet werden. Die Warnung «1 database check is failing» schauen wir beim Testlauf 2 mit «Show the findings» genauer an und dokumentieren die Ursache. Die Installation und der Betrieb sind davon nicht betroffen. Für das Schulprojekt ist HTTPS nicht verlangt.

## T8 Login und Upload

- **Vorgehen:** Mit Admin-Konto anmelden, eine Datei hochladen und wieder öffnen.
- **Erwartet:** Datei erscheint in der Dateiliste und lässt sich öffnen.
- **Ergebnis:** OK. Abmelden und neu anmelden mit `admin` funktioniert. Die Datei `t1-cloud-init.png` (149 KB) wurde hochgeladen, steht in der Dateiliste und öffnet sich in der Vorschau.
- **Screenshot:**
  ![T8](img/t8-upload.png)
  ![T8 geöffnet](img/t8-datei-offen.png)
- **Fazit / Massnahmen:** Anmelden und Dateien hochladen funktioniert, Nextcloud ist damit benutzbar. Keine Massnahme nötig.

---

## Gesamtfazit

Sieben von acht Tests waren beim ersten Durchlauf erfolgreich: Assistent, Datenbankverbindung, Root-Schutz, Installation und Upload funktionieren wie verlangt. Beim Web-Server brach die Installation wegen eines Fehlers auf dem Ubuntu-Paketserver ab. Das zeigte uns, dass die Skripte robuster werden müssen, deshalb gibt es jetzt eine Wiederholung bei `apt-get`. Ausserdem soll der DB-Server laut Lehrperson nur eine private IP haben. Nach diesen Anpassungen machen wir einen zweiten Testlauf und prüfen besonders T1 und T3.
