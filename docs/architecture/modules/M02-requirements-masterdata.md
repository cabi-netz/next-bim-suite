# Modul-Blueprint `M02`: Requirements & Master-Data Management

## 1. Steckbrief & Prototyp-Scope
- **Modul-ID & Paketpfad:** `M02` · `src/backend/modules/m02_requirements_masterdata/`
- **Empfohlener Feature-Branch (Stufe 3):** `feat/m02-requirements-rules` (Meilenstein `MS-1`)
- **Prototyp-Einstufung:**
  - `Prototyp-Kern (voll)`:
    1. **4 verzahnte AIA/LOIN-Kernbestandteile:** Verfasser/Disziplinen, Liefertypen/Modellarten, projektspezifisch erweiterbare Plancodierung (7 Norm-Minimalrollen + **15-teilige Praxis-Vorlage `PRAXIS_15`**), mehrdimensionale LOIN-Erwartungsmatrix (inkl. Fremdelement-Warnung & automatischer Ableitung von Standard-AIA/IDS-Regeln in die `RuleIR`).
    2. **Zentraler DB-Wörterbuchkatalog:** In PostgreSQL gespeichert, mit vorinstalliertem Offline-Basisbestand (`bSDD/UCM Core Base v1`, `ASM-10`) + Online-Sync-Client für buildingSMART bSDD/UCM.
    3. **Gemeinsame Regel-Übersichtsliste & `RuleIR`-Lifecycle:** `simple` (`selector + operation` führend) + `node_based` (`node_graph` allein führend) in einer Liste (inkl. schreibgeschützter Einblendung aktiver Verfasser-Mapping-Regeln aus `M04`), **nicht umkehrbarer Wechsel `simple -> node_based`**, statischer `RuleIR`-Validator, kryptografische `PreviewReceipt`-Prüfung vor `Release`, Übernahme von System-Regelpaketen als sofort aktive Projektkopie (`adopt-system`, wechselt erst bei Bearbeitung in `draft`), Transparenz-Katalog, IDS-/JSON-/Excel-Import & IDS/JSON/Excel-Export.
  - `Klick-Dummy / Stub-Mock`: Migrations-Wizard / `.cset`-Vorschau-Tab (`GET /migrations/cset-preview`, `is_stub_mock: true`).
- **Erlaubte DAG-Abhängigkeiten (`j < 2`):** `M00` (`Shared Kernel`), `M01` (`ProjectAuthFacade`, Audit, RBAC).
- **Explizite Nicht-Ziele:** Führt niemals selbst Geometrie- oder Parquet-Modellläufe aus (prüft bei `Release` ausschließlich das von `M05`/`M06` über `M00` signierte `PreviewReceipt`).

---

## 2. Öffentliche Verträge & Schnittstellen (Contracts-First)

### 2.1 Internes Python-Service-Interface (`RequirementsMasterDataFacade`)
```python
class RequirementsMasterDataFacade(Protocol):
    async def parse_filename(self, ctx: TenantContext, project_id: UUID, filename: str) -> NamingParseResult: ...
    async def get_pinned_governance_bundle(self, ctx: TenantContext, project_id: UUID, delivery_type_id: UUID | None) -> PinnedGovernanceBundle: ...
    async def get_dictionary_snapshot(self, ctx: TenantContext, dictionary_id: UUID) -> DictionarySnapshot: ...
    async def save_rule_draft(self, ctx: TenantContext, project_id: UUID, rule_ir: dict, source_kind: str) -> RuleRecordDTO: ...
    async def release_rule(self, ctx: TenantContext, project_id: UUID, rule_id: UUID, receipt: PreviewReceipt) -> RuleRecordDTO: ...
```

### 2.2 HTTP-Endpunkte (`contracts/openapi.yaml`), Publizierte Events & Schema-Vertrag
- `/api/v1/projects/{project_id}/requirements/authors`, `/delivery-types`, `/naming-convention`, `/loin-matrix`
- `/api/v1/data-dictionaries`, `/api/v1/data-dictionaries/bsdd-sync`, `/api/v1/transparency-catalog`
- `/api/v1/projects/{project_id}/rules`, `/rulesets/adopt-system`, `/rules/{rule_id}/convert-to-node-based`, `/rules/{rule_id}/release`, `/rules/import` (`format = ids_xml | rule_ir_json | excel_xlsx`), `/migrations/cset-preview` (`stub-mock`)
- **Publizierte Domänen-Events (`M00 EventBusPort`, abonniert von `M07` ohne Rückwärts-Import):** `RuleReleasedEvent(tenant_id, project_id, rule_id, rule_stage, trigger_filtered_refresh)` und `LoinMatrixUpdatedEvent(tenant_id, project_id, matrix_version)`.
- Validiert jede Regel strikt gegen [rule-ir.schema.json](../contracts/rule-ir.schema.json) (`rules.rule_stage` in PostgreSQL speichert Projektsätze `enrichment_s1..s4 | validation | mvd_filter`; `mapping`-Regeln liegen exklusiv in `M04`).

