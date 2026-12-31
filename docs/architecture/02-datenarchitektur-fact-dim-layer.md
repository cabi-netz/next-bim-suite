# 02 – Kanonische Datenarchitektur (`FACT/DIM`), Layer-Modell & Snapshots

> Dieses Kapitel spezifiziert das verbindliche Daten-, Schichten- und Versionierungsmodell über alle Persistenzspeicher (`StoragePort`, `PostgreSQL` mit RLS, `Parquet + Polars`, `Valkey`), inklusive der finalen `stable_element_id`-Spezifikation, der ISO-19650-CDE-Container-Zustände, der `SnapshotManifest`-Struktur und des ursachengenauen 2-Schritt-Delta-Modells.

---

## 1. Grundprinzip: `FACT / DIM`-Trennung & Durchgängige Mandanten-Isolation

Alle Daten in `next-bim-suite` sind strikt in drei technische Speicherklassen mit identischem Mandanten-Sicherheitsanker (`tenant_id`) aufgeteilt:

| Datenklasse | Technologie | Inhalt & Lebenszyklus | Mandanten-Isolation (Defense-in-Depth) |
|---|---|---|---|
| **1. RAW / BLOB** | `StoragePort` (`LocalVolume` lokal/VPS → `Managed EU-S3` im Ausbau) | Unveränderliche Original-IFCs (`SHA-256`), gechunkte glTF-2.0-Server-Meshes (`L0` & `L2`), serialisierte OCCT-BVH-Bäume, generierte Exporte (`.pdf`, `.xlsx`, `.csv`, `.bcf`, `.ifc`, `.ids`, `.json`) | Kein direkter Client-Pfadzugriff; `StoragePort` erzwingt `tenants/{tenant_id}/projects/{project_id}/...` nach vorheriger PostgreSQL-RLS-Berechtigungsprüfung; im S3-Ausbau separate Prefix-IAM-Policies |
| **2. DIM / AUX / Governance** | `PostgreSQL 16+` | Mandanten, Nutzer, Projekte (2×2-Matrix, KI-Modus, LBO-Parameter), Verfasser, Liefertypen, erweiterbare Plancodierung, LOIN-Erwartungsmatrix, Verfasser-Mapping-Profile, DB-Wörterbuchkatalog, Regelsets (`RuleIR`), Transparenz-Katalog, CDE-Slots & Revisionen, Pipeline-Runs, Snapshots, Issues, OpenCDE-Sync, In-App-Notifications, Audit-Log | Jede fachliche Tabelle führt `tenant_id UUID NOT NULL` mit aktivem `ENABLE ROW LEVEL SECURITY` + `FORCE ROW LEVEL SECURITY` gegen `current_setting('app.current_tenant_id', true)::uuid` |
| **3. FACT / Analytische Modell-Layer** | `Parquet` (hinter `StoragePort`) + `Polars` (Lazy/DAG) | Spaltenorientierte, immutable Modell-Schichten `L0 Raw`, `L0n` (pro `revision_id`) sowie `L1 Mapped`, `L2 Enriched`, `L3 Validated` (pro `pipeline_run_id`) | Liegt unter demselben `tenants/{tenant_id}/projects/{project_id}/...`-Prefix im `StoragePort`; Polars-Scans erhalten ausschließlich über `StoragePort` geöffnete Datei-Handles |
| **4. Ephemeral / Queue** | `Valkey 8` (`BSD-3-Clause`) | Prioritäts-Job-Queues (`occt_ingest`, `occt_geom`, `tabular`), SSE-Fortschritts-Channels, kurzlebige Preview-Caches | Key-Prefixing `t:{tenant_id}:p:{project_id}:...` + Payload-Signaturprüfung gegen `TenantContext` im Worker |

### Kanonisches `StoragePort`-Key-Layout
```text
tenants/{tenant_id}/projects/{project_id}/
├── blobs/ifc/{file_sha256}.ifc                          # Write-once Original-IFC (file_sha256 = Hash der entpackten .ifc)
├── revisions/{revision_id}/                             # Unveränderlich je Datei-Upload (nie bei Refresh neu erzeugt)
│   ├── l0_raw/
│   │   ├── elements_l0.parquet                          # Original-Entitäten, Original-Einheiten, Original-Koordinaten
│   │   ├── properties_l0.parquet                        # Unveränderte Psets / Quantities / Attribute
│   │   ├── relationships_l0.parquet                     # Spatial-, Aggregations-, Öffnungs-, Raumgrenz-Relationen
│   │   └── health_report.json                           # Strukturierter IFC-Model-Health-Report
│   ├── l0n/
│   │   └── elements_l0n.parquet                         # SI-Einheiten (m, m2, m3), Projekt-Matrix T_4x4, BBox-mm, Geom-Signatur
│   └── geom/
│       ├── mesh_manifest.json                           # Chunk-Index + stable_element_id -> glTF-Node/Batch-ID
│       ├── chunks/chunk_{0000..NNNN}.glb                # Server-Viewer-Meshes (Single Geometry Truth)
│       ├── terrain_ifcsite.glb                          # Separiertes IfcSite-Mesh für vertikalen Z-Raycast (UC-06)
│       └── occt_bvh.cache                               # Serialisierter C++-BVH-Index für Clash & Raycast
├── runs/{pipeline_run_id}/                              # Unveränderlich je Pipeline- / Refresh-Lauf
│   ├── l1_mapped/
│   │   ├── elements_l1.parquet                          # Gemappte Zielklassen im internen bSDD/UCM-Namespace
│   │   ├── properties_l1.parquet                        # Gemappte & einheitenkonvertierte Zielmerkmale
│   │   ├── second_validation_findings.parquet           # Befunde des unabhängigen 4-fach-Mapping-Zweitvalidators
│   │   └── classification_report.json                   # Zusammenfassung Abdeckung, Kollisionen & Zweitcheck
│   ├── l2_enriched/
│   │   ├── elements_l2.parquet                          # Virtuelle 3D-Elemente (<slot_id>::virt::<sha256>)
│   │   ├── properties_l2.parquet                        # Berechnete Merkmale (Stufe 1) mit 1:1-Traceability
│   │   ├── contact_surfaces_l2.parquet                  # Wand<->Raum-Kontaktflächen netto (Stufe 3)
│   │   ├── quantity_blocks_l2.parquet                   # Mengenbausteine & volle DIN 277 R/S (Stufe 4)
│   │   └── virtual_meshes/virt_chunk_{0000..NNNN}.glb   # Server-Meshes der virtuellen Stufe-2-Elemente
│   └── l3_validated/
│       ├── findings_l3.parquet                          # Einzelbefunde (LOIN, IDS, Semantik, 5 LBO, Clash)
│       └── clash_zones_l3.parquet                       # Räumlich gruppierte Durchbruchszonen (UC-01)
├── snapshots/{snapshot_id}/
│   └── manifest.json                                    # Eingefrorenes SnapshotManifest (SHA-256-gesichert)
└── exports/{export_id}/
    └── {artifact_filename}                              # Typst-PDF, Excel, CSV, BCF, MVD-IFC, IDS, JSON
```

