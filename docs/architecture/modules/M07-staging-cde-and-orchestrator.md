# Modul-Blueprint `M07`: ISO-19650 Staging-CDE & Modellverwalter (inkl. Pipeline-Orchestrator)

## 1. Steckbrief & Prototyp-Scope
- **Modul-ID & Paketpfad:** `M07` · `src/backend/modules/m07_staging_cde/`
- **Empfohlener Feature-Branch (Stufe 3):** `feat/m07-staging-cde` (Meilenstein `MS-4`)
- **Prototyp-Einstufung:** `Prototyp-Kern (voll)` (Upload-Annahme & Plancodierungs-Routing, Container-Slots & Revisionen, ISO-19650-Lebenszyklus `WIP -> Shared -> Published -> Archived` strikt getrennt vom inhaltlichen Modellstatus `content_status_code`, 2×2-Quality-Gate inkl. `override_reason`, Einfrieren unveränderlicher `SnapshotManifest`e, Orchestrierung von `Dark Processing` und stufengenauem `Refresh gefiltert`, 1:1-Traceability-Abfrage & SSE-Progress-Stream).
- **Erlaubte DAG-Abhängigkeiten (`j < 7`):** `M00`, `M01` (2×2-Policy, RBAC, Audit), `M02` (Plancodierungs-Parser, gepinnte LOIN-/Regel-/Wörterbuch-Versionen), `M03` (Ingest), `M04` (Mapping), `M05` (Modification), `M06` (Validation). **Null** Abhängigkeiten auf `M08`–`M12` (Benachrichtigung an `M08` erfolgt rein über `EventBusPort.publish(RevisionValidatedEvent)` in `M00`).
- **Explizite Nicht-Ziele:** Enthält keine eigene Geometrie-, Mapping- oder Prüflogik; verschiebt niemals Dateien physisch zwischen Ordnern (Zustandssteuerung rein über Metadaten + `SnapshotManifest`).

---

## 2. Öffentliche Verträge & Schnittstellen (Contracts-First)

### 2.1 HTTP- & SSE-Endpunkte (`contracts/openapi.yaml`)
- `POST /api/v1/projects/{project_id}/uploads` (`Idempotency-Key`, inkl. `save_previous_wip_as_snapshot`)
- `GET /api/v1/projects/{project_id}/slots` (inkl. `has_active_wip_revision`), `GET /api/v1/projects/{project_id}/revisions/{revision_id}`
- `GET /api/v1/projects/{project_id}/revisions/{revision_id}/health-report`
- `GET /api/v1/projects/{project_id}/revisions/{revision_id}/meshes/manifest`
- `GET /api/v1/projects/{project_id}/revisions/{revision_id}/elements/{stable_element_id}/trace`
- `POST /api/v1/projects/{project_id}/revisions/{revision_id}/runs` (`Refresh gefiltert` ab `MAP | MOD | VAL`)
- `GET /api/v1/projects/{project_id}/revisions/{revision_id}/runs/{run_id}/events` (`text/event-stream`)
- `POST /api/v1/projects/{project_id}/revisions/{revision_id}/cde-transition` (`WIP -> Shared -> Published`; `Archived` erfolgt ausschließlich automatisch bei Ablösung einer `Shared`/`Published`-Revision!)
- `GET /api/v1/projects/{project_id}/snapshots`, `POST /api/v1/projects/{project_id}/snapshots` (manueller `WIP_checkpoint`)

### 2.2 Konsumierte & Publizierte Domänen-Events (`M00 EventBusPort`)
- **Abonniert (DAG-konform `7 > 2`, `7 > 4`):** `M02.RuleReleasedEvent`, `M02.LoinMatrixUpdatedEvent` und `M04.MappingProfileReleasedEvent` → triggert automatisch `Refresh gefiltert` ab der betroffenen Stufe (`VAL`, `MOD` oder `MAP`), ohne dass `M02` oder `M04` `M07` importieren müssen!
- **Publiziert:**
  - `RevisionValidatedEvent(tenant_id, project_id, slot_code, revision_id, pipeline_run_id, l3_findings_parquet_key)`
  - `RevisionSharedEvent(tenant_id, project_id, slot_code, revision_id, snapshot_id)`

---

## 3. Interne Komponenten & Paketstruktur
```text
src/backend/modules/m07_staging_cde/
├── api.py                      # FastAPI-Endpunkte & SSE-Stream-Adapter
├── slot_and_naming_router.py   # Plancodierung -> Slot-Auflösung + 2x2-Governance-Gate beim Upload
├── cde_state_machine.py        # ISO-19650-Zustandsautomat (WIP/Shared/Published/Archived) + Auto-Archive
├── quality_gate.py             # Prüft L3-Error-Count gegen 2x2-Profil & erzwingt override_reason + AuditLog
├── snapshot_freezer.py         # Baut, hasht und speichert unveränderliche SnapshotManifeste
├── pipeline_orchestrator.py    # Steuert Dark Processing & Zero-Copy 'Refresh gefiltert' (M03->M04->M05->M06)
├── trace_resolver.py           # Löst 1:1-Traceability (L0->L1->L2 + Regel-Pop-up fuer ::virt::) auf
└── models.py                   # model_container_slots, model_revisions, pipeline_runs, snapshots
```

