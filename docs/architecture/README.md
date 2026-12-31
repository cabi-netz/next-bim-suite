# Software-Architektur (Prototyp Stufe 2): `next-bim-suite` (aka BimCore)

> **Status:** Verbindliche, umsetzungsreife Prototyp-Architektur (Build-Ready Specification) | **Stand:** 30.12.2026  
> **Verbindliche Grundlagen:** [BASELINE.md](../BASELINE.md) (fachliche & technische Single Source of Truth) und [CONTEXT.md](../CONTEXT.md) (Projektrahmen).  
> **Ziel dieser Dokumentation:** Vollständige, widerspruchsfreie Spezifikation aller Modulgrenzen, Datenmodelle, Laufzeit-Pipelines, Querschnittskonzepte, Schnittstellen-Verträge (Contracts-First) und Build-Ready Modul-Blueprints, sodass die Implementierung ab Stufe 3 isoliert je Modul und parallel auf separaten Feature-Branches erfolgen kann.

---

## 1. Architektur-Kurzprofil & Leitplanken

`next-bim-suite` (aka BimCore) wird für den Prototypen (Stufe S: bis ~300 MB IFC / ~100.000 Elemente, 2–4 Fachmodelle parallel, 5–20 gleichzeitige Nutzer) als **modularer Backend-Monolith in Python 3.12+ (`FastAPI`, `Pydantic v2`, `Polars`, `Typst`)** mit **prozessisolierten C++/Geometrie-Workern (`IfcOpenShell / OCCT / ifctester / bcf`)** und einem **TypeScript/React-Split-Screen-Frontend (`Three.js`, `TanStack Table`, `React Flow`)** realisiert.

### Die 8 nicht verhandelbaren Architektur-Invarianten
1. **Non-Destructive Data Ownership (`L0` Immutability):** Hochgeladene IFC-Dateien werden unverändert als `SHA-256`-gesicherte Blobs über einen mandantenisolierten `StoragePort` persistiert. `L0 Raw` bewahrt Original-Einheiten und Original-Koordinaten; alle Normalisierungen (`L0n`), Mappings (`L1`), 4-Stufen-Anreicherungen (`L2`) und Prüfbefunde (`L3`) liegen als separate, versionierte Parquet-Layer darüber.
2. **100 % Determinismus & Reproduzierbarkeit:** Gleicher Datei-`SHA-256` (entpackte `.ifc`) + gleiches `SnapshotManifest` (gepinnte Versionen von Verfasser-Mapping-Profil, LOIN-Matrix, Regelsätzen, DB-Wörterbuch sowie `pipeline_run_id` aller `Shared`-Referenzmodelle) + gleicher `engine_container_digest` + gleiche Toleranz-/Rundungsparameter liefern bit- bzw. zahlenidentische Ergebnisse. Alle Float-Aggregationen erfolgen nach kanonischer Sortierung über `stable_element_id` mit fester interner Quantisierung.
3. **Single Geometry Truth & Prozess-Isolation:** Alle 3D-Prüfungen, Kontaktflächen, Z-Raycasts und Viewer-Darstellungen nutzen identische serverseitig durch `IfcOpenShell/OCCT` erzeugte Geometrien/Meshes. C++-Operationen laufen ausschließlich in isolierten Worker-Prozessen mit harten RAM-, Timeout- und Entpack-Limits.
4. **Nativer Bürostandard + Unabhängige Deterministische Mapping-Zweitvalidierung:** Verfasser-zugeordnete Mapping-Profile und der zentrale Wörterbuchkatalog liegen versioniert in PostgreSQL (inkl. bSDD/UCM-Sync und Offline-Basisbestand). Jedes Mapping `L0 -> L1` wird zusätzlich durch ein **zweites, von den Mapping-Regeln unabhängiges deterministisches Prüfverfahren** (Geometrie-Signatur, Wertebereich/Einheit, Abdeckung, Zielschema-Kollisionsfreiheit) validiert.
5. **Robuste Slot-gescopte `stable_element_id` & 1:1-Traceability:** Jede Element-ID ist mit `<slot_id>::` präfixiert, fängt doppelte `GlobalId`s innerhalb einer IFC-Datei deterministisch ohne Import-Abbruch ab, verzichtet bei Nicht-`IfcRoot`-Entitäten strikt auf instabile STEP-Zeilennummern (`#123`) und verknüpft jedes virtuelle/angereicherte `L2`-Objekt lückenlos mit `parent_stable_id`, `rule_id` und `rule_version`.
6. **LOIN-Erwartungsmatrix + Einheitliche JSON-Regel-IR + Gemeinsame Regel-Liste:** Alle Regelquellen kompilieren in **eine** versionierte JSON-Regel-IR (`contracts/rule-ir.schema.json`). Regeln vom Typ `simple` und `node_based` stehen in einer gemeinsamen Regel-Übersichtsliste; der Wechsel `simple -> node_based` ist eine bewusste **Einbahnstraße**; vor `Release` ist ein **Live-3D-Preview** technisch erzwungen.
7. **ISO-19650-CDE-Container-Zyklen × Orthogonale 2×2-Projektsteuerung:** Der Container-Zustand (`WIP -> Shared -> Published -> Archived`) ist strikt vom fachlichen Modellstatus (`content_status_code` aus der Plancodierung) getrennt und wird über die orthogonale Matrix `Single-User | Multi-User` × `Schnellstart | Governance` gesteuert.
8. **Strikte KI-HITL-Grenze & Lizenz-Governance:** Der interne `AI-Wizard` arbeitet ausschließlich über eine **In-Process-MCP-Registry** und ein **anbieterneutrales LLM-Gateway** (Modi: `no_ai`, `eu_cloud_avv` inkl. Gemini/Claude/OpenAI/Mistral, `local_llm` via vLLM/Ollama) im `Draft-Only`-Modus mit PII-/Prompt-Injection-Guard. **GPL- und AGPL-Komponenten sind im Produkt strikt verboten** (`Dataregium` dient ausschließlich als externer lokaler Dev-Testserver).

