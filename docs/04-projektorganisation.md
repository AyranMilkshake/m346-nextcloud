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

Die Tabelle oben ist die Planung vom Projektstart. So wurde die Arbeit **tatsächlich** verteilt (nachvollziehbar in den Commits und Pull Requests):

| Arbeit | Umgesetzt von | Review / Merge | PR |
|---|---|---|---|
| Projektgerüst: `install-web.sh`, `install-db.sh`, `render.sh`, Doku-Vorlagen, GitHub Action | Ayan Basalamah | – (Start auf `main`) | – |
| AWS-Automatisierung `deploy-aws.sh` und `destroy-aws.sh` | Ayan Basalamah | Samiullah Safi | #1 |
| Projektorganisation, README | Ayan Basalamah | Samiullah Safi | #2 |
| Testlauf 1 (T1–T8) in AWS, Screenshots, Testprotokoll | Samiullah Safi | Ayan Basalamah | #5 |
| Frage an die Lehrperson (DB-IP) | Samiullah Safi | – | – |
| `apt-get` mit Wiederholung | Ayan Basalamah | Samiullah Safi | #3 |
| apt-Proxy (tinyproxy) für den DB-Server | Ayan Basalamah | Samiullah Safi | #4 |
| DB-Server nur mit privater IP, AWS-Fehler im Log | Samiullah Safi | Ayan Basalamah | #6 |
| DB-Passwort nicht mehr in `/etc/motd` | Ayan Basalamah | Samiullah Safi | #7 |
| Branch-Schutz, Lehrperson eingeladen, Git-Workflow-Doku | Ayan Basalamah | Samiullah Safi | #8 |
| Doku-Korrekturen (Architektur-Subnetz, Review-Punkte) | Samiullah Safi | Ayan Basalamah | #9 |
| Testlauf 2: T1, T2, T4, T5, T7, T8 / T3, T6 | Samiullah Safi / Ayan Basalamah | gegenseitig | – |
| `destroy-aws.sh`: gegenseitige SG-Regeln entfernen | Samiullah Safi (Code), Ayan Basalamah (Nachtest in AWS) | Ayan Basalamah | #10 |
| MariaDB `innodb_log_file_size = 256M` | Ayan Basalamah | Samiullah Safi | #11 |
| Nachtest von `main` in AWS (Deploy, InnoDB, Abbau) | Samiullah Safi | Ayan Basalamah | #12 |
| Testprotokoll Testlauf 2, Inbetriebnahme, Projektorganisation | Samiullah Safi | Ayan Basalamah | #12 |

## 4.2 Zeitplan

| Termin | Ziele |
|---|---|
| Lektion 1-2 | Gruppe bilden, Repo anlegen (alle + Lehrperson eingeladen), Cloud-Zugang, Netz planen, Skripte entwerfen |
| Lektion 3-4 | Skripte fertigstellen, erste vollständige Bereitstellung in der Cloud, Fehler beheben |
| Lektion 5-6 | Tests mit Screenshots, Doku fertigstellen, Review aller Pull Requests, Abgabe prüfen |

Tatsächlicher Ablauf:

