# Architektur & Kontext: `next-bim-suite`

> Kompakter technischer & organisatorischer Projektrahmen. Die vollständige Anforderungs-, Scope- & Entscheidungsbasis (`UC-01`..`UC-25`, `E-01`..`E-22`) liegt in [BASELINE.md](BASELINE.md), der aktuelle Sitzungsstand in [HANDOFF.md](HANDOFF.md), Arbeitsregeln in `AGENTS.md`.

---

## 1. Zielgruppe & Nutzung
- **Für wen:** Architekten, Fachplaner (Tragwerk, TGA, Brandschutz), BIM-Koordinatoren und Kalkulatoren/AVA-Planer (auch ohne BIM-Spezialwissen); perspektivisch Prüfingenieure & Behörden.
- **Produktkern:** OpenBIM-Web-Plattform mit „5-Sekunden-Einstieg“, die **Standard-Mapping, 100 % deterministische Modellanreicherung (4 Stufen), semantische & 3D-geometrische Modellprüfung, Split-Screen-Auswertung und Kollaboration** vereint.
- **Projektsteuerung:** Orthogonale 2×2-Matrix aus **Kollaboration (`Single-User` vs. `Multi-User`)** × **Strenge (`Schnellstart` vs. `Governance`)**.

## 2. Prototyp-Scope (Übersicht — Details in `docs/BASELINE.md` Kap. 2)
- **Voll im Kern:** IFC2x3/IFC4-Ingestion + Health-Check, Mapping (versionierte Profile + lokal gepinntes Offline-Wörterbuch), Anreicherung Stufe 1 & 4, AIA/IDS-Prüfung (`UC-03`), neutrale Mengenermittlung (`UC-02`), volle DIN 277:2021-08 (`UC-05`: `BGF, KGF, NRF` nach `R/S`), 3D-Split-Screen (Server-Meshes), Form-Wizard + Live-3D-Preview, interner KI-Assistent (In-Process-MCP, alle 3 KI-Modi), 2-Schritt-Snapshot-Delta, Issue-/Mengen-Reports (Typst-PDF, Excel, CSV, BCF, IDS, JSON), Staging-CDE & 4-Stufen-Issues.
- **Beispiel-Szenarien:** 2-Modell-Hard-Clash (`UC-01`), generische Extrusions-/Offset-Typen (Stufe 2), Wand↔Raum-Kontaktfläche (Stufe 3), 5 LBO/B-Plan-Regeln inkl. `IfcSite`-Z-Raycast (`UC-06`), schema-erhaltendes MVD-IFC (`UC-04`), ~10–15 Core-Nodes (Node-Editor), OpenCDE gegen lokalen Mock-Server.
- **4 Klick-Dummies:** GAEB/AVA-Zuordnung, One-Button-CAD-Plugin-Preview, Migrations-Wizard/`.cset`-Tab, In-App-Notification-Feed *(Rest & `UC-07`..`UC-25` = `Später` / `Out-of-Scope`)*.

## 3. Tech-Stack, Lizenzrahmen & Hosting
- **Backend & Worker:** Modularer Monolith in **Python 3.12+ (FastAPI, Pydantic v2)** + **Polars** (Tabular-/DAG-Engine) + **Typst** (PDF, Apache-2.0) + prozessisolierte **`IfcOpenShell / OCCT / ifctester / bcf`**-Worker (Crash-/OOM-Schutz & Server-Viewer-Meshes als Single Geometry Truth). *Eigene Rust/PyO3-Crates erst benchmark-getrieben bei Bedarf (`E-22`).*
- **Frontend:** **TypeScript + React**, **Three.js**, **React Flow (MIT)**, **TanStack Table**.
- **Persistenz (FACT/DIM) & Mandanten-Isolation:** `StoragePort` (Docker-Volume lokal/VPS → Managed EU-S3 im Ausbau, Pfad `tenants/<tenant_id>/...`), **PostgreSQL** (`tenant_id` + RLS für DIM/AUX), **Parquet + Polars** (FACT Layer `L0 Raw` unverändert + `L0n` + `L1–L3`), **Valkey (`BSD-3-Clause`)** (Prioritäts-Queue & Cache).
- **Lizenzen:** Permissive Lizenzen frei; `LGPL-2.1/3.0` & `MPL-2.0` mit erfüllten Verbreitungspflichten (Lizenztexte, Source-Offer, dynamische Austauschbarkeit + CI-SBOM); **GPL & AGPL strikt verboten**.
- **Hosting (Dual-Mode, 1–3 Pers. Low-Ops):** Ein Docker-Stack mit Caddy/Traefik-HTTPS für **EU-VPS/Container-Web-Hosting** (~8 vCPU / 24–32 GB RAM) **und 1:1 lokal (`docker compose up`)**; Ausbau auf Managed DB/EU-S3, Worker-Scaling (`S → L`) & **optionales Self-Hosting-Bundle**.