---

## 2. Dokumentenstruktur & Empfohlener Lesepfad

### 2.1 Kernkapitel (arc42-orientiert)
| Kapitel | Datei | Fokus & Kerninhalte | Primäre Zielgruppe |
|---|---|---|---|
| **01** | [01-systemkontext-und-c4.md](01-systemkontext-und-c4.md) | Systemkontext, C4-Container-/Komponentensicht, die 12 Bounded Contexts (`M01`–`M12`) + Shared Kernel (`M00`), Scope-Einstufung & **streng azyklische Abhängigkeitsmatrix (DAG)** | Alle Rollen, Tech-Lead |
| **02** | [02-datenarchitektur-fact-dim-layer.md](02-datenarchitektur-fact-dim-layer.md) | FACT/DIM-Datenmodell, PostgreSQL-DDL + RLS, Parquet-Schemas (`L0 Raw`, `L0n`, `L1`–`L3`), `StoragePort`-Key-Layout, finaler `stable_element_id`-Algorithmus, `SnapshotManifest`, 2-Schritt-Delta | Backend, Data/Polars, DB |
| **03** | [03-laufzeit-pipelines-und-geometrie.md](03-laufzeit-pipelines-und-geometrie.md) | End-to-End-Pipelines: Upload/Plancodierung/Health-Check, Verfasser-Mapping + 4-fach-Zweitvalidator, Dark Processing, `Refresh gefiltert`, Sharding, OCCT-Meshes, 2-Modell-Hard-Clash, Wand↔Raum, `IfcSite`-Z-Raycast, volle DIN 277 | Backend, Geometry-Worker |
| **04** | [04-querschnitt-security-ki-mcp-betrieb.md](04-querschnitt-security-ki-mcp-betrieb.md) | AuthN/RBAC, 2×2-Matrix-Enforcement, LLM-Gateway & In-Process-MCP-Guardrails (4 Workflows), Observability & Fehlerformat, DSGVO/Löschkonzept, Dual-Mode-Docker-Stack, 3 Ressourcen-Profile (`local-16g` inkl. Swapfile, `vps-24g`, `vps-32g`) & Lizenz-/SBOM-Compliance | Security, KI, DevOps |
| **05** | [05-integration-golden-path-und-fahrplan.md](05-integration-golden-path-und-fahrplan.md) | End-to-End-Durchstich („Golden Path“), Contract-Test-Strategie, synthetische & anonyme IFC-Test-Fixtures, lokales Dev-/CI-Setup (`docker compose` + FastAPI-OpenCDE-Stub vs. lokales `Dataregium`), Meilenstein-Integrationsfahrplan | Alle Entwickler, QA |
| **06** | [06-traceability-annahmen-und-risiken.md](06-traceability-annahmen-und-risiken.md) | Lückenlose Traceability-Matrix (`UC-01`..`UC-25` & alle Fachbausteine aus `BASELINE.md`), explizite Prototyp-Annahmen (`ASM-01`..`ASM-10`), technisches Risikoregister (`RSK-01`..`RSK-10`) & Offene-Punkte-Register (`OPN-01`..`OPN-06`) | Product Owner, Review |

