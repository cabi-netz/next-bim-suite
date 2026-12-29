# Übergabe & aktueller Stand (HANDOFF)

> Für mich selbst und jede neue Antigravity-Sitzung. **Der neueste Stand steht immer ganz oben.**

---

## 29.12.2026: Markco-Review eingearbeitet, `BASELINE.md` & `CONTEXT.md` quellenbereinigt + `BASELINE_PROVENANCE.md` archiviert

- **Stand (`feat/baseline-bereinigung` / `main`):** PR #4 (`b92895b`, inkl. `res/`-Versionierung & 12 Markco-Review-Kommentaren) ist in `main` gemergt, der lokale Branch `fix/docs-entschlackung` wurde gelöscht. Auf `feat/baseline-bereinigung` liegen die bereinigte, quellenfreie [BASELINE.md](BASELINE.md), die aktualisierte [CONTEXT.md](CONTEXT.md) sowie der ausgelagerte Herkunfts- & Entscheidungsnachweis [BASELINE_PROVENANCE.md](BASELINE_PROVENANCE.md) *(Live-Release: noch keines, Vor-Prototyp `v0.0.0`)*.
- **Gemacht:**
  - **Alle 12 Markco-Kommentare aus `CONTEXT.md` (3) & `BASELINE.md` (9) abgestimmt und eingearbeitet (und erledigte Kommentarblöcke entfernt):**
    - *Mapping & Wörterbücher (`E-23`, `E-24`):* Verfasser-zugeordnete Mapping-Profile und Wörterbuchkatalog zentral online in PostgreSQL gespeichert (+ bSDD/UCM-Sync & vorinstallierter DB-Basisbestand für Offline-Betrieb); Voraussetzung „sauberes Arbeiten“ im Bürostandard verankert; **zweites unabhängiges, rein deterministisches Validierungsverfahren** für das Mapping (Geometrie-Signatur, Wertebereiche/Einheiten, Abdeckung, Zielschema-Kollisionsfreiheit) ergänzt.
    - *`stable_element_id` für reale IFC-Fälle (`E-25`):* Container-Slot-Prefix (`<slot_id>::...` gegen kopierte CAD-Dateien), `IfcRoot`-`GlobalId` & `virt_`-Hash verbindlich; doppelte `GlobalId`s in einer Datei (z. B. `cadwork` = Befund, kein Abbruch) und Nicht-`IfcRoot`-Entitäten ohne `GlobalId` (keine STEP-IDs) als verbindliche Anforderung mit offenem Detaildesign (erster Lösungsansatz für `ADR-004` dokumentiert).
    - *ISO-19650-CDE-Zyklen & Anforderungsmanagement analog BIMQ (`E-26`, `E-27`):* Vier aktive CDE-Container-Zustände (`WIP → Shared → Published → Archived`) strikt vom inhaltlichen Modellstatus getrennt; Anforderungsmanagement um Verfasser, Liefertypen, LOIN-Erwartungsmatrix (inkl. Fremdelement-Warnung & automatischer Regel-/IDS-Ableitung) und projektspezifisch erweiterbare Plancodierung (Norm-Minimalblöcken + 15-teiliges Praxis-Preset) ausgebaut.
    - *KI-Flexibilität & OpenCDE-Referenzserver (`E-28`):* Anbieterneutrales LLM-Gateway (u. a. **Google Gemini / Vertex AI EU**, Claude, OpenAI/Azure EU, Mistral EU & vLLM/Ollama); OpenCDE-Referenzserver (`Dataregium`/`Dataspatium`, `AGPL-3.0`) lizenzsauber als rein externer lokaler Dev-Testserver abgegrenzt (+ kleiner eigener FastAPI-Stub für CI/Online-Demo); Titel auf `(aka BimCore)` angepasst und SHA-256-Tabelle nach `res/`-Versionierung entfernt.
  - **Quellenbereinigung & Provenienz-Archivierung:** Alle Quellenverweise, das Konflikt-Register (`K-1..K-6`), die HTML-Abgrenzung und das Entscheidungsprotokoll (`E-01..E-28`) inhaltlich in die Fachkapitel von [BASELINE.md](BASELINE.md) integriert und als historische Referenz in [BASELINE_PROVENANCE.md](BASELINE_PROVENANCE.md) gesichert.
- **Geprüft:**
  - Quellenfreiheit von `BASELINE.md` & `CONTEXT.md` (keine `.docx`/`.xlsx`/`.jpg`/`.html`-Quellenverweise, keine `E-xx`/`K-x`-Kürzel, keine `markco-comments`-Blöcke), Dateigröße < 46 KB, Datenschutz-/Namensfreiheit (`AGENTS.md` §1) und Markdown-Tabellenintegrität automatisiert geprüft.
  - **Noch nicht geprüft:** Noch kein Anwendungscode/Tests unter `src/` und `tests/`.
- **Entschieden:** Alle Festlegungen sind direkt in [BASELINE.md](BASELINE.md) integriert (vollständige Historie `E-01` bis `E-28` in [BASELINE_PROVENANCE.md](BASELINE_PROVENANCE.md)).
- **Als Nächstes:** Nach Merge dieses PRs direkt **Stufe 2 (`/goal`)** starten — Software-Architektur unter `docs/architecture/` ausschließlich auf Basis von `docs/BASELINE.md` und `docs/CONTEXT.md` ausarbeiten.

---

## 27.12.2026: Stufe 1 abgeschlossen & entschlackt (PR #2 & PR #4 gemergt in `main` `b92895b`)

- **Stand (`main`):** Vollanalyse aller Quellen in `res/`, Experten-Interview, 26-Punkte-Konsistenz-Review, Entschlackungs-Pass sowie `res/`-Versionierung und Markco-Review-Kommentare abgeschlossen und gemergt.

---

## 24.12.2026: Projektstart

- **Stand (`main` / Live):** Grundstruktur angelegt, noch kein Feature gebaut *(Live-Release: noch keines)*.
- **Gemacht:** Standard-Repo-Struktur, `.gitignore`, `pr-check.yml` und `pre-push`-Schutz eingerichtet.
- **Geprüft:** Setup-Grundchecks erledigt. **Noch nicht geprüft:** Erster Feature-Branch-PR.
- **Entschieden:** –
- **Als Nächstes:** Erstes kleines Feature auf einem Branch `feat/...` umsetzen.
