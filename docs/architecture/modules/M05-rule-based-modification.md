# Modul-Blueprint `M05`: Rule-based Modification (Kernmodul 1 – 4-Stufen-Anreicherung)

## 1. Steckbrief & Prototyp-Scope
- **Modul-ID & Paketpfad:** `M05` · `src/backend/modules/m05_modification/` + `src/worker/occt_modification/`
- **Empfohlener Feature-Branch (Stufe 3):** `feat/m05-m06-polars-core` (Stufe 1 & 4 in `MS-2`) + `feat/m05-occt-enrichment` (Stufe 2 & 3 in `MS-3`)
- **Prototyp-Einstufung:**
  - **Stufe 1 (Merkmalsberechnung in Polars):** `Prototyp-Kern (voll)`
  - **Stufe 2 (Virtuelle 3D-Bauteile mit Server-Mesh & `::virt::`-ID):** `Prototyp-Kern (Beispiel-Szenario)` — 3 generische Operatoren (`layer_offset`, `edge_profile`, `volume_proxy`)
  - **Stufe 3 (Kontaktflächen):** `Prototyp-Kern (Beispiel-Szenario)` — `IfcSpace <-> IfcWall` netto nach Öffnungsabzug (speist u. a. „Malerfläche“); Datenvertrag für weitere Paarungen offen vorbereitet
  - **Stufe 4 (Mengenbausteine & volle DIN 277:2021-08 `R/S` in Polars):** `Prototyp-Kern (voll)`
- **Erlaubte DAG-Abhängigkeiten (`j < 5`):** `M00` (`Shared Kernel`, `PreviewReceipt`), `M01`, `M02` (`RuleIR` für `enrichment_s1..s4`), `M03` (`L0/L0n` + OCCT-BVH), `M04` (`L1 Mapped`).
- **Explizite Nicht-Ziele:** Erzeugt keine Prüfbefunde (`L3` = Aufgabe von `M06`) und verändert weder `L0`, `L0n` noch `L1`.

---

## 2. Öffentliche Verträge & Schnittstellen (Contracts-First)

### 2.1 Internes Python-Service-Interface (`ModificationFacade`)
```python
class ModificationFacade(Protocol):
    async def run_enrichment_pipeline(self, ctx: TenantContext, job: EnrichmentJobInput) -> EnrichmentResultDTO: ...
    async def preview_enrichment_rule(self, ctx: TenantContext, project_id: UUID, revision_id: UUID, rule_id: UUID, rule_ir: dict) -> RulePreviewResultDTO: ...
```
- `preview_enrichment_rule` führt eine `Draft`-Anreicherungsregel isoliert ohne Persistenz im produktiven Run aus, liefert betroffene `stable_element_id`s + Beispielwerte (bzw. temporäres Preview-Mesh bei Stufe 2) und stellt über `M00` das kryptografisch signierte `PreviewReceipt` für `M02.release_rule` aus.

### 2.2 Determinismus-, Priorisierungs- & Traceability-Vertrag
1. **1:1-Traceability:** Jede Zeile in `elements_l2`, `properties_l2`, `contact_surfaces_l2` und `quantity_blocks_l2` führt verpflichtend `parent_stable_id` (bzw. `contributing_stable_ids`), `rule_id` und `rule_version`.
2. **Kanonische Virtuelle ID:** `<slot_id>::virt::<sha256(parent_stable_id + "\x1f" + rule_id + "\x1f" + rule_version + "\x1f" + sub_key)>`.
3. **Konfliktauflösung:** Konkurrieren zwei Stufe-1-Regeln um dasselbe `(stable_element_id, target_property_key)`, gewinnt deterministisch `execution_priority ASC`, danach `rule_code ASC`.
4. **Reihenfolge der 4 Stufen:** Da Stufe-1-Merkmale (z. B. „Malerfläche pro Raum/Wand“) Ergebnisse aus Stufe 3 (`contact_surfaces_l2`) nutzen können, wertet der Polars-DAG Abhängigkeiten topologisch aus: `S1_pre -> S2 & S3 (OCCT, falls aktive Regeln vorhanden) -> S1_post (Formeln mit contact_area_lookup) -> S4 (Mengenbausteine & DIN 277)`.

---