### 2.2 Verbindliche Architecture Decision Records (`adr/`)
- [ADR-001: Modularer Monolith (Python/FastAPI + Polars + Typst) & prozessisolierte OCCT-Worker](adr/ADR-001-modularer-monolith-polars-occt-worker.md)
- [ADR-002: FACT/DIM-Persistenz (`StoragePort`, PostgreSQL+RLS, Parquet, Valkey), LOIN-/Wörterbuch-DB & Mandanten-Isolation](adr/ADR-002-fact-dim-persistenz-und-mandanten-isolation.md)
- [ADR-003: LOIN-Erwartungsmatrix, einheitliche JSON-Regel-IR, gemeinsame Regel-Liste & IDS-Hybrid (`Polars` + `ifctester`)](adr/ADR-003-loin-json-regel-ir-und-ids-hybrid.md)
- [ADR-004: Single Geometry Truth, finaler `stable_element_id`-Algorithmus, unabhängige Mapping-Zweitvalidierung & 2-Schritt-Delta](adr/ADR-004-single-geometry-truth-stable-id-zweitvalidierung-delta.md)
- [ADR-005: In-Process-MCP-Registry, anbieterneutrales LLM-Gateway (3 KI-Modi inkl. Gemini), Prompt-Injection-Schutz & HITL-Draft-Gate](adr/ADR-005-in-process-mcp-llm-gateway-und-hitl-gate.md)
- [ADR-006: Leichtgewichtige Authentifizierung (Dual-Mode Web + Lokal) & DSGVO-/PII-/Aufbewahrungskonzept](adr/ADR-006-authentifizierung-dual-mode-und-dsgvo.md)
- [ADR-007: Dual-Mode Container-Deployment & Lizenz-/SBOM-Compliance (inkl. Self-Hosting-Bundle & externer Dev-Abgrenzung `Dataregium`)](adr/ADR-007-dual-mode-deployment-und-lizenz-compliance.md)

### 2.3 Maschinenlesbare Schnittstellen-Contracts (`contracts/`)
- [rule-ir.schema.json](contracts/rule-ir.schema.json) — JSON Schema (Draft 2020-12) der einheitlichen deterministischen Regel-IR (LOIN-Ableitung, Mapping, Anreicherung Stufe 1–4, Semantik-/IDS-/3D-Geometrie-/Clash-Prüfung, MVD-Filter, `editor_mode`, Toleranzen/Rundung, Node-Graph-Repräsentation).
- [openapi.yaml](contracts/openapi.yaml) — OpenAPI-3.1-Vertrag aller REST- & SSE-Endpunkte über sämtliche Module (`M01`–`M11`), inklusive RFC-9457-Fehlerformat (`ProblemDetails`), Idempotenz-Header und DTO-Schemas.
- [mcp-tools.schema.json](contracts/mcp-tools.schema.json) — JSON Schema aller internen In-Process-MCP-Read- und `Draft-Only`-Write-Tools inkl. PII-Redaktionsregeln, `confidence_pct` und HITL-Freigabe-Metadaten.

---

## 3. Modul-Katalog & Build-Ready Blueprints (`modules/`)

Die Modulnummerierung `M01`–`M12` (auf Basis des domänenneutralen Shared Kernels `M00`) folgt strikt der topologischen Abhängigkeitsordnung: Ein Modul `Mi` darf ausschließlich von Modulen `Mj` mit **`j < i`** abhängen. Dadurch ist Zyklusfreiheit mathematisch garantiert und jedes Modul kann isoliert gegen Mocks entwickelt werden.

