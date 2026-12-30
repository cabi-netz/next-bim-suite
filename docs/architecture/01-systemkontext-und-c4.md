# 01 – Systemkontext, C4-Sichten & Modulgrenzen (Bounded Contexts)

> Dieses Kapitel definiert die äußere Systemabgrenzung (C4 Level 1), die Laufzeit-Container (C4 Level 2), die interne Komponentenstruktur des modularen Monolithen und der prozessisolierten Worker (C4 Level 3), die verbindliche Prototyp-Einstufung jedes Moduls sowie die **streng azyklische Abhängigkeitsmatrix**.

---

## 1. Systemkontext (C4 Level 1)

`next-bim-suite` agiert als zentrale OpenBIM-Anforderungs-, Anreicherungs-, Prüf-, Auswertungs- und Staging-CDE-Plattform zwischen den autorenseitigen CAD-Systemen, externen Wörterbuch-/CDE-Diensten und optionalen LLM-Endpunkten.

```mermaid
flowchart TB
    subgraph Actors["Akteure (RBAC-Rollen)"]
        A_ADMIN["System- & Stammdaten-Admin"]
        A_AUTHOR["Modellautor / Fachplaner (Architektur, Tragwerk, TGA)"]
        A_COORD["Entwurfsverfasser / Projektkoordinator"]
        A_REVIEW["Issue-Autor / Gesamtkoordinator (3. Instanz) / AVA"]
    end

    subgraph Core["next-bim-suite (aka BimCore)"]
        NBS["OpenBIM Web-Plattform (Anforderungsmanagement, Mapping + Zweitvalidierung, 4-Stufen-Anreicherung, Semantik-/3D-Prüfung, Split-Screen & ISO-19650-Staging-CDE)"]
    end

    subgraph External["Externe Systeme & Standards"]
        CAD["Autoren-CAD (Revit, Archicad, Allplan, Vectorworks, cadwork) — Austausch via IFC2x3/IFC4 & BCF"]
        BSDD["buildingSMART bSDD / UCM API (Online-Sync in zentrale Plattform-DB; Offline-Basisbestand vorinstalliert)"]
        LLM_EU["EU-Cloud LLM-Anbieter mit AVV (Gemini / Vertex AI EU, Claude, OpenAI/Azure EU, Mistral EU) — nur KI-Modus 2"]
        LLM_LOC["Eigener GPU-LLM-Host (vLLM / Ollama) — nur KI-Modus 3"]
        OCDE["Externe CDEs via OpenCDE (Foundation 1.0, Documents 1.0, BCF 2.1/3.0; Dev-Test gegen lokales Dataregium)"]
    end

    A_ADMIN -->|"Mandanten, Wörterbuch, System-Regelpakete"| NBS
    A_AUTHOR -->|"5-Sek.-IFC-Upload in WIP, Self-Check, Mapping-Freigabe, WIP->Shared"| NBS
    A_COORD -->|"LOIN-Matrix, Plancodierung, Regeln, Shared->Published"| NBS
    A_REVIEW -->|"Sammel-Issues, Re-Prüfung & Schließung, DIN-277-/Mengen-Reports"| NBS

    CAD <-->|"IFC2x3 / IFC4 Upload, MVD-IFC Export, BCF 2.1/3.0"| NBS
    NBS -->|"HTTPS REST Sync (nur Online-Betrieb)"| BSDD
    NBS -->|"PII-bereinigte Read-Auszüge -> JSON-Drafts"| LLM_EU
    NBS -->|"Interne API -> JSON-Drafts"| LLM_LOC
    NBS <-->|"OpenCDE REST / OAuth2"| OCDE
```

### Verbindliche Kontext-Abgrenzung
- **Keine direkte CAD-Datei-Mutation:** `next-bim-suite` liest ausschließlich offene Formate (`IFC2x3`, `IFC4`, `.ifczip`, `IDS`, `BCF 2.1/3.0`, `Excel/CSV`, `JSON-IR`) und lässt Originaldateien unangetastet. Native `.rvt`-Verarbeitung, 2D-Planableitung (`UC-07`), Rendering (`UC-09`), Scan-to-BIM (`UC-12`), CAM (`UC-15`), 4D-Simulation (`UC-22`) und Bauphysik-CFD (`UC-24`) liegen außerhalb der Systemgrenze (`Out-of-Scope`).
- **Lizenzsaubere Systemgrenze zu `Dataregium` (`AGPL-3.0`):** Der Open-Source-Referenzserver `Dataregium`/`Dataspatium` ist **kein Bestandteil** des Produkts oder Deployments, sondern ein externer Gegenpunkt auf Entwicklerrechnern zur Interoperabilitätsprüfung von `M10`. Für CI und Online-Demos nutzt das Repository einen eigenen minimalen FastAPI-Contract-Stub (`MIT`/Eigenbau).