| Datum | Erledigt |
|---|---|
| 25.11.2026 | Gruppe gebildet, Repository angelegt, Lehrperson eingeladen, Projektgerüst (Skripte, Doku, GitHub Action), AWS-Deploy-Skripte (PR #1 erstellt), Projektorganisation (PR #2) |
| 09.12.2026 | PR #1 reviewt und gemergt, Testlauf 1 in AWS (T1–T8), Probleme gefunden (apt-404, öffentliche DB-IP), Frage an die Lehrperson |
| 10.–11.12.2026 | Antwort der Lehrperson (DB nur private IP), Fixes `apt`-Wiederholung (PR #3) und tinyproxy (PR #4) |
| 15.12.2026 | Testprotokoll (PR #5), private DB-IP (PR #6), motd (PR #7), Git-Workflow-Doku (PR #8), Doku-Korrekturen (PR #9), Testlauf 2, destroy-Fix (PR #10) mit Nachtest, InnoDB (PR #11), Nachtest von `main` in AWS, Doku für Testlauf 2, Prüfung vor der Abgabe |
| 16.12.2026 | Review und Merge PR #12, Repository in die Organisation GBS-SG übertragen, Branch-Schutz neu angelegt, Zugriff der Lehrperson erneut geprüft (PR #13), Schluss-Check gegen die Bewertungskriterien mit letzten Korrekturen (PR #14, #15), Abgabe |

## 4.3 Kommunikation mit der Lehrperson

Bei Blockaden (z. B. Cloud-Zugang, Netzwerkprobleme) wird die Lehrperson **am gleichen Tag** informiert und nicht erst am Ende der Lektionsreihe.

| Datum | Thema | Ergebnis |
|---|---|---|
| 09.12.2026 | Frage an Herrn Lux: Darf der DB-Server für die Installation eine öffentliche IP haben, wenn Port 3306 gesperrt ist? | Antwort 10.12.2026: Der DB-Server soll nur eine private IP haben. |

Herr Lux (`oliverlux`) ist als Collaborator im Repository eingetragen und hat die Einladung angenommen (geprüft am 15.12.2026):

![Collaborators](img/collaborators.png)

Nach dem Umzug in die Organisation GBS-SG (siehe 4.4) am 16.12.2026 erneut geprüft: `oliverlux` ist weiterhin als Outside Collaborator mit Schreibrechten eingetragen.

![Collaborators nach dem Umzug](img/collaborators-gbs-sg.png)

## 4.4 Probleme und Lösungen

| Datum | Problem | Lösung | Wer |
|---|---|---|---|
| 25.11.2026 | Die ersten Commits auf `main` wurden über die GitHub-Weboberfläche gemacht und haben deren Standardtext («Update …», «Fix formatting …») statt unseres Formats. | Commit-Konvention (5.4) festgelegt, seither alle Commits im Format `art(bereich): beschreibung`. Die alten Commits haben wir nicht umgeschrieben, weil `main` geschützt ist und die History nachvollziehbar bleiben soll. | Ayan Basalamah, Samiullah Safi |
| 09.12.2026 | Beim AWS-Test brach `install-web.sh` ab: `apt-get install` bekam `404 Not Found` (Pakete `libheif` von security.ubuntu.com). Der Assistent war nicht erreichbar. | Skript manuell neu gestartet (`web 'sudo bash /usr/local/sbin/install-web.sh'`), danach lief alles. Dauerhaft gelöst mit Wiederholung bei `apt-get` in beiden Install-Skripten (PR #3). | Samiullah Safi (Test), Ayan Basalamah (Fix) |
| 09.12.2026 | Der DB-Server bekam in AWS automatisch eine öffentliche IP. Port 3306 war zwar gesperrt, aber der Auftrag verlangt nur eine interne IP. | Lehrperson am 09.12. gefragt, Antwort am 10.12.: nur private IP. Lösung: DB ohne öffentliche IP, Pakete über tinyproxy auf dem Web-Server (PR #4), Anpassung im Deploy-Skript (PR #6, `fix/db-private-ip`). | Samiullah Safi, Ayan Basalamah |
| 09.12.2026 | Die CloudShell wurde nach längerer Pause neu gestartet, die Abkürzungen `web` und `db` waren weg. | Mit `cd m346-nextcloud` und dem Block aus der Testanleitung wieder eingerichtet. | Samiullah Safi |
| 15.12.2026 | Approvals wurden ungültig («merge-base changed after approval» bzw. Branch hinter `main`), weil `main` sich während offener PRs geändert hat (PR #4, #6, #8). | `main` per Merge in den Feature-Branch geholt (`git merge origin/main --no-edit`, kein Rebase), danach neu reviewt und gemergt. Ablauf dokumentiert in 5.1 und 5.6. | Ayan Basalamah, Samiullah Safi |
| 15.12.2026 | Testlauf 2, T7: Nextcloud meldet «1 database check is failing». Ursache: `innodb_log_file_size` 96 MB statt mind. 128 MB. | Ursache mit «Show the findings» bestimmt, nur Performance. Fix: `innodb_log_file_size = 256M` in `install-db.sh` (PR #11). | Samiullah Safi (Test), Ayan Basalamah (Fix) |
| 15.12.2026 | Testlauf 2, Abbau: `destroy-aws.sh` brach mit `DependencyViolation` ab, weil sich Web-SG (8888 von DB) und DB-SG (3306/22 von Web) seit PR #6 gegenseitig referenzieren. | Regel 8888 von Hand mit `revoke-security-group-ingress` entfernt, danach Abbau OK. Dauerhaft: `destroy-aws.sh` entfernt zuerst alle SG-Verweise (PR #10). | Samiullah Safi (Fix), Ayan Basalamah (Nachtest) |
| 16.12.2026 | Repository kurz auf privat gestellt. GitHub Free setzt den Branch-Schutz bei privaten Repos nicht durch, die Regel für `main` war danach weg. Über den Link in der GitHub-Warnung wurde das Repository in die neue Organisation GBS-SG übertragen. | Repository wieder öffentlich (der Auftrag verlangt nur Zugriff der Lehrperson), Regel für `main` neu angelegt (PR, 1 Approval, Dismiss stale approvals, kein Bypass), Zugriff von `oliverlux` geprüft (4.3). Neue Adresse: https://github.com/GBS-SG/m346-nextcloud, die alte leitet weiter; History, PRs und Reviews sind erhalten. In der Zwischenzeit gab es keinen direkten Push auf `main`. | Ayan Basalamah |