> **Warum `revisions/{revision_id}/` strikt von `runs/{pipeline_run_id}/` getrennt ist:**  
> `L0 Raw`, `L0n` und die Server-Meshes hängen ausschließlich von der hochgeladenen IFC-Datei (`revision_id`) ab. Ändert ein Koordinator später ein Mapping, eine LOIN-Anforderung oder eine Prüfregel (`Refresh gefiltert`), wird **nur** ein neuer `pipeline_run_id` angelegt, der `L0/L0n` lesend wiederverwendet — und falls sich z. B. nur eine Prüfregel geändert hat, referenziert der neue Run sogar die unveränderten `l1_mapped`- und `l2_enriched`-Pfade des Vorgänger-Runs (Zero-Copy-Reuse). Gleichzeitig behalten eingefrorene `Snapshots` dauerhaft ihren gepinnten `pipeline_run_id`.

---

## 2. Relationales Governance- & Stammdatenmodell (`PostgreSQL DIM/AUX`)

### 2.1 Entity-Relationship-Übersicht

```mermaid
erDiagram
    TENANTS ||--o{ PROJECTS : owns
    TENANTS ||--o{ USERS : employs
    TENANTS ||--o{ TENANT_PROJECT_SETTINGS : configures
    TENANTS ||--o{ DATA_DICTIONARIES : scopes
    TENANTS ||--o{ AUTHOR_MAPPING_PROFILES : owns
    USE_CASE_CATALOG ||--o{ PROJECT_ACTIVE_USE_CASES : defines
    PROJECTS ||--o{ PROJECT_ACTIVE_USE_CASES : enables
    PROJECTS ||--o{ AUTHORS_DISCIPLINES : defines
    PROJECTS ||--o{ NAMING_CONVENTIONS : configures
    PROJECTS ||--o{ MILESTONES : schedules
    PROJECTS ||--o{ RULESETS : manages
    PROJECTS ||--o{ MODEL_CONTAINER_SLOTS : hosts
    PROJECTS ||--o{ ISSUES : tracks

    AUTHORS_DISCIPLINES ||--o{ DELIVERY_TYPES : delivers
    AUTHOR_MAPPING_PROFILES ||--o{ AUTHORS_DISCIPLINES : assigned_to
    AUTHOR_MAPPING_PROFILES ||--o{ AUTHOR_MAPPING_VERSIONS : versions

    DELIVERY_TYPES ||--o{ LOIN_EXPECTATION_ENTRIES : specifies
    MILESTONES ||--o{ LOIN_EXPECTATION_ENTRIES : gates
    LOIN_EXPECTATION_ENTRIES }o--|| RULES : auto_generates

    RULESETS ||--o{ RULES : contains
    RULES }o--o| TRANSPARENCY_CATALOG_ENTRIES : references

    MODEL_CONTAINER_SLOTS }o--|| AUTHORS_DISCIPLINES : assigned_to
    MODEL_CONTAINER_SLOTS }o--|| DELIVERY_TYPES : typed_as
    MODEL_CONTAINER_SLOTS ||--o{ MODEL_REVISIONS : versions
    MODEL_REVISIONS ||--o{ PIPELINE_RUNS : executes
    MODEL_REVISIONS ||--o{ SNAPSHOTS : freezes
    PIPELINE_RUNS ||--o{ SNAPSHOTS : backs

    ISSUES ||--o{ ISSUE_FINDING_LINKS : bundles_N_to_1
    ISSUES ||--o{ ISSUE_COMMENTS : logs
```

### 2.2 Verbindliche PostgreSQL-Kernentitäten & Invarianten

Alle fachlichen Primärschlüssel nutzen zeitlich sortierbare **`UUIDv7`** (`id UUID PRIMARY KEY`), alle Zeitstempel `TIMESTAMPTZ NOT NULL DEFAULT now()`.

#### A. Mandanten, Nutzer, Einstellungen, Use-Cases & Projektsteuerung (`M01`)
- **`tenants`**: `id`, `slug` (unique), `display_name`, `storage_quota_bytes`, `is_active`, `allowed_ai_policy_modes TEXT[] NOT NULL DEFAULT ARRAY['no_ai']` *(vom `system_admin` rechtlich freigegebene KI-Modi, z. B. nach AVV-Abschluss)*. **Revisionssicherheits-Invariante:** Es existiert **keine** automatische Ablauffrist für `Archived`-Revisionen oder `Snapshots` während ein Projekt existiert (dauerhafte Aufbewahrung über mehrjährige Bau- und Gewährleistungsphasen; Löschung ausschließlich bei expliziter Projekt-Löschung).
- **`users`** & **`tenant_memberships`**: `user_id`, `tenant_id`, `email`, `password_hash` (Argon2id), `roles TEXT[]` aus dem verbindlichen RBAC-Vokabular:
  - `system_admin` *(System-/Stammdaten-Admin)*
  - `model_author` *(Modellautor / Verfasser)*
  - `project_coordinator` *(Entwurfsverfasser / Projektkoordinator)*
  - `issue_reviewer` *(Issue-Autor / Gesamtkoordinator / 3. Instanz)*