---

## 2. Laufzeit-Container-Architektur (C4 Level 2)

Derselbe Container-Stack läuft **1:1 lokal (`docker compose up` mit Default-Profil `local-16g` für 16-GB-Mac/Windows-Rechner inkl. Swapfile-Nutzung)** und auf einem **EU-VPS (~8 vCPU, 24–32 GB RAM, Profile `vps-24g` / `vps-32g`)** hinter einem TLS-Reverse-Proxy. Alle C++/OCCT-Geometrieoperationen sind zum Schutz vor Segfaults, Speicherlecks und OOM-Kills in kurzlebige bzw. streng überwachte Worker-Prozesse ausgelagert.

```mermaid
flowchart LR
    Browser["Web-Browser (SPA: React + TypeScript, Three.js, TanStack Table, React Flow)"]

    subgraph DockerStack["Dual-Mode Container-Stack (Lokal & EU-VPS)"]
        Proxy["Caddy / Traefik Reverse Proxy (TLS, HTTP/2, Upload-Size-Guard, Static SPA)"]
        API["FastAPI Modular Monolith (Python 3.12+, Pydantic v2, Polars, Typst, In-Process-MCP)"]
        PyWorker["Tabular & Export Worker (Python 3.12+, Polars DAG, Typst PDF, Excel, OpenCDE Sync)"]
        OcctWorker["Prozessisolierter Geometry Worker Pool (IfcOpenShell, OCCT C++ BVH, ifctester, bcf — max-tasks-per-child & Memory-Cap)"]
        PG[("PostgreSQL 16+ (DIM/AUX, RLS via tenant_id: Projekte, LOIN, Mappings, Wörterbücher, Regeln, CDE-Slots, Issues, Snapshots, Audit)")]
        VK[("Valkey 8 (BSD-3-Clause: Prioritäts-Queues 'kleinste Gruppe zuerst', SSE-PubSub, Hot-Cache)")]
        SP[("StoragePort (Lokal/VPS: Docker-Volume -> Ausbau: Managed EU-S3; Pfadzwang tenants/<tenant_id>/... für IFC-Blobs, Parquet L0-L3, glTF-Meshes, Exporte)")]
    end

    Browser <-->|"HTTPS REST (OpenAPI 3.1), SSE-Progress & glTF-Mesh-Streams"| Proxy
    Proxy --> API
    API <-->|"SQL + RLS (app.current_tenant_id)"| PG
    API <-->|"Job-Dispatch & SSE-Subscribe"| VK
    API <-->|"Tenant-Scoped Read/Write (Parquet, Blobs, Reports)"| SP

    VK <-->|"Queue: tabular / export"| PyWorker
    VK <-->|"Queue: occt_ingest / occt_geom (prio by group size)"| OcctWorker

    PyWorker <--> PG
    PyWorker <--> SP
    OcctWorker <-->|"Read Raw IFC / Write L0, L0n, BVH, glTF, L2-Geom, L3-Geom"| SP
    OcctWorker -->|"Status & Heartbeat"| VK
```

### Warum zwei getrennte Worker-Pools (`PyWorker` vs. `OcctWorker`)?
1. **Crash- & OOM-Isolation:** Ein defektes IFC-BRep in OpenCascade (`OCCT`) darf niemals den API-Server oder laufende Polars-/Report-Jobs zum Absturz bringen. Jeder `OcctWorker`-Subprozess wird mit hartem Adressraum-/Container-RAM-Limit, Wall-Clock-Timeout und Recycling nach $N$ Jobs (`max_tasks_per_child = 25`) betrieben.
2. **Kein Fast-Path-Blockieren:** Semantische `Refresh gefiltert`-Läufe in `Polars` (`p95 < 5 s` bei 100k Elementen) laufen im `API`-Fast-Path bzw. im leichtgewichtigen `PyWorker` und werden niemals durch einen 20-minütigen 300-MB-Geometrie-Batch blockiert.

