# Modul-Blueprint `M09`: Analytics, 2-Schritt-Delta & Exporter

## 1. Steckbrief & Prototyp-Scope
- **Modul-ID & Paketpfad:** `M09` · `src/backend/modules/m09_analytics_export/`
- **Empfohlener Feature-Branch (Stufe 3):** `feat/m09-delta-exports` (Meilenstein `MS-5`)
- **Prototyp-Einstufung:**
  - `Prototyp-Kern (voll)`:
    - Split-Screen-Auswertungen in Polars: Neutrale Mengenermittlung (inkl. gewichteter Summen `weighted_sum`) sowie Fenster-, Tür- & Ausstattungslisten (`UC-02`), volle **DIN 277:2021-08** (`BGF, KGF = BGF - NRF, NRF = NUF 1..7 + TF + VF` getrennt nach `R` und `S`) inkl. digitalem Raumbuch (`UC-05`).
    - Ursachengenaues **2-Schritt-Delta** (`Delta_CAD` vs. `Delta_Regel` über $S_{B,A} = (\text{Models}_B, \text{Governance}_A)$, inkl. `engine_digest_changed`-Transparenzflag und optionalem heuristischem Geometrie-Fingerprint-Fallback).
    - Strikt **getrennte Issue-Reports und Mengen-Reports** als druckbares **Typst-PDF** (`Apache-2.0`), Excel (`.xlsx`) und CSV sowie Export von IDS (semantisches Subset), JSON-Regelsätzen und Excel-Regelsätzen (`ruleset_excel`).
  - `Prototyp-Kern (Beispiel-Szenario)`: **Schema-erhaltender MVD-IFC-Export (`UC-04`)** (`IFC4 -> IFC4` bzw. `IFC2X3 -> IFC2X3` auf unveränderter `L0`-Basis, wahlweise `originär` vs. `angereichert`, Klassen-/Pset-Filter & Rück-Mapping in externe Zielstandards).
  - `Klick-Dummy / Stub-Mock`: GAEB-/AVA-Mock-Zuordnung & Dummy-GAEB-Export (`export_kind = 'gaeb_ava_dummy'`, `is_stub_mock: true`).
- **Erlaubte DAG-Abhängigkeiten (`j < 9`):** `M00`–`M08`. **Null** Abhängigkeiten auf `M10`–`M12`.
- **Explizite Nicht-Ziele:** Strikte Pipeline-Trennung — MVD-IFC-, BCF- und GAEB-Ausgaben werden niemals in einem Misch-Exporter verquickt; kein Cross-Schema-Konverter (`IFC2X3 <-> IFC4 <-> IFC4.3` = `Später`), keine direkte XBau-Behörden-API (`Später`).

---

## 2. Öffentliche Verträge & Schnittstellen (Contracts-First)

### 2.1 HTTP-Endpunkte (`contracts/openapi.yaml`)
- `GET /api/v1/projects/{project_id}/revisions/{revision_id}/analytics/quantities` (`preset = neutral_qto | window_schedule | door_schedule | equipment_schedule`)
- `GET /api/v1/projects/{project_id}/revisions/{revision_id}/analytics/din277`
- `POST /api/v1/projects/{project_id}/deltas` (`snapshot_a_id`, `snapshot_b_id`, `enable_heuristic_geometry_fallback`)
- `POST /api/v1/projects/{project_id}/exports` (`Idempotency-Key`)

### 2.2 Determinismus- & Rundungs-Vertrag
- Vor jeder Aggregation und vor jedem Report-Export sortiert `M09` alle Zeilen nach `stable_element_id ASC` (bzw. `storey_elevation ASC, group_key ASC`) und rundet Ausgabewerte erst im finalen Darstellungsschritt gemäß `SnapshotManifest.tolerance_and_rounding_profile` (`ROUND_HALF_EVEN`: Längen `0.01 m`, Flächen `0.01 m²`, Volumen `0.01 m³`).
- Jede Tabellenzeile der Split-Screen-API liefert `contributing_stable_ids: list[str]`, sodass ein Klick in `TanStack Table` (`M12`) die zugehörigen Bauteile im `Three.js`-Viewer O(1) hervorhebt.

---