- **`subscriptions`** *(vorbereitetes Schema für `Später`)*: `id`, `tenant_id`, `plan_code` (`prototype_default`), `seat_limit`, `valid_until`.
- **`tenant_project_settings`** *(DIM-Entität `Settings`)*: `id`, `tenant_id`, `project_id UUID NULL` (`NULL` = Mandanten-Default), `default_mapping_coverage_gate_pct NUMERIC(5,2) NOT NULL DEFAULT 95.0`, `settings_json JSONB NOT NULL DEFAULT '{}'`.
- **`use_case_catalog`** & **`project_active_use_cases`** *(DIM-Entität `Use cases`)*: Systemweiter Katalog aller Anwendungsfälle (`UC-01`..`UC-25` mit Priorität und `prototype_scope`) sowie Zuordnung der im jeweiligen Projekt aktiven Use Cases (`tenant_id`, `project_id`, `use_case_code`).
- **`projects`**:
  - `id`, `tenant_id`, `project_code`, `name`
  - **2×2-Steuerungsachse 1:** `collaboration_mode TEXT CHECK (collaboration_mode IN ('single_user', 'multi_user'))` (Default beim 5-Sek.-Einstieg: `'single_user'`)
  - **2×2-Steuerungsachse 2:** `governance_mode TEXT CHECK (governance_mode IN ('quickstart', 'governance'))` (Default beim 5-Sek.-Einstieg: `'quickstart'`)
  - **KI-Policy-Modus:** `ai_policy_mode TEXT CHECK (ai_policy_mode IN ('no_ai', 'eu_cloud_avv', 'local_llm'))` (Default: `'no_ai'`, `ASM-11`; durch `project_coordinator` oder `system_admin` wählbar, muss Teilmenge von `tenants.allowed_ai_policy_modes` sein!)
  - `llm_provider_profile TEXT NULL` (z. B. `'gemini_vertex_eu'`, `'claude_eu'`, `'azure_openai_eu'`, `'mistral_eu'`, `'local_vllm'`)
  - **Fach- & LBO-Pflichtparameter:** `federal_state TEXT NULL` (z. B. `'DE-SN'`, `'DE-BY'`, `'MBO'`), `building_class TEXT NULL` (`'GK1'..'GK5'`, `'Sonderbau'`), `max_building_height_m NUMERIC(8,3) NULL`, `reference_elevation_m NUMERIC(9,3) NULL`, `site_boundary_geojson JSONB NULL`, `project_crs_transform_json JSONB NOT NULL` (Einheitsmatrix als Default).

#### B. Anforderungsmanagement (4 Kernbestandteile), Wörterbuch & Regeln (`M02`)
1. **`authors_disciplines`** *(Bestandteil 1: Verfasser/Disziplinen)*:
   - `id`, `tenant_id`, `project_id`, `author_code` (z. B. `'ARC'`, `'TWP'`, `'HLS'`, `'ELT'`, `'BRS'`, `'FRL'`), `display_name`, `discipline_template`, `active_mapping_profile_id UUID NULL` (FK auf `author_mapping_profiles`).
2. **`delivery_types`** *(Bestandteil 2: Liefertypen/Modellarten je Verfasser)*:
   - `id`, `tenant_id`, `project_id`, `author_id`, `delivery_code` (z. B. `'FM-ARC'`, `'RM-DIN277'`, `'FM-TWP'`, `'FM-TGA'`, `'DM-SLD'`), `name`, `foreign_element_policy TEXT CHECK (foreign_element_policy IN ('warn', 'error')) DEFAULT 'warn'`.
3. **`naming_conventions`** *(Bestandteil 3: Projektspezifisch erweiterbare Plancodierung)*:
   - `id`, `tenant_id`, `project_id`, `version_number INT`, `is_active BOOLEAN`, `separator CHAR(1) DEFAULT '-'`, `segments_json JSONB NOT NULL`, `minimal_role_map_json JSONB NOT NULL`.
   - **Verbindlicher 7-Rollen-Minimalvertrag (`minimal_role_map_json`):** Jede projektspezifische Plancodierung (egal ob 7 oder 20 Segmente) muss exakt diese 7 Norm-Minimalrollen auf jeweils ein Segment abbilden:
     1. `project_code` (Projekt)
     2. `author_code` (Verfasser / Fach-Disziplin → routet zum `AuthorMappingProfile`!)
     3. `delivery_type_code` (Liefertyp / Planinhalt / Modellart)
     4. `spatial_ref_code` (Gebäude / Baufeld / räumlicher Container-Bezug → bildet zusammen mit `author_code` + `delivery_type_code` den `slot_code`!)
     5. `content_status_code` (**inhaltlicher Modellstatus** / Leistungsphase, z. B. `V` Vorabzug, `E` Entwurf, `G` Genehmigung/Bauantrag, `A` Ausführung — **strikt unabhängig vom CDE-Container-Zustand!**)
     6. `revision_index` (Index, z. B. `00`, `01`, `a`, `b`)
     7. `file_extension` (`ifc` / `ifczip`)
   - **Mitgelieferte 15-teilige Praxis-Vorlage (Preset `PRAXIS_15`):** `ProjektID` (`project_code`) · `Projektbezeichnung` · `Baufeld` · `Gebäude/Haus` (`spatial_ref_code`) · `Fach-Disziplin / Verfasser` (`author_code`) · `Leistungsphase` · `Planinhalt` (`delivery_type_code`) · `Planart` · `Ansicht / Ebene` · `GeschossArt` · `PlanNr` · `Freitext` · `Index` (`revision_index`) · `Status` (`content_status_code`) · `Dateiformat` (`file_extension`).
4. **`loin_expectation_entries`** *(Bestandteil 4: Mehrdimensionale LOIN-Erwartungsmatrix)*:
   - `id`, `tenant_id`, `project_id`, `matrix_version INT`, `delivery_type_id`, `milestone_id UUID NULL`, `use_case_code TEXT` (`'UC-01'..'UC-06'`), `target_class_key TEXT` (FK in `dictionary_entries`), `presence_policy TEXT CHECK (presence_policy IN ('required_at_least_one', 'allowed_optional', 'forbidden_foreign'))`, `required_properties_json JSONB` (Liste aus `property_key`, `must_be_non_empty`, `allowed_values`, `min/max`), `auto_generated_rule_id UUID NULL`.
   - Jede Freigabe einer `matrix_version` kompiliert deterministisch entsprechende Prüfregeln (`source_kind = 'loin_auto'`) in die gemeinsame Regel-Liste (`rules`).
