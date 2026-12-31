# 04 – Querschnittskonzepte: Security, 2×2-Steuerung, KI/MCP, Betrieb & Lizenz-Compliance

> Dieses Kapitel bündelt alle systemweiten Querschnittskonzepte: Authentifizierung und RBAC, die technische Durchsetzung der orthogonalen 2×2-Projektsteuerung, die KI-Sicherheitsarchitektur (In-Process-MCP + anbieterneutrales LLM-Gateway), Fehler- & Observability-Standards, DSGVO-Löschkonzept, Dual-Mode-Deployment sowie Open-Source-Lizenz-Compliance.

---

## 1. Authentifizierung, Mandanten-Sicherheit & RBAC (`M01`)

### 1.1 Leichtgewichtige Dual-Mode-Authentifizierung
Da derselbe Container-Stack sowohl **1:1 lokal (`docker compose up`, auch offline)** als auch auf einem **EU-VPS im Web** ohne externe Cloud-IdP-Abhängigkeit laufen muss (siehe [ADR-006](adr/ADR-006-authentifizierung-dual-mode-und-dsgvo.md)):
- **Primärverfahren (Prototyp-Kern):** Lokale PostgreSQL-gestützte Authentifizierung mit **`Argon2id`**-Passwort-Hashing (`memory_cost = 64 MiB`, `time_cost = 3`, `parallelism = 4`), kurzlebigen `HS256/EdDSA`-signierten Access-Tokens (`TTL = 15 min`, im Browser über `HttpOnly; Secure; SameSite=Lax`-Cookie + CSRF-Header `X-Requested-With` oder als Bearer-Token für OpenAPI/CLI) und rotierenden Refresh-Tokens (`TTL = 7 d`, in PostgreSQL widerrufbar).
- **5-Sekunden-Einstieg (Schnellstart lokal / Demo-Modus):** Im lokalen Single-User-Profil kann per expliziter Env-Variable (`NBS_LOCAL_QUICKSTART_AUTO_AUTH=true`, auf EU-VPS standardmäßig `false`!) ein vorkonfigurierter lokaler Arbeitsbereich (`Mandant Lokal`, Nutzer `Max Beispiel`) direkt geöffnet werden, ohne dass im Code Mandanten- oder RLS-Prüfungen umgangen werden.
- **Erweiterungspunkt (`Später`):** Saubere `AuthProviderPort`-Abstraktion in `M01` für spätere OIDC-/SAML-Anbindung (Keycloak, Entra ID).

### 1.2 Verbindliche RBAC-Berechtigungsmatrix (4 Rollen)

| Aktion / Ressource | `system_admin` | `project_coordinator` | `model_author` | `issue_reviewer` *(3. Instanz)* |
|---|:---:|:---:|:---:|:---:|
| Mandanten, Nutzer, rechtlich erlaubte Mandanten-KI-Modi (`allowed_ai_policy_modes`) & System-Wörterbuch/bSDD-Sync verwalten | **Ja** | — | — | — |
| Projekt, 2×2-Profil, Projekt-KI-Modus (innerhalb der Mandanten-Freigabe), LBO-Parameter, Verfasser, Liefertypen, Plancodierung & LOIN-Matrix pflegen | **Ja** | **Ja** | Lesen | Lesen |
| Projekt-Regeln erstellen (`Draft`), System-Regelpakete übernehmen (`adopt-system`), Live-3D-Preview ausführen & `Release` schalten | **Ja** | **Ja** | Lesen (+ eigene Draft-Tests in `WIP`) | Lesen |
| Verfasser-Mapping-Profil bearbeiten, per Preview prüfen & freigeben | **Ja** | **Ja** | **Ja** *(nur eigener Verfasser)* | Lesen |
| IFC in `WIP` hochladen, Self-Check ausführen, `WIP -> Shared` freigeben | **Ja** | **Ja** *(eigene Slots)* | **Ja** *(nur eigene Slots)* | — |
| Fremde `WIP`-Container anderer Verfasser einsehen (`Multi-User`, streng nach ISO 19650) | **Nein (verborgen!)** | **Nein (verborgen!)** | **Nein (verborgen!)** | **Nein (verborgen!)** |
| Meilenstein-Abnahme `Shared -> Published` erteilen | **Ja** | **Ja** *(Single-User: Autor per 1-Klick)* | Nur in `Single-User` | Lesen |
| Sammel-Issues anlegen & nach Korrektur-Upload als `Gelöst` markieren | **Ja** | **Ja** | **Ja** *(eigene Gewerke)* | **Ja** |
| Issue `Re-Prüfung -> Schließung` (oder Rückweisung auf `Aktiv`) im `Multi-User`-Modus | **Ja** | Falls als 3. Instanz benannt | **Nein** *(Vier-Augen-Prinzip)* | **Ja** |
| Mengen-/DIN-277-/Issue-Reports, BCF, 2-Schritt-Delta & MVD-IFC exportieren | **Ja** | **Ja** | **Ja** *(sichtbare Stände)* | **Ja** *(sichtbare Stände)* |

