# Architektur & Kontext: `next-bim-suite`

> Technischer & organisatorischer Projektrahmen (Kurzbeschreibung in `README.md`, Spielregeln in `AGENTS.md`, vollständige Anforderungs- & Entscheidungsbasis in `docs/BASELINE.md`, aktueller Stand in `docs/HANDOFF.md`).

---

## 1. Zielgruppe, Vision & Nutzung
- **Zielgruppe:** Professionelle Baubeteiligte — primär Architekten, Entwurfsverfasser, Fachplaner (Tragwerk, TGA, Brandschutz), BIM-Koordinatoren und Kalkulatoren/AVA-Planer (auch ohne tiefes BIM-Spezialwissen); perspektivisch Prüfingenieure & Behörden.
- **Produktkern:** Modulare OpenBIM-Web-Plattform, die Einstiegshürden radikal senkt („5-Sekunden-Einstieg“) und **Standard-Mapping, 100 % deterministische Modellanreicherung (4 Stufen), semantische und 3D-geometrische Modellprüfung, Split-Screen-Auswertung und Kollaboration** in einem System vereint.
- **Orthogonale 2×2-Projektsteuerung (Progressive Disclosure):** Zwei unabhängige Achsen je Projekt — **Kollaboration (`Single-User` vs. `Multi-User`)** × **Governance-Strenge (`Schnellstart` vs. `Governance`)** — ermöglichen sowohl sofortiges Arbeiten ohne Setup-Zwang als auch strenge Meilenstein-/AIA-Governance mit 4-stufigem Issue-Lifecycle (3. Instanz im Multi-User-Betrieb, `Gelöst = Geschlossen` im Single-User-Betrieb).

---

## 2. Prototyp-Scope auf einen Blick
- **Voll funktionaler Kern:** IFC2x3/IFC4-Upload + Model-Health-Check + Upload-Limits, Bürostandard-Mapping (versionierte Profile, lokal gepinntes Basis-Wörterbuch + optionaler bSDD/UCM-Sync), Projektkontext (inkl. Bundesland & Pflichtparameter wie Gebäudeklasse), Anreicherung Stufe 1 (Merkmale) & Stufe 4 (Mengenbausteine) mit 1:1-Traceability, **AIA/IDS-Prüfung (`UC-03`, hybrider IDS→Regel-IR-Pfad + In-Memory-`ifctester`)**, **neutrale Mengenermittlung (`UC-02`, inkl. Fenster-/Türlisten)**, **volle DIN-277:2021-08-Flächenlisten (`UC-05`: `BGF, KGF, NRF` getrennt nach Regelfall/Sonderfall aus modellseitigen `IfcSpace`/`IfcSpatialZone`-Objekten, `KGF = BGF − NRF`)**, 3D-Viewer (Server-Meshes als Single Geometry Truth) + Power-BI-Split-Screen, Form-Wizard (Semantik + Geometrie, 3D-Selection-Filtervorschläge, Plausibilitätscheck & Live-3D-Preview), **KI-Assistent (HITL) über internen MCP-Server** (alle 3 KI-Modi), ursachengenauer **2-Schritt-Snapshot-Delta-Vergleich** (inkl. manueller Zwischen-Snapshots), getrennte Issue- & Mengen-Reports (**PDF via Typst, Excel, CSV, BCF 2.1/3.0, IDS, JSON**), Staging-CDE & Sammel-Issues (N → 1).
- **Gezielte Beispiel-Szenarien (echter Code, begrenzter Scope):**
  - **Planungskoordination (`UC-01`, Prio 10):** 2-Modell-Hard-Clash (Architektur vs. TGA, Toleranz in mm, Durchbruchs-Gruppierung, BCF).
  - **Anreicherung Stufe 2:** Wenige generische virtuelle 3D-Bauteil-Typen (Extrusion/Offset, stabile Hash-ID, Regel-Pop-up).
  - **Anreicherung Stufe 3:** Kontaktflächen nur Wand ↔ Raum (`IfcSpace ↔ IfcWall` inkl. Öffnungsabzug → Malerfläche; weitere vorbereitet).
  - **Bauordnung / B-Plan (`UC-06`, Prio 5):** 5 LBO/B-Plan-Regeln (Belichtung ≥ 1/8, Raumhöhe ≥ 2,40 m, Brüstungshöhe, B-Plan-Gebäudehöhe, 2D-Grenzabstand `0,4 H`) inkl. `IfcSite`-Z-Raycast (Hanglagen-fähig) + Referenzkoten-Fallback & Transparenz-Katalog.
  - **Design Transfer / MVD (`UC-04`, Prio 8):** Schema-erhaltender MVD-IFC-Export auf `L0`-Basis (`originär` vs. `angereichert`, Rück-Mapping).
  - **Visueller Node-Editor:** Kuratierter Core-Satz (~10–15 Nodes auf der gemeinsamen JSON-Regel-IR).
  - **OpenCDE-Connector:** Standardkonformer Adapter (Documents + BCF 3.0) gegen lokalen OpenCDE-Mock-Server.