5. **`data_dictionaries`** & **`dictionary_entries`** *(Zentraler DB-Wörterbuchkatalog)*:
   - `data_dictionaries`: `id`, `tenant_id UUID NULL` (`NULL` = schreibgeschützter, vorinstallierter Offline-Systembestand `bSDD/UCM Core Base v1`), `catalog_code`, `version_tag`, `sync_source` (`'system_preinstalled' | 'bsdd_online_sync' | 'ucm_online_sync' | 'tenant_extension'`), `synced_at`, `content_sha256`.
   - `dictionary_entries`: `id`, `dictionary_id`, `entry_type` (`'class' | 'property' | 'enum_value'`), `canonical_key` (z. B. `'bimcore.class.Wall'`, `'bimcore.prop.ThermalTransmittance'`), `bsdd_uri TEXT NULL`, `label_de`, `data_type` (`'string' | 'boolean' | 'integer' | 'float' | 'enum'`), `si_unit TEXT NULL`, `plausible_min DOUBLE PRECISION NULL`, `plausible_max DOUBLE PRECISION NULL`, `allowed_enum_json JSONB NULL`, `geom_signature_profile_json JSONB NULL` (erwartete Orientierungs-/BBox-/Manifold-Kriterien für den Mapping-Zweitvalidator!).
6. **`rulesets`** & **`rules`** *(Gemeinsame Regel-Übersichtsliste & Einheitliche JSON-Regel-IR)*:
   - `rules`: `id`, `tenant_id UUID NULL` (`NULL` = schreibgeschütztes System-Regelpaket, z. B. `SYS-DIN277-2021`, `SYS-LBO-SAMPLE-5`), `project_id UUID NULL`, `ruleset_id`, `rule_code`, `version_number INT`, `title`, `rule_stage` (`'enrichment_s1' | 'enrichment_s2' | 'enrichment_s3' | 'enrichment_s4' | 'validation' | 'mvd_filter'`), `source_kind` (`'loin_auto' | 'form_wizard' | 'node_editor' | 'ai_wizard' | 'ids_import' | 'json_import' | 'excel_import' | 'system_preset'`), `editor_mode TEXT CHECK (editor_mode IN ('simple', 'node_based'))`, `lifecycle_state TEXT CHECK (lifecycle_state IN ('draft', 'preview_verified', 'released', 'archived'))`, `execution_priority INT DEFAULT 100`, `rule_ir_json JSONB NOT NULL` (validiert gegen `contracts/rule-ir.schema.json`), `rule_ir_sha256 CHAR(64) NOT NULL`, `preview_receipt_json JSONB NULL`, `transparency_entry_id UUID NULL`.
   - **Alleinige Persistenzquelle für Mapping-Regeln (Kein Split-Brain):** Regeln mit `RuleIR.rule_stage = 'mapping'` nutzen zwar exakt dasselbe `RuleIR`-JSON-Schema, werden in PostgreSQL aber **ausschließlich** im mandantenweiten Verfasser-Mapping-Profil (`author_mapping_versions.mapping_rules_ir_json`, Abschnitt C) gespeichert und in der gemeinsamen Regel-Übersichtsliste schreibgeschützt eingeblendet.
   - **Übernahme von System-Regelpaketen (`adopt-system`):** Wird ein System-Regelpaket (`tenant_id IS NULL`) als bearbeitbare Projektkopie übernommen, starten die unveränderten Kopien direkt mit `lifecycle_state = 'released'` (erben die System-Verifikation); erst bei einer inhaltlichen Änderung durch den Nutzer wechselt die betroffene Regel automatisch auf `'draft'` und unterliegt der Preview-Pflicht.
   - **DB-Trigger-Invariante 1 (Einbahnstraße `simple -> node_based`):** Ein `BEFORE UPDATE`-Trigger auf `rules` weist jedes Update mit `OLD.editor_mode = 'node_based' AND NEW.editor_mode = 'simple'` hart mit SQLSTATE `23514` (`EDITOR_MODE_DOWNGRADE_FORBIDDEN`) zurück.
   - **DB-Trigger-Invariante 2 (Pflicht-Preview vor `Release`):** Übergang auf `lifecycle_state = 'released'` erfordert `preview_receipt_json IS NOT NULL` mit `(preview_receipt_json->>'rule_ir_sha256') = NEW.rule_ir_sha256` (Ausnahme nur für unveränderte `source_kind = 'system_preset'`-Vorlagen bzw. deren initiale 1:1-Projektkopie).

#### C. Verfasser-Mapping-Profile (`M04`)
- **`author_mapping_profiles`** & **`author_mapping_versions`**:
  - Mandantenweit (`tenant_id`) definiert und projektübergreifend wiederverwendbar; die Projekt-Verknüpfung erfolgt ausschließlich über `authors_disciplines.active_mapping_profile_id` (kein zirkuläres `author_id`-Feld auf der Profil-Tabelle!): `id`, `tenant_id`, `author_discipline_key`, `office_standard_name` (z. B. `'Büro Beispiel Architektur Standard v2'`), `version_number INT`, `status` (`'draft' | 'released' | 'archived'`), `verification_state` (`'preview_verified' | 'pending_first_upload_check'`), `dictionary_id UUID NOT NULL`, `mapping_rules_ir_json JSONB NOT NULL` (Array von `RuleIR`-Objekten mit `rule_stage = 'mapping'`), `preview_receipt_json JSONB NULL`, `profile_sha256 CHAR(64)`.
  - **Kontextabhängige 3D-Preview-Pflicht:** Liegt für das Profil bzw. den zugeordneten Verfasser bereits mindestens eine Modell-Revision vor, erfordert `status = 'released'` zwingend ein valides `PreviewReceipt` aus `POST .../mapping-preview` (`verification_state = 'preview_verified'`). Lediglich bei der Vorab-Einrichtung in **Prozess 0** (vor dem ersten Modell-Upload) darf ein Profil mit `verification_state = 'pending_first_upload_check'` hinterlegt werden und wird beim ersten Upload automatisch im Klassifizierungs-Report geprüft.

#### D. ISO-19650-CDE-Container, Pipeline-Runs & Snapshots (`M07`)
> **Verbindliches Slot-Begriffsglossar:**
> - **`slot_uuid`** (`UUID`): Technischer Primärschlüssel von `model_container_slots.id` für relationale Foreign Keys in PostgreSQL.
> - **`slot_code` ≡ `<slot_id>` ≡ `container_slot_id`** (`TEXT`, z. B. `'arc-h1-fmarc'`): Unveränderlicher fachlicher Slot-Schlüssel. Er bildet das Präfix `<slot_id>::...` in jeder `stable_element_id` und heißt im `SnapshotManifest` `container_slot_id`.

