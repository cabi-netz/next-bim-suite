# Modul-Blueprint `M04`: Rule-based Mapping & Independent Validator

## 1. Steckbrief & Prototyp-Scope
- **Modul-ID & Paketpfad:** `M04` · `src/backend/modules/m04_mapping/`
- **Empfohlener Feature-Branch (Stufe 3):** `feat/m04-mapping-validator` (Meilenstein `MS-2`)
- **Prototyp-Einstufung:** `Prototyp-Kern (voll)` (Mandantenweite, projektübergreifend wiederverwendbare Verfasser-Mapping-Profile in PostgreSQL; **rein deterministischer `MappingSuggester` für den Modus `1. Ohne KI`**; vektorisierte Polars-Übersetzung `L0/L0n -> L1 Mapped` in den separaten internen bSDD/UCM-Namespace; **unabhängiger deterministischer 4-fach-Zweitvalidator**; verpflichtender Klassifizierungs-Report & Live-3D-Mapping-Preview mit `PreviewReceipt`).
- **Erlaubte DAG-Abhängigkeiten (`j < 4`):** `M00` (`Shared Kernel`), `M01` (`ProjectAuthFacade`), `M02` (`DataDictionaries`, `Authors`, `RuleIR`-Validator), `M03` (`L0 Raw` & `L0n` Parquet-Verträge).
- **Explizite Nicht-Ziele:** Verändert niemals `L0` oder `L0n`; enthält keinerlei LLM-/KI-Aufrufe (KI-Mapping-Vorschläge kommen ausschließlich als externe `Draft`-Eingabe über `M11 -> M04` und werden nie ohne menschliches `Release` aktiv).

---

## 2. Öffentliche Verträge & Schnittstellen (Contracts-First)

### 2.1 Internes Python-Service-Interface (`MappingFacade`)
```python
class MappingFacade(Protocol):
    async def get_profile(self, ctx: TenantContext, profile_id: UUID) -> AuthorMappingProfileDTO | None: ...
    async def suggest_deterministic_mappings(self, ctx: TenantContext, project_id: UUID, revision_id: UUID) -> list[dict]: ...
    async def preview_profile_on_revision(self, ctx: TenantContext, project_id: UUID, revision_id: UUID, profile_id: UUID, rules_ir: list[dict]) -> tuple[PreviewReceipt, ClassificationReportDTO]: ...
    async def save_profile_version(self, ctx: TenantContext, profile_id: UUID, req: AuthorMappingProfileSaveRequest) -> AuthorMappingProfileDTO: ...
    async def execute_mapping_and_second_validation(
        self, ctx: TenantContext, job: MappingJobInput
    ) -> ClassificationReportDTO: ...
```

### 2.2 HTTP-Endpunkte (`contracts/openapi.yaml`) & Publizierte Events
- `GET /api/v1/mapping-profiles`, `POST /api/v1/mapping-profiles`
- `GET /api/v1/mapping-profiles/{profile_id}`, `PUT /api/v1/mapping-profiles/{profile_id}`
- `GET /api/v1/projects/{project_id}/revisions/{revision_id}/mapping-suggestions` (100 % deterministisch, `no_ai`-fähig)
- `POST /api/v1/projects/{project_id}/revisions/{revision_id}/mapping-preview` (stellt `PreviewReceipt` über `M00` aus)
- `GET /api/v1/projects/{project_id}/revisions/{revision_id}/classification-report`
- **Publiziertes Domänen-Event (`M00 EventBusPort`, abonniert von `M07`):** `MappingProfileReleasedEvent(tenant_id, profile_id, version_number)`.

### 2.3 Determinismus- & Idempotenz-Regeln
- Gleiches `L0/L0n` + gleiche `author_mapping_version_id` + gleiche `dictionary_id` erzeugt deterministisch identische `elements_l1.parquet`, `properties_l1.parquet` und `second_validation_findings.parquet` (sortiert nach `stable_element_id ASC, target_property_key ASC`).
- Der Zweitvalidator besitzt **keinen Lesezugriff auf `mapping_rules_ir_json`** (Code-Architektur-Trennung in zwei disjunkte Submodule `translator.py` und `independent_second_validator.py`!), sodass ein logischer Fehler in einer Mapping-Regel sich niemals selbst „grün prüfen“ kann.

---

## 3. Interne Komponenten & Paketstruktur
```text
src/backend/modules/m04_mapping/
├── api.py                              # FastAPI-Router fuer Mapping-Profile & Klassifizierungs-Report
├── profile_repository.py               # Mandantenweite PostgreSQL-Versionierung (verknüpft via authors_disciplines.active_mapping_profile_id)
├── suggester.py                        # Rein deterministischer MappingSuggester (IFC2x3/IFC4-Standard-Psets/Qtos + Wörterbuch-Synonyme fuer 'no_ai')
├── translator.py                       # Rein vektorisierte Polars-Engine L0 + L0n -> L1 Mapped
├── independent_second_validator.py     # Komplett unabhängiger 4-fach-Prüfer auf (L0n, L1, DataDictionary):
│                                       # 1. GEOM_SIGNATURE  2. VALUE_UNIT_RANGE
│                                       # 3. COVERAGE_GAP    4. TARGET_COLLISION
├── preview_and_report_builder.py       # Erzeugt classification_report.json, PreviewReceipt & HITL-Pause-Entscheidung
└── models.py                           # author_mapping_profiles, author_mapping_versions
```

