# Modul-Blueprint `M01`: Projects, Mandants & User Manager

## 1. Steckbrief & Prototyp-Scope
- **Modul-ID & Paketpfad:** `M01` · `src/backend/modules/m01_projects_auth/`
- **Empfohlener Feature-Branch (Stufe 3):** `feat/m01-projects-auth` (Meilenstein `MS-1`)
- **Prototyp-Einstufung:**
  - `Prototyp-Kern (voll)`: Mandantenverwaltung (inkl. rechtlich freigegebener KI-Modi `allowed_ai_policy_modes` & `Settings`), Dual-Mode-AuthN (Argon2id + Cookie/JWT), 4 RBAC-Rollen, Projektkontext (Bundesland + Regelpaket-Vorschlag, LBO-Pflichtparameter, orthogonales 2×2-Steuerungsprofil, Projekt-KI-Modus 1–3 innerhalb der Mandanten-Freigabe, `Use cases`-Katalog), zentrales `AuditLog`, DSGVO-Lösch-Workflow (ohne automatische Löschfrist für `Archived`-Stände aktiver Projekte).
  - `Klick-Dummy / Stub-Mock`: Persistenter `In-App-Notification-Feed` (`GET /api/v1/notifications`, `is_stub_mock: true`, ersetzt im Prototyp externen SMTP-Versand).
  - `Später`: `Subscriptions`-/Billing-UI (DB-Tabelle vorbereitet), externe OIDC-/SAML-IdP-Adapter hinter `AuthProviderPort`.
- **Erlaubte DAG-Abhängigkeiten (`j < 1`):** Ausschließlich `M00` (`Shared Kernel`: `TenantContext`, `StoragePort`, `DbSessionPort`, `ProblemDetails`). **Null** Abhängigkeiten auf `M02`–`M12`.
- **Explizite Nicht-Ziele:** Keine Plancodierungs-Auswertung, keine LOIN-/Regel-Speicherung, kein IFC-Dateizugriff, kein direkter LLM-Aufruf.

---

## 2. Öffentliche Verträge & Schnittstellen (Contracts-First)

### 2.1 Internes Python-Service-Interface (`ProjectAuthFacade`)
```python
class ProjectAuthFacade(Protocol):
    async def authenticate_token(self, raw_token: str) -> TenantContext: ...
    async def get_project_policy(self, ctx: TenantContext, project_id: UUID) -> ProjectPolicySnapshot: ...
    def assert_permission(self, ctx: TenantContext, action: PermissionAction, resource_owner_author_id: UUID | None = None) -> None: ...
    async def append_audit_log(self, ctx: TenantContext, entry: AuditEventCreate) -> UUID: ...
    async def push_in_app_notification(self, ctx: TenantContext, recipient_user_id: UUID, event_type: str, message_de: str) -> UUID: ...
```
- **`ProjectPolicySnapshot` (Immutable Value Object für `M02`–`M11`):** Enthält `project_id`, `collaboration_mode` (`single_user | multi_user`), `governance_mode` (`quickstart | governance`), `ai_policy_mode` (`no_ai | eu_cloud_avv | local_llm`), `llm_provider_profile`, `federal_state`, `building_class`, `max_building_height_m`, `reference_elevation_m`, `site_boundary_geojson`, `project_crs_transform`.

### 2.2 HTTP-Endpunkte (`contracts/openapi.yaml`)
- `GET /api/v1/health/live`, `GET /api/v1/health/ready` (`engine_container_digest`)
- `POST /api/v1/auth/login`, `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`, `GET /api/v1/auth/me`
- `GET /api/v1/tenant/settings`, `PATCH /api/v1/tenant/settings` (`allowed_ai_policy_modes`, nur `system_admin`), `GET /api/v1/use-cases`
- `GET /api/v1/projects`, `POST /api/v1/projects` (`Idempotency-Key`), `GET /api/v1/projects/{project_id}`, `PATCH /api/v1/projects/{project_id}` (`ProjectPatchRequest`), `DELETE /api/v1/projects/{project_id}`
- `GET /api/v1/notifications` (`x-prototype-status: stub-mock`)

### 2.3 Determinismus- & Idempotenz-Regeln
- `POST /api/v1/projects` ist über `Idempotency-Key` idempotent.
- `ProjectPolicyEvaluator` entscheidet rein funktional (ohne Uhrzeit- oder Zufallseinfluss) alle 2×2-Entscheidungen (`requires_mandatory_naming_fix`, `hides_wip_from_other_authors`, `requires_hard_quality_gate`, `auto_closes_resolved_issues`).