| ID | Modul (Bounded Context) | Paketpfad (ab Stufe 3) | Prototyp-Einstufung | Build-Ready Blueprint |
|---|---|---|---|---|
| `M00` | **Shared Kernel & Infrastructure Ports** *(internes Fundament)* | `src/backend/shared/` | `Prototyp-Kern (voll)` | Spezifiziert in [Kap. 01 §4](01-systemkontext-und-c4.md#4-shared-kernel--infrastructure-ports-m00) & [Kap. 02](02-datenarchitektur-fact-dim-layer.md) |
| `M01` | **Projects, Mandants & User Manager** | `src/backend/modules/m01_projects_auth/` | `Prototyp-Kern (voll)` *(In-App-Feed: `Klick-Dummy / Stub-Mock`; Billing: `Später`)* | [M01-projects-mandants-users.md](modules/M01-projects-mandants-users.md) |
| `M02` | **Requirements & Master-Data Management** | `src/backend/modules/m02_requirements_masterdata/` | `Prototyp-Kern (voll)` *(`.cset`-Tab: `Klick-Dummy / Stub-Mock`)* | [M02-requirements-masterdata.md](modules/M02-requirements-masterdata.md) |
| `M03` | **Ingestion, Health-Check & Mesh-Builder** | `src/backend/modules/m03_ingestion/` + `src/worker/occt_ingestion/` | `Prototyp-Kern (voll)` | [M03-ingestion-health-mesh.md](modules/M03-ingestion-health-mesh.md) |
| `M04` | **Rule-based Mapping & Independent Validator** | `src/backend/modules/m04_mapping/` | `Prototyp-Kern (voll)` | [M04-mapping-and-validator.md](modules/M04-mapping-and-validator.md) |
| `M05` | **Rule-based Modification (Kernmodul 1)** | `src/backend/modules/m05_modification/` + `src/worker/occt_modification/` | Stufe 1 & 4: `Prototyp-Kern (voll)` · Stufe 2 & 3: `Beispiel-Szenario` | [M05-rule-based-modification.md](modules/M05-rule-based-modification.md) |
| `M06` | **Rule-based Validation (Kernmodul 2)** | `src/backend/modules/m06_validation/` + `src/worker/occt_validation/` | AIA/IDS (`UC-03`): `voll` · `UC-01` & `UC-06`: `Beispiel-Szenario` | [M06-rule-based-validation.md](modules/M06-rule-based-validation.md) |
| `M07` | **ISO-19650 Staging-CDE & Modellverwalter** | `src/backend/modules/m07_staging_cde/` | `Prototyp-Kern (voll)` | [M07-staging-cde-and-orchestrator.md](modules/M07-staging-cde-and-orchestrator.md) |
| `M08` | **Issue Management** | `src/backend/modules/m08_issues/` | `Prototyp-Kern (voll)` *(CAD-Select-Payload: `Klick-Dummy / Stub-Mock`)* | [M08-issue-management.md](modules/M08-issue-management.md) |
| `M09` | **Analytics, Delta & Exporter** | `src/backend/modules/m09_analytics_export/` | `UC-02`/`UC-05`/Delta/Reports: `voll` · `UC-04`: `Beispiel-Szenario` · GAEB: `Klick-Dummy / Stub-Mock` | [M09-analytics-delta-exporter.md](modules/M09-analytics-delta-exporter.md) |
| `M10` | **OpenCDE Connector (& CI-Test-Stub)** | `src/backend/modules/m10_opencde/` + `tests/stubs/opencde_stub/` | `Prototyp-Kern (Beispiel-Szenario)` | [M10-opencde-connector.md](modules/M10-opencde-connector.md) |
| `M11` | **In-Process-MCP & Anbieterneutrales LLM-Gateway** | `src/backend/modules/m11_mcp_llm/` | `Prototyp-Kern (voll)` *(Externe MCP-Clients: `Später`)* | [M11-in-process-mcp-llm-gateway.md](modules/M11-in-process-mcp-llm-gateway.md) |
| `M12` | **Web-Frontend & Split-Screen Workspace** | `src/frontend/` | `Prototyp-Kern (voll)` *(Node-Editor: `Beispiel-Szenario`; 4 Dummies: `Klick-Dummy / Stub-Mock`)* | [M12-web-frontend-workspace.md](modules/M12-web-frontend-workspace.md) |

---

## 4. Schnell-Einstieg nach Arbeitsrolle

- **Neue Backend-/Polars-Entwicklung starten:** Lies [01-systemkontext-und-c4.md](01-systemkontext-und-c4.md) → [02-datenarchitektur-fact-dim-layer.md](02-datenarchitektur-fact-dim-layer.md) → deinen Modul-Blueprint unter `modules/M0x-...md` → prüfe DTOs gegen [openapi.yaml](contracts/openapi.yaml) und [rule-ir.schema.json](contracts/rule-ir.schema.json).
- **Geometrie-/OCCT-Worker entwickeln (`M03`, `M05`, `M06`, `M09` MVD):** Lies [03-laufzeit-pipelines-und-geometrie.md](03-laufzeit-pipelines-und-geometrie.md) und [ADR-004](adr/ADR-004-single-geometry-truth-stable-id-zweitvalidierung-delta.md).
- **Frontend & 3D-Split-Screen entwickeln (`M12`):** Lies [M12-web-frontend-workspace.md](modules/M12-web-frontend-workspace.md), [openapi.yaml](contracts/openapi.yaml) und die Server-Mesh-Spezifikation in [03-laufzeit-pipelines-und-geometrie.md](03-laufzeit-pipelines-und-geometrie.md).
- **Integration, Tests & lokaler Stack:** Lies [05-integration-golden-path-und-fahrplan.md](05-integration-golden-path-und-fahrplan.md) und [04-querschnitt-security-ki-mcp-betrieb.md](04-querschnitt-security-ki-mcp-betrieb.md).