---

## 4. Datenhoheit & Persistenz-Zugriff
- **Exklusiver Schreibbesitz (PostgreSQL):** `model_container_slots`, `model_revisions`, `pipeline_runs`, `snapshots`.
- **Exklusiver Schreibbesitz (`StoragePort`):** `snapshots/{snapshot_id}/manifest.json` (inkl. gepinntem `pipeline_run_id`, `reference_snapshot_id` und `author_mapping_version_id` für alle `shared_reference`-Modelle; das Schreiben des unveränderlichen Raw-IFC-Blobs delegiert `M07` synchron an `M03.upload_guard`, das den exklusiven Schreibbesitz für `blobs/ifc/*` hält!).
- **Sichtbarkeits-Filter (`Multi-User`, streng nach ISO 19650):** Jede Abfrage auf `model_revisions` und `model_container_slots` verbirgt fremde `cde_state = 'WIP'`-Revisionen anderer Verfasser technisch auf SQL-Query-Ebene **auch vor dem Projektkoordinator** (`WHERE cde_state != 'WIP' OR author_id = ANY(:caller_author_ids)`).

---

## 5. Edge-Cases, Limits & Fehlercodes (`ProblemDetails`)
- **`422 NAMING_CONVENTION_VIOLATION` (nur in `Governance`):** Upload ohne valide Plancodierung liefert strukturierte Segment-Fehler für den Pflicht-Korrektur-Dialog, bevor ein Slot angelegt wird.
- **`409 QUALITY_GATE_BLOCKED`:** Übergang `WIP -> Shared` im `Governance`-Modus mit `l3_blocking_error_count > 0` ohne gesetztes `override_reason` (`minLength: 15`). Wird `override_reason` angegeben, schreibt `M07` verpflichtend einen `QUALITY_GATE_OVERRIDE`-Eintrag ins `AuditLog` (`M01`) und in `SnapshotManifest.quality_gate`.
- **Atomare Auto-Archivierung vs. ungeteilte `WIP`-Ersetzung im selben Slot:** Erreicht Revision `N` den Status `Shared` (bzw. `Published`), wird die bisherige `Shared`- (bzw. `Published`-)Revision desselben `model_container_slots` in derselben PostgreSQL-Transaktion auf `Archived` umgestellt (ohne automatische Löschfrist während der Projektlaufzeit). Lädt ein Autor dagegen einen neuen `WIP`-Stand in einen Slot mit noch ungeteiltem `WIP`-Stand hoch, wandert der verworfene `WIP`-Vorversuch **nicht** ins offizielle `Archived`-Journal, sondern wird auf `is_superseded_wip = true` gesetzt — sofern `save_previous_wip_as_snapshot = true` übergeben wurde, friert `M07` zuvor automatisch einen `WIP_checkpoint`-Snapshot des alten `WIP`-Stands ein.
- **Gleichzeitige Uploads im selben Slot:** `SELECT ... FOR UPDATE` auf `model_container_slots` verhindert Race-Conditions bei `revision_seq`.

---

## 6. Mock-Strategie für isolierte Parallelentwicklung
- `pipeline_orchestrator.py` ruft `M03`–`M06` über deren Python-Protocol-Facades (`IngestDispatcher`, `MappingFacade`, `ModificationFacade`, `ValidationFacade`) auf. In Unit-Tests von `M07` werden deterministische In-Memory-Fakes injiziert, sodass alle CDE-Zyklen, 2×2-Gates, `Refresh gefiltert`-Abkürzungen und `SnapshotManifest`-Inhalte ohne OCCT in `< 1 s` getestet werden.

---

## 7. Konkrete Test- & Abnahmekriterien (DoD)
- [ ] **Trennung Container-Zustand vs. Inhaltlicher Status:** Ein Modell mit Plancodierungs-Status `G` (Genehmigungsplanung) durchläuft sauber `WIP -> Shared -> Published -> Archived`, ohne dass sich `content_status_code = 'G'` verändert.
- [ ] **Multi-User `WIP`-Geheimhaltungstest:** Verfasser `HLS` (`TGA`) ruft `GET /slots` und `GET /revisions` auf und sieht von Verfasser `ARC` ausschließlich dessen `Shared`/`Published`-Stand, niemals dessen aktiven `WIP`-Upload.
- [ ] **Zero-Copy `Refresh gefiltert`-Test:** Bei `start_stage = 'VAL'` verifiziert der Test, dass `M03`, `M04` und `M05` exakt `0×` aufgerufen werden und der neue `pipeline_run_id` die `L1`- und `L2`-Artefakte des Vorgänger-Runs referenziert.
- [ ] **Governance-Override-Audit-Test:** `WIP -> Shared` bei `3` offenen `L3`-Fehlern schlägt ohne Begründung mit `409` fehl und gelingt mit Begründung inklusive Eintrag in `audit_logs` und `manifest.json`.
