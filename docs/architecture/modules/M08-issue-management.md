# Modul-Blueprint `M08`: Issue Management (& BCF 2.1 / 3.0)

## 1. Steckbrief & Prototyp-Scope
- **Modul-ID & Paketpfad:** `M08` · `src/backend/modules/m08_issues/`
- **Empfohlener Feature-Branch (Stufe 3):** `feat/m08-issues-bcf` (Meilenstein `MS-4`)
- **Prototyp-Einstufung:**
  - `Prototyp-Kern (voll)`: Befund-Gruppierung (insb. aus `clash_zones_l3` & gleichartigen Regelverstößen), **Sammel-Issues (N→1)**, automatischer Lösungsvorschlag (`auto_resolve_suggested`) nach Korrektur-Upload inkl. Warnhinweis-Pflicht bei manuellem Übersteuern, **4-Stufen-Issue-Lifecycle** gemäß 2×2-Matrix (`active -> resolved -> re_review -> closed` mit **3. Instanz** im Multi-User-Modus bzw. `resolved == closed` im Single-User-Modus), Speicherung optionaler KI-Triage-Entwürfe (*Mangel / wohl keiner / Frage*), BCF 2.1 & BCF 3.0 Import/Export (`bcf`-Bibliothek).
  - `Klick-Dummy / Stub-Mock`: „In CAD selektieren“-Endpunkt (`GET /issues/{id}/cad-select-payload`, `is_stub_mock: true`, liefert echte `raw_global_id`s + Welt-Kamerakoordinaten für späteres CAD-Desktop-Plugin).
- **Erlaubte DAG-Abhängigkeiten (`j < 8`):** `M00` (`StoragePort`, `EventBusPort`), `M01` (2×2-Policy, RBAC 3. Instanz, In-App-Notification-Feed, Audit), `M06` (`L3` Befund-Schemas), `M07` (`ModelRevision` & `RevisionValidatedEvent`).
- **Explizite Nicht-Ziele:** Führt keine eigenen Modellprüfungen durch; erzeugt keine PDF-/Excel-/MVD-IFC-/GAEB-Exporte (`M09`).

---

## 2. Öffentliche Verträge & Schnittstellen (Contracts-First)

### 2.1 Internes Python-Service-Interface (`IssueManagementFacade`)
```python
class IssueManagementFacade(Protocol):
    async def bundle_findings_to_issue(self, ctx: TenantContext, project_id: UUID, req: IssueBundleCreate) -> IssueDTO: ...
    async def transition_issue(self, ctx: TenantContext, project_id: UUID, issue_id: UUID, req: IssueTransitionReq) -> IssueDTO: ...
    async def attach_ai_triage_draft(self, ctx: TenantContext, project_id: UUID, issue_id: UUID, draft: AiTriageDraft) -> IssueDTO: ...
    async def export_bcf_archive(self, ctx: TenantContext, project_id: UUID, version: Literal["2.1", "3.0"], issue_ids: list[UUID] | None) -> str: ...
    async def import_bcf_archive(self, ctx: TenantContext, project_id: UUID, bcf_stream: BinaryIO) -> list[IssueDTO]: ...
```

### 2.2 Konsumierte Events & HTTP-Endpunkte
- Abonniert `RevisionValidatedEvent` (`M07`) für den automatischen Abgleich offener Sammel-Issues.
- HTTP-Endpunkte: `GET/POST /api/v1/projects/{project_id}/issues`, `POST /issues/{issue_id}/transition`, `GET /issues/{issue_id}/cad-select-payload` (`stub-mock`).

---

## 3. Interne Komponenten & Paketstruktur
```text
src/backend/modules/m08_issues/
├── api.py                      # FastAPI-Router
├── grouping_service.py         # N->1 Bündelung (aus Clash-Zonen oder Mehrfachselektion im Split-Screen)
├── lifecycle_machine.py        # 4-Stufen-Automat gekoppelt an M01 ProjectPolicyEvaluator (Single vs. Multi-User)
├── auto_resolve_matcher.py     # Abonniert RevisionValidatedEvent -> prüft verknüpfte finding_ids in neuem L3
├── bcf_adapter.py              # BCF 2.1 (.bcfzip) & BCF 3.0 XML/JSON Serialisierung + Kamera-/Schnitt-Viewpoint
├── cad_plugin_stub.py          # Klick-Dummy-Payload fuer 'In CAD selektieren'
└── models.py                   # issues, issue_finding_links, issue_comments, issue_viewpoints
```