- **`model_container_slots`**:
  - Repräsentiert den logischen Lieferplatz eines Modells über alle Revisionen hinweg: `id` (`slot_uuid`), `tenant_id`, `project_id`, `slot_code` (immutable `<slot_id>`), `author_id`, `delivery_type_id`, `spatial_ref_code`, `current_wip_revision_id UUID NULL`, `current_shared_revision_id UUID NULL`, `current_published_revision_id UUID NULL`.
- **`model_revisions`**:
  - `id`, `tenant_id`, `project_id`, `slot_uuid` (FK `model_container_slots.id`), `slot_code`, `revision_seq INT` (`1, 2, 3...`), `original_filename`, `file_sha256 CHAR(64)` (**immer SHA-256 der entpackten `.ifc`-Datei**), `upload_archive_sha256 CHAR(64) NULL` (zusätzlicher Container-Hash bei `.ifczip`-Upload), `file_size_bytes BIGINT`, `ifc_schema` (`'IFC2X3' | 'IFC4'`),
  - **ISO-19650-Container-Zustand:** `cde_state TEXT NOT NULL CHECK (cde_state IN ('WIP', 'Shared', 'Published', 'Archived')) DEFAULT 'WIP'`, ergänzt um `is_superseded_wip BOOLEAN NOT NULL DEFAULT false` für verworfene, nie geteilte `WIP`-Vorversuche,
  - **Inhaltlicher Modellstatus (strikt getrennt!):** `content_status_code TEXT NOT NULL` (z. B. `'E'` Entwurf, `'G'` Bauantrag, `'V'` Vorabzug; im Schnellstart ohne erkannte Plancodierung `'UNSPECIFIED'`),
  - `plan_revision_index TEXT NULL`, `naming_parse_result_json JSONB`, `health_summary_status` (`'ok' | 'warnings' | 'errors_recoverable' | 'failed_fatal'`), `active_pipeline_run_id UUID NULL`, `uploaded_by`, `uploaded_at`.

```mermaid
stateDiagram-v2
    [*] --> WIP : IFC-Upload (startet immer in WIP; Dark Processing L0->L3)
    WIP --> WIP : Regel-/Mapping-Update ("Refresh gefiltert") oder manueller WIP-Zwischen-Snapshot
    WIP --> SupersededWIP : Neuer WIP-Upload im selben Slot ersetzt nie geteilten WIP-Stand (optional vorher WIP_checkpoint-Snapshot per Upload-Checkbox!)
    WIP --> Shared : Autoren-Freigabe ohne Neu-Upload (Quality Gate erfüllt ODER auditierter Override)
    Shared --> Published : Meilenstein-Abnahme durch Projektkoordinator (Single-User: 1-Klick-Durchreichung)
    Shared --> Archived : Neue Revision im selben Slot erreicht "Shared" (Auto-Historisierung)
    Published --> Archived : Neue Revision im selben Slot erreicht "Published" (Auto-Historisierung)
    SupersededWIP --> [*]
    Archived --> [*]
```

> **Reinhaltung des offiziellen ISO-19650-`Archived`-Journals:** Ins offizielle `Archived`-Journal gelangen **ausschließlich** abgelöste `Shared`- und `Published`-Freigabestände. Existiert beim Hochladen einer neuen `WIP`-Datei im selben Slot bereits ein ungeteilter `WIP`-Stand (`has_active_wip_revision = true`), bietet der Upload-Dialog die Option **„Vorherigen WIP-Stand als Zwischen-Snapshot sichern“** (`save_previous_wip_as_snapshot`, sonst im UI ausgegraut) an.

#### E. `SnapshotManifest` (Verbindliche Struktur für `snapshots.manifest_json`)
Jeder Übergang nach `Shared` oder `Published`, jede automatische Archivierung sowie jeder `WIP_checkpoint`-Zwischen-Snapshot friert ein unveränderliches `SnapshotManifest` ein (inkl. gepinntem `pipeline_run_id` und Mapping-Stand aller `shared_reference`-Modelle für 100 % reproduzierbare `L1`-Clash-Selektoren):

```json
{
  "manifest_schema_version": "1.0.0",
  "snapshot_id": "019416a0-7c10-7000-8000-000000000101",
  "tenant_id": "01941690-0000-7000-8000-000000000001",
  "project_id": "01941695-0000-7000-8000-000000000010",
  "container_slot_id": "arc-h1-fmarc",
  "revision_id": "0194169f-1100-7000-8000-000000000055",
  "pipeline_run_id": "0194169f-9900-7000-8000-000000000088",
  "cde_state": "Shared",
  "content_status_code": "E",
  "milestone_id": "01941696-2200-7000-8000-000000000020",
  "models": [
    {
      "role": "primary",
      "container_slot_id": "arc-h1-fmarc",
      "revision_id": "0194169f-1100-7000-8000-000000000055",
      "pipeline_run_id": "0194169f-9900-7000-8000-000000000088",
      "file_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
      "author_mapping_version_id": "01941698-0001-7000-8000-000000000031",
      "author_mapping_sha256": "4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a"
    },
    {
      "role": "shared_reference",
      "container_slot_id": "hls-h1-fmtga",
      "reference_snapshot_id": "0194169e-8800-7000-8000-000000000049",
      "revision_id": "0194169e-0500-7000-8000-000000000042",
      "pipeline_run_id": "0194169e-7700-7000-8000-000000000045",
      "file_sha256": "8f434346648f6b96df89dda901c5176b10a6d83961dd3c1ac88b59b2dc327aa4",
      "author_mapping_version_id": "01941698-0002-7000-8000-000000000039",
      "author_mapping_sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
    }
  ],
  "pinned_governance_versions": {
    "author_mapping_version_id": "01941698-0001-7000-8000-000000000031",
    "author_mapping_sha256": "4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a",
    "loin_matrix_version": 3,
    "data_dictionary_id": "01941691-0000-7000-8000-000000000005",
    "data_dictionary_sha256": "ef2d127de37b942baad06145e54b0c619a1f22327b2ebbcfbec78f5564afe39d",
    "released_rules": [
      {
        "rule_id": "01941699-0010-7000-8000-000000000077",
        "version_number": 2,
        "rule_ir_sha256": "7902699be42c8a8e46fbbb4501726517e86b22c56a189f7625a6da49081b2451"
      }
    ],
    "tolerance_and_rounding_profile": {
      "internal_length_quantum_m": 1e-6,
      "clash_tolerance_mm": 5.0,
      "output_length_decimals": 2,
      "output_area_decimals": 2,
      "output_volume_decimals": 2,
      "rounding_mode": "ROUND_HALF_EVEN"
    }
  },
  "engine_container_digest": "sha256:9c7b1f04a1e2d3c4b5a69788796a5b4c3d2e1f00112233445566778899aabbcc",
  "quality_gate": {
    "l3_blocking_error_count": 0,
    "gate_passed": true,
    "override_used": false,
    "override_reason": null
  },
  "created_by_user_id": "01941692-0000-7000-8000-000000000009",
  "created_at": "2026-12-30T10:15:00Z"
}
```