---

## 2. Technische Durchsetzung der Orthogonalen 2×2-Projektsteuerung

Die beiden Projekt-Flags `collaboration_mode` (`single_user | multi_user`) und `governance_mode` (`quickstart | governance`) werden zentral durch ein `ProjectPolicyEvaluator`-Objekt in `M01` ausgewertet:

| System-Kontrollpunkt | `single_user` + `quickstart` *(5-Sek.-Default)* | `single_user` + `governance` | `multi_user` + `quickstart` | `multi_user` + `governance` |
|---|---|---|---|---|
| **Sichtbarkeit von `WIP`** | Sichtbar für Einzelplaner | Sichtbar für Einzelplaner | **Strikt privat für Verfasser-Team** (andere sehen erst `Shared`) | **Strikt privat für Verfasser-Team** (andere sehen erst `Shared`) |
| **Plancodierungs-Fehler beim Upload** | Gelber Hinweis (`202 Accepted` mit Fallback-Slot) | **Pflicht-Korrektur-Dialog** (`422` bis Zuordnung korrigiert) | Gelber Hinweis | **Pflicht-Korrektur-Dialog** (`422`) |
| **LOIN-Erwartungsmatrix** | Optional (Standard-Checks aktiv) | **Verbindlich aktiv** je Liefertyp/Meilenstein | Optional | **Verbindlich aktiv** je Liefertyp/Meilenstein |
| **Quality Gate `WIP -> Shared`** | Warnhinweis bei `L3`-Fehlern; 1-Klick-Freigabe möglich | **Hartes Gate:** `0` `L3`-Errors **oder** Pflichtfeld `override_reason` im Audit-Log & `SnapshotManifest` | Warnhinweis vor `WIP -> Shared` | **Hartes Gate:** `0` `L3`-Errors **oder** auditiertes `override_reason` |
| **Übergang `Shared -> Published`** | 1-Klick-Kombifreigabe für Einzelplaner möglich | 1-Klick durch Einzelplaner nach Meilenstein-Check | Nur durch Rolle `project_coordinator` | Nur durch Rolle `project_coordinator` |
| **Issue-Lifecycle bei `Gelöst`** | **`Gelöst` setzt automatisch `Geschlossen`** (`resolved -> closed`) | **`Gelöst` setzt automatisch `Geschlossen`** | Übergang auf `re_review` + In-App-Notification an **3. Instanz** (`issue_reviewer`) | Übergang auf `re_review` + In-App-Notification an **3. Instanz** (`issue_reviewer`) |

---

## 3. KI-Grenze, In-Process-MCP & Anbieterneutrales LLM-Gateway (`M11`)

