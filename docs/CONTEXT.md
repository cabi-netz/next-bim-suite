# Architektur & Kontext: `next-bim-suite` (aka BimCore)

> Kompakter technischer & organisatorischer Projektrahmen. Die vollständige, quellenbereinigte Anforderungs- & Architektur-Spezifikation liegt in [BASELINE.md](BASELINE.md) (historische Quellenherkunft bei Bedarf in [BASELINE_PROVENANCE.md](BASELINE_PROVENANCE.md)), der aktuelle Sitzungsstand in [HANDOFF.md](HANDOFF.md), Arbeitsregeln in `AGENTS.md`.

---

## 1. Zielgruppe & Nutzung
- **Für wen:** Architekten, Fachplaner (Tragwerk, TGA, Brandschutz, Freianlagen), BIM-Koordinatoren und Kalkulatoren/AVA-Planer (auch ohne BIM-Spezialwissen); perspektivisch Prüfingenieure & Behörden.
- **Produktkern:** OpenBIM-Web-Plattform mit „5-Sekunden-Einstieg“, die **strukturiertes Anforderungsmanagement (AIA/LOIN), Verfasser-Mapping inkl. unabhängiger Zweitvalidierung, 100 % deterministische Modellanreicherung (4 Stufen), semantische & 3D-geometrische Modellprüfung, Split-Screen-Auswertung und ISO-19650-konforme CDE-Kollaboration** vereint (setzt konsistentes, „sauberes Arbeiten“ im jeweiligen Bürostandard voraus).
- **Projektsteuerung:** Orthogonale 2×2-Matrix aus **Kollaboration (`Single-User` vs. `Multi-User`)** × **Strenge (`Schnellstart` vs. `Governance`)** sowie vier ISO-19650-CDE-Container-Zyklen (`WIP → Shared → Published → Archived`) unabhängig vom inhaltlichen Modellstatus aus der Plancodierung.

## 2. Prototyp-Scope (Übersicht — Details in `docs/BASELINE.md` Kap. 2)
- **Voll im Kern:** IFC2x3/IFC4-Ingestion + Health-Check, **Anforderungsmanagement analog BIMQ** (Verfasser, Liefertypen, erweiterbare Plancodierung inkl. 15-teiliger Praxis-Vorlage, LOIN-Erwartungsmatrix mit Fremdelement-Check & automatischer Regel-/IDS-Ableitung), **Verfasser-Mapping in PostgreSQL + zentraler DB-Wörterbuchkatalog** (online mit bSDD/UCM-Sync + vorinstallierter DB-Basisbestand für Offline-Modus), **zweites unabhängiges deterministisches Verfahren zur Mapping-Validierung** (Geometrie-Signatur, Wertebereiche/Einheiten, Abdeckung, Zielschema-Kollisionsfreiheit), Anreicherung Stufe 1 & 4, AIA/IDS-Prüfung (`UC-03`), neutrale Mengenermittlung (`UC-02`), volle DIN 277:2021-08 (`UC-05`: `BGF, KGF, NRF` nach `R/S`), 3D-Split-Screen (Server-Meshes), gemeinsame Regel-Liste + Form-Wizard + Live-3D-Preview, interner KI-Assistent (In-Process-MCP über anbieterneutrales LLM-Gateway inkl. Gemini, alle 3 KI-Modi), 2-Schritt-Snapshot-Delta, Issue-/Mengen-Reports (Typst-PDF, Excel, CSV, BCF, IDS, JSON), ISO-19650-Staging-CDE & 4-Stufen-Issues.
- **Beispiel-Szenarien:** 2-Modell-Hard-Clash (`UC-01`), generische Extrusions-/Offset-Typen (Stufe 2), Wand↔Raum-Kontaktfläche (Stufe 3), 5 LBO/B-Plan-Regeln inkl. `IfcSite`-Z-Raycast (`UC-06`), schema-erhaltendes MVD-IFC (`UC-04`), ~10–15 Core-Nodes (Node-Editor), eigener OpenCDE-Connector (lokal getestet gegen externen Referenzserver `Dataregium` + kleiner eigener FastAPI-Stub für CI/Demo).
- **4 Klick-Dummies:** GAEB/AVA-Zuordnung, One-Button-CAD-Plugin-Preview, Migrations-Wizard/`.cset`-Tab, In-App-Notification-Feed *(Rest & `UC-07`..`UC-25` = `Später` / `Out-of-Scope`)*.

