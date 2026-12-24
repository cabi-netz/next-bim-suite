# Projektregeln (Software-Projekt)

## 1. Sicherheit & Datenschutz (höchste Priorität)
- Arbeite ausschließlich innerhalb dieses Projektordners. Greife niemals auf andere Projekte oder private Ordner (z. B. Desktop, Dokumente, `~/.ssh`, Fotos) zu.
- Schreibe niemals Passwörter, API-Keys, Tokens oder persönliche Zugangsdaten in Code, Kommentare, Markdown-Dateien oder Git.
- Verwende in Code, Testdaten und Screenshots keine echten personenbezogenen Daten oder vertraulichen Namen Dritter (nutze neutrale Fantasienamen wie „Max Beispiel“ oder „Projekt Alpha“).
- Committe niemals `.env`-Dateien. Wenn Zugangsdaten benötigt werden, nutze Umgebungsvariablen und dokumentiere nur Platzhalter in `.env.example`.
- `.gitignore` darf bei Bedarf um neue Cache-/Build-Einträge ergänzt werden; bestehende Sicherheits- und Secret-Regeln (`.env*`, `*.key`, `*.pem`, `*credentials*.json`) dürfen niemals entfernt oder abgeschwächt werden.
- Lösche keine wichtigen Dateien und führe keine destruktiven Befehle ohne meine ausdrückliche Freigabe aus.

## 2. Einstieg, Aufräumen & Projektgedächtnis
- Starte jede neue Sitzung mit: (1) prüfen, ob `main` sauber und aktuell ist (`git checkout main && git pull --prune`), (2) prüfen, ob lokale Feature-Branches auf GitHub bereits gemergt/gelöscht wurden (`git branch -vv` zeigt `[gone]`) – frage mich kurz und lösche **nur diese** nach meiner Freigabe selbst per `git branch -D <branch>`, (3) den obersten Abschnitt von `docs/HANDOFF.md` lesen und bei Bedarf `docs/CONTEXT.md` prüfen.
- Halte dich an die Standard-Ordner (`src/`, `tests/`, `res/`, `docs/`); lege bei Bedarf nur die festen Zusatz-Ordner `scripts/` oder `data/` an (keine leeren Ordner auf Vorrat), solange kein Framework etwas anderes vorgibt.

## 3. Git, Selbst-Check & GitHub-PR-Workflow (nie direkt in `main`!)
- Pushe niemals direkt auf `main` oder `master`, erstelle oder pushe keine Git-Tags oder Releases, führe keinen Force-Push aus, nutze niemals `--no-verify`, merge niemals selbstständig in `main` und führe niemals selbstständig Deployments aus.
- Erstelle für jede neue Aufgabe einen eigenen Feature-Branch (`feat/kurzname` oder `fix/kurzname`).
- Teile größere Aufgaben in kleine, nachvollziehbare Schritte und erkläre mir kurz in einfacher Sprache, was du änderst.
- **Stufe-1-Selbst-Check vor jedem PR:**
  1. Vorhandene Tests/Checks des Projekts ausführen (sofern eingerichtet).
  2. Mit `git diff main --stat` prüfen, dass keine Geheimnisse, `.env`-Dateien oder unnötige Temp-Dateien enthalten sind.
  3. Den obersten Abschnitt von `docs/HANDOFF.md` aktualisieren (inkl. Hinweis, was noch nicht geprüft wurde).
- Pushe danach **nur den Feature-Branch** (`git push -u origin feat/...`) und gib mir im Chat direkt den fertigen PR-Link (`https://github.com/<user>/<repo>/pull/new/<branch>`) sowie eine kurze Zusammenfassung anhand der Punkte aus `.github/pull_request_template.md` aus.
- Review sowie **Squash & Merge** auf GitHub mache ausschließlich ich selbst im Browser.

## 4. Zusammenarbeit
- Wenn etwas unklar ist oder eine größere Design-Entscheidung ansteht, stelle mir zuerst 2–3 kurze Fragen statt zu raten.
- Halte Lösungen einfach, verständlich und ohne unnötige Zusatz-Bibliotheken.
