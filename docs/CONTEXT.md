# Architektur & Kontext: `next-bim-suite`

> Technischer & organisatorischer Projektrahmen (Kurzbeschreibung in `README.md`, Spielregeln in `AGENTS.md`, vollständige Anforderungs- & Entscheidungsbasis in `docs/BASELINE.md`, aktueller Stand in `docs/HANDOFF.md`).

---

## 1. Zielgruppe, Vision & Nutzung
- **Zielgruppe:** Professionelle Baubeteiligte — primär Architekten, Entwurfsverfasser, Fachplaner (Tragwerk, TGA, Brandschutz), BIM-Koordinatoren und Kalkulatoren/AVA-Planer (auch ohne tiefes BIM-Spezialwissen); perspektivisch Prüfingenieure & Behörden.
- **Produktkern:** Modulare OpenBIM-Web-Plattform, die Einstiegshürden radikal senkt („5-Sekunden-Einstieg“) und **Standard-Mapping, 100 % deterministische Modellanreicherung (4 Stufen), semantische/3D-geometrische Modellprüfung, Split-Screen-Auswertung und Kollaboration** in einem System vereint.
- **Nutzungsmodi (Progressive Disclosure):** Sowohl reibungslos im **Single-User-/Schnellstart-Profil** als auch im vollen **Multi-User-/Governance-Profil** (Mandanten, Rollen, Sandbox-Quality-Gate, 4-stufiger Issue-Lifecycle mit 3. Instanz) nutzbar.

---

## 2. Prototyp-Scope auf einen Blick
- **Voll funktionaler Kern:** IFC2x3/IFC4-Upload + Model-Health-Check, selbstlernendes Bürostandard-Mapping (bSDD/UCM), Anreicherung Stufe 1 (Merkmale) & Stufe 4 (Mengenbausteine) mit 1:1-Traceability, **AIA/IDS-Prüfung**, **neutrale Mengenermittlung** (inkl. Fenster-/Türlisten), **DIN-277-Flächenlisten**, 3D-Viewer + Power-BI-Split-Screen, Form-Wizard (inkl. 3D-Selection → Filtervorschläge & Live-3D-Preview), **KI-Assistent (HITL) auf Basis eines eigenen MCP-Servers** (alle 3 KI-Modi), ursachengenauer **Snapshot-Delta-Vergleich**, Basis-Exporte (**PDF, Excel, CSV, IDS, JSON, BCF 2.1/3.0**), leichte Staging-CDE & 4-Stufen-Issue-Lifecycle.
- **Gezielte Beispiel-Szenarien (echter Code, begrenzter Scope):**
  - **Planungskoordination (Prio 10):** 2-Modell-Hard-Clash (Architektur vs. TGA, Toleranz in mm, Durchbruchs-Gruppierung, BCF).
  - **Anreicherung Stufe 2:** Wenige generische virtuelle 3D-Bauteil-Typen (Extrusion/Offset, Regel-Pop-up).
  - **Anreicherung Stufe 3:** Kontaktflächen nur Wand ↔ Raum (`IfcSpace ↔ IfcWall` inkl. Öffnungsabzug → Malerfläche; weitere vorbereitet).
  - **Bauordnung / B-Plan (Prio 5):** 5 einfache LBO-Regeln inkl. Transparenz-Katalog.
  - **Design Transfer / MVD (Prio 8):** Schema-erhaltender MVD-IFC-Export (`originär` vs. `angereichert`).
  - **Visueller Node-Editor:** Kuratierter Core-Satz (~10–15 Nodes auf der gemeinsamen JSON-Regel-IR).
  - **OpenCDE-Connector:** Standardkonformer Adapter (Documents + BCF 3.0) gegen lokalen OpenCDE-Mock-Server.