## 3. Tech-Stack, Lizenzrahmen & Hosting
- **Backend & Worker:** Modularer Monolith in **Python 3.12+ (FastAPI, Pydantic v2)** + **Polars** (Tabular-/DAG-Engine) + **Typst** (PDF, Apache-2.0) + prozessisolierte **`IfcOpenShell / OCCT / ifctester / bcf`**-Worker (Crash-/OOM-Schutz & Server-Viewer-Meshes als Single Geometry Truth). *Eigene Rust/PyO3-Crates erst benchmark-getrieben bei Bedarf.*
- **Frontend:** **TypeScript + React**, **Three.js**, **React Flow (MIT)**, **TanStack Table**.
- **Persistenz (FACT/DIM) & Mandanten-Isolation:** `StoragePort` (Docker-Volume lokal/VPS → Managed EU-S3 im Ausbau, Pfad `tenants/<tenant_id>/...`), **PostgreSQL** (`tenant_id` + RLS für DIM/AUX inkl. Verfasser-Mapping-Profilen, LOIN-Matrix & DB-Wörterbüchern), **Parquet + Polars** (FACT Layer `L0 Raw` unverändert + `L0n` + `L1–L3`), **Valkey (`BSD-3-Clause`)** (Prioritäts-Queue & Cache).
- **Lizenzen:** Permissive Lizenzen frei; `LGPL-2.1/3.0` & `MPL-2.0` mit erfüllten Verbreitungspflichten (Lizenztexte, Source-Offer, dynamische Austauschbarkeit + CI-SBOM); **GPL & AGPL im Produkt strikt verboten** (`Dataregium` nur als externer lokaler Dev-Testserver).
- **Hosting (Dual-Mode, 1–3 Pers. Low-Ops):** Ein Docker-Stack mit Caddy/Traefik-HTTPS und 3 Ressourcen-Profilen: **`local-16g`** für **1:1 Lokalbetrieb (`docker compose up` auf 16-GB-RAM-Mac/Windows zzgl. SSD-Swapfile, ohne offenes CAD, sequentielle Worker + Chunk-Streaming)** sowie **`vps-24g` / `vps-32g`** für **EU-VPS/Container-Web-Hosting** (~8 vCPU / 24–32 GB RAM); Ausbau auf Managed DB/EU-S3, Worker-Scaling (`S → L`) & **optionales Self-Hosting-Bundle**.

## 4. Ordnerstruktur & geplante Befehle
- **Struktur:** `docs/BASELINE.md` (bereinigte SSOT), `docs/BASELINE_PROVENANCE.md` (Quellen- & Entscheidungshistorie), `docs/CONTEXT.md`, `docs/HANDOFF.md`, `docs/architecture/` (Stufe 2: `README.md`, Kapitel `01–06`, `adr/ADR-001..007`, `modules/M01..M12`, `contracts/`), `src/` & `tests/` (ab Stufe 3: `backend/`, `worker/`, `frontend/`, optional später `rust_core/`).
- **Befehle:** Aktuell aktiv: `.github/workflows/pr-check.yml`. Geplant ab Stufe 3: `docker compose up --build`, `uv run pytest`, `npm test && npm run build`.

## 5. Zentrale Grundentscheidungen („Warum so und nicht anders?“)
1. **Modularer Monolith + isolierte OCCT-Worker:** Schnell für 1–3 Personen, isoliert C++-Geometrie-Crashes und skaliert über Worker-Queues.
2. **Vorkompilierte Rust-Power (Polars, Pydantic v2, Typst) vor Eigenbau:** Sekunden-Performance sofort ohne 4-Toolchain-Build-Zwang ab Tag 1.
3. **FACT/DIM über `StoragePort` + PostgreSQL + Parquet:** Spart AGPL-Object-Stores im Prototyp, speichert Verfasser-Mappings & Wörterbücher zentral in der DB und hält `L0` unverändert.
4. **LOIN-Matrix + eine JSON-Regel-IR + gemeinsame Regel-Liste (`einfach → node-basiert` nicht umkehrbar):** Verbindet BIMQ-artiges Anforderungsmanagement nahtlos mit Prüf-/Anreicherungsregeln ohne fragile Graph-Rückübersetzung.
5. **Deterministische Mapping-Zweitvalidierung & Slot-gescopte `stable_element_id`:** Fängt Fehl-Mappings und reale IFC-Tücken (Datei-Kopien, Duplikat-GUIDs, Nicht-`IfcRoot`) systematisch ab.
6. **Server-Meshes als Single Geometry Truth & ISO-19650-CDE-Zyklen:** Identische Geometrie in Prüfung und Viewer sowie normgerechte Trennung von Container-Zustand (`WIP/Shared/Published/Archived`) und inhaltlichem Modellstatus.
7. **In-Process-MCP (Draft-Only) + anbieterneutrales LLM-Gateway (inkl. Gemini):** Volle Projekt-Policy-Kontrolle für alle 3 KI-Modi ohne Modell-Lock-In oder Netzwerk-Overhead.
8. **Strikte Lizenz-Governance (kein GPL/AGPL im Produkt + geregelte LGPL/MPL-Compliance):** Sichert Cloud-SaaS, Self-Hosting-Bundle und die externe Dev-Nutzung des OpenCDE-Referenzservers rechtlich ab.
