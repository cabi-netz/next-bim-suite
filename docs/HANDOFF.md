# Übergabe & aktueller Stand (HANDOFF)

> Für mich selbst und jede neue Antigravity-Sitzung. **Der neueste Stand steht immer ganz oben.**

---

## 27.12.2026 (Update): Konsistenz-Review (`R-01` bis `R-26`) durchgeführt & vollständig in `docs/` eingearbeitet

- **Stand (`feat/architektur-prototyp` / `main`):** `main` unverändert auf Projektstart (`4a488f0`); auf `feat/architektur-prototyp` sind [BASELINE.md](BASELINE.md) und [CONTEXT.md](CONTEXT.md) um alle 26 Befunde des strukturierten Konsistenz- und Inhalts-Reviews bereinigt und geschärft *(Live-Release: noch keines, Vor-Prototyp `v0.0.0`)*.
- **Gemacht:**
  - Strukturiertes Review gegen die Rohtexte von `.docx`/`.xlsx`, die Miro-Skizzen und alle Interview-Festlegungen durchgeführt (`26 Befunde`: 2 kritisch, 6 hoch, 12 mittel, 6 niedrig — Korrektur der früheren ungeprüften Behauptung aus dem Erstentwurf, `R-24`).
  - Alle 7 offenen Architekturentscheidungen mit dem Product Owner geklärt (`E-15` bis `E-21`) und zusammen mit den 19 direkten Korrekturen in [BASELINE.md](BASELINE.md) und [CONTEXT.md](CONTEXT.md) eingearbeitet:
    - *Lizenz- & Stack-Bereinigung (`R-01`, `R-02`, `R-05`, `R-22`):* AGPL-Konflikt behoben (`StoragePort`-Adapter auf Docker-Volume lokal/VPS → Managed EU-S3 im Ausbau statt eines AGPL-Object-Stores; **Valkey** [`BSD-3-Clause`] als alleiniger Queue-/Cache-Server; **Polars** als alleinige primäre Tabular-Engine); LGPL/MPL-Verbreitungspflichten für Self-Hosting & Frontend rechtlich präzise von Prozessisolation (Crash-Schutz) getrennt.
    - *Regel-IR, IDS & Geometrie-Wahrheit (`R-03`, `R-12`, `R-13`, `E-16`):* JSON-Regel-IR explizit als Obermenge (Semantik **und** Geometrie) definiert, hybriden IDS-Pfad (`IDS → Regel-IR` für Sekunden-Läufe auf `L1/L2` + `ifctester` auf In-Memory-gepatchtem IFC) verankert, `L0 Raw` strikt unverändert gehalten (`L0n`-Transformationssicht separat) und Server-`IfcOpenShell/OCCT` als Single Geometry Truth (liefert Viewer-Meshes) festgelegt.
    - *Security, Datenschutz, Determinismus & Delta (`R-04`, `R-06`–`R-08`, `R-14`, `R-15`, `E-17`):* MCP-Server im Prototyp rein tool-intern (`AI-Wizard`), KI-Policy-Matrix, lokal gepinntes Basis-Wörterbuch für Offline-Modus, Prompt-Injection- & Upload-Limits, Mandanten-Isolation über alle Speicher (`StoragePort`-Namespaces + RLS), prüfbarer Determinismus-Vertrag sowie vollständiges Snapshot-Manifest, stabile `virt_`-Hash-IDs und 2-Schritt-Delta (`CAD vs. Regel`).
    - *Fachlicher Zuschnitt & Governance (`R-09`–`R-11`, `R-16`–`R-21`, `R-23`, `R-25`, `R-26`, `E-18`–`E-21`):* 5 LBO/B-Plan-Regeln exakt auf `UC-06` zugeschnitten (inkl. Hanglagen-Z-Raycast auf `IfcSite` + Referenzkoten-Fallback), **volle DIN 277:2021-08** (`BGF, KGF, NRF` nach `Regelfall/Sonderfall`, modellseitige BGF-Objekte + `KGF = BGF − NRF`), orthogonale 2×2-Projektmatrix (`Single/Multi` × `Schnellstart/Governance`), Meilenstein-/Liefermatrix-Entitäten, 7 ergänzte `.docx`-Anforderungen im Kern, realistische NFR-Trennung (Semantik vs. Geometrie) + Hardware-Profile, stabile IDs `UC-01`..`UC-25` mit `xlsx`-Zeile & `res/`-SHA-256-Tabelle, korrigiertes Mermaid-Diagramm sowie Pflicht-ADRs für AuthN & DSGVO in Stufe 2.
- **Geprüft:**
  - Alle 26 Abnahmekriterien aus dem Konsistenz-Review (`R-01` bis `R-26`) einzeln gegen `docs/BASELINE.md`, `docs/CONTEXT.md` und `docs/HANDOFF.md` geprüft (inkl. Grep-Checks auf verbotene Lizenz-/Stack-Altlasten, Datenschutz-/Namensfreiheit, relative Links und Markdown-Tabellenintegrität).
  - **Noch nicht geprüft:** Noch kein Anwendungscode / keine automatisierten Software-Tests unter `src/` und `tests/` vorhanden; Benchmarks für Geometrie-/300-MB-Laufzeiten folgen in Stufe 3; die bereits vor Sitzungsbeginn uncommitteten Änderungen an `AGENTS.md` (`v1.2.0`) liegen weiterhin separat und unberührt im Working Tree.
- **Entschieden:** Vollständiges Entscheidungsprotokoll `E-01` bis `E-21` in [BASELINE.md](BASELINE.md) Kapitel 6.
- **Als Nächstes:** **Stufe 2 (`/goal`)** starten — Software-Architektur (`docs/architecture/README.md`, arc42-Kapitel `01`–`04`, `ADR-001` bis `ADR-007`, Modul-Blueprints & JSON-/OpenAPI-/MCP-Contracts) auf Basis der konsistenzgeprüften `docs/BASELINE.md` und `docs/CONTEXT.md` ausarbeiten.

---

## 27.12.2026: Stufe 1 Erstentwurf – Vollanalyse, Experten-Interview & konsolidierte Basis

- **Stand (`feat/architektur-prototyp`):** Erstentwurf von `docs/BASELINE.md` und `docs/CONTEXT.md` nach Vollanalyse von `res/` und Experten-Interview erstellt (`a27387f`); anschließend durch obiges strukturiertes Konsistenz-Review (`R-01` bis `R-26`) geprüft und überarbeitet.

---

## 24.12.2026: Projektstart

- **Stand (`main` / Live):** Grundstruktur angelegt, noch kein Feature gebaut *(Live-Release: noch keines)*.
- **Gemacht:** Standard-Repo-Struktur, `.gitignore`, `pr-check.yml` und `pre-push`-Schutz eingerichtet.
- **Geprüft:** Setup-Grundchecks erledigt. **Noch nicht geprüft:** Erster Feature-Branch-PR.
- **Entschieden:** –
- **Als Nächstes:** Erstes kleines Feature auf einem Branch `feat/...` umsetzen.
