# 4. Projektorganisation

Zur Verfügung stehen 3 × 2 Lektionen im Unterricht.

## 4.1 Aufgabenverteilung

| Bereich | Verantwortlich | Weitere Beteiligte (Review) |
|---|---|---|
| DB-Server: `install-db.sh`, Firewall, Root-Absicherung | `Ayan Basalamah` | `Samiullah Safi` |
| Web-Server: `install-web.sh`, Apache, PHP, Nextcloud | `Ayan Basalamah` | `Samiullah Safi` |
| Automatisierung: `render.sh`, Cloud-Init, Cloud-Setup (Netz, Security Groups) | `Samiullah Safi` | `Ayan Basalamah` |
| Doku: README, Architektur, Inbetriebnahme | `Samiullah Safi` | `Ayan Basalamah` |
| Tests und Testprotokoll | `Samiullah Safi` | `Ayan Basalamah` |
| Git-Verwaltung: Branch-Schutz, Pull-Request-Regeln | `Ayan Basalamah` | `Samiullah Safi` |

## 4.2 Zeitplan

| Termin | Ziele |
|---|---|
| Lektion 1-2 | Gruppe bilden, Repo anlegen (alle + Lehrperson eingeladen), Cloud-Zugang, Netz planen, Skripte entwerfen |
| Lektion 3-4 | Skripte fertigstellen, erste vollständige Bereitstellung in der Cloud, Fehler beheben |
| Lektion 5-6 | Tests mit Screenshots, Doku fertigstellen, Review aller Pull Requests, Abgabe prüfen |

## 4.3 Kommunikation mit der Lehrperson

Bei Blockaden (z. B. Cloud-Zugang, Netzwerkprobleme) wird die Lehrperson **am gleichen Tag** informiert und nicht erst am Ende der Lektionsreihe.

| Datum | Thema | Ergebnis |
|---|---|---|
| 09.12.2026 | Frage an Herrn Lux: Darf der DB-Server für die Installation eine öffentliche IP haben, wenn Port 3306 gesperrt ist? | Antwort 10.12.2026: Der DB-Server soll nur eine private IP haben. |

## 4.4 Probleme und Lösungen (laufend ergänzen)

| Datum | Problem | Lösung | Wer |
|---|---|---|---|
| 09.12.2026 | Beim AWS-Test brach `install-web.sh` ab: `apt-get install` bekam `404 Not Found` (Pakete `libheif` von security.ubuntu.com). Der Assistent war nicht erreichbar. | Skript manuell neu gestartet (`web 'sudo bash /usr/local/sbin/install-web.sh'`), danach lief alles. Dauerhaft gelöst mit Wiederholung bei `apt-get` in beiden Install-Skripten (PR #3). | Samiullah Safi (Test), Ayan Basalamah (Fix) |
| 09.12.2026 | Der DB-Server bekam in AWS automatisch eine öffentliche IP. Port 3306 war zwar gesperrt, aber der Auftrag verlangt nur eine interne IP. | Lehrperson am 09.12. gefragt, Antwort am 10.12.: nur private IP. Lösung: DB ohne öffentliche IP, Pakete über tinyproxy auf dem Web-Server (PR #4), Anpassung im Deploy-Skript (PR #6, `fix/db-private-ip`). | Samiullah Safi, Ayan Basalamah |
| 09.12.2026 | Die CloudShell wurde nach längerer Pause neu gestartet, die Abkürzungen `web` und `db` waren weg. | Mit `cd m346-nextcloud` und dem Block aus der Testanleitung wieder eingerichtet. | Samiullah Safi |
