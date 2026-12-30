# Modul-Blueprint `M03`: Ingestion, Health-Check & Mesh-Builder

## 1. Steckbrief & Prototyp-Scope
- **Modul-ID & Paketpfad:** `M03` · `src/backend/modules/m03_ingestion/` + `src/worker/occt_ingestion/`
- **Empfohlener Feature-Branch (Stufe 3):** `feat/m03-occt-ingestion` (Meilenstein `MS-1`)
- **Prototyp-Einstufung:** `Prototyp-Kern (voll)` (IFC2x3/IFC4/ `.ifczip`-Härtung, finaler `stable_element_id`-Algorithmus inkl. Duplikat-GUID-Disambiguierung & Nicht-`IfcRoot`, Model-Health-Check, unveränderliches `L0 Raw`, Transformationssicht `L0n` inkl. Geometrie-Signatur-Invarianten, C++-BVH-Cache, gechunkte `glTF 2.0` Server-Viewer-Meshes & separates `IfcSite`-Terrain-Mesh).
- **Erlaubte DAG-Abhängigkeiten (`j < 3`):** `M00` (`Shared Kernel`: `StoragePort`, `QueuePort`, `DeterministicMath`), `M01` (`ProjectPolicySnapshot` für `project_crs_transform` & Limits). **Null** Abhängigkeiten auf `M02` oder `M04`–`M12`.
- **Explizite Nicht-Ziele:** Verändert niemals den hochgeladenen `L0`-IFC-Blob; führt kein fachliches Bürostandard-Mapping (`M04`) und keine AIA-Prüfung (`M06`) durch.

---

## 2. Öffentliche Verträge & Schnittstellen (Contracts-First)

### 2.1 Asynchroner Worker-Job-Vertrag (`IngestJobPayload` -> `IngestResultDTO`)
```python
class IngestJobPayload(BaseModel):
    tenant_id: UUID
    project_id: UUID
    revision_id: UUID
    slot_code: str                          # Verbindliches <slot_id>-Praefix fuer stable_element_id
    raw_ifc_blob_key: str
    expected_file_sha256: str
    previous_revision_id: UUID | None       # Fuer GLOBAL_ID_CHURN_DETECTED Vergleich
    project_crs_transform_4x4: list[float]  # 16 Floats (Default: Einheitsmatrix + lokaler Offset)

class IngestResultDTO(BaseModel):
    revision_id: UUID
    ifc_schema: Literal["IFC2X3", "IFC4"]
    element_count_ifc_root: int
    health_summary_status: Literal["ok", "warnings", "errors_recoverable", "failed_fatal"]
    health_codes: list[str]
    l0_prefix: str
    l0n_parquet_key: str
    mesh_manifest_key: str
    has_ifcsite_terrain_mesh: bool
```

### 2.2 Determinismus- & Idempotenz-Regeln
- Ein erneuter Aufruf von `IngestJobPayload` für dieselbe `(revision_id, expected_file_sha256, slot_code)` überschreibt `revisions/{revision_id}/...` atomar mit exakt identischen Parquet-Zeilen (`stable_element_id ASC`), identischen Geometrie-Fingerprints und identischen `.glb`-Batch-Tabellen.
- OCCT-Tessellierung läuft mit fester linearer Deflektion `0.005 m` (`5 mm`) und Winkeldeflektion `0.5 rad`; Multi-Thread-Geometrie-Iteration sammelt Ergebnisse und sortiert sie vor Chunk-Zuweisung strikt nach `stable_element_id ASC`!

---

## 3. Interne Komponenten & Paketstruktur
```text
src/backend/modules/m03_ingestion/
├── contracts.py            # IngestJobPayload, IngestResultDTO, HealthReportSchema
├── upload_guard.py         # Exklusiver Raw-Blob-Schreiber: Streaming file_sha256 (entpackte .ifc) + upload_archive_sha256, Größengrenze (350 MiB) & .ifczip-Bomb-Schutz (Ratio <= 15:1)
└── dispatcher.py           # Valkey-Dispatch an Queue 'occt_ingest'

src/worker/occt_ingestion/
├── runner.py               # Prozess-Isolation, Profil-Cgroup-Memory + Swapfile-Support (kein RLIMIT_AS!), 90s Bauteil-Watchdog
├── stable_id_builder.py    # Finaler Algorithmus fuer ::ifc::, ::ifcdup:: (inkl. NO_GEOM & Klon-Sortierung), ::sub::, ::res:: (ADR-004)
├── health_analyzer.py      # Prüft alle 8 Health-Check-Codes (inkl. EXACT_GEOMETRY_CLONE & GLOBAL_ID_CHURN_DETECTED)
├── l0_extractor.py         # Schreibt elements_l0, properties_l0, relationships_l0 (unverändert!)
├── l0n_normalizer.py       # SI-Faktoren, Projekt-Matrix, OBB, Vertikalität, Manifold, Fingerprint
└── gltf_bvh_builder.py     # Streamt chunk_*.glb geschossweise auf Disk (schont 16-GB-RAM), terrain_ifcsite.glb, mesh_manifest.json & occt_bvh.cache
```