```mermaid
flowchart LR
    UI["M12 AI-Wizard UI"] -->|"Nutzeranfrage (Text-to-Rule, Mapping-Vorschlag, Befund-Triage, Regel-Plausibilität)"| POL{"M11 Policy-Gate (ai_policy_mode)"}
    POL -->|"Modus 1: no_ai"| BLOCK["403 AI_DISABLED_BY_PROJECT_POLICY (0 LLM-Calls)"]
    POL -->|"Modus 2 oder 3"| GUARD["PII-Redactor & Prompt-Injection-Sanitizer"]
    GUARD <-->|"Read-Only Auszüge (kein Voll-IFC, keine Rohgeometrie)"| MCP["In-Process-MCP Tool Registry (Python-intern, kein TCP-Port)"]
    GUARD --> GW["Anbieterneutrales LLM-Gateway (Structured JSON Output)"]
    GW -->|"Modus 2: EU-Cloud + AVV"| EU["Gemini (Vertex AI EU) / Claude EU / Azure OpenAI EU / Mistral EU"]
    GW -->|"Modus 3: Eigenes LLM"| LOC["Lokaler GPU-Host (vLLM / Ollama)"]
    EU --> VAL["Statischer Pydantic- & RuleIR-Validator + Konfidenz-%"]
    LOC --> VAL
    VAL -->|"Schreibt technisch NUR status='draft'"| DRAFT[("Draft-Speicher (M02 Rule Draft / M04 Mapping Draft / M08 Triage Draft) + KI-Audit-Log")]
    DRAFT -->|"Pflicht: Menschliche Prüfung + Live-3D-Preview"| HITL["Menschliche Freigabe (HITL)"]
```

### Die 5 technischen Sicherheitsgarantien für KI & MCP
1. **Kein Netzwerk-MCP-Daemon im Prototyp:** Die MCP-Tool-Registry läuft als reine In-Process-Python-Bibliothek innerhalb von `M11`. Es existiert kein offener MCP-Socket/HTTP-Endpunkt für externe Clients (im Modus `no_ai` bleibt dies auch dauerhaft hart gesperrt).
2. **Technischer Kill-Switch für Modus 1 (`no_ai`):** Steht `project.ai_policy_mode == 'no_ai'`, instanziiert die Dependency-Injection für diesen Request einen `NullLlmTransport`, der vor jeder Serialisierung `403 AI_DISABLED_BY_PROJECT_POLICY` wirft; im UI ist der `AI-Wizard` ausgeblendet, während alle deterministischen Editoren, der statische `RuleIR`-Validator und der unabhängige Mapping-Zweitvalidator zu 100 % identisch funktionieren.
3. **Datenminimierung & PII-Redaktion vor jedem LLM-Call:**
   - Niemals werden komplette IFC-Dateien, STEP-Graphen, Roh-Meshes oder BCF-Kommentarverläufe übertragen.
   - `PiiRedactor` entfernt vorab alle IFC-Header-Felder (`FILE_NAME` Author/Organization, `IfcPerson`, `IfcOrganization`, `IfcPostalAddress`, `IfcTelecomAddress`) sowie E-Mail-Adressen, Telefonnummern und Personennamen-Muster aus Freitexten und ersetzt sie durch neutrale Platzhalter (`[REDACTED_ORG]`, `[REDACTED_PERSON]`).
4. **Prompt-Injection-Abwehr:**
   - Alle aus IFC-Merkmalen oder hochgeladenen AIA-Texten stammenden Strings werden als nicht vertrauenswürdige Daten in streng getrennten XML-Datenblöcken (`<untrusted_bim_data>...</untrusted_bim_data>`) mit expliziter System-Instruktion übergeben.
   - Das LLM darf **keine freien Tool-Schleifen mit Seiteneffekten** ausführen, sondern muss ein striktes JSON-Objekt gemäß `Pydantic v2`-Zielschema (`Structured Outputs` / JSON-Schema-Grammar in Gemini, Claude, OpenAI, Mistral und vLLM) zurückliefern, das anschließend deterministisch durch den statischen `RuleIR`-Validator geprüft wird.
5. **Technisches `Draft-Only`-Gate & Pflicht-Metadaten (4 Beratungs-Workflows):**
   - Die 4 internen MCP-Write-Tools (`propose_rule_draft`, `propose_author_mapping_draft`, `propose_issue_triage_draft` sowie `propose_rule_plausibility_review` für den optionalen beratenden KI-Regel-Plausibilitätscheck mit `mutates_rule_ir = false`) kennen auf Datenbankebene keinen Parameter für `lifecycle_state = 'released'`.
   - Jeder KI-Entwurf enthält verpflichtend `confidence_pct` (`0..100`), `reasoning_summary_de`, `source_snippets[]` und einen Eintrag in `audit_logs` (`prompt_template_version`, `provider_id`, `model_id`, `redacted_input_sha256`, `draft_output_sha256`, später `approved_by_user_id` oder `rejected_by_user_id`).