- **Klick-Dummies (UI-Stub):** GAEB/AVA-Positionszuordnung, One-Button-CAD-Plugin-Preview (virtuelles Regel-Pop-up echt), Migrations-Wizard/`.cset`-Tab, In-App-Notification-Feed.
- **Bewusst `Später` / `Out-of-Scope`:** 19 Non-MVP-Use-Cases aus `UseCases.xlsx` (inkl. voller MBO/SächsBO-Brandschutz-/Barrierefreiheits-Pakete), echtes CAD-Desktop-Plugin, Self-Service-Billing-UI, 2D-CAD-Plangrafik-Symbole, XBau-API, `.cset`-Parser, `iFrame`, Python-SDK, IFC-Converter, natives `.rvt`.

---

## 3. Tech-Stack, Lizenzrahmen & Hosting
- **Architekturstil:** Modularer Monolith (API & Domain-Kern) + asynchrone, prozessisolierte Geometrie-/Engine-Worker-Queues.
- **Backend & Engine:** **Python 3.12+ (FastAPI, Pydantic v2)**, **Polars / DuckDB** für Sekunden-Re-Runs, gezielte **Rust-/PyO3-Hot-Paths** (z. B. DAG-Evaluation, Spatial-Broadphase/`parry3d`, Snapshot-Diffing), **Typst** (Rust, Apache-2.0) für druckbare PDF-Berichte; Tooling via `uv` & `ruff`.
- **OpenBIM-/Geometrie-Worker (prozessisoliert):** **IfcOpenShell + OpenCASCADE (OCCT) + `ifctester` (IDS) + `bcf`**.
- **Frontend:** **TypeScript + React** + **Three.js / `web-ifc` (MPL-2.0)** + **React Flow (MIT)** + **TanStack Table**.
- **Persistenz (FACT/DIM bzw. DATA/AUX):**
  - `S3`-kompatibler Blob-Storage (lokal **MinIO**, Cloud **EU-S3**): unveränderliche Original-IFCs, Geometrie-/Mesh-Caches, Exporte.
  - **PostgreSQL** (`tenant_id` + RLS): DIM/AUX-Daten (Mandanten, Projekte, Nutzer/Rollen, Regelwerke Draft/Release, Issues, Snapshots, Audit-Logs).
  - **Parquet + Polars/DuckDB:** FACT-Daten (Bauteil-Fakten, Layer `L0–L3`, Mengen, Kontaktflächen, Prüfbefunde).
  - **Redis / Valkey:** Prioritäts-Queues (*kleinste Gruppe zuerst*), Progress-Streaming, Cache.
- **KI-Gateway & MCP:** Eigener **MCP-Server** + OpenAI-kompatibler LLM-Adapter für alle 3 Projekt-Modi (**Ohne KI / EU-API+AVV / lokales LLM** wie Ollama/vLLM) mit strikter Datenminimierung und technischem HITL-Draft-Gate.
- **Lizenzgrenze:** MIT / Apache-2.0 / BSD / MPL-2.0 sowie streng prozessisolierte LGPL-2.1/3.0 zulässig; **GPL & AGPL strikt verboten**.
- **Hosting & Skalierung (Dual-Mode, Low-Ops für 1–3 Personen):**
  - Ein einziger Docker-Stack mit HTTPS (`Caddy`/`Traefik`), identisch betreibbar auf **EU-VPS / Container-Web-Hosting** (z. B. Hetzner Cloud / Coolify / EU-PaaS) **und 1:1 lokal (`docker compose up`)** ohne externen Hoster. *(Kein klassisches Shared-Webhosting.)*
  - Zielgröße Prototyp (**S**): IFC bis ~300 MB, ~100k Elemente, 2–4 Fachmodelle, 5–20 gleichzeitige Nutzer (1–5 Mandanten) → nahtlos skalierbar auf **L** (1 GB+, 500k+ Elemente, 50+ Mandanten via Managed Postgres/S3 & horizontale Worker).

---

## 4. Geplante Ordnerstruktur & Befehle

*(Wird in Stufe 2 detailliert und ab Stufe 3 im Code umgesetzt; aktuell existiert noch kein produktiver Code unter `src/`.)*