#### F. PostgreSQL Row-Level-Security (RLS) Standard-Policy
```sql
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
ALTER TABLE projects FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_projects ON projects
    USING (tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid)
    WITH CHECK (tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid);
```
Für Tabellen mit systemweiten schreibgeschützten Vorlagen (`data_dictionaries`, `rules` mit `tenant_id IS NULL`) erlaubt die `SELECT`-Policy zusätzlich `tenant_id IS NULL`, während `INSERT/UPDATE/DELETE` strikt `tenant_id = current_setting('app.current_tenant_id')::uuid` erzwingt.

---

## 3. Finaler `stable_element_id`-Algorithmus (Alle 4 IFC-Praxisfälle)

Um 1:1-Traceability, Multi-Modell-Eindeutigkeit bei kopierten CAD-Dateien und Fehlertoleranz gegenüber realen IFC-Exporten zu garantieren, erzeugt `M03` für jede Entität nach folgendem deterministischen Regelwerk die `stable_element_id` (Details & verworfene Alternativen in [ADR-004](adr/ADR-004-single-geometry-truth-stable-id-zweitvalidierung-delta.md)):

| Fall | Bedingung | Verbindliches Format der `stable_element_id` | Verhalten im Health-Check & Delta |
|---|---|---|---|
| **1. Reguläres `IfcRoot`-Element** | `entity.is_a("IfcRoot")`, `GlobalId` ist syntaktisch nicht leer und kommt in der Datei exakt `1×` vor | `<slot_id>::ifc::<GlobalId>` | `OK`; direkter 1:1-Primärmatch im 2-Schritt-Delta |
| **2. Doppelte `GlobalId` in derselben Datei** *(z. B. fehlerhafter Holzbau-/CAD-Export)* | `entity.is_a("IfcRoot")` und `count_in_file(GlobalId) > 1` (oder leere `GlobalId` → Ersatzschlüssel `__EMPTY__`) | `<slot_id>::ifcdup::<GlobalId>::<sig_hash12>` *(bei 100 % identischem Klon am exakt selben mm-Ort zusätzlich `#1`, `#2`)* | **Kein Import-Abbruch!** Health-Check meldet `DUPLICATE_GLOBAL_ID` (bzw. `EXACT_GEOMETRY_CLONE`) mit Bauteil-Liste. Durch `<sig_hash12>` bleibt die ID auch dann stabil, wenn das CAD beim Re-Export die STEP-Zeilennummern vertauscht! |
| **3a. Nicht-`IfcRoot` im Besitz eines `IfcRoot`-Elements** | z. B. `IfcMaterialLayer`, `IfcPropertySingleValue`, `IfcPhysicalSimpleQuantity` eines Bauteils | `<parent_stable_element_id>::sub::<IfcClass>::<canonical_path_key>` *(z. B. `...::sub::IfcMaterialLayer::Layer[0]`)* | **Niemals STEP-IDs (`#123`)!** Pfad ist relativ zum besitzenden `IfcRoot` deterministisch |
| **3b. Geteilte Nicht-`IfcRoot`-Ressource** | z. B. globales `IfcMaterial`, `IfcClassificationReference`, `IfcSIUnit` ohne Einzel-Owner | `<slot_id>::res::<IfcClass>::<sha256(canonical_natural_key)[:16]>` | Deterministischer Hash aus normalisierten Fachattributen (`Name`, `Identification`, `Category`) |
| **4. Plattformgeneriertes virtuelles `L2`-Element** | Durch Anreicherung Stufe 2 erzeugtes 3D-Objekt (Putzschicht, Sockelleiste, Volumen-Proxy) | `<slot_id>::virt::<sha256(parent_stable_id + "\x1f" + rule_id + "\x1f" + rule_version + "\x1f" + sub_key)>` | Voller 64-stelliger Hex-SHA-256 mit ASCII-Unit-Separator `\x1f`; Klick im 3D-Viewer löst über `properties_l2`/`elements_l2` direkt das Regel-Pop-up (`rule_id`, `rule_version`, `parent_stable_id`) auf |

### Deterministische Signatur `<sig_hash12>` für Fall 2 (Doppelte `GlobalId`)
Für alle kollidierenden `IfcRoot`-Instanzen einer Kollisionsgruppe $G$ wird die Signatur **ohne Verwendung der STEP-Zeilennummer** berechnet (besitzt eine Instanz keine Geometrie `has_geometry = false`, wird für den Geometrie-Block das feste Literal `"NO_GEOM"` eingesetzt):
```text
geom_part = (
    round_mm(l0n_bbox_center_x) + "," + round_mm(l0n_bbox_center_y) + "," + round_mm(l0n_bbox_center_z) + "\x1f" +
    round_mm(l0n_bbox_dx) + "," + round_mm(l0n_bbox_dy) + "," + round_mm(l0n_bbox_dz)
) if has_geometry else "NO_GEOM"

sig_payload = UTF8_NFC(
    ifc_class + "\x1f" +
    spatial_parent_global_id_or_ROOT + "\x1f" +
    trim(Name) + "\x1f" +
    trim(ObjectType) + "\x1f" +
    trim(Tag) + "\x1f" +
    geom_part
)
sig_hash12 = sha256(sig_payload).hexdigest()[0:12]
```
Stimmen bei echten Klonen (`EXACT_GEOMETRY_CLONE`) sogar alle Bestandteile von `sig_payload` überein, erfolgt die deterministische `#1, #2`-Sortierung über den SHA-256-Hash der kanonisch nach `(pset_or_qto_name, property_name, raw_value_str)` sortierten `properties_l0`-Einträge (vollständig identische Zwillingsklone sind fachlich ununterscheidbar und damit symmetrisch).

