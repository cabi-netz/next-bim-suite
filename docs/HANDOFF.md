# Übergabe & aktueller Stand (HANDOFF)

> Für mich selbst und jede neue Antigravity-Sitzung. **Der neueste Stand steht immer ganz oben.**

---

## 31.12.2026: Dokumentations-Konsistenz hergestellt (`Baufenster` entfernt, `local-16g` zzgl. Swapfile präzisiert)

- **Stand (`fix/docs-konsistenz-baufenster-local16g`):** PR #6 (`feat/architektur-prototyp`) ist in `main` (`ad2e192`) gemergt. Auf diesem Korrektur-Branch wurden die verbliebenen Begriffs- und Formulierungskonsistenzen zwischen [BASELINE.md](BASELINE.md), [CONTEXT.md](CONTEXT.md) und `docs/architecture/` bereinigt *(Live-Release: noch keines, Vor-Prototyp `v0.0.0`)*.
- **Gemacht:**
  - **Korrektur `UC-06` Regel 5 (`Baufenster` entfernt):** „Baufenster“ aus [BASELINE.md](BASELINE.md) entfernt (klar `2D-Grenzabstand` `max(3,0 m, faktor * H)`) und die darauf bezogenen Synonym-Verweise in [03-laufzeit-pipelines-und-geometrie.md](architecture/03-laufzeit-pipelines-und-geometrie.md), [M06-rule-based-validation.md](architecture/modules/M06-rule-based-validation.md) und [rule-ir.schema.json](architecture/contracts/rule-ir.schema.json) bereinigt.
  - **Klarstellung `local-16g` (`16 GB RAM zzgl. SSD-Swapfile`, nicht inkl.):** Durchgängig in [BASELINE.md](BASELINE.md), [CONTEXT.md](CONTEXT.md), [architecture/README.md](architecture/README.md), Kapiteln `01`/`03`/`04`/`05`/`06`, `ADR-001` und `ADR-007` klargestellt, dass `local-16g` **16 GB physisches RAM zuzüglich SSD-Swapfile** voraussetzt (und Docker `mem_limit: 8g` + `memswap_limit: 20g` für `worker-occt` genau `8 GiB` RAM **zzgl.** bis zu `12 GiB` Swapfile entspricht). Gleichzeitig den `RLIMIT_AS`-Verzicht (`VSZ` vs. Cgroup-`RSS`/Swap) präzisiert und in [architecture/README.md](architecture/README.md) die Spanne `ASM-01..ASM-16` nachgezogen.
- **Geprüft:**
  - Automatischer Konsistenz-Check (`Baufenster` außerhalb `docs/__archived__/` = 0 Treffer, `inkl.*Swap` = 0 Treffer), JSON-Syntaxprüfung (`rule-ir.schema.json`, `mcp-tools.schema.json`), `BASELINE.md`-Größenprüfung sowie `git diff main --stat` & Secret-Check (`pr-check.yml`-Muster) fehlerfrei bestanden.
  - **Noch nicht geprüft:** Weiterhin noch kein ausführbarer Anwendungscode oder Laufzeit-Benchmark unter `src/` und `tests/` (folgt in Stufe 3 ab `MS-0`).
- **Entschieden:** `UC-06` Regel 5 deckt im Prototyp ausschließlich den LBO-2D-Grenzabstand / die Abstandsfläche ab (kein BauNVO-Baufenster); `local-16g` ist verbindlich als `16 GB physisches RAM zzgl. SSD-Swapfile` definiert.
- **Als Nächstes:** Diesen PR (`fix/docs-konsistenz-baufenster-local16g -> main`) im Browser reviewen & mergen (sowie nach ggf. erfolgter Remote-Löschung den gemergten lokalen Branch `feat/architektur-prototyp` aufräumen); danach Stufe 3 mit Meilenstein `MS-0` (`feat/ms0-foundation`) starten.

---

## 30.12.2026: Stufe 2 abgeschlossen & Architektur-Review eingearbeitet – Vollständige Prototyp-Architektur unter `docs/architecture/`

