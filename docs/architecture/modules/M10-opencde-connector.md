# Modul-Blueprint `M10`: OpenCDE Connector (& Eigener CI-Contract-Stub)

## 1. Steckbrief & Prototyp-Scope
- **Modul-ID & Paketpfad:** `M10` · `src/backend/modules/m10_opencde/` + `tests/stubs/opencde_stub/`
- **Empfohlener Feature-Branch (Stufe 3):** `feat/m10-opencde` (Meilenstein `MS-5`)
- **Prototyp-Einstufung:** `Prototyp-Kern (Beispiel-Szenario)` — Komplett eigenständig und lizenzsauber (`MIT`-kompatibler Eigenbau) nach den öffentlichen **buildingSMART OpenCDE OpenAPI-Spezifikationen** implementierter Client/Adapter für:
  1. **OpenCDE Foundation API 1.0** (`/versions`, `/auth` OAuth2 Authorization-Code / Client-Credentials)
  2. **OpenCDE Documents API 1.0** (Dokument-Metadaten-Upload/-Abfrage & 2-Step-Signed-Download/Upload für freigegebene `Shared`/`Published`-Modelle)
  3. **buildingSMART BCF REST API 2.1 / 3.0** (Bidirektionaler Sync von Sammel-Issues, Kommentaren & Kamera-Viewpoints)
- **Erlaubte DAG-Abhängigkeiten (`j < 10`):** `M00` (`StoragePort`, `QueuePort`), `M01` (Auth/RBAC, Verschlüsselung hinterlegter Verbindungs-Tokens, Audit), `M07` (`ModelRevision` & `Snapshot` Read/Upload-Trigger), `M08` (`IssueManagementFacade` / BCF-DTOs). **Kein einziges anderes Backend-Modul hängt von `M10` ab** (echtes gekapseltes Blatt-Modul!).
- **Explizite Nicht-Ziele & Harte Lizenzgrenze (`ADR-007`):**
  - Der Open-Source-Referenzserver **`Dataregium` / `Dataspatium` (`AGPL-3.0`)** darf **niemals** in das Repository, in `docker-compose.yml`, in Container-Images oder in gehostete Umgebungen aufgenommen werden. Er dient ausschließlich als externer, vom Entwickler separat auf seinem Rechner gestarteter HTTP-Gegenpunkt für manuelle Interop-Tests.

---

## 2. Öffentliche Verträge & Schnittstellen (Contracts-First)

### 2.1 HTTP-Endpunkte (`contracts/openapi.yaml`)
- `GET /api/v1/projects/{project_id}/opencde/connections`, `POST /api/v1/projects/{project_id}/opencde/connections`
- `POST /api/v1/projects/{project_id}/opencde/sync` (`sync_scope = documents_push | documents_pull | bcf_bidirectional`)

### 2.2 Determinismus-, Sicherheits- & Idempotenz-Regeln
- Externe CDE-URLs werden gegen **SSRF (Server-Side Request Forgery)** gehärtet: Im EU-VPS-Produktionsmodus sind Loopback-, Link-Local- (`169.254.0.0/16` Cloud-Metadata!) und private RFC-1918-Zieladressen standardmäßig gesperrt (im lokalen Dev-Modus nur per expliziter Whitelist `NBS_OPENCDE_ALLOW_LOCAL_DEV_TARGETS=true` für `host.docker.internal` / lokalen Stub freigeschaltet!).
- BCF-Topics werden über ihre stabile `bcf_topic_guid` idempotent abgeglichen (`Upsert` nach `modified_date`, kein Duplizieren bei wiederholtem Sync).

---

## 3. Interne Komponenten & Paketstruktur
```text
src/backend/modules/m10_opencde/
├── api.py                      # FastAPI-Endpunkte fuer Verbindungsverwaltung & Sync-Trigger
├── ssrf_guard.py               # DNS-/IP-Validierung gegen Cloud-Metadata- & Intranet-SSRF
├── foundation_client.py        # OpenCDE Foundation 1.0 Discovery (/versions) & OAuth2-Token-Handling
├── documents_client.py         # OpenCDE Documents 1.0 Upload-Session & Download -> M07 WIP-Import
├── bcf_rest_client.py          # BCF 2.1 / 3.0 Topics, Viewpoints & Comments <-> M08 Issues
└── models.py                   # opencde_connections (verschluesselte Tokens), opencde_sync_logs

tests/stubs/opencde_stub/
└── app.py                      # Kleiner, 100 % eigener FastAPI-Contract-Stub fuer CI & Online-Demo (0 Zeilen AGPL!)
```

---

## 4. Datenhoheit & Persistenz-Zugriff
- **Exklusiver Schreibbesitz (PostgreSQL):** `opencde_connections`, `opencde_sync_logs`.
- **Delegierter Zugriff:** Übergibt heruntergeladene IFC-Dokumente regulär an `M07` (landen wie jeder Upload zunächst sicher in `WIP`!) und synchronisierte BCF-Topics an `M08`.

---

## 5. Edge-Cases, Limits & Fehlercodes (`ProblemDetails`)
- **`403 OPENCDE_TARGET_BLOCKED_SSRF`:** Verbindungsversuch auf `169.254.169.254` oder gesperrtes internes Subnetz wird vor TCP-Connect blockiert.
- **`409 OPENCDE_WIP_PUSH_FORBIDDEN`:** Versuch, eine unveröffentlichte `WIP`-Revision an eine externe CDE zu pushen — gemäß ISO 19650 dürfen nur `Shared`- oder `Published`-Snapshots nach außen synchronisiert werden!
- **`502 OPENCDE_REMOTE_CONTRACT_ERROR`:** Fremd-CDE verletzt das buildingSMART-OpenAPI-Schema oder liefert Timeout (`connect_timeout = 5 s`, `read_timeout = 60 s`); lokaler Projektzustand bleibt vollständig konsistent.

---

## 6. Mock-Strategie für isolierte Parallelentwicklung & CI
- **Stufe A (Unit & CI — immer aktiv):** Automatisierte Contract-Tests laufen gegen den eigenen FastAPI-Contract-Stub `tests/stubs/opencde_stub/app.py` (validiert alle Requests/Responses gegen die offiziellen buildingSMART-JSON-Schemas).
- **Stufe B (Lokaler Entwickler-Interop-Test — optional, rein extern):** Anleitung in `05-integration-golden-path-und-fahrplan.md` §4 zum Testen gegen ein separat außerhalb des Projektordners laufendes lokales `Dataregium` über `OPENCDE_TEST_BASE_URL`.

---

## 7. Konkrete Test- & Abnahmekriterien (DoD)
- [ ] **ISO-19650-Push-Schranke:** `documents_push` für eine `WIP`-Revision wird mit `409` abgewiesen; für eine `Shared`-Revision wird der Dokument-Transfer gegen den OpenCDE-Stub vollständig durchgeführt.
- [ ] **BCF-Bidirektional-Idempotenztest:** Zweimaliger `bcf_bidirectional`-Sync erzeugt keine doppelten Issues oder Kommentare.
- [ ] **SSRF-Schutztest:** URLs auf `http://169.254.169.254/latest/meta-data` und `http://127.0.0.1:5432` werden deterministisch mit `403` abgewiesen.
- [ ] **Lizenz-Reinheitstest:** `git ls-files` und `docker-compose.yml` enthalten null Referenzen oder Artefakte von `Dataregium`/`Dataspatium`.
