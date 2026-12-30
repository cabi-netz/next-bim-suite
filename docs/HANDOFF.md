# Übergabe & aktueller Stand (HANDOFF)

> Für mich selbst und jede neue Antigravity-Sitzung. **Der neueste Stand steht immer ganz oben.**

---

## 30.12.2026: Stufe 2 abgeschlossen – Vollständige Prototyp-Architektur unter `docs/architecture/` erstellt

- **Stand (`feat/architektur-prototyp`):** Vollständige, umsetzungsreife Software-Architektur (29 Architektur-Artefakte unter [docs/architecture/README.md](architecture/README.md)) ausschließlich auf Basis der bereinigten [BASELINE.md](BASELINE.md) und [CONTEXT.md](CONTEXT.md) ausgearbeitet *(Live-Release: noch keines, Vor-Prototyp `v0.0.0` — Architektur-Basis für Prototyp `v0.1.0`)*.
- **Gemacht:**
  - **Architektur-Kernkapitel (`01`–`06`) & Rahmen-Übersicht:**
    - [README.md](architecture/README.md) & [01-systemkontext-und-c4.md](architecture/01-systemkontext-und-c4.md): C4-Sichten (Level 1–3), Shared Kernel `M00` + 12 Bounded Contexts (`M01`–`M12`), Prototyp-Einstufung und **streng azyklische Abhängigkeitsmatrix (untere Dreiecksmatrix `Mi -> Mj` nur für `i > j`)**.
    - [02-datenarchitektur-fact-dim-layer.md](architecture/02-datenarchitektur-fact-dim-layer.md): `FACT/DIM`-Schema (`StoragePort` Volume→EU-S3, PostgreSQL+RLS, Parquet+Polars, Valkey), 4-teiliges AIA/LOIN-Modell inkl. 15-teiliger Plancodierungs-Vorlage `PRAXIS_15`, Trennung `revisions/` (`L0 Raw`, `L0n`, Server-Meshes) vs. `runs/` (`L1`–`L3`), **finaler STEP-zeilenunabhängiger `stable_element_id`-Algorithmus** (inkl. `::ifcdup::`-Signatur für Datei-Duplikate & Besitzpfad `::sub::`/`::res::` für Nicht-`IfcRoot`), `SnapshotManifest` und ursachengenaues **2-Schritt-Delta** (`Delta_CAD` vs. `Delta_Regel`).
    - [03-laufzeit-pipelines-und-geometrie.md](architecture/03-laufzeit-pipelines-und-geometrie.md): Upload-/`.ifczip`-Härtung, Health-Check-Katalog, 4-fach unabhängiger Mapping-Zweitvalidator, 4-Stufen-Anreicherung (inkl. voller DIN 277:2021-08 `R/S` & `IfcSpace <-> IfcWall`), IDS-Hybrid (`Polars` + In-Memory-`ifctester`), 5 LBO-Regeln inkl. `IfcSite`-Z-Raycast, 2-Modell-Hard-Clash & `CrossStoreyBoundarySet`.
    - [04-querschnitt-security-ki-mcp-betrieb.md](architecture/04-querschnitt-security-ki-mcp-betrieb.md): Dual-Mode-Auth & 4-Rollen-RBAC, 2×2-Steuerungs-Enforcement, In-Process-MCP & anbieterneutrales LLM-Gateway (alle 3 KI-Modi inkl. Gemini, PII-/Injection-/Draft-Gate), DSGVO-Purge/Tombstone, Dual-Mode-Docker-Stack & Lizenz-/SBOM-Governance (`Dataregium` strikt extern).
    - [05-integration-golden-path-und-fahrplan.md](architecture/05-integration-golden-path-und-fahrplan.md) & [06-traceability-annahmen-und-risiken.md](architecture/06-traceability-annahmen-und-risiken.md): End-to-End-Durchstich („Golden Path“), 4-stufige Contract-Test-Strategie, 5 synthetische anonyme IFC-Fixtures, Meilenstein-Fahrplan `MS-0`–`MS-6`, lückenlose Traceability-Matrix (`UC-01`–`UC-25`), Prototyp-Annahmen (`ASM-01`–`ASM-10`), Risiken (`RSK-01`–`RSK-10`) & Offene Punkte (`OPN-01`–`OPN-06`).
  - **7 ADRs, 3 Maschinenlesbare Contracts & 12 Build-Ready Modul-Blueprints:**
    - `adr/ADR-001` bis `ADR-007` (jeweils inkl. verworfener Alternativen & Konsequenzen).
    - [rule-ir.schema.json](architecture/contracts/rule-ir.schema.json) (inkl. `editor_mode`, Einbahnstraße & 12 Core-Nodes), [mcp-tools.schema.json](architecture/contracts/mcp-tools.schema.json) (5 Read- & 3 `Draft-Only`-Tools), [openapi.yaml](architecture/contracts/openapi.yaml) (OpenAPI 3.1, 45 Pfade, RFC-9457-`ProblemDetails`).
    - Eigenständige Umsetzungs-Blueprints `modules/M01-...md` bis `modules/M12-...md` für isolierte Parallelentwicklung.
- **Geprüft:**
  - Automatisierter Konsistenz-, Relativ-Link-, Mermaid-Syntax-, JSON-Schema-, OpenAPI-3.1-`$ref`- (alle Referenzen & Enums synchron), Quellenfreiheits- sowie Secret-/PII-/Namensfreiheits-Check (`pr-check.yml`-Muster & `AGENTS.md` §1) fehlerfrei bestanden.
  - **Noch nicht geprüft:** Noch kein ausführbarer Anwendungscode oder Laufzeit-Benchmark unter `src/` und `tests/` (folgt in Stufe 3 entlang `MS-0` bis `MS-6`, insbesondere empirischer 300-MB-/100k-Elemente-Benchmark gemäß `OPN-01`).
- **Entschieden:** Alle Architektur-Weichenstellungen in `ADR-001` bis `ADR-007` sowie Detail-Schwellenwerte explizit als `ASM-01` bis `ASM-10` dokumentiert.
- **Als Nächstes:** PR `feat/architektur-prototyp -> main` im Browser reviewen & mergen; anschließend Stufe 3 mit Meilenstein `MS-0` (`feat/ms0-foundation`: `M00` Shared Kernel, `docker-compose.yml`, CI-Lizenz-/DAG-Gates & synthetischer IFC-Fixture-Generator) starten.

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