## 3. Interne Komponenten & Paketstruktur
```text
src/backend/modules/m05_modification/
├── dag_planner.py              # Topologische Sortierung der S1..S4 Regeln & Fast-Path-Erkennung (0 OCCT-Regeln -> 100% Polars!)
├── polars_s1_engine.py         # Übersetzt ExpressionAst ohne eval() in native Polars-Expressions (pl.Expr)
├── polars_s4_quantities.py     # Neutrale Mengenbausteine, Fenster-/Tür-/Ausstattungs-Aggregate
├── din277_calculator.py        # Volle DIN 277:2021-08 (BGF, KGF = BGF - NRF, NRF = NUF 1..7 + TF + VF je Geschoss & R/S)
└── preview_runner.py           # Ephemerer 3D-Preview + Ausstellung von PreviewReceipt

src/worker/occt_modification/
├── virtual_geom_s2.py          # layer_offset, edge_profile, volume_proxy + virt_chunk_*.glb Builder
└── contact_surface_s3.py       # BVH-Broadphase + 2D-Polygon-Clipping IfcSpace <-> IfcWall minus Öffnungen
```

---

## 4. Datenhoheit & Persistenz-Zugriff
- **Exklusiver Schreibbesitz (`StoragePort`):** `runs/{pipeline_run_id}/l2_enriched/*` (`elements_l2.parquet`, `properties_l2.parquet`, `contact_surfaces_l2.parquet`, `quantity_blocks_l2.parquet`, `virtual_meshes/virt_chunk_*.glb`).
- **Read-Only:** `L0`, `L0n`, `occt_bvh.cache`, `L1`, `M02` freigegebene `RuleIR`s.

---

## 5. Edge-Cases, Limits & Fehlercodes (`ProblemDetails`)
- **Fast-Path ohne OCCT:** Sind bei einem `Refresh gefiltert` nur Regeln der Stufen 1 oder 4 betroffen, wird **kein** `OcctWorker`-Task eingereiht; der gesamte Lauf bleibt in `Polars` (`p95 < 5 s` bei 100k Elementen) und übernimmt bestehende `elements_l2`/`contact_surfaces_l2` per Referenz!
- **Division durch Null in `ExpressionAst` (`div_safe`):** Liefert deterministisch `null` + Info-Flag in den Run-Metriken statt `NaN`/`Inf`.
- **DIN 277:2021-08 (`R` / `S` inkl. nicht überdeckter Sonderfälle) & `BGF`-Randfälle:** Sonderfall `S` umfasst normgerecht alle konstruktiv verbundenen, nicht allseitig vollständig umschlossenen Flächen (auch nicht überdeckte Balkone, Dachterrassen, Außentreppen). Fehlen im Modell für ein Geschoss jegliche `BGF`-Objekte, schreibt `din277_calculator` `KGF = null`; ist eine `BGF`-Zone modelliert, aber kleiner als `NRF` (`0 < BGF < NRF`), wird die negative Differenz `BGF - NRF` ausgewiesen und im nachgelagerten `VAL`-Lauf (`M06`) als Fehlerbefund `DIN277_BGF_LESS_THAN_NRF` gemeldet.
- **Stufe-3-Öffnungsabzug bei raumübergreifenden Wänden:** Eine 10 m lange Flurwand grenzt an 3 Einzelräume à ~3,3 m und besitzt 3 Türen; `contact_surface_s3` schneidet jede Türöffnung geometrisch exakt gegen das jeweilige `space <-> wall`-Kontaktpolygon, sodass jedem Raum nur *seine* Tür abgezogen wird!

---

## 6. Mock-Strategie für isolierte Parallelentwicklung
- Stufe 1 & 4 testen komplett ohne OCCT gegen `L0n + L1` Parquet-Fixtures (inkl. vorberechneter `contact_surfaces_l2`-Fixtures).
- Stufe 2 & 3 testen isoliert im `OcctWorker` gegen `fixture_alpha_arc_v1.ifc`.

---

## 7. Konkrete Test- & Abnahmekriterien (DoD)
- [ ] **DIN-277-Referenztest (`UC-05`):** Auf `fixture_alpha_arc_v1` stimmen `NUF 1..7`, `TF`, `VF`, `NRF`, `BGF` und `KGF = BGF - NRF` für `EG` und `OG1` getrennt nach `R` und `S` auf `0.01 m²` exakt mit der analytischen Handrechnung überein.
- [ ] **Stufe-3-Raum-Tür-Clipping-Test:** Flurwand an 2 Räumen mit Tür nur in Raum 1 zieht die Türfläche ausschließlich von der Kontaktfläche von Raum 1 ab.
- [ ] **Virtuelles Element & Traceability-Test (Stufe 2):** Erzeugter Wandputz besitzt deterministische `<slot_id>::virt::<sha256>`-ID, valides `.glb`-Mesh und verweist exakt auf `parent_stable_id` der Wand sowie `rule_id` + `rule_version`.
- [ ] **Polars-Performance-Test:** 25 verkettete Stufe-1- & Stufe-4-Regeln auf `100.000` Elementen laufen in `< 3.5 s`.