- **Klick-Dummies (UI-Stub):** GAEB/AVA-Positionszuordnung, One-Button-CAD-Plugin-Preview (virtuelles Regel-Pop-up echt), Migrations-Wizard/`.cset`-Tab, In-App-Notification-Feed.
- **Bewusst `Später` / `Out-of-Scope`:** 19 Non-MVP-Use-Cases (`UC-07`..`UC-25`, inkl. voller MBO/SächsBO-Brandschutz-/Barrierefreiheits-Pakete), externe MCP-Clients, CAD-interne Eingabeart-Doku, Regel-Teamzuweisung, echtes CAD-Desktop-Plugin, Self-Service-Billing-UI, 2D-CAD-Plangrafik-Symbole, XBau-API, `.cset`-Parser, `iFrame`, Python-SDK, IFC-Converter, natives `.rvt`.

---

## 3. Tech-Stack, Lizenzrahmen & Hosting
- **Architekturstil:** Modularer Monolith (API & Domain-Kern) + asynchrone, prozessisolierte Geometrie-/Engine-Worker-Queues.
- **Backend & Engine:** **Python 3.12+ (FastAPI, Pydantic v2)**, **Polars** (primäre spaltenorientierte Tabular-/DAG-Engine für Sekunden-Re-Runs auf Semantik-/Attribut-/Mengenregeln), gezielte **Rust-/PyO3-Hot-Paths** (z. B. DAG-Evaluation, Spatial-Broadphase/`parry3d`, Snapshot-Diffing), **Typst** (Rust, Apache-2.0) für druckbare PDF-Berichte; Tooling via `uv` & `ruff`.
- **OpenBIM-/Geometrie-Worker (prozessisoliert für Crash-/OOM-Robustheit):** **IfcOpenShell + OpenCASCADE (OCCT) + `ifctester` (IDS) + `bcf`** (erzeugt auch die Viewer-Meshes als alleinige Geometrie-Wahrheit).
- **Frontend:** **TypeScript + React** + **Three.js** (optional mit MPL-2.0-Viewer-Helfern) + **React Flow (MIT)** + **TanStack Table**.
- **Persistenz (FACT/DIM bzw. DATA/AUX) & durchgängige Mandanten-Isolation:**
  - **`StoragePort`-Adapter (BLOB/RAW & Parquet-Dateien):** Im Prototyp (lokal & Single-VPS) direkt auf gemountetem Docker-Dateisystem-Volume; im Multi-Node-Cloud-Ausbau per Config auf Managed **EU-S3** umschaltbar. Serverseitig erzwungener Namespace `tenants/<tenant_id>/projects/<project_id>/...` hinter RLS-geprüftem Storage-Service.
  - **PostgreSQL** (`tenant_id` + RLS): DIM/AUX-Daten (Mandanten, Projekte, Nutzer/Rollen, Liefer-/Meilenstein-Matrix, Regelwerke Draft/Release, gepinnte Wörterbuch-Snapshots, Issues, Snapshot-Manifeste, Audit-Logs).
  - **Parquet + Polars:** FACT-Daten (unverändertes `L0 Raw` + Transformationssicht `L0n`, `L1 Mapped`, `L2 Enriched`, `L3 Validated`).
  - **Valkey (`BSD-3-Clause`):** Prioritäts-Queues (*kleinste Gruppe zuerst*), Progress-Streaming, Cache.
- **KI-Gateway & interner MCP-Server:** Plattformeigener **MCP-Server (im Prototyp rein tool-intern)** + OpenAI-kompatibler LLM-Adapter für alle 3 Projekt-Modi (**Ohne KI / EU-API+AVV / lokales LLM** wie Ollama/vLLM) mit Datenminimierung/PII-Filter, Prompt-Injection-Schutz, HITL-Draft-Gate und Audit-Log.
- **Lizenzgrenze:** Permissive Lizenzen (`MIT, Apache-2.0, BSD, ISC, PostgreSQL, Zlib`) frei; `LGPL-2.1/3.0` & `MPL-2.0` zulässig unter Einhaltung aller Verbreitungspflichten (insb. für Self-Hosting-Container & Frontend: dynamische Austauschbarkeit, Lizenztexte/NOTICE, Source-Offer) + CI-SBOM-Check; **GPL & AGPL strikt verboten**.
- **Hosting, Skalierung & Hardware-Richtwerte (Dual-Mode, Low-Ops für 1–3 Personen):**
  - Ein einziger Docker-Stack mit HTTPS (`Caddy`/`Traefik`), identisch betreibbar auf **EU-VPS / Container-Web-Hosting** (Richtwert Prototyp-VPS: ~8 vCPU / 24–32 GB RAM / NVMe) **und 1:1 lokal (`docker compose up`)** ohne externen Hoster (Laptop ab 16 GB RAM, 32 GB empfohlen; KI-Modus 3 produktiv auf separatem GPU-Host). *(Kein klassisches Shared-Webhosting.)*
  - Zielgröße Prototyp (**S**): IFC bis ~300 MB, ~100k Elemente, 2–4 Fachmodelle, 5–20 gleichzeitige Nutzer (1–5 Mandanten) → skalierbar auf **L** (1 GB+, 500k+ Elemente, 50+ Mandanten via Managed Postgres/EU-S3, horizontale Worker & **optionales Self-Hosting-Container-Bundle**).