## 4. Ordnerstruktur & geplante Befehle
- **Struktur:** `docs/BASELINE.md` (SSOT), `docs/CONTEXT.md`, `docs/HANDOFF.md`, `docs/architecture/` (Stufe 2: `README.md`, arc42 `01–04`, `adr/`, `modules/`, `contracts/`), `src/` & `tests/` (ab Stufe 3: `backend/`, `worker/`, `frontend/`, optional später `rust_core/`).
- **Befehle:** Aktuell aktiv: `.github/workflows/pr-check.yml`. Geplant ab Stufe 3: `docker compose up --build`, `uv run pytest`, `npm test && npm run build`.

## 5. Zentrale Grundentscheidungen („Warum so und nicht anders?“)
1. **Modularer Monolith + isolierte OCCT-Worker:** Schnell für 1–3 Personen, isoliert C++-Geometrie-Crashes und skaliert über Worker-Queues.
2. **Vorkompilierte Rust-Power (Polars, Pydantic v2, Typst) vor Eigenbau:** Sekunden-Performance sofort ohne 4-Toolchain-Build-Zwang ab Tag 1.
3. **FACT/DIM über `StoragePort` + PostgreSQL + Parquet:** Spart AGPL-Object-Stores im Prototyp, trennt Mandanten durchgängig und hält `L0` unverändert.
4. **Eine JSON-Regel-IR & gemeinsame Regel-Liste (`einfach` vs. `node-basiert`, Wechsel `einfach → node-basiert` nicht umkehrbar):** Hält alle Regeln übersichtlich in einer Liste und verhindert Drift ohne fragile Graph-zu-Formular-Rückübersetzung.
5. **Server-Meshes als Single Geometry Truth:** Identische Geometrie in OCCT-Prüfung und Browser-Viewer ohne doppelten Browser-IFC-Parse.
6. **In-Process-MCP (Draft-Only) für alle 3 KI-Modi:** Volle Projekt-Policy-Kontrolle (inkl. Offline-Wörterbuch) ohne Netzwerk-Overhead im Prototyp.
7. **Beispiel-Szenarien + Klick-Dummies auf echter Ziel-Architektur:** Beweist alle 6 MVP-Use-Cases ohne CAD-Kernel- oder Desktop-SDK-Sackgassen.
8. **Strikte Lizenz-Governance (kein GPL/AGPL + geregelte LGPL/MPL-Compliance):** Sichert Cloud-SaaS und späteres Self-Hosting-Bundle rechtlich ab.


<!-- markco-comments
{
  "version": 2,
  "comments": [
    {
      "id": "d616d611-7a9e-4b97-a9c7-87356edece27",
      "anchor": {
        "text": "versionierte Profile + lokal gepinntes Offline-Wörterbuch",
        "startLine": 12,
        "startChar": 67,
        "endLine": 12,
        "endChar": 124
      },
      "content": "warum nur lokal?\nMapping soll Verfasser zugeordnet sein und in der Datenbank gespeichert werden",
      "author": "Michael Pescht",
      "createdAt": "2026-12-29T19:28:54.811Z"
    },
    {
      "id": "4eafe5de-2c14-4516-aea6-0048e1e6693f",
      "anchor": {
        "text": "Prototyp-Scope",
        "startLine": 11,
        "startChar": 6,
        "endLine": 11,
        "endChar": 20
      },
      "content": "Zusätzlicher Punkt in diesem Abschnitt:\nFunktionalität zur Validierung des Mappings im Sinne eines zweiten unabhängigen Verfahrens",
      "author": "Michael Pescht",
      "createdAt": "2026-12-29T19:42:37.764Z"
    },
    {
      "id": "08274af3-0d0b-4f42-bdce-677cd88dd8e7",
      "anchor": {
        "text": "Offline-Wörterbuch",
        "startLine": 12,
        "startChar": 106,
        "endLine": 12,
        "endChar": 124
      },
      "content": "sollte je nach Modus auch online gespeichert werden",
      "author": "Michael Pescht",
      "createdAt": "2026-12-29T19:48:16.146Z",
      "orphaned": false
    }
  ]
}
-->