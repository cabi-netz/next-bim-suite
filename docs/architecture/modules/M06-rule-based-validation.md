# Modul-Blueprint `M06`: Rule-based Validation (Kernmodul 2 – Semantik, IDS-Hybrid, LBO & Clash)

## 1. Steckbrief & Prototyp-Scope
- **Modul-ID & Paketpfad:** `M06` · `src/backend/modules/m06_validation/` + `src/worker/occt_validation/`
- **Empfohlener Feature-Branch (Stufe 3):** `feat/m05-m06-polars-core` (Polars-Pfad in `MS-2`) + `feat/m06-occt-lbo-clash` (OCCT/`ifctester`-Pfad in `MS-3`)
- **Prototyp-Einstufung:**
  - `Prototyp-Kern (voll)`: LOIN-Pflicht- & Fremdelementprüfung, semantische Regeln & Standard-IDS-Facetten in Polars, komplexe IDS-Facetten & Konformitätsabnahme via In-Memory-IfcOpenShell-Patcher + `ifctester` (`UC-03`), nachgelagerte DIN-277-Invariantenprüfung (`R/S`-Pflichtmerkmal & `BGF >= sum(NRF)` auf `L2` für `UC-05`), Live-3D-Preview inkl. `PreviewReceipt`.
  - `Prototyp-Kern (Beispiel-Szenario)`:
    - **2-Modell-Hard-Clash (`UC-01`):** `WIP`-Modell gegen übergebene `Shared`-Referenzmodelle im gemeinsamen Koordinatensystem `L0n` mit mm-Toleranz & Durchbruchszonen-Gruppierung.
    - **5 LBO/B-Plan-Regeln (`UC-06`):** (1) Belichtung `>= 1/8`, (2) Lichte Raumhöhe `>= 2.40 m`, (3) Brüstungshöhe nach Absturzhöhe, (4) Gebäudehöhe via vertikalem **`IfcSite`-Z-Raycast** (+ Fallback `reference_elevation_m`), (5) 2D-Grenzabstand `max(3.0 m, faktor * H)` zur Grundstücksgrenze (in `BASELINE.md` synonym „Grenzabstand/Baufenster“ genannt) inkl. Verknüpfung zum Transparenz-Katalog.
- **Erlaubte DAG-Abhängigkeiten (`j < 6`):** `M00`, `M01` (Projektparameter), `M02` (LOIN, `RuleIR`, Transparenz-Katalog), `M03` (`L0`, `L0n`, OCCT-BVH, `terrain_ifcsite.glb`), `M04` (`L1`), `M05` (`L2`).
- **Explizite Nicht-Ziele:** Verwaltet keinen Issue-Status (`M08`), entscheidet keine CDE-Übergänge (`M07`) und verändert niemals den `L0`-IFC-Blob auf Disk.

---

## 2. Öffentliche Verträge & Schnittstellen (Contracts-First)

### 2.1 Internes Python-Service-Interface (`ValidationFacade`)
```python
class ValidationFacade(Protocol):
    async def run_validation_pipeline(self, ctx: TenantContext, job: ValidationJobInput) -> ValidationSummaryDTO: ...
    async def preview_validation_rule(self, ctx: TenantContext, project_id: UUID, revision_id: UUID, rule_id: UUID, rule_ir: dict) -> RulePreviewResultDTO: ...
```
- `ValidationJobInput` erhält alle Inputs explizit als Parameter (`primary_revision_id`, `primary_run_id`, `shared_reference_revisions: list[ReferenceModelRef]`, `released_validation_rules: list[RuleIR]`), sodass `M06` niemals rückwärts in `M07` (`Staging-CDE`) abfragen muss!

### 2.2 Deterministische `finding_id`
Jeder Prüfbefund in `findings_l3.parquet` erhält die deterministische ID:
`finding_id = sha256(rule_id + "\x1f" + str(rule_version) + "\x1f" + primary_stable_id + "\x1f" + (secondary_stable_id or "")).hexdigest()[:32]`
Dadurch erkennt `M08` bei Folge-Revisionen sofort, ob genau dieser Befund zwischen genau diesen Bauteilen behoben wurde oder fortbesteht.

---

## 3. Interne Komponenten & Paketstruktur
```text
src/backend/modules/m06_validation/
├── router_planner.py           # Teilt Regeln in Polars-Fast-Path vs. Worker-Tasks (ifctester / LBO / Clash)
├── polars_validator.py         # LOIN-Pflicht-/Fremdelemente, Semantik, Standard-IDS & DIN-277-Invarianten
└── preview_runner.py           # Live-3D-Preview + Ausstellung von PreviewReceipt

src/worker/occt_validation/
├── in_memory_ids_runner.py     # Öffnet L0 read-only in RAM, patcht L1/L2-Psets flüchtig, ruft ifctester auf
├── lbo_five_rules.py           # Die 5 geometrischen LBO/B-Plan-Algorithmen inkl. Z-Raycast auf terrain_ifcsite.glb
└── hard_clash_engine.py        # Geschoss-Sharding ('kleinste Gruppe zuerst') + CrossStoreyBoundarySet + BVH/Narrowphase + 300mm Zonen-Clustering
```