---

## 3. Interne Modulgrenzen (C4 Level 3 – Bounded Contexts)

### 3.1 Übersicht & Verbindliche Scope-Abgrenzung je Modul

| Modul-ID | `BASELINE` §3.1 Nr. | Name (kanonisch gemäß `BASELINE.md` §3.1) | Kernverantwortung (Single Responsibility) | Explizite Nicht-Ziele (Verboten im Modul) | Prototyp-Einstufung |
|---|---:|---|---|---|---|
| **`M00`** | *Shared Kernel* | `Shared Kernel & Infrastructure Ports` | Mandantenkontext (`TenantContext`), `StoragePort`, `DbSessionPort` (RLS-Setter), `QueuePort`, `EventBusPort`, `PreviewReceipt`-Signatur, deterministische Quantisierungs-/Rundungshelfer, RFC-9457-Fehlerklassen | Keinerlei Fachlogik zu IFC, LOIN, Regeln, Issues oder KI | `Prototyp-Kern (voll)` |
| **`M01`** | Backend `1` | `Projects, Mandants & User Manager` | Mandanten (inkl. freigegebener KI-Modi & Settings), Nutzer, AuthN (JWT/Cookie Dual-Mode), 4 RBAC-Rollen, Projektkontext (Bundesland, Pflichtparameter, 2×2-Profil, Projekt-KI-Modus 1–3, Use-Case-Katalog), zentrales `AuditLog`, In-App-Notification-Feed | Keine Plancodierungs-Logik, kein IFC-Zugriff, kein externer SMTP-Versand im Prototyp | `Prototyp-Kern (voll)` *(Notification-Feed: `Klick-Dummy / Stub-Mock`; Billing-UI: `Später`)* |
| **`M02`** | Backend `5` | `Requirements & Master-Data Management` | Verfasser/Disziplinen, Liefertypen, erweiterbare Plancodierung (7 Norm-Minimalrollen + 15-teilige Praxis-Vorlage), LOIN-Erwartungsmatrix (inkl. Fremdelement-Policy & Auto-Ableitung von AIA/IDS-Regeln), zentraler DB-Wörterbuchkatalog (+ bSDD/UCM-Sync + Offline-Basis), Regelsets (+ Projektkopie `adopt-system`) & gemeinsame Regel-Liste (`simple` -> `node_based` Einbahnstraße), statischer `RuleIR`-Validator, Transparenz-Katalog, IDS/JSON/Excel-Regel-I/O | Führt selbst keine Modellläufe auf Parquet/OCCT aus; prüft bei `Release` nur kryptografisches `PreviewReceipt` | `Prototyp-Kern (voll)` *(`.cset`-Migrations-Tab: `Klick-Dummy / Stub-Mock`)* |
| **`M03`** | Backend `4` | `Ingestion, Health-Check & Mesh-Builder` | Upload-Härtung (Größe, `.ifczip`-Ratio, Entity-Limit, exklusives Schreiben des Raw-IFC-Blobs), IFC2x3/IFC4-Parsing, finaler `stable_element_id`-Algorithmus (inkl. Duplikat-GUID-Disambiguierung & Nicht-`IfcRoot`), Model-Health-Check (8 Codes), Schreiben von `L0 Raw` (unverändert) & `L0n` (SI + Projekttransformation + Geometrie-Signatur), OCCT-BVH-Cache & gechunkte Server-Viewer-Meshes | Verändert niemals `L0`-Werte; führt kein fachliches Bürostandard-Mapping und keine AIA-Prüfung aus | `Prototyp-Kern (voll)` |
| **`M04`** | Backend `6` | `Rule-based Mapping & Independent Validator` | Mandantenweite versionierte Verfasser-Mapping-Profile in PostgreSQL, rein deterministischer `MappingSuggester` (funktioniert 100 % in `no_ai`), Übersetzung `L0/L0n -> L1 Mapped` im internen bSDD/UCM-Namespace, **unabhängiger 4-fach-Zweitvalidator** (Geometrie-Signatur, Wertebereich/Einheit, Abdeckung, Zielschema-Kollision), Klassifizierungs-Report & Mapping-3D-Preview (`PreviewReceipt`) | Keine Veränderung von `L0`/`L0n`; kein stillschweigendes Auto-Aktivieren von Mapping-Vorschlägen ohne HITL-Release | `Prototyp-Kern (voll)` |
| **`M05`** | Backend `7` | `Rule-based Modification` *(Kernmodul 1)* | Deterministische 4-Stufen-Modellanreicherung (`L0n + L1 -> L2 Enriched`) mit Regelpriorisierung & 1:1-Traceability (`parent_stable_id`, `rule_id`, `rule_version`): Stufe 1 (Merkmale in Polars), Stufe 2 (generische Extrusions-/Offset-3D-Objekte mit `::virt::`-ID & Server-Mesh), Stufe 3 (`IfcSpace <-> IfcWall` Kontaktfläche netto nach Öffnungsabzug), Stufe 4 (Mengenbausteine inkl. `KGF = BGF - NRF`) + `PreviewReceipt` | Keine Prüfbefunde/Issues (`L3`), keine Mutation von `L0` oder `L1` | Stufe 1 & 4: `Prototyp-Kern (voll)` · Stufe 2 & 3: `Prototyp-Kern (Beispiel-Szenario)` |
| **`M06`** | Backend `8` | `Rule-based Validation` *(Kernmodul 2)* | Ausführung aller Prüfregeln auf `L0..L2 -> L3 Validated`: LOIN-Pflicht-/Fremdelementcheck & Standard-IDS/Semantik in Polars, komplexe IDS-Facetten via In-Memory-IfcOpenShell-Patcher + `ifctester`, 5 LBO/B-Plan-Regeln inkl. `IfcSite`-Z-Raycast (`UC-06`), 2-Modell-Hard-Clash gegen übergebene `Shared`-Referenzmodelle (`UC-01`) + Live-3D-Preview (`PreviewReceipt`) | Verwaltet keinen Issue-Lifecycle und entscheidet keine CDE-Freigaben | `UC-03`: `Prototyp-Kern (voll)` · `UC-01` & `UC-06`: `Prototyp-Kern (Beispiel-Szenario)` |
| **`M07`** | Backend `2` | `ISO-19650 Staging-CDE & Modellverwalter` | `ModelContainerSlots` & `ModelRevisions`, Plancodierungs-Auswertung gegen `M02`, ISO-19650-Zustandsautomat (`WIP -> Shared -> Published -> Archived`, strikte `WIP`-Privatheit auch gegenüber Koordinator) getrennt von `content_status_code`, optionale `WIP`-Snapshot-Sicherung bei Neu-Upload, Quality-Gate gemäß 2×2-Matrix, unveränderliche `SnapshotManifest`e, Orchestrierung von `Dark Processing` und `Refresh gefiltert` | Enthält keine eigene Geometrie-, Mapping- oder Regel-Auswertungslogik (delegiert strikt an `M03`–`M06`) | `Prototyp-Kern (voll)` |
| **`M08`** | Backend `9` | `Issue Management` | Befund-Gruppierung & Sammel-Issues (N→1 aus `L3`), Auto-Vorschlag `Gelöst` nach Neu-Upload (mit Warn-Quittung bei Override), 4-Stufen-Issue-Lifecycle gemäß 2×2-Matrix (`Aktiv -> Gelöst -> Re-Prüfung -> Schließung` inkl. 3. Instanz), BCF 2.1/3.0 Import/Export, simulierte CAD-Selektions-Payload | Keine direkte Modellprüfung, kein MVD-IFC- oder GAEB-Export | `Prototyp-Kern (voll)` *(CAD-Plugin-Select: `Klick-Dummy / Stub-Mock`)* |
| **`M09`** | Backend `10` | `Analytics, Delta & Exporter` | Split-Screen-Aggregationen in Polars (neutrale Mengenermittlung `UC-02` inkl. gewichteter Summen, Fenster-/Tür-/Ausstattungslisten, volle DIN 277:2021-08 `R/S` `UC-05`), ursachengenaues **2-Schritt-Delta** (`Delta_CAD` vs. `Delta_Regel`), getrennte Issue- & Mengen-Reports (Typst-PDF, Excel, CSV, IDS/JSON/Excel-Regeln), schema-erhaltender MVD-IFC-Export mit Rück-Mapping auf `L0` (`UC-04`), Dummy-GAEB | Keine Vermischung von MVD-IFC-, BCF- und GAEB-Pipelines; kein Cross-Schema-IFC-Konverter (`Später`) | `UC-02`/`UC-05`/Delta/Reports: `voll` · `UC-04`: `Beispiel-Szenario` · GAEB: `Klick-Dummy / Stub-Mock` |
| **`M10`** | Backend `3` | `OpenCDE Connector` | Lizenzsauberer eigener REST-Client/Adapter für buildingSMART OpenCDE (Foundation 1.0, Documents 1.0, BCF 2.1/3.0) + isolierter eigener FastAPI-Contract-Stub unter `tests/stubs/opencde_stub/` für CI & Demo | Kein Bundling von `Dataregium` (`AGPL-3.0`); keine Rückwirkung auf Kern-Datenmodell bei Offline-Betrieb | `Prototyp-Kern (Beispiel-Szenario)` |
| **`M11`** | Backend `11` | `In-Process-MCP & Anbieterneutrales LLM-Gateway` | Interne Python-MCP-Tool-Registry (kein Netzwerk-Daemon), Policy-Router für alle 3 KI-Modi (`no_ai` = 0 Calls, `eu_cloud_avv` inkl. Gemini/Claude/OpenAI/Mistral, `local_llm` vLLM/Ollama), PII-Redaktion, Prompt-Injection-Kapselung, 4 `Draft-Only`-Workflows mit `confidence_pct` (Text-to-Rule, Mapping-Vorschlag, Issue-Triage, Regel-Plausibilitätscheck), KI-Audit-Log | Kein direkter Schreibzugriff auf produktive `Released`-Regeln, Mapping-Profile, CDE-Status oder Issues; keine externen MCP-Clients im Prototyp | `Prototyp-Kern (voll)` *(Externe MCP-Clients: `Später`)* |
| **`M12`** | Frontend `1–7` | `Web-Frontend & Split-Screen Workspace` | 5-Sekunden-Startseite, 3D-Viewer (`Three.js` auf Server-Meshes inkl. Schnittebenen, Grundrisse, Röntgen, Messlinien, Regel-Pop-up auf `::virt::`), Split-Screen-Matrix (`TanStack Table`), LOIN-Matrix & gemeinsame Regel-Liste (`Form-Editor` + nicht umkehrbarer Wechsel zu `React Flow` Node-Editor mit 12 Core-Nodes), `AI-Wizard`, Projekt-/Admin-Setup, CDE-/Delta-/Issue-Views & 4 klar markierte Klick-Dummies | Keine clientseitige IFC-Geometrieberechnung (kein `web-ifc`-Zweit-Kernel -> wahrt Single Geometry Truth!) | `Prototyp-Kern (voll)` *(Node-Editor: `Beispiel-Szenario`; 4 Dummies: `Klick-Dummy / Stub-Mock`)* |