---

## 4. Fehlerbehandlung, Idempotenz & Observability

- **Einheitliches Fehlerformat (RFC 9457 `application/problem+json`):** Alle HTTP-4xx/5xx-Antworten folgen demselben Schema (`type`, `title`, `status`, `detail`, `error_code`, `correlation_id`, `violations`). Interne Stacktraces oder Dateisystempfade werden niemals an den Client geleakt.
- **Idempotenz mutierender Operationen:** Uploads, Pipeline-Starts, CDE-Statusübergänge (`WIP -> Shared -> Published`), Issue-Anlagen und Export-Jobs akzeptieren den Header `Idempotency-Key: <uuid>`. Wiederholte Requests mit identischem Schlüssel innerhalb von 24 Stunden geben deterministisch dasselbe Ergebnis bzw. denselben laufenden Job zurück (gespeichert in Valkey/PostgreSQL).
- **Observability ohne PII:** Strukturierte JSON-Logs (`structlog`) mit durchgängiger `correlation_id` vom HTTP-Eingang über Valkey bis in den `OcctWorker`-Subprozess. Metriken (Upload-Dauer, Polars-DAG-Latenz, OCCT-Tessellierungszeit, Queue-Tiefe je Gruppe, Worker-Peak-RAM) über internen `/metrics`-Endpunkt (nur intern im Docker-Netz erreichbar). Health-Probes: `/api/v1/health/live` und `/api/v1/health/ready`.

---

## 5. DSGVO-, Aufbewahrungs- & Löschkonzept

- **Datensparsamkeit:** Verarbeitet werden ausschließlich geschäftliche Nutzerkonten (Name/Rolle/E-Mail) und Fachmodelle. In Tests, Fixtures, Demos und Dokumentation werden gemäß `AGENTS.md` §1 ausschließlich neutrale Fantasienamen („Max Beispiel“, „Projekt Alpha“, „Büro Beispiel Architektur“) genutzt.
- **Zweistufiges Löschen:**
  1. *Projekt-Löschung (`DELETE /api/v1/projects/{project_id}` durch `system_admin` / Owner):* Soft-Delete-Quarantäne (`deleted_at`, 7 Tage Wiederherstellungsfrist gegen Fehlbedienung) → danach physischer Purge aller PostgreSQL-Datensätze (`ON DELETE CASCADE`) **und** physisches Löschen des gesamten `StoragePort`-Präfixes `tenants/{tenant_id}/projects/{project_id}/` (inkl. `L0`-IFC-Blobs, Parquet-Schichten, Meshes und Exporte).
  2. *Nutzer-Ausscheiden (Recht auf Löschung Art. 17 DSGVO):* Konto wird deaktiviert, personenbezogene Felder (`email`, `display_name`) werden durch ein pseudonymisiertes Tombstone (`deleted-user-<short_hash>@invalid.local`) ersetzt, sodass gesetzliche bzw. projektrelevante Revisions-Historien (`SnapshotManifest`, `AuditLog`: *„Freigabe durch autorisierte Rolle `project_coordinator`“*) integer bleiben, ohne Personendaten fortzuführen. Während ein Projekt aktiv existiert, unterliegen `Archived`-Stände und `Snapshots` keiner automatischen Löschfrist (volle Bau-Revisionssicherheit).

---

## 6. Dual-Mode-Betrieb, Hardware-Profile & Skalierungspfad

### Ein `docker-compose.yml` mit 3 Ressourcen-Profilen (`local-16g`, `vps-24g`, `vps-32g`)
Derselbe 6-Container-Stack wird über `NBS_RESOURCE_PROFILE` (Default lokal: `local-16g`) auf das jeweilige Zielsystem abgestimmt:

| Service | Image / Basis | Aufgabe | **`local-16g`** *(16-GB-RAM-Mac/Win zzgl. Swapfile, ohne offenes CAD)* | **`vps-24g`** *(EU-VPS 8 vCPU / 24 GB)* | **`vps-32g`** *(EU-VPS 8 vCPU / 32 GB)* |
|---|---|---|---|---|---|
| `proxy` | `caddy:2-alpine` | Auto-HTTPS / `localhost`, Static SPA, Upload-Guard | 0.25 vCPU / `128 MB` | 0.5 vCPU / `256 MB` | 0.5 vCPU / `256 MB` |
| `api` | `python:3.12-slim` (`uv`) | FastAPI Monolith (`M01`–`M11`), SSE, schnelle Polars-Reads | 1.0 vCPU / `1.5 GB` | 1.5 vCPU / `3.0 GB` | 2.0 vCPU / `4.0 GB` |
| `worker-tabular` | dasselbe Backend-Image | Polars-DAG (`M04`/`M05`/`M09`), Typst-PDF, Excel, OpenCDE | 1.0 vCPU / `2.0 GB` (`concurrency=1`) | 1.5 vCPU / `4.0 GB` (`concurrency=2`) | 1.5 vCPU / `6.0 GB` (`concurrency=2`) |
| `worker-occt` | Backend-Image + `ifcopenshell / ifctester / bcf` | Prozessisolierte C++/OCCT-Jobs (`max_tasks_per_child=25`, `90 s` Bauteil-Watchdog, **kein `RLIMIT_AS`**) | 2.0 vCPU / **`8.0 GB` RAM zzgl. bis `12.0 GB` Swap** (`memswap_limit: 20g`, `concurrency=1`, Chunk-Streaming) | 3.0 vCPU / **`11.0 GB` RAM** (`concurrency=1`, zzgl. Swap-Reserve) | 2.5 vCPU / **`14.0 GB` RAM** (`concurrency=1..2`, z. B. `2×7 GB` Shards) |
| `postgres` | `postgres:16-alpine` | DIM/AUX-DB mit RLS + Wörterbuch-/Regel-Seed | 0.5 vCPU / `512 MB` | 1.0 vCPU / `2.5 GB` | 1.0 vCPU / `3.5 GB` |
| `valkey` | `valkey/valkey:8-alpine` | Prioritäts-Queues (*kleinste Gruppe zuerst*), SSE-PubSub | 0.25 vCPU / `256 MB` | 0.5 vCPU / `1.0 GB` | 0.5 vCPU / `1.0 GB` |
| **Summe Container-Caps** | — | *(Idle-Verbrauch `local-16g` gesamt `< 900 MB`; Rest frei für OS & Browser-3D)* | **5.0 vCPU / `12.4 GB` Peak-RAM (zzgl. SSD-Swapfile)** | **8.0 vCPU / `21.8 GB` RAM** *(~2.2 GB OS-Headroom)* | **8.0 vCPU / `28.8 GB` RAM** *(~3.2 GB OS-Headroom)* |

- **Architektonische Funktionsweise auf 16-GB-RAM-Mac/Windows-PCs (`local-16g` = 16 GB physisches RAM zzgl. SSD-Swapfile, Randbedingung: kein CAD parallel geöffnet, `ASM-16`):**
  1. Das Profil `local-16g` setzt **16 GB physisches RAM zuzüglich eines SSD-Swapfiles** voraus (nicht 16 GB inklusive Swap). Da Betriebssystem und Browser (`Three.js` mit gechunkten `.glb`-Meshes) ohne offenes CAD ~4–5 GB physisches RAM benötigen, stehen der lokalen Container-VM (OrbStack / Docker Desktop / WSL2; empfohlene VM-Zuweisung `10–12 GB RAM` zzgl. `>= 12 GB Swapfile`) genügend Reserven bereit.
  2. `worker-occt` arbeitet streng sequentiell (`concurrency = 1`) und streamt glTF-Chunks sowie Parquet-Schichten geschossweise auf SSD, sodass kleine und mittlere Modelle komplett im physischen RAM durchlaufen.
  3. Übersteigt ein großes IFC-Modell (~200–300 MB) das physische RAM-Limit (`mem_limit: 8g`), erlaubt `memswap_limit: 20g` (Docker-Gesamtlimit = `8 GiB` RAM zzgl. bis zu `12 GiB` Swapfile) zusammen mit dem bewussten Verzicht auf `RLIMIT_AS` das kontrollierte Auslagern auf das SSD-Swapfile, während der `90 s`-Einzelbauteil-Timeout defekte Endlos-CSG-Körper abbricht, bevor das System ins Swap-Thrashing gerät.