---

## 4. Datenhoheit & Persistenz-Zugriff
- **Exklusiver Schreibbesitz (`StoragePort`):** `runs/{pipeline_run_id}/l3_validated/*` (`findings_l3.parquet`, `clash_zones_l3.parquet`).
- **Read-Only:** `L0` (inkl. Raw-IFC-Stream für In-Memory-`ifctester`), `L0n`, `terrain_ifcsite.glb`, `occt_bvh.cache` (eigenes Modell + `Shared`-Referenzmodelle), `L1`, `L2`, `M01` Projektparameter, `M02` Regeln & Transparenz-Katalog.

---

## 5. Edge-Cases, Limits & Fehlerbehandlung
- **In-Memory-Immutability-Schutz (`ifctester`):** `in_memory_ids_runner` liest den `L0`-IFC-Blob ausschließlich über `StoragePort.get_blob_stream` (Read-Only BytesIO) in `ifcopenshell.file.from_string(...)` und schreibt niemals eine IFC-Datei zurück.
- **Fehlendes `IfcSite`-Gelände UND fehlende `reference_elevation_m` bei `UC-06` Regel 4/5:** Statt Absturz oder stillschweigender Annahme `z = 0.0 m` erzeugt die Regel exakt `1` strukturierten Konfigurations-Befund `MISSING_TERRAIN_REFERENCE` mit Handlungsaufforderung (*„Bitte `IfcSite` modellieren oder `reference_elevation_m` in den Projektparametern setzen“*).
- **Überhängende Bauteile außerhalb des `IfcSite`-Mesh-Randes beim Z-Raycast:** Trifft ein einzelner Raster-Strahl knapp neben die `IfcSite`-Triangulation, projiziert der Algorithmus auf den nächstgelegenen Randpunkt des `IfcSite`-Meshes (Distanz `<= 5.0 m`), sonst Fallback `reference_elevation_m`.
- **Reine Oberflächenberührung beim Clash (`UC-01`):** Decke liegt mit `0.0 mm` exakt auf Wand auf → Penetration `0.0 mm <= penetration_tolerance_mm (5.0 mm)` → **0 Fehlalarme**.

---

## 6. Mock-Strategie für isolierte Parallelentwicklung
- `polars_validator.py` testet komplett ohne OCCT gegen `L1/L2` Parquet-Fixtures.
- `lbo_five_rules.py` und `hard_clash_engine.py` testen direkt gegen `fixture_hanglage_site_lbo.ifc` sowie `fixture_alpha_arc_v1.ifc` + `fixture_alpha_tga_v1.ifc` ohne `M07` (`Staging-CDE`).

---

## 7. Konkrete Test- & Abnahmekriterien (DoD)
- [ ] **LOIN-Fremdelement-Test (`UC-03`):** Ein `IfcFlowSegment` (Lüftungsrohr) innerhalb eines Architektur-Liefertyps erzeugt deterministisch den Fremdelement-Befund gemäß `foreign_element_policy`.
- [ ] **IDS-Hybrid-Äquivalenztest (`UC-03`):** Standard-IDS-Regel liefert im Polars-Fast-Path (`< 1 s`) exakt dieselbe Befundmenge wie der In-Memory-`ifctester`-Lauf; `sha256` des `L0`-Blobs bleibt vor/nach `ifctester` identisch.
- [ ] **5-LBO-Regeln- & Hanglagen-Z-Raycast-Test (`UC-06`):** Auf `fixture_hanglage_site_lbo.ifc` werden alle 5 Regeln (Belichtung `< 1/8`, Raumhöhe `< 2.40 m`, Brüstung an Absturzkante, Gebäudehöhe über geneigtem Gelände, Grenzabstand `< 0.4 H`) mit korrektem Messwert, Grenzwert und `transparency_entry_id` erkannt.
- [ ] **2-Modell-Hard-Clash & Shared-Boundary-Test (`UC-01`):** Auf `ARC` vs. `TGA` werden die 2 benachbarten Rohrdurchdringungen (`120 mm` Abstand) zu `1` `clash_zone_id` gebündelt, die `0.0 mm` Berührung ignoriert und eine geschossübergreifende Steigleitung exakt `1×` (ohne Duplikat an der Geschossdecke) erfasst.