---

## 4. Analytische FACT-Schichten (`Parquet + Polars` Schemas)

Alle Parquet-Tabellen werden mit `zstd`-Kompression und **kanonischer Sortierung nach `stable_element_id ASC`** geschrieben.

### 4.1 `L0 Raw` (Unveränderte Original-Extraktion) & `L0n` (Transformationssicht)
- **`elements_l0.parquet`** *(strikt unverändert in Original-Einheiten & Original-Koordinaten)*:
  - `stable_element_id: Utf8` (PK), `slot_id: Utf8`, `raw_global_id: Utf8`, `is_duplicate_guid: Boolean`, `entity_category: Enum('ifc_root','owned_sub','shared_res')`, `ifc_schema: Utf8`, `ifc_class: Utf8`, `predefined_type: Utf8`, `name: Utf8`, `object_type: Utf8`, `tag: Utf8`, `spatial_parent_stable_id: Utf8`, `storey_stable_id: Utf8`, `storey_name: Utf8`, `native_length_unit: Utf8`, `native_area_unit: Utf8`, `native_volume_unit: Utf8`, `native_local_origin_xyz: Array(Float64, 3)`, `has_geometry: Boolean`.
- **`properties_l0.parquet`**:
  - `stable_element_id: Utf8`, `pset_or_qto_name: Utf8`, `property_name: Utf8`, `ifc_value_type: Utf8`, `raw_value_str: Utf8`, `raw_value_f64: Float64`, `raw_value_bool: Boolean`, `raw_unit: Utf8`.
- **`relationships_l0.parquet`**:
  - `rel_type: Enum('spatial_containment','aggregates','voids_element','fills_element','space_boundary','assigns_to_group','associates_material','associates_classification')`, `source_stable_id: Utf8`, `target_stable_id: Utf8`, `rel_attr_json: Utf8`.
- **`elements_l0n.parquet`** *(Transformationssicht in SI-Basiseinheiten `m`, `m²`, `m³` & Projekt-Koordinatensystem)*:
  - `stable_element_id: Utf8` (PK), `length_to_m_factor: Float64`, `world_transform_4x4: Array(Float64, 16)`, `bbox_min_m: Array(Float64, 3)`, `bbox_max_m: Array(Float64, 3)`, `obb_extents_sorted_m: Array(Float64, 3)`, `gross_volume_m3: Float64`, `net_volume_m3: Float64`, `gross_surface_area_m2: Float64`, `footprint_area_m2: Float64`, `clear_height_m: Float64`, `axis_verticality: Float64`, `is_closed_manifold: Boolean`, `geom_fingerprint_sha256: Utf8` (für heuristisches Fallback-Delta bei GUID-Wechsel!), `mesh_chunk_id: Int32`, `mesh_batch_id: Int32`.

### 4.2 `L1 Mapped` (Separater interner bSDD/UCM-Namespace + Zweitvalidierung)
- **`elements_l1.parquet`**:
  - `stable_element_id: Utf8` (PK), `target_class_key: Utf8` (z. B. `'bimcore.class.Wall'`), `target_bsdd_uri: Utf8`, `mapping_rule_id: Utf8`, `mapping_profile_version_id: Utf8`, `is_mapped: Boolean`, `second_validator_status: Enum('valid','warning','collision_error','unmapped')`.
- **`properties_l1.parquet`**:
  - `stable_element_id: Utf8`, `target_property_key: Utf8` (z. B. `'bimcore.prop.FireRating'`, `'bimcore.prop.Din277EnclosureType'`), `value_type: Utf8`, `value_str: Utf8`, `value_f64: Float64`, `value_i64: Int64`, `value_bool: Boolean`, `si_unit: Utf8`, `source_trace: Utf8` (z. B. `'Pset_WallCommon.FireRating'`), `mapping_rule_id: Utf8`.
- **`second_validation_findings.parquet`**:
  - `finding_id: Utf8`, `stable_element_id: Utf8`, `check_category: Enum('GEOM_SIGNATURE','VALUE_UNIT_RANGE','COVERAGE_GAP','TARGET_COLLISION')`, `severity: Enum('warning','error')`, `expected_constraint: Utf8`, `actual_observation: Utf8`, `message_de: Utf8`.

### 4.3 `L2 Enriched` (4-Stufen-Anreicherung mit 1:1-Traceability)
- **`elements_l2.parquet`** *(Stufe 2: Virtuelle 3D-Elemente)*:
  - `stable_element_id: Utf8` (`<slot_id>::virt::<sha256>`), `parent_stable_id: Utf8` (**Pflicht-FK auf `L0/L1`!**), `rule_id: Utf8`, `rule_version: Int32`, `virtual_kind: Enum('layer_offset','edge_profile','volume_proxy')`, `target_class_key: Utf8`, `bbox_min_m: Array(Float64, 3)`, `bbox_max_m: Array(Float64, 3)`, `net_area_m2: Float64`, `net_volume_m3: Float64`, `virt_mesh_chunk_id: Int32`, `virt_mesh_batch_id: Int32`.
- **`properties_l2.parquet`** *(Stufe 1: Abgeleitete Merkmale)*:
  - `stable_element_id: Utf8` (kann `::ifc::` oder `::virt::` sein), `parent_stable_id: Utf8`, `target_property_key: Utf8`, `value_str: Utf8`, `value_f64: Float64`, `value_bool: Boolean`, `si_unit: Utf8`, `rule_id: Utf8`, `rule_version: Int32`, `rule_priority: Int32`.
- **`contact_surfaces_l2.parquet`** *(Stufe 3: `IfcSpace <-> IfcWall`)*:
  - `contact_id: Utf8`, `space_stable_id: Utf8`, `wall_stable_id: Utf8`, `gross_contact_area_m2: Float64`, `opening_deduction_area_m2: Float64`, `net_contact_area_m2: Float64`, `subtracted_opening_ids: List(Utf8)`, `rule_id: Utf8`, `rule_version: Int32`.
- **`quantity_blocks_l2.parquet`** *(Stufe 4: Mengenbausteine & volle DIN 277:2021-08)*:
  - `block_row_id: Utf8`, `block_type: Enum('neutral_qto','window_schedule','door_schedule','equipment_schedule','din277_2021')`, `storey_stable_id: Utf8`, `storey_name: Utf8`, `din277_category: Utf8` (`'BGF' | 'KGF' | 'NRF' | 'NUF1'..'NUF7' | 'TF' | 'VF' | null`), `din277_enclosure: Utf8` (`'R' | 'S' | null`), `group_key: Utf8`, `quantity_value: Float64`, `si_unit: Utf8`, `contributing_stable_ids: List(Utf8)`, `rule_id: Utf8`, `rule_version: Int32`.