---

## 4. Datenhoheit & Persistenz-Zugriff
- **Exklusiver Schreibbesitz (PostgreSQL):** `issues`, `issue_finding_links`, `issue_comments`, `issue_viewpoints`.
- **Schreibzugriff (`StoragePort`):** BCF-Export-Archive & Viewpoint-Snapshot-PNGs unter `exports/{export_id}/...` bzw. `issues/{issue_id}/...`.
- **Read-Only:** `runs/{run_id}/l3_validated/findings_l3.parquet`, `clash_zones_l3.parquet`, `elements_l0.parquet` (für Rückauflösung `stable_element_id -> raw_global_id` im BCF-Viewpoint!).

---

## 5. Kernlogik, Edge-Cases & Fehlercodes (`ProblemDetails`)

```mermaid
stateDiagram-v2
    [*] --> active : Sammel-Issue (N->1) erstellt
    active --> active : Korrektur-Upload hat 0 verbleibende finding_ids -> setzt auto_resolve_suggested=true
    active --> resolved : Autor bestätigt 'Gelöst'
    resolved --> closed : Single-User-Modus ('Gelöst == Geschlossen' automatisch in derselben Transaktion!)
    resolved --> re_review : Multi-User-Modus (automatischer Übergang + In-App-Notification an 3. Instanz)
    re_review --> closed : 3. Instanz bestätigt Behebung (Vier-Augen-Prinzip)
    re_review --> active : 3. Instanz weist zurück (Mangel besteht fort)
```

- **Übersteuern bei fortbestehenden Befunden (`409 UNRESOLVED_FINDINGS_WARNING_REQUIRED`):** Versucht ein Autor, ein Sammel-Issue auf `resolved` zu setzen, obwohl im neuesten `L3`-Run desselben Slots noch mindestens `1` verknüpfte `finding_id` aktiv ist, lehnt die API den Request zunächst mit Warn-Details ab, bis der Nutzer explizit `acknowledge_unresolved_findings_warning = true` + Pflichtkommentar mitsendet (wird im `AuditLog` markiert).
- **Vier-Augen-Schutz (`403 THIRD_INSTANCE_REQUIRED`):** Im `Multi-User`-Modus darf der `assigned_author` (Verursacher/Bearbeiter) sein eigenes Issue niemals von `re_review` auf `closed` setzen.
- **Virtuelle `::virt::`-Elemente beim BCF-Export:** Da externe CAD-Systeme plattforminterne `::virt::`-IDs nicht kennen, löst `bcf_adapter` für jedes virtuelle Element automatisch `parent_stable_id -> raw_global_id` auf, sodass das Bauteil im Autoren-CAD trotzdem korrekt selektiert wird!

---

## 6. Mock-Strategie für isolierte Parallelentwicklung
- Testet gegen `FakeProjectAuthFacade` (`M01`), statische `findings_l3.parquet`-Fixtures (`M06`) und synthetische `RevisionValidatedEvent`-Aufrufe ohne laufendes `M07`.

---

## 7. Konkrete Test- & Abnahmekriterien (DoD)
- [ ] **N→1-Bündelung & Partial-Fix-Test:** Sammel-Issue aus `3` Clash-Befunden: Werden in Revision `01` nur `2` von `3` Clashes behoben, bleibt `auto_resolve_suggested = false` (`1` verbleibend); erst wenn alle `3` verschwunden sind, springt `auto_resolve_suggested = true`.
- [ ] **Single- vs. Multi-User-Lifecycle-Test:** In `single_user` schaltet `resolved` direkt auf `closed`; in `multi_user` landet das Issue in `re_review`, erzeugt einen Eintrag im In-App-Notification-Feed der 3. Instanz und verweigert dem Autor das Selbst-Schließen (`403`).
- [ ] **BCF 2.1 & 3.0 Roundtrip-Test:** Export eines Sammel-Issues inkl. Kamera-Viewpoint und Bauteil-`GlobalId`s → Re-Import erzeugt konsistente Topic-GUID, Kommentare und Bauteil-Referenzen.