---

### 3.2 Azyklische Abhängigkeitsmatrix (Strenger DAG: `Mi -> Mj` nur für `i > j`)

In der folgenden Matrix steht **Zeile `Mi`** für das aufrufende/abhängige Modul (Consumer) und **Spalte `Mj`** für das genutzte Modul (Provider). Jedes `X` liegt **strikt unterhalb der Hauptdiagonalen (`i > j`)**. Oberhalb und auf der Hauptdiagonalen existieren **null Abhängigkeiten** — damit ist Zyklusfreiheit formal bewiesen.

| Consumer \ Provider | `M00` | `M01` | `M02` | `M03` | `M04` | `M05` | `M06` | `M07` | `M08` | `M09` | `M10` | `M11` |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **`M00` Shared Kernel** | · | | | | | | | | | | | |
| **`M01` Projects/Auth** | **X** | · | | | | | | | | | | |
| **`M02` Requirements/MasterData** | **X** | **X** | · | | | | | | | | | |
| **`M03` Ingestion/Health/Mesh** | **X** | **X** | — | · | | | | | | | | |
| **`M04` Mapping & 2nd Validator** | **X** | **X** | **X** | **X** | · | | | | | | | |
| **`M05` Modification (Stufe 1–4)** | **X** | **X** | **X** | **X** | **X** | · | | | | | | |
| **`M06` Validation (Kernmodul 2)** | **X** | **X** | **X** | **X** | **X** | **X** | · | | | | | |
| **`M07` Staging-CDE & Orchestrator** | **X** | **X** | **X** | **X** | **X** | **X** | **X** | · | | | | |
| **`M08` Issue Management** | **X** | **X** | — | — | — | — | **X** | **X** | · | | | |
| **`M09` Analytics, Delta & Exporter** | **X** | **X** | **X** | **X** | **X** | **X** | **X** | **X** | **X** | · | | |
| **`M10` OpenCDE Connector** | **X** | **X** | — | — | — | — | — | **X** | **X** | — | · | |
| **`M11` In-Process-MCP & LLM** | **X** | **X** | **X** | **X** | **X** | — | **X** | **X** | **X** | — | — | · |
| **`M12` Web-Frontend (via HTTP/SSE)** | — | **X** | **X** | **X** | **X** | **X** | **X** | **X** | **X** | **X** | **X** | **X** |