### 2.3 Determinismus- & Idempotenz-Regeln
- `rule_ir_sha256` wird über RFC-8785-artiges kanonisches JSON (`sort_keys=True`, keine Leerzeichen, normierte Floats) berechnet.
- Die Kompilierung der `LoinExpectationMatrix` in `RuleIR`-Einträge (`source_kind = 'loin_auto'`) erzeugt bei identischer Matrix-Eingabe bit-identische `RuleIR`-Dokumente.

---

## 3. Interne Komponenten & Paketstruktur
```text
src/backend/modules/m02_requirements_masterdata/
├── api.py                      # FastAPI-Endpunkte
├── naming_engine.py            # Erweiterbarer Plancodierungs-Parser + 15-teiliges Preset PRAXIS_15
├── loin_compiler.py            # Kompiliert LOIN-Zellen -> Pflicht- & Fremdelement-RuleIRs
├── dictionary_service.py       # DB-Wörterbuch + Offline-Seed-Loader + bSDD/UCM-HTTPS-Sync
├── rule_ir_validator.py        # JSON-Schema + statischer Typ-/Einheiten-/DAG-Zyklus-Prüfer
├── simple_to_node_expander.py  # Einbahnstraßen-Compiler simple -> 12-Core-Node-Graph
├── ids_excel_adapter.py        # Import/Export IDS 1.0 XML (semantisches Subset) & Excel-Vorlagen
├── transparency_catalog.py     # Schreibgeschützte & projektspezifische Transparenz-Einträge (UC-06)
└── models.py                   # PostgreSQL-Tabellen inkl. DB-Trigger gegen node_based -> simple
```

---

## 4. Datenhoheit & Persistenz-Zugriff
- **Exklusiver Schreibbesitz (PostgreSQL):** `authors_disciplines`, `delivery_types`, `naming_conventions`, `milestones`, `loin_expectation_entries`, `data_dictionaries`, `dictionary_entries`, `rulesets`, `rules`, `transparency_catalog_entries`.
- **Kein Schreibzugriff** auf `StoragePort` / Parquet-Schichten.

---

## 5. Edge-Cases, Limits & Fehlercodes (`ProblemDetails`)
- **`409 EDITOR_MODE_DOWNGRADE_FORBIDDEN`:** Jeder Versuch, eine `node_based`-Regel wieder als `simple` zu speichern (doppelt abgesichert im Service und per PostgreSQL `BEFORE UPDATE`-Trigger).
- **`409 PREVIEW_RECEIPT_STALE_OR_INVALID`:** `Release` wird abgelehnt, wenn `PreviewReceipt` fehlt, die HMAC-Signatur ungültig ist oder `receipt.rule_ir_sha256 != current_rule.rule_ir_sha256` (Nutzer hat nach dem 3D-Preview noch einen Parameter geändert!).
- **`422 RULE_IR_CYCLE_OR_TYPE_MISMATCH`:** Der statische Validator erkennt Zyklen im `node_graph` (`edges`) oder inkompatible Einheiten (z. B. Addition von `m` und `m²`) vor dem Speichern.
- **`422 NAMING_ROLE_MAPPING_INCOMPLETE`:** Benutzerdefiniertes Plancodierungs-Schema bildet nicht alle 7 Norm-Minimalrollen ab.
- **Offline-Betrieb bei `bsdd-sync`:** Ist keine Internetverbindung verfügbar oder `ai_policy_mode`/Netzwerk Air-Gapped, liefert `bsdd-sync` `503 BSDD_UPSTREAM_UNREACHABLE`, während der vorinstallierte DB-Wörterbuchbestand zu 100 % weiterarbeitet.

---

## 6. Mock-Strategie für isolierte Parallelentwicklung
- Nutzt `FakeProjectAuthFacade` aus `M01`.
- Für den `Release`-Test erzeugt die Test-Suite über `M00.sign_preview_receipt(...)` gültige sowie absichtlich veraltete (`stale_sha256`) `PreviewReceipt`s, ohne dass `M05` oder `M06` existieren müssen.
- bSDD-Online-Sync wird gegen aufgezeichnete `httpx.MockTransport`-JSON-Fixtures getestet.

---

## 7. Konkrete Test- & Abnahmekriterien (DoD)
- [ ] **15-teilige Plancodierung (`PRAXIS_15`) & Custom-Schema-Test:** Korrekte Extraktion aller 7 Minimalrollen (insb. Trennung `slot_code` vs. `content_status_code`) sowie präzise Segment-Fehlerdiagnose bei ungültigen Dateinamen.
- [ ] **LOIN-Auto-Ableitungstest:** Matrix mit Pflichtklasse `Wall` + Pflichtattribut `IsExternal` + verbotener Fremdklasse `DuctSegment` im Architektur-Liefertyp generiert exakt die erwarteten `loin_auto`-`RuleIR`s.
- [ ] **Einbahnstraßen- & Preview-Gate-Test:** `simple -> node_based` gelingt deterministisch; `node_based -> simple` scheitert sowohl via API (`409`) als auch bei direktem SQL-`UPDATE`; `Release` nach kleinster Parameteränderung ohne neuen Preview scheitert mit `409`.
- [ ] **IDS-Roundtrip-Test:** Import einer offiziellen buildingSMART-IDS-Beispieldatei → `RuleIR` → Re-Export nach IDS XML erzeugt ein gegen das offizielle IDS-XSD valides Dokument.