```text
docs/
  BASELINE.md           # Verbindliche Single Source of Truth (Stufe 1)
  CONTEXT.md            # Technischer & organisatorischer Projektrahmen (diese Datei)
  HANDOFF.md            # Sitzungsübergabe & aktueller Stand
  architecture/         # Software-Architektur (Stufe 2)
    README.md           # Zentrales Rahmen-Dokument mit Links
    adr/                # Architecture Decision Records
    modules/            # Eigenständige Modul-Blueprints
    contracts/          # Regel-IR JSON-Schema, OpenAPI 3.1, MCP-Tools JSON-Schema
src/                    # Geplant ab Stufe 3: backend/, worker/, rust_core/, frontend/
tests/                  # Geplant ab Stufe 3: Unit-, Integrations-, Determinismus- & IFC-Tests
```

- **Geplante Befehle (ab Implementierungsstart / Stufe 3):**
  - Lokaler Vollstart: `docker compose up --build` *(noch nicht eingerichtet)*
  - Backend-/Engine-Tests: `uv run pytest` *(noch nicht eingerichtet)*
  - Rust-Hot-Path-Tests: `cargo test` *(noch nicht eingerichtet)*
  - Frontend-Tests & Build: `npm test && npm run build` *(noch nicht eingerichtet)*
  - Aktive Repo-Checks: `.github/workflows/pr-check.yml` (Secret-/`.env`-Check bei PRs)

---

## 5. Zentrale Grundentscheidungen („Warum so und nicht anders?“)
1. **Modularer Monolith + isolierte Worker-Queues statt Microservices:** Ein Kleinteam (1–3 Personen) gewinnt hohe Entwicklungsgeschwindigkeit und konsistente Transaktionen, während absturzanfällige C++/OCCT-Geometrie-Jobs sauber isoliert und horizontal skalierbar bleiben.
2. **Python + Rust-Hot-Paths statt reinem TypeScript oder .NET:** `IfcOpenShell`/`ifctester`/OCCT bilden das reifste OpenBIM-Ökosystem (inkl. IDS, BCF & MCP); Rust (`Polars`, `Pydantic v2`, `Typst`, `PyO3`-Crates) schließt gezielt die Performance-Lücke für Sekunden-Live-Updates, Spatial-Broadphase und PDF-Erzeugung.
3. **FACT/DIM-Datentrennung statt 11 isolierter Modul-DBs oder 4 Modell-Kopien:** Trennt hochvolumige analytische Modell-Fakten (Parquet/Polars) sauber von Governance-/Stammdaten (PostgreSQL) und unveränderlichen Dateien (S3) — ermöglicht echte Non-Destructive Layers (`L0–L3`) und ursachengenaue Delta-Vergleiche.
4. **Eine gemeinsame deterministische JSON-Regel-IR für alle Eingabewege:** Verhindert Drift zwischen Form-Wizard, Node-Editor, KI/MCP-Assistent, IDS-Import und Engine — und erlaubt Live-3D-Previews gegen „deterministisch falsche“ KI-Regeln.
5. **KI-Assistent über eigenen MCP-Server (Draft-Only):** Eine einzige, auditierbare und policy-gesteuerte Tool-Grenze für internen AI-Wizard und externe KI-Clients erzwingt technisch Datenschutz (Datenminimierung) und Human-in-the-Loop.
6. **Gezielte Beispiel-Szenarien + Klick-Dummies statt abgespeckter Architektur:** Alle 6 MVP-Use-Cases und 4 Anreicherungsstufen werden auf der echten Ziel-Architektur bewiesen, ohne den Prototyp durch generische CAD-Kernel-, Desktop-Plugin- oder Drittsystem-Randfälle zu blockieren.
7. **Dual-Mode Container-Deployment statt Shared-Webhosting oder Kubernetes-Zwang:** C++/BRep-Worker erfordern Container/VPS; ein einzelner Compose-Stack mit Caddy/Traefik funktioniert identisch im günstigen EU-Web-Hosting und lokal ohne Cloud-Abhängigkeit.
8. **Strikte Prozessisolation für LGPL & Verbot von GPL/AGPL:** Sichert langfristige kommerzielle SaaS-Verwertbarkeit trotz Nutzung führender Open-Source-BIM-Engines.