---

## 4. Datenhoheit & Persistenz-Zugriff
- **Exklusiver Schreibbesitz (PostgreSQL):** `author_mapping_profiles`, `author_mapping_versions`.
- **Exklusiver Schreibbesitz (`StoragePort`):** `runs/{pipeline_run_id}/l1_mapped/*` (`elements_l1.parquet`, `properties_l1.parquet`, `second_validation_findings.parquet`, `classification_report.json`).
- **Read-Only:** `revisions/{revision_id}/l0_raw/*`, `revisions/{revision_id}/l0n/*`, `M02` `dictionary_entries`.

---

## 5. Kernalgorithmen, Edge-Cases & Fehlerbehandlung
1. **Voraussetzung „Sauberes Arbeiten“ im Bürostandard:** Enthält eine Datei innerhalb derselben nativen Klasse widersprüchliche Pset-Konventionen (z. B. die Hälfte der Wände nutzt `Büro_Wand.Feuerwiderstand`, die andere Hälfte unstrukturierte Freitext-Kommentare), deckt Check 3 (`COVERAGE_GAP`) genau diese Lücke mit Bauteil-Liste und 3D-Highlight im Klassifizierungs-Report als Autoren-Befund auf, statt fragile Einzelfall-Heuristiken zu erfinden.
2. **Wann pausiert `Dark Processing` auf `awaiting_mapping_review`?**
   - Wenn für den Verfasser noch kein `released` Mapping-Profil existiert, **oder**
   - wenn der unabhängige Zweitvalidator mindestens `1` Fehler vom Typ `TARGET_COLLISION` meldet, **oder**
   - wenn im `governance`-Modus `mapped_element_coverage_pct < 95.0 %` oder `GEOM_SIGNATURE`-Mismatches auftreten (im `quickstart`-Modus läuft `Dark Processing` mit Warn-Badge durch, damit der 5-Sekunden-Einstieg sofort ein 3D-Ergebnis zeigt).
3. **Kontextabhängige 3D-Preview-Pflicht & Fehlercodes:** Liegt für das Profil bzw. den zugeordneten Verfasser bereits mindestens eine Modell-Revision vor, schlägt `release = true` ohne gültiges `PreviewReceipt` mit `409 PREVIEW_RECEIPT_STALE_OR_INVALID` fehl (bei Vorab-Anlage in Prozess 0 vor dem ersten Upload wird `verification_state = 'pending_first_upload_check'` gesetzt). Weitere Codes: `404 MAPPING_PROFILE_NOT_FOUND`, `422 MAPPING_DICTIONARY_KEY_UNKNOWN`.

---

## 6. Mock-Strategie für isolierte Parallelentwicklung
- Nutzt statische `L0/L0n`-Parquet-Fixtures aus `tests/fixtures/` (kein OCCT nötig!) und ein In-Memory-`DictionarySnapshot`-Fixture aus `M02`.
- Stellt für `M05`, `M06` und `M09` fertige `L1`-Parquet-Fixtures (`tests/fixtures/l1_alpha_arc/`) bereit.

---

## 7. Konkrete Test- & Abnahmekriterien (DoD)
- [ ] **Geometrie-Signatur-Fangtest (`GEOM_SIGNATURE`):** Ein absichtlich fehlerhaftes Mapping, das eine horizontale `IfcSlab` (`axis_verticality = 0.99`, Dicke `0.25 m`, Fläche `120 m²`) auf `bimcore.class.Wall` mappt, wird vom unabhängigen Zweitvalidator zu 100 % als `GEOM_SIGNATURE`-Warnung erkannt.
- [ ] **Einheiten-/Faktor-1000-Fangtest (`VALUE_UNIT_RANGE`):** Ein U-Wert von `1100.0 W/(m²K)` oder eine gemappte Raumfläche von `185000 m²` (mm² statt m²) bei `footprint_area_m2 = 18.5 m²` löst deterministisch `VALUE_UNIT_RANGE` aus.
- [ ] **Kollisions-Fangtest (`TARGET_COLLISION`):** Zwei gleichrangige Mapping-Regeln, die verschiedene Werte auf `(el_1, bimcore.prop.FireRating)` schreiben, lösen `TARGET_COLLISION` (`severity = error`) aus.
- [ ] **Performance-Test:** Mapping + 4-fach-Zweitvalidierung von `100.000` synthetischen Parquet-Zeilen läuft in Polars in `< 2.5 s`.