## 3. Interne Komponenten & Paketstruktur
```text
src/backend/modules/m09_analytics_export/
├── api.py                      # FastAPI-Endpunkte
├── split_screen_queries.py     # Polars-Abfragen fuer UC-02 (Mengen, Fenster/Türen/Ausstattung) & UC-05 (DIN 277 + Raumbuch)
├── two_step_delta_engine.py    # Berechnet S_{B,A} = (Models_B, Governance_A), prüft Fast-Path inkl. Toleranzprofil & engine_container_digest, trennt Delta_CAD vs. Delta_Regel
├── typst_pdf_reporter.py       # Getrennte Typst-Templates: issue_report.typ, quantity_report.typ, din277_raumbuch.typ
├── tabular_exporter.py         # Excel (.xlsx fuer Mengen + ruleset_excel mit Summenzeilen & Traceability-Sheet) & RFC-4180 CSV
├── mvd_ifc_exporter.py         # Isolierter OcctWorker-Task: L0-Kopie im RAM filtern, L1/L2 rück-mappen, Schema erhalten (UC-04)
└── gaeb_dummy_exporter.py      # Klar als Stub-Mock gekennzeichneter GAEB-X83-Vorschau-Generator
```

---

## 4. Datenhoheit & Persistenz-Zugriff
- **Exklusiver Schreibbesitz (`StoragePort`):** `exports/{export_id}/{filename}` sowie kurzlebige synthetische Delta-Zwischenläufe unter `runs/{delta_synthetic_run_id}/...`.
- **Read-Only:** `L0`–`L3` Parquet-Layer, `L0`-IFC-Blob (strikt Read-Only beim MVD-Export!), `M07` `Snapshots`, `M08` `Issues` & BCF-Service, `M02` `Rules` & `TransparencyCatalog`.

---

## 5. Kernalgorithmen, Edge-Cases & Fehlerbehandlung
1. **Schema-erhaltender MVD-IFC-Export auf `L0`-Basis (`UC-04`):**
   - Lädt den unveränderten `L0`-Blob in-memory in `IfcOpenShell`, behält **Original-IFC-Schema (`IFC2X3` bleibt `IFC2X3`, `IFC4` bleibt `IFC4`), Original-Einheiten und Original-Koordinaten** exakt bei!
   - Entfernt nicht im MVD-Filter enthaltene `IfcProduct`-Klassen bzw. nicht freigegebene Psets.
   - Im Modus `enriched_l0_plus_l1_l2` werden ausgewählte `L1/L2`-Merkmale (bei Bedarf über `reverse_target_standard_code` in die Namenskonvention des Zielstandards rückübersetzt und von SI wieder in die Original-Dateieinheit zurückskaliert!) als sauber benannte `IfcPropertySet`s in die neue Export-Datei geschrieben. Virtuelle `::virt::`-Elemente sind optional als `IfcBuildingElementProxy` / `IfcCovering` zuschaltbar.
2. **Transparenz-Katalog in Issue-Reports:** Enthält ein Issue-PDF Befunde aus `UC-06` (LBO/B-Plan), druckt `typst_pdf_reporter` automatisch die zugehörigen Abgrenzungshinweise aus `transparency_catalog_entries` in die Fußnote/Prüfgrundlagen-Sektion des Reports.
3. **2-Schritt-Delta über verschiedene Slots (`422 DELTA_SLOT_MISMATCH`):** Delta-Vergleiche erfordern standardmäßig zwei Snapshots desselben `container_slot_id` (Ausnahme: expliziter Cross-Slot-Vergleichsflag).

---

## 6. Mock-Strategie für isolierte Parallelentwicklung
- `split_screen_queries`, `two_step_delta_engine` (Fast-Path), `typst_pdf_reporter` und `tabular_exporter` testen komplett gegen statische Parquet- und `SnapshotManifest`-Fixtures ohne OCCT.
- `mvd_ifc_exporter` testet isoliert auf `fixture_alpha_arc_v1.ifc` (`IFC4`) und `fixture_edge_cases_cadwork_sim.ifc` (`IFC2X3`).

---

## 7. Konkrete Test- & Abnahmekriterien (DoD)
- [ ] **2-Schritt-Delta-Kausalitätstest:** Gleichzeitige Änderung einer Wandlänge im IFC (`+2.0 m`) **und** einer Berechnungsformel in Stufe 1 (`Faktor 1.0 -> 1.1`) wird exakt in `delta_cad` (reiner Geometriezuwachs) und `delta_rule` (reiner Formelzuwachs) zerlegt; Summe `delta_cad + delta_rule == Snapshot_B - Snapshot_A`.
- [ ] **MVD-IFC-Schema- & `L0`-Integritätstest (`UC-04`):** Export aus `IFC2X3` erzeugt valides `IFC2X3`, Export aus `IFC4` valides `IFC4` in Original-Einheiten; `sha256` des `L0`-Quellblobs bleibt unverändert.
- [ ] **Typst-PDF- & Excel-Trennungstest:** Generiert eigenständiges `issue_report.pdf` (inkl. Transparenz-Hinweis) und eigenständiges `quantity_report.pdf` / `din277_raumbuch.pdf` in `< 2 s`.