---

## 4. Datenhoheit & Persistenz-Zugriff
- **Exklusiver Schreibbesitz (`StoragePort`):** Alles unter `tenants/{t}/projects/{p}/blobs/ifc/{sha256}.ifc` sowie `tenants/{t}/projects/{p}/revisions/{revision_id}/` (`l0_raw/*`, `l0n/*`, `geom/*`).
- **Lesend:** Optional `elements_l0.parquet` der `previous_revision_id` desselben Slots zur Erkennung von `GLOBAL_ID_CHURN_DETECTED`.

---

## 5. Edge-Cases, Limits & Fehlercodes (`ProblemDetails`)
- **Doppelte `GlobalId` in einer Datei (z. B. `cadwork`):** `stable_id_builder` zählt vorab alle `GlobalId`s; Kollisionen erhalten `<slot_code>::ifcdup::<GlobalId>::<sig_hash12>` (Kap. 02 §3), `health_analyzer` protokolliert `DUPLICATE_GLOBAL_ID` — **niemals Abbruch**!
- **Nicht-`IfcRoot`-Objekte:** Erhalten `<parent_stable_id>::sub::<IfcClass>::<path>` bzw. `<slot_code>::res::<IfcClass>::<hash16>` — **niemals `#STEP_ID`**.
- **Defektes Einzel-Solid / Endlos-CSG in OCCT:** Der Bauteil-Tessellierer fängt C++-Ausnahmen bzw. das `90 s`-Timeout je Element ab, setzt `has_geometry = false` für dieses eine Bauteil, schreibt `INVALID_SOLID_OR_TESSELLATION_FAIL` in `health_report.json` und verarbeitet die übrigen 99.999 Bauteile normal fertig.
- **Harte Abbruch-Fehler:** `413 UPLOAD_TOO_LARGE`, `413 IFCZIP_RATIO_EXCEEDED`, `422 UNSUPPORTED_IFC_SCHEMA` (z. B. Nicht-IFC-Textdatei oder korrupter STEP-Header), `422 ENTITY_LIMIT_EXCEEDED` (`> 15 Mio.` STEP-Zeilen).

---

## 6. Mock-Strategie für isolierte Parallelentwicklung
- Nutzt `LocalVolumeStorageAdapter` (`M00`) auf `tmp_path` und `FakeProjectAuthFacade` (`M01`).
- Exportiert für alle nachgelagerten Module (`M04`–`M09`) vorab generierte Mini-Parquet- und `.glb`-Fixtures (`tests/fixtures/l0_l0n_alpha_arc/`), sodass `M04`–`M09` ihre Unit-Tests in Millisekunden ohne `IfcOpenShell`-Start ausführen können.

---

## 7. Konkrete Test- & Abnahmekriterien (DoD)
- [ ] **Duplikat-GUID- & STEP-Umsortierungs-Test (`fixture_edge_cases_cadwork_sim.ifc`):** Werden in derselben IFC-Datei die STEP-Zeilen `#100` und `#500` zweier Balken mit identischer `GlobalId` vertauscht und neu gespeichert, erhalten beide Balken nach dem Re-Ingest **exakt dieselben** `::ifcdup::`-IDs wie zuvor.
- [ ] **Kein-STEP-ID-Leak-Test:** Automatisierte Assertion auf `elements_l0.parquet`, `properties_l0.parquet` und `relationships_l0.parquet`, dass kein einziger ID-Wert ein `#<digits>`-Muster enthält.
- [ ] **Zip-Bomb- & Corrupt-Solid-Härtungstest:** Manipuliertes `.ifczip` (`Ratio 50:1`) bricht nach wenigen KB Streaming mit `413` ab; defektes BRep crasht nicht den Worker-Supervisor und erzeugt korrekten Health-Befund.
- [ ] **Doppel-Ingest-Determinismustest:** Zweimaliger Ingest derselben IFC-Datei auf verschiedenen Worker-Thread-Anzahlen (`threads=1` vs. `threads=4`) liefert identische Parquet-Inhalte.