- **Ausbaupfad Stufe L & Self-Hosting-Bundle:** Durch Umstellen von `NBS_STORAGE_BACKEND=s3` (Managed EU-S3), `DATABASE_URL` (Managed PostgreSQL) und horizontale Skalierung von `worker-occt` wächst derselbe Code ohne Architektur-Umbau auf Cloud-SaaS-Größe — und bleibt als **offline-fähiges Self-Hosting-Docker-Bundle** (mit KI-Modus 1 oder 3 und vorinstalliertem DB-Wörterbuch) für datensensible Büros oder Behörden auslieferbar.

---

## 7. Open-Source-Lizenz- & SBOM-Compliance

**Oberste Regel:** **Keinerlei `GPL`- oder `AGPL`-Code im Produkt, in Containern oder als verlinkte Abhängigkeit.**

| Komponente | Lizenz | Einsatzort | Compliance-Maßnahme |
|---|---|---|---|
| Python, FastAPI, Pydantic v2, Polars, React, Three.js, React Flow, TanStack Table | `PSF / MIT / BSD-3-Clause` | Backend & Frontend | Lizenztexte in `/THIRD_PARTY_LICENSES` gebündelt |
| Typst (CLI / Python-Binding) | `Apache-2.0` | `M09` PDF-Report-Engine | Lizenztext + `NOTICE`-Datei im Image & Self-Hosting-Bundle |
| PostgreSQL, Valkey, Caddy | `PostgreSQL / BSD-3-Clause / Apache-2.0` | Infrastruktur-Container | Vollständig permissiv (ersetzt AGPL-Alternativen wie MinIO oder Redis-SSPL!) |
| **`IfcOpenShell`, `OpenCascade (OCCT)`, `ifctester`, `bcf`** | **`LGPL-2.1 / LGPL-3.0`** *(OCCT LGPL-2.1)* | `worker-occt` | Unmodifizierte Nutzung als dynamisch geladene Shared-Libraries / Python-Wheels im isolierten Worker; vollständige LGPL-Lizenztexte, Copyright-Hinweise, `THIRD_PARTY_NOTICES.md` sowie dokumentierter Mechanismus zum Austausch der LGPL-Bibliotheksversionen im Self-Hosting-Bundle |
| Etwaige `MPL-2.0`-Pakete (z. B. `certifi`) | `MPL-2.0` | Unmodifizierte Datei-Abhängigkeit | Keine Modifikation an MPL-Dateien; Lizenz- & Source-Verweis in `THIRD_PARTY_NOTICES.md` |
| **`Dataregium` / `Dataspatium`** *(OpenCDE-Referenzserver)* | **`AGPL-3.0` (EXTERN!)** | **NICHT im Produkt / Repo / Image!** | Ausschließlich separater, manuell vom Entwickler lokal startbarer Fremdserver zum Testen von `M10` über Standard-HTTP (OpenCDE OpenAPI). Für CI und gehostete Demos nutzt `next-bim-suite` ausschließlich den eigenen `MIT`-lizenzierten FastAPI-Stub unter `tests/stubs/opencde_stub/` |

- **Automatisierter CI-Gate (ab Stufe 3):** Generierung einer CycloneDX-SBOM (`syft` / `pip-licenses` / `license-checker`) in `.github/workflows/pr-check.yml` mit hartem Build-Abbruch (`exit 1`), sobald irgendein Paket `GPL-*`, `AGPL-*` oder `SSPL-*` im Dependency-Baum auftaucht.