- **Stand (`feat/architektur-prototyp`):** Vollständige, umsetzungsreife Software-Architektur (29 Architektur-Artefakte unter [docs/architecture/README.md](architecture/README.md)) auf Basis von [BASELINE.md](BASELINE.md) und [CONTEXT.md](CONTEXT.md) ausgearbeitet und anhand eines externen Konsistenz-Reviews (lokal archiviert unter `docs/__archived__/architektur-review_261230_1126.md`) sowie `/grill-me`-Fachabstimmung vollständig geschärft *(Live-Release: noch keines, Vor-Prototyp `v0.0.0` — Architektur-Basis für Prototyp `v0.1.0`)*.
- **Gemacht:**
  - **Architektur-Kernkapitel (`01`–`06`) & Rahmen-Übersicht:**
    - [README.md](architecture/README.md) & [01-systemkontext-und-c4.md](architecture/01-systemkontext-und-c4.md): C4-Sichten (Level 1–3), Shared Kernel `M00` + 12 Bounded Contexts (`M01`–`M12`) inkl. Zuordnung zu `BASELINE` §3.1, Prototyp-Einstufung und **streng azyklische Abhängigkeitsmatrix (DAG `Mi -> Mj` nur für `i > j`, inkl. Event-Entkopplung `M02`/`M04` → `M07`)**.
    - [02-datenarchitektur-fact-dim-layer.md](architecture/02-datenarchitektur-fact-dim-layer.md): `FACT/DIM`-Schema (`StoragePort` Volume→EU-S3, PostgreSQL+RLS inkl. `Settings` & `Use cases`, Parquet+Polars, Valkey), mandantenweite Verfasser-Mapping-Profile als alleinige Persistenzquelle für Mapping-Regeln, kanonischer `file_sha256` (entpackte `.ifc` + `upload_archive_sha256`), Slot-Glossar, **finaler STEP-zeilenunabhängiger `stable_element_id`-Algorithmus** (inkl. `NO_GEOM` & Klon-Sortierung), ISO-19650-konformes `Archived`-Journal (nur abgelöste `Shared`/`Published`-Stände ohne Auto-Löschfrist + Upload-Option `save_previous_wip_as_snapshot`), `SnapshotManifest` (inkl. `pipeline_run_id` für `shared_reference`) und kausales **2-Schritt-Delta** ($S_{B,A} = (\text{Models}_B, \text{Governance}_A)$).
    - [03-laufzeit-pipelines-und-geometrie.md](architecture/03-laufzeit-pipelines-und-geometrie.md): Upload-/`.ifczip`-Härtung (exklusiv über `M03.upload_guard`), 8 vereinheitlichte Health-Check-Codes, deterministischer `MappingSuggester` (100 % `no_ai`-fähig) + 4-fach-Zweitvalidator + kontextabhängige Mapping-3D-Preview, 4-Stufen-Anreicherung (inkl. normgerechter DIN 277:2021-08 `R/S` auch für nicht überdeckte Balkone/Dachterrassen), IDS-Hybrid, 5 LBO-Regeln (Grenzabstand `max(3,0 m, faktor * H)` + `IfcSite`-Z-Raycast) & 2-Modell-Hard-Clash.
    - [04-querschnitt-security-ki-mcp-betrieb.md](architecture/04-querschnitt-security-ki-mcp-betrieb.md): Dual-Mode-Auth & 4-Rollen-RBAC (2-stufige KI-Modus-Freigabe Admin/Koordinator; strikte ISO-19650-`WIP`-Privatheit auch gegenüber Koordinator), In-Process-MCP & anbieterneutrales LLM-Gateway (**4 beratende KI-Workflows** inkl. `rule_plausibility_review`), DSGVO-Purge/Tombstone, **3 abgestimmte Ressourcen-Profile (`local-16g` für 16-GB-Mac/Windows ohne offenes CAD mit Chunk-Streaming & Swapfile-Nutzung ohne `RLIMIT_AS`, `vps-24g`, `vps-32g`)** & Lizenz-/SBOM-Governance.
    - [05-integration-golden-path-und-fahrplan.md](architecture/05-integration-golden-path-und-fahrplan.md) & [06-traceability-annahmen-und-risiken.md](architecture/06-traceability-annahmen-und-risiken.md): Golden Path, 4-stufige Contract-Test-Strategie, 5 synthetische anonyme IFC-Fixtures, Fahrplan `MS-0`–`MS-6`, Traceability-Matrix (`UC-01`–`UC-25`), Prototyp-Annahmen (**`ASM-01`–`ASM-16`**), Risiken (`RSK-01`–`RSK-10`) & Offene Punkte (`OPN-01`–`OPN-06`).
  - **7 ADRs, 3 Maschinenlesbare Contracts & 12 Build-Ready Modul-Blueprints:**
    - `adr/ADR-001` bis `ADR-007` sowie `modules/M01-...md` bis `modules/M12-...md` vollständig synchronisiert.
    - [rule-ir.schema.json](architecture/contracts/rule-ir.schema.json) (saubere Trennung `simple` → `selector+operation` vs. `node_based` → `node_graph` DAG, `weighted_sum`, 12 Core-Nodes), [mcp-tools.schema.json](architecture/contracts/mcp-tools.schema.json) (6 Read- & 4 `Draft-Only`-Tools inkl. `propose_rule_plausibility_review`), [openapi.yaml](architecture/contracts/openapi.yaml) (OpenAPI 3.1, `0.0.0-arch`, 51 Pfade inkl. `adopt-system`, `rules/import`, `ruleset_excel`, `/mapping-profiles`, `mapping-suggestions`, `mapping-preview`, `ProjectPatchRequest`, `/tenant/settings`, `/use-cases`).
- **Geprüft:**
  - Automatisierter Konsistenz-, Relativ-Link-, Mermaid-Syntax-, JSON-Schema-, OpenAPI-3.1-`$ref`- (alle Referenzen & Enums synchron), Quellenfreiheits- sowie Secret-/PII-/Namensfreiheits-Check (`pr-check.yml`-Muster & `AGENTS.md` §1) fehlerfrei bestanden.
  - **Noch nicht geprüft:** Noch kein ausführbarer Anwendungscode oder Laufzeit-Benchmark unter `src/` und `tests/` (folgt in Stufe 3 entlang `MS-0` bis `MS-6`, insbesondere empirischer 300-MB-/100k-Elemente-Benchmark auf `local-16g` und `vps-24g/32g` gemäß `OPN-01`).
- **Entschieden:** Alle Architektur-Weichenstellungen in `ADR-001` bis `ADR-007`, alle Review-Befunde und alle Detail-Schwellenwerte explizit in `ASM-01` bis `ASM-16` dokumentiert.
- **Als Nächstes:** PR `feat/architektur-prototyp -> main` im Browser reviewen & mergen; anschließend Stufe 3 mit Meilenstein `MS-0` (`feat/ms0-foundation`: `M00` Shared Kernel, `docker-compose.yml` mit Profil `local-16g`, CI-Lizenz-/DAG-Gates & synthetischer IFC-Fixture-Generator) starten.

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