---

## 3. Interne Komponenten & Paketstruktur
```text
src/backend/modules/m01_projects_auth/
├── api.py                  # FastAPI-Router & Cookie/Bearer-Extractor
├── auth_provider.py        # AuthProviderPort + LocalArgon2JwtAdapter + LocalQuickstartGuard
├── policy_evaluator.py     # Zentrale 2x2-Matrix- & RBAC-Entscheidungslogik (rein funktional)
├── service.py              # Projekt-CRUD, Bundesland->System-Regelpaket-Hinweis, DSGVO-Purge
├── audit_writer.py         # Append-Only Audit-Log-Service
├── notifications_stub.py   # In-App-Notification-Feed (Stub-Mock ohne SMTP)
├── models.py               # SQLAlchemy/SQL-Tabellen (tenants, users, projects, audit_logs, ...)
└── schemas.py              # Pydantic-v2-DTOs synchron zu openapi.yaml
```

---

## 4. Datenhoheit & Persistenz-Zugriff
- **Exklusiver Schreibbesitz (PostgreSQL):** `tenants`, `tenant_project_settings`, `use_case_catalog`, `project_active_use_cases`, `users`, `tenant_memberships`, `refresh_tokens`, `subscriptions`, `projects`, `in_app_notifications`, `audit_logs`.
- **`StoragePort`-Zugriff:** Ausschließlich `delete_project_prefix(ctx, project_id)` im asynchronen DSGVO-Purge-Job nach Ablauf der Soft-Delete-Quarantäne (`ASM-09`).

---

## 5. Edge-Cases, Limits & Fehlercodes (`ProblemDetails`)
- **`401 AUTH_INVALID_CREDENTIALS` / `401 AUTH_TOKEN_EXPIRED`:** Konstante Antwortzeit via Dummy-Argon2-Verify bei unbekannter E-Mail (verhindert User-Enumeration).
- **`403 RBAC_FORBIDDEN`:** Rolle fehlt für angeforderte Operation (z. B. `model_author` versucht `Shared -> Published` in `multi_user`).
- **`500 QUICKSTART_AUTO_AUTH_UNSAFE_BIND` (Startup-Guard):** Ist `NBS_LOCAL_QUICKSTART_AUTO_AUTH=true`, während der Server auf eine Nicht-Loopback-Adresse exponiert ist (`NBS_PUBLIC_HOST != localhost`), verweigert der Prozess den Start (`ASM-08`).
- **Fehlende LBO-Pflichtparameter:** Wird `federal_state` gesetzt oder `UC-06` aktiviert, liefert `ProjectDTO` fehlende Pflichtparameter (`building_class`, `max_building_height_m`, `reference_elevation_m` / `site_boundary_geojson`) strukturiert im Feld `missing_required_parameters[]` zurück, blockiert aber im `quickstart`-Modus nicht das Speichern.

---

## 6. Mock-Strategie für isolierte Parallelentwicklung
- `M01` benötigt keinerlei Mocks höherer Module (`j < 1` = nur `M00`).
- Für alle abhängigen Module (`M02`–`M11`) exportiert `M01` eine fertige In-Memory-Testimplementierung `FakeProjectAuthFacade` (`tests/fakes/fake_m01.py`), mit der sich alle 4 Kombinationen der 2×2-Matrix und alle 3 KI-Modi per Einzeiler in Unit-Tests umschalten lassen.

---

## 7. Konkrete Test- & Abnahmekriterien (DoD)
- [ ] **2×2-Matrix-Volltest:** Parametrisierter Pytest über alle 4 Kombinationen `(single_user|multi_user) × (quickstart|governance)` × alle 4 RBAC-Rollen (16 Permutationen).
- [ ] **Cross-Tenant-RLS-Isolationstest:** Nutzer aus `Tenant B` liest/patcht/löscht `project_id` aus `Tenant A` → PostgreSQL-RLS liefert `0` Zeilen (`404 PROJECT_NOT_FOUND`, kein Metadaten-Leak).
- [ ] **DSGVO-Purge- & Nutzer-Tombstone-Test:** Nach Projekt-Purge existieren unter `tenants/{t}/projects/{p}/` im `StoragePort` `0` Dateien; nach Nutzer-Löschung sind `email` und `display_name` pseudonymisiert, `audit_logs` bleiben referenziell intakt.
- [ ] **Startup-Guard-Test:** `NBS_LOCAL_QUICKSTART_AUTO_AUTH=true` bei öffentlicher Domain bricht deterministisch beim Booten ab.