### 4.4 `L3 Validated` (Prüfbefunde & Clash-Zonen)
- **`findings_l3.parquet`**:
  - `finding_id: Utf8` (`sha256(rule_id + "\x1f" + str(rule_version) + "\x1f" + primary_stable_id + "\x1f" + (secondary_stable_id or "")).hexdigest()[:32]` — einheitlich 32 Hex-Zeichen mit ASCII-Unit-Separator `\x1f`), `rule_id: Utf8`, `rule_version: Int32`, `rule_code: Utf8`, `check_engine: Enum('polars_semantic','polars_loin','ifctester_ids','occt_lbo','occt_clash')`, `severity: Enum('error','warning','info')`, `status: Enum('fail','pass_with_warn')`, `primary_stable_id: Utf8`, `secondary_stable_id: Utf8`, `clash_zone_id: Utf8`, `measured_value: Float64`, `limit_value: Float64`, `comparison_op: Utf8`, `si_unit: Utf8`, `world_focus_xyz_m: Array(Float64, 3)`, `message_de: Utf8`, `transparency_entry_id: Utf8`.
- **`clash_zones_l3.parquet`** *(für N→1-Gruppierung in `UC-01`)*:
  - `clash_zone_id: Utf8`, `slot_a_id: Utf8`, `slot_b_id: Utf8`, `storey_name: Utf8`, `zone_bbox_min_m: Array(Float64, 3)`, `zone_bbox_max_m: Array(Float64, 3)`, `max_penetration_mm: Float64`, `member_finding_ids: List(Utf8)`.

---

## 5. Ursachengenauer 2-Schritt-Delta-Algorithmus (`CAD` vs. `Regel`)

Vergleicht der Nutzer zwei historische Snapshots **Snapshot A** (`[Modell_A, Manifest_A]`) und **Snapshot B** (`[Modell_B, Manifest_B]`), trennt `M09` die Ursachen mathematisch sauber über einen **synthetischen Zwischenstand $S_{B,A} = (\text{Modell}_B, \text{Manifest}_A)$**:

```mermaid
flowchart LR
    SA["Snapshot A: (Modell_A, Regeln_A)"]
    SBA["Synthetischer Zwischenlauf: (Modell_B, Regeln_A)"]
    SB["Snapshot B: (Modell_B, Regeln_B)"]

    SA -->|"1. Delta_CAD = (B, Regeln_A) minus (A, Regeln_A)"| DCAD["Reine Planer-/CAD-Änderung (Geometrie, neue/gelöschte Bauteile, geänderte IFC-Attribute)"]
    SBA -->|"2. Delta_Regel = (B, Regeln_B) minus (B, Regeln_A)"| DREG["Reine Plattform-/Regeländerung (geändertes Mapping, neue Anreicherungsformel, strengerer Grenzwert)"]
    SA -.-> SBA
    SBA -.-> SB
```

### Ausführungs- & Matching-Regeln des 2-Schritt-Deltas
1. **Kausale Definition des Zwischenstands $S_{B,A} = (\text{Models}_B, \text{Governance}_A)$:** `Models_B` umfasst das Primärmodell **und** die in `Manifest_B` gepinnten `Shared`-Referenzmodelle (jeweils auf ihren gepinnten `L1`-Ständen), während `Governance_A` das Verfasser-Mapping-Profil des Primärmodells, Wörterbuch, LOIN-Matrix, freigegebene Regeln und das `tolerance_and_rounding_profile` aus `Manifest_A` festhält. Dadurch landen auch CAD-Änderungen eines Nachbargewerks (z. B. verschobenes TGA-Rohr löst Clash auf) kausal korrekt unter **`Delta_CAD`** (aufgeschlüsselt nach eigenem Slot vs. Referenz-Slot) und verunreinigen niemals **`Delta_Regel`**.
2. **Fast-Path-Optimierung (0 Zusatzkosten bei unverändertem Regel- & Engine-Stand):** Stimmen zwischen `Manifest_A` und `Manifest_B` die Hashes `author_mapping_sha256`, `data_dictionary_sha256`, `loin_matrix_version`, `released_rules[].rule_ir_sha256`, das gesamte `tolerance_and_rounding_profile` **sowie** `engine_container_digest` überein, gilt $S_{B,A} \equiv S_B$. Dann ist $\Delta_{\text{Regel}} = \emptyset$ und $\Delta_{\text{CAD}} = S_B - S_A$ wird sofort per Polars-Join in `< 1 s` berechnet. Hat sich zwischen A und B der `engine_container_digest` geändert (Plattform-Upgrade), wird der Fast-Path deaktiviert und im Ergebnis transparent `engine_digest_changed = true` ausgewiesen.
3. **Synthetischer Zwischenlauf bei geänderten Regeln/Toleranzen:** Haben sich Mappings, Regeln oder Toleranzen geändert, startet `M09` einen schreibgeschützten `delta_synthetic`-Run (`M04 -> M05 -> M06`) auf den bereits vorhandenen `L0/L0n`-Parquet-Dateien von `Models_B` (kein erneutes IFC-Parsing!) mit `Governance_A`.
4. **Zweistufiges Element-Matching (`stable_element_id` + Heuristik-Fallback):**
   - *Stufe A (Exakt):* Inner/Full-Outer-Join über `stable_element_id` (`match_confidence = 'exact_stable_id'`).
   - *Stufe B (Optionaler Fallback bei im Health-Check gemeldeter `GlobalId`-Instabilität nach CAD-Re-Export):* Nur für ungematchte `deleted`-Elemente aus A und `added`-Elemente aus B derselben `ifc_class` im selben Geschoss mit BBox-Zentrumsdistanz $\le 50\,\text{mm}$ und Volumenabweichung $\le 1\,\%$ (`geom_fingerprint_sha256`-Nähe) wird eine Zuordnung mit Pflichtkennzeichnung **`match_confidence = 'heuristic_geometry_fingerprint'`** (*„heuristisch zugeordnet“*) vorgeschlagen — niemals stillschweigend mit exakten Matches vermischt.
