# 5. Git-Workflow

## 5.1 Regeln

- Gemeinsames Repository, jede Person arbeitet mit dem **eigenen** Git-Account.
- `main` ist geschützt: keine direkten Pushes, Änderungen nur über **Pull Requests**.
- Jede Änderung entsteht in einem eigenen Branch.
- Jeder Pull Request wird von **einer anderen Person** geprüft und freigegeben, bevor gemergt wird.
- Ist `main` weitergelaufen oder gibt es Merge-Konflikte, holt die Person, die den Branch ändert, `main` per **Merge** in ihren Branch (kein Rebase, kein Force-Push), damit die History nachvollziehbar bleibt (siehe [5.6](#56-beispiel-pr-4-approval-verworfen-nach-änderung-von-main)).
- Die Lehrperson ist als Mitglied/Collaborator eingeladen.

## 5.2 Ablauf

```bash
git clone <repo-url>
git switch -c feature/db-firewall          # eigener Branch
# ... Änderungen ...
git add scripts/install-db.sh
git commit -m "feat(db): Firewall erlaubt 3306 nur aus Web-Subnetz"
git push -u origin feature/db-firewall     # danach Pull Request auf GitHub
```

Nach dem Merge lokal aktualisieren: `git switch main && git pull`.

## 5.3 Branch-Namen

`<typ>/<kurzbeschreibung>` in Kleinbuchstaben, z. B. `feature/web-apache`, `fix/db-bind-address`, `docs/testprotokoll`.

## 5.4 Commit-Messages

Format: `<typ>(<bereich>): <kurze Beschreibung im Präsens>`

| Typ | Verwendung |
|---|---|
| `feat` | neue Funktion |
| `fix` | Fehlerbehebung |
| `docs` | Dokumentation |
| `test` | Testprotokoll, Screenshots |
| `refactor` | Umbau ohne Verhaltensänderung |
| `chore` | Sonstiges (z. B. `.gitignore`) |

Bereiche: `db`, `web`, `render`, `aws`, `deploy`, `destroy`, `ci`, `readme`, `docs`, `tests`. Betrifft ein Commit zwei Bereiche, werden beide genannt, z. B. `fix(web,db): ...`.

Beispiele:

```
feat(web): Apache-VirtualHost mit Document Root auf Nextcloud
fix(db): bind-address auf interne IP statt 127.0.0.1
docs(tests): Screenshots für T1-T3 ergänzt
```

Pro Commit eine logische Änderung, keine Sammel-Commits wie "update" oder "fix".

## 5.5 Automatische Prüfung (CI)

Bei jedem Push und Pull Request läuft die GitHub Action [`check.yml`](../.github/workflows/check.yml):

| Prüfung | Zweck |
|---|---|
| ShellCheck | Fehler in den Bash-Skripten früh erkennen |
| `render.sh` + YAML-Validierung | Cloud-Init-Dateien sind gültig und unter dem AWS-Limit von 16 KB |
| Secret-Check | `rendered/` und `.env`-Dateien sind nicht eingecheckt |

Ein Pull Request wird erst gemergt, wenn die Prüfung grün ist.

## 5.6 Beispiel: PR #4, Approval verworfen nach Änderung von `main`

**Branch-Schutz auf `main`** (Settings → Branches):

| Einstellung | Wirkung |
|---|---|
| Require a pull request before merging | Kein direkter Push auf `main` |
| Require approvals: 1 | Eine andere Person muss den PR freigeben |
| Dismiss stale pull request approvals when new commits are pushed | Approval verfällt, wenn sich der PR danach ändert |
| Do not allow bypassing the above settings | Gilt auch für den Repository-Owner |

**Was passiert ist:**

| Schritt | Commit / PR | Ergebnis |
|---|---|---|
| 1. Branch `feat/db-apt-proxy` erstellt, PR #4 geöffnet | `75990ba` | Branch basiert auf `fix/apt-retry`, noch vor dem Merge von PR #3 |
| 2. PR #3 (`fix/apt-retry`) in `main` gemergt | `955dd21` | `main` hat einen neuen Merge-Commit |
| 3. Approval von PR #4 | – | GitHub verwirft es: «The merge-base changed after approval». Ein zweites Approval wird nicht gezählt, Merge bleibt gesperrt |
| 4. `main` in den Feature-Branch gemergt | `7817cfe` | Branch ist aktuell, keine Konflikte |
| 5. Neues Approval, PR #4 gemergt | `95ee9b7` | Änderung ist in `main` |

**Lösung (Schritt 4):**

```bash
git switch feat/db-apt-proxy
git fetch origin
git merge origin/main --no-edit   # Merge-Commit statt Rebase
git push                          # kein Force-Push nötig
```

**Erkenntnis:** Der Branch-Schutz verhindert, dass ein Stand gemergt wird, den niemand mit dem aktuellen `main` geprüft hat. Wird `main` während eines offenen PRs geändert, muss der Feature-Branch zuerst aktualisiert und danach erneut reviewt werden. Wir verwenden dafür einen Merge statt Rebase, damit keine bestehenden Commits umgeschrieben werden.

**Merge-Konflikte:** Echte Konflikte (gleiche Zeilen in beiden Branches geändert) sind im Projekt nicht aufgetreten, weil jede Person in eigenen Dateien bzw. Abschnitten gearbeitet hat und `main` jeweils vor dem Merge in den Branch geholt wurde. Bei einem Konflikt gehen wir so vor:

```bash
git merge origin/main            # Git meldet CONFLICT in <datei>
# Datei öffnen, Bereich zwischen <<<<<<< und >>>>>>> bereinigen, Marker entfernen
git add <datei>
git commit --no-edit             # Merge abschliessen
git push                         # danach erneutes Review im PR
```

## 5.7 Checkliste vor Abgabe

Geprüft am 16.12.2026 (Abgabe: 16.12.2026, 23:59):

- [x] Lehrperson hat Zugriff aufs Repository (`oliverlux`, Einladung angenommen, nach dem Umzug nach GBS-SG erneut geprüft, siehe 4.3)
- [x] Alle Pull Requests gemergt (#1–#15), `main` ist lauffähig (Nachtest 3.3 mit `375a41f`, danach nur noch Dokumentation und CI geändert)
- [x] Alle Gruppenmitglieder haben Commits in der History
- [x] `rendered/` und Passwörter sind **nicht** im Repository (`git log -p | grep -i pass` geprüft)
- [x] Testprotokoll ausgefüllt, Screenshots eingebunden und Links funktionieren
- [x] README-Quickstart auf frischer Umgebung getestet (Nachtest 3.3)
