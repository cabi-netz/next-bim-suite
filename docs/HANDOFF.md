# Übergabe & aktueller Stand (HANDOFF)

> Für mich selbst und jede neue Antigravity-Sitzung. **Der neueste Stand steht immer ganz oben.**

---

## 27.12.2026: Stufe 1 abgeschlossen – Vollanalyse, Experten-Interview & konsolidierte Basis

- **Stand (`feat/architektur-prototyp` / `main`):** `main` unverändert auf Projektstart (`4a488f0`); auf dem neuen Feature-Branch `feat/architektur-prototyp` liegt die vollständige, widerspruchsfreie Architektur-Ausgangsbasis (`docs/BASELINE.md` + `docs/CONTEXT.md`) bereit *(Live-Release: noch keines, Vor-Prototyp `v0.0.0`)*.
- **Gemacht:**
  - Alle validen Quellen in `res/` vollständig ausgewertet (`BimCore_Vision-Konsolidierung_261120.docx`, `UseCases.xlsx` [aktueller 1-Blatt-Stand mit 25 Use Cases inkl. ausgeblendeter MVP-Zeilen], `BimCore-Module.jpg`, `BimCore-Kernprozesse.jpg`) und sauber von der veralteten Referenz `BimCore_Architektur_261127_1500.html` abgegrenzt.
  - Strukturiertes Experten-Interview über alle 5 Entscheidungsblöcke + 5 vertiefende Nachklärungen (Miro-Interpretation, Einzel-Auflösung aller 6 Konflikte/Lücken, Risiko-Reduzierung über Beispiel-Szenarien, Klick-Dummies, Dual-Mode Web-Hosting + lokal) durchgeführt.
  - [BASELINE.md](BASELINE.md) als selbsttragende Single Source of Truth (anonymisiert, ohne echte Personennamen aus `res/`) erstellt und [CONTEXT.md](CONTEXT.md) verbindlich ausgefüllt.
- **Geprüft:**
  - Widerspruchsfreiheit zwischen `docs/BASELINE.md`, `docs/CONTEXT.md` und allen Interview-Entscheidungen verifiziert.
  - Datenschutz- & Secret-Check durchgeführt (keine echten Personennamen aus `res/`, keine `.env`/Secrets, nur geplante Doku-Dateien im Diff).
  - **Noch nicht geprüft:** Noch kein Anwendungscode/Tests vorhanden; die lokalen, uncommitteten Änderungen in `AGENTS.md` (Vorlage `v1.2.0`) wurden bewusst nicht in diesen Branch committet und liegen noch separat im Working Tree.
- **Entschieden (Kernpunkte – vollständig in `docs/BASELINE.md` Kap. 6):**
  - *Scope:* Voll-MVP (6 MVP-Use-Cases aus `UseCases.xlsx` + 4 Anreicherungsstufen + Node-Editor + OpenCDE + 4-Stufen-Issue-Lifecycle + Delta + PDF/Excel/BCF + KI-Assistent via MCP) mit gezielten **Beispiel-Szenarien** für die komplexesten Bausteine (2-Modell-Hard-Clash, generische Extrusions-/Offset-Typen, Wand↔Raum-Kontaktfläche, 5 einfache LBO-Regeln, schema-erhaltender MVD-Export, kuratierter Node-Editor, OpenCDE-Mock-Server) und **4 Klick-Dummies** (GAEB/AVA, CAD-Plugin-Preview, Migrations-Wizard/`.cset`-Tab, In-App-Notifications).
  - *Architektur & Stack:* Modularer Monolith + asynchrone prozessisolierte Worker-Queues; Python 3.12+ (FastAPI, Polars/DuckDB, Rust/PyO3-Hot-Paths, Typst) + IfcOpenShell/OCCT/`ifctester` + React/TypeScript (`Three.js`/`web-ifc`, React Flow, TanStack Table); FACT/DIM-Persistenz (S3/MinIO, PostgreSQL+RLS, Parquet, Redis/Valkey); LGPL/MPL prozessisoliert ok, GPL/AGPL verboten.
  - *Betrieb & KI:* Dual-Mode Container-Stack (EU-VPS/Container-Web-Hosting mit HTTPS **und** 1:1 lokal via `docker compose up`); alle 3 KI-Modi ab Prototyp (Ohne KI / EU-API+AVV / lokales LLM) + Privacy-/HITL-Draft-Gate + Audit-Log.
  - *Stufe-2-Format:* Reines Markdown- & Contract-Paket unter `docs/architecture/` mit zentralem Rahmen-Dokument `docs/architecture/README.md` (arc42 + C4/Mermaid, `adr/`, `modules/`, `contracts/`), ohne separate HTML-Übersicht.
- **Als Nächstes:** **Stufe 2 (`/goal`)** starten — Software-Architektur vollständig auf Basis von `docs/BASELINE.md` und `docs/CONTEXT.md` unter `docs/architecture/` ausarbeiten (ohne erneutes Durcharbeiten von `res/`). Keine offenen Blocker.

---

## 24.12.2026: Projektstart

- **Stand (`main` / Live):** Grundstruktur angelegt, noch kein Feature gebaut *(Live-Release: noch keines)*.
- **Gemacht:** Standard-Repo-Struktur, `.gitignore`, `pr-check.yml` und `pre-push`-Schutz eingerichtet.
- **Geprüft:** Setup-Grundchecks erledigt. **Noch nicht geprüft:** Erster Feature-Branch-PR.
- **Entschieden:** –
- **Als Nächstes:** Erstes kleines Feature auf einem Branch `feat/...` umsetzen.