### Architektonische Entkopplungs-Mechanismen (Wie Rückwärts-Zyklen vermieden werden)
1. **`M02` ↔ `M05`/`M06` (Pflicht-3D-Preview vor Regel-Release ohne Rückwärts-Import):** `M05` und `M06` stellen Preview-Endpunkte bereit und signieren nach erfolgreichem Lauf ein `PreviewReceiptDTO` (`M00`: `rule_id`, `rule_ir_sha256`, `revision_id`, `matched_elements_count`, `executed_at`, `hmac_signature`). Beim `Release`-Aufruf in `M02` übergibt der Client dieses `PreviewReceiptDTO`; `M02` prüft Signatur und SHA-256-Gleichheit rein über `M00`, ohne `M05` oder `M06` zu kennen (analog signiert `M04` Mapping-Previews über `M00`).
2. **`M02`/`M04` → `M07` (`Refresh gefiltert` ohne Rückwärts-Abhängigkeit):** Bei Freigabe einer Regel (`trigger_filtered_refresh`), einer LOIN-Matrix-Version oder eines Verfasser-Mapping-Profils publizieren `M02` (`RuleReleasedEvent`, `LoinMatrixUpdatedEvent`) bzw. `M04` (`MappingProfileReleasedEvent`) ihre im jeweiligen Quellmodul definierten Events auf den generischen `EventBusPort` (`M00`). Der Orchestrator `M07` (`7 > 2`, `7 > 4`) abonniert diese Events DAG-konform und startet `Refresh gefiltert`, ohne dass `M02` oder `M04` jemals `M07` importieren.
3. **`M07` → `M08` (Auto-Vorschlag `Gelöst` nach Korrektur-Upload ohne Zyklus):** `M07` publiziert nach Abschluss eines Prüflaufs ein typisiertes Domänen-Event `RevisionValidatedEvent` auf den `EventBusPort` (`M00`). `M08` abonniert dieses Event (`M08 -> M07`, `8 > 7`) und gleicht offene Issues desselben Slots gegen die neuen `L3`-Befunde ab.
4. **`M11` ↔ Deterministischer Kern (`M01`–`M10`):** Kein einziges Kernmodul importiert `M11`. Fällt ein LLM-Provider aus oder steht das Projekt auf `ai_policy_mode = "no_ai"`, läuft die gesamte Plattform ohne Codepfad-Änderung zu 100 % deterministisch weiter.
5. **Erzwingung in CI (ab Stufe 3):** `import-linter` (Python) prüft bei jedem PR die obige Dreiecksmatrix automatisiert gegen verbotene Quer-Imports zwischen `src/backend/modules/mXX_*`.