---

## 4. Geplante Ordnerstruktur & Befehle

*(Wird in Stufe 2 detailliert und ab Stufe 3 im Code umgesetzt; aktuell existiert noch kein produktiver Code unter `src/`.)*

```text
docs/
  BASELINE.md           # Verbindliche, konsistenzgeprüfte Single Source of Truth (Stufe 1)
  CONTEXT.md            # Technischer & organisatorischer Projektrahmen (diese Datei)
  HANDOFF.md            # Sitzungsübergabe & aktueller Stand
  architecture/         # Software-Architektur (Stufe 2)
    README.md           # Zentrales Rahmen-Dokument mit Links
    adr/                # Architecture Decision Records (ADR-001 bis ADR-007+)
    modules/            # Eigenständige Modul-Blueprints
    contracts/          # Regel-IR JSON-Schema, OpenAPI 3.1, MCP-Tools JSON-Schema
src/                    # Geplant ab Stufe 3: backend/, worker/, rust_core/, frontend/
tests/                  # Geplant ab Stufe 3: Unit-, Integrations-, Cross-Tenant-, Determinismus- & IFC-Tests
```

- **Geplante Befehle (ab Implementierungsstart / Stufe 3):**
  - Lokaler Vollstart: `docker compose up --build` *(noch nicht eingerichtet)*
  - Backend-/Engine-Tests: `uv run pytest` *(noch nicht eingerichtet)*
  - Rust-Hot-Path-Tests: `cargo test` *(noch nicht eingerichtet)*
  - Frontend-Tests & Build: `npm test && npm run build` *(noch nicht eingerichtet)*
  - Aktive Repo-Checks: `.github/workflows/pr-check.yml` (Secret-/`.env`-Check bei PRs)

---

## 5. Zentrale Grundentscheidungen („Warum so und nicht anders?“)
1. **Modularer Monolith + prozessisolierte Worker-Queues statt Microservices:** Hohe Entwicklungsgeschwindigkeit und konsistente Transaktionen für ein Kleinteam (1–3 Personen), während C++/OCCT-Geometrie-Jobs gegen Segfaults/OOM isoliert und horizontal skalierbar bleiben.
2. **Python + Polars + Rust-Hot-Paths:** `IfcOpenShell`/`ifctester`/OCCT bilden das reifste OpenBIM-Ökosystem (inkl. IDS & BCF), ergänzt um ein ausgereiftes Python-MCP-SDK; Rust (`Polars`, `Pydantic v2`, `Typst`, `PyO3`-Crates) liefert die Performance für Sekunden-Updates auf Attribut-/Mengenregeln, Spatial-Broadphase und PDF-Erzeugung ohne zweite Tabular-Engine.
3. **FACT/DIM-Datentrennung (`StoragePort` + PostgreSQL + Parquet/Polars) mit durchgängiger Mandantentrennung:** Trennt große Modell-Fakten sauber von Governance-/Stammdaten, spart einen AGPL-Object-Store im Prototyp (Docker-Volume lokal/VPS → EU-S3 im Ausbau) und garantiert Non-Destructive Layers (`L0` unverändert + `L1–L3`) sowie exakte 2-Schritt-Delta-Vergleiche.
4. **Eine gemeinsame deterministische JSON-Regel-IR für Semantik UND Geometrie:** Bildet als Obermenge sowohl das semantische IDS-Subset (inkl. In-Memory-`ifctester`-Abnahme) als auch 3D-Geometrieprüfungen, Mapping, Anreicherung und MVD-Filter ab — verhindert Drift zwischen Form-Wizard, Node-Editor, KI-Assistent und Engine.
5. **Server-Geometrie als Single Source of Truth:** Der OCCT-Worker erzeugt die Viewer-Meshes gleich mit; Server-Prüfung und Browser-Viewer zeigen exakt dieselbe Geometrie ohne doppelten Browser-Parse großer IFCs.
6. **Interner MCP-Server (Draft-Only) für alle 3 KI-Modi:** Erzwingt technisch Datenminimierung, Prompt-Injection-Schutz, Projekt-KI-Policies (inkl. Offline-Wörterbuch bei „Ohne KI“) und Human-in-the-Loop mit Live-3D-Preview.
7. **Gezielte Beispiel-Szenarien + Klick-Dummies statt abgespeckter Architektur:** Beweist alle 6 MVP-Use-Cases (`UC-01`..`UC-06`) und 4 Anreicherungsstufen auf der echten Ziel-Architektur ohne monatelange CAD-Kernel- oder Desktop-SDK-Randfälle.
8. **Saubere Lizenz-Governance statt AGPL/GPL-Risiken:** Verzicht auf AGPL/GPL-Komponenten (Storage-Adapter statt AGPL-Store, Valkey unter BSD-3-Clause) und geregelte LGPL/MPL-Compliance (Lizenztexte, Source-Offer, dynamische Austauschbarkeit + CI-SBOM) sichern SaaS-Betrieb und optionales Self-Hosting-Bundle rechtlich ab.