> **Hinweis zum folgenden Diagramm:** Visueller Auszug der primären Aufrufflüsse zur besseren Lesbarkeit — die vollständige, formal verbindliche Kantenmenge ist die Dreiecksmatrix oben.

```mermaid
flowchart TD
    M12["M12: Web-Frontend & Split-Screen Workspace"]
    M11["M11: In-Process-MCP & LLM-Gateway (Draft-Only)"]
    M10["M10: OpenCDE Connector"]
    M09["M09: Analytics, 2-Schritt-Delta & Exporter"]
    M08["M08: Issue Management & BCF"]
    M07["M07: ISO-19650 Staging-CDE, Snapshots & Pipeline-Orchestrator"]
    M06["M06: Rule-based Validation (LOIN/IDS, 5 LBO, 2-Modell-Clash)"]
    M05["M05: Rule-based Modification (Anreicherung Stufe 1-4)"]
    M04["M04: Verfasser-Mapping & Unabhängiger Zweitvalidator"]
    M03["M03: Ingestion, Health-Check, L0/L0n & Server-Mesh-Builder"]
    M02["M02: Requirements (LOIN, Plancodierung), Wörterbuch & Regel-IR"]
    M01["M01: Projects, Mandants, RBAC, 2x2-Profil & Audit"]
    M00["M00: Shared Kernel (TenantContext, StoragePort, RLS, Determinism)"]

    M12 --> M07
    M12 --> M08
    M12 --> M09
    M12 --> M10
    M12 --> M11
    M12 --> M02

    M11 --> M02
    M11 --> M04
    M11 --> M08
    M11 --> M07

    M10 --> M08
    M10 --> M07

    M09 --> M08
    M09 --> M07
    M09 --> M06
    M09 --> M05

    M08 --> M07
    M08 --> M06

    M07 --> M06
    M07 --> M05
    M07 --> M04
    M07 --> M03
    M07 --> M02

    M06 --> M05
    M05 --> M04
    M04 --> M03
    M04 --> M02
    M03 --> M01
    M02 --> M01
    M01 --> M00
```

---

## 4. Shared Kernel & Infrastructure Ports (`M00`)

Um Infrastruktur-Austauschbarkeit (Docker-Volume → EU-S3, lokaler Dev-Betrieb → EU-VPS) und Mandanten-Sicherheit ohne Boilerplate in jedem Modul zu garantieren, kapselt `M00` (`src/backend/shared/`) exakt folgende domänenneutrale Bausteine:

1. **`TenantContext` (Immutable Request/Job Context):**
   - Pflichtfelder: `tenant_id: UUID`, `user_id: UUID`, `roles: frozenset[Role]`, `correlation_id: str`.
   - Kein Port (`StoragePort`, `DbSessionPort`, `QueuePort`) akzeptiert Lese- oder Schreiboperationen ohne ein valides `TenantContext`-Objekt (Compile-/Type-Time-Enforcement).
2. **`StoragePort` (Protocol / Abstract Interface):**
   - Methoden: `put_immutable_blob(ctx, project_id, category, key_suffix, stream, expected_sha256)`, `get_blob_stream(ctx, project_id, key)`, `write_parquet_atomic(ctx, project_id, key_suffix, dataframe)`, `scan_parquet_lazy(ctx, project_id, key_suffix) -> pl.LazyFrame`, `delete_project_prefix(ctx, project_id)`.
   - Erzwingt intern das Pfad-Präfix `tenants/{ctx.tenant_id}/projects/{project_id}/...` und wehrt Pfad-Traversal (`..`, führende `/`, Symlinks) technisch ab.
   - Implementierungen: `LocalVolumeStorageAdapter` (Prototyp lokal & Single-VPS mit atomarem Temp-File-Rename + `fsync`) und `S3CompatibleStorageAdapter` (EU-S3-Ausbau mit `If-None-Match: *` für Immutability und Prefix-IAM).
3. **`DbSessionPort` (PostgreSQL + RLS Enforcement):**
   - Öffnet jede Transaktion mit `SET LOCAL app.current_tenant_id = '<ctx.tenant_id>';` und `SET LOCAL ROLE app_tenant_user;` (kein `BYPASSRLS`!).
4. **`QueuePort` & `ProgressPubSubPort` (Valkey):**
   - Unterstützt deterministische Prioritäts-Scores (`priority_score = group_element_count`, sodass *kleinste Gruppe zuerst* abgearbeitet wird) und Server-Sent Events (`SSE`) für Live-Fortschritt im Frontend.
5. **`DeterministicMath` (`quantize.py`):**
   - Zentrale Konstanten & Helfer für interne Festkomma-/Quantisierungsarithmetik: Längen intern auf `1e-6 m` (`1 µm`, BBox-Signaturen `1 mm`), Flächen-Ausgaberundung `0.01 m²`, Volumen-Ausgaberundung `0.01 m³`, `ROUND_HALF_EVEN` nach vorheriger Sortierung über `stable_element_id ASC`.
6. **`ProblemDetails` (RFC 9457 Fehler-Envelope):**
   - Einheitliches Fehlerformat über alle Module (`type`, `title`, `status`, `detail`, `instance`, `error_code`, `correlation_id`, `violations[]`).
