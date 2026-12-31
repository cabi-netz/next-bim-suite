# 05 – Integrations-, Zusammenführungs- & Verifikationsplan („Golden Path“)

> Dieses Kapitel definiert den verbindlichen End-to-End-Durchstich („Golden Path“), die Contract-Test-Strategie an allen Modulgrenzen, das Set anonymisierter synthetischer IFC-Test-Fixtures, das lokale Dev-/CI-Setup sowie den schrittweisen Meilenstein-Fahrplan für die parallele Umsetzung und Zusammenführung ab Stufe 3.

---

## 1. End-to-End-Durchstich („Golden Path“ des Prototyps)

Der **Golden Path** ist das verbindliche Abnahme-Szenario, das alle `Prototyp-Kern`-Module (`M01`–`M12`) in einem durchgängigen, automatisiert testbaren Ablauf verbindet (neutrales Testszenario: **„Projekt Alpha – Neubau Bürogebäude Haus 1“**, Mandant **„Büro Beispiel Planungsgemeinschaft“**, Autoren **„Max Beispiel (Architektur)“** und **„Erika Muster (TGA-HLSK)“**).

```mermaid
flowchart TD
    GP0["Schritt 0 (M01 + M02): Projekt Alpha anlegen (Multi-User + Governance, Bundesland DE-SN -> System-Regelpaket via adopt-system sofort als 'released' übernehmen, GK3, max_building_height_m=16.0), Verfasser ARC & HLS, 15-teilige Plancodierung & LOIN-Matrix aktivieren"]
    GP1["Schritt 1 (M07 -> M03 -> M04 -> M05 -> M06): TGA-Referenzmodell PRJ01-...-HLS-...-FM-TGA-...-00-E.ifc hochladen -> WIP -> Self-Check OK -> Freigabe auf Shared (Snapshot TGA_S1)"]
    GP2["Schritt 2 (M07 -> M03): Architekturmodell PRJ01-...-ARC-...-FM-ARC-...-00-E.ifc (inkl. Räumen, Fenstern, Türen, IfcSite-Hanggelände & 1 simulierten Duplikat-GUID) hochladen -> WIP"]
    GP3["Schritt 3 (M04): Verfasser-Mapping ARC -> L1 Mapped + Unabhängiger 4-fach-Zweitvalidator -> Klassifizierungs-Report prüfen & bestätigen"]
    GP4["Schritt 4 (M05): 4-Stufen-Anreicherung -> Stufe 1 (Malerfläche), Stufe 2 (virtueller Wandputz ::virt:: + Sockelleiste), Stufe 3 (Wand<->Raum netto), Stufe 4 (Mengen & volle DIN 277 R/S: KGF = BGF - NRF)"]
    GP5["Schritt 5 (M06): Prüfung -> LOIN/IDS (UC-03), 5 LBO-Regeln inkl. IfcSite-Z-Raycast (UC-06) & 2-Modell-Hard-Clash ARC vs. TGA-Shared (UC-01) -> L3 Validated"]
    GP6["Schritt 6 (M12 + M08 + M11): 3D-Split-Screen (Klick auf ::virt:: öffnet Regel-Pop-up; DIN-277-Tabelle filtert 3D), Clash-Zone zu Sammel-Issue (N->1) bündeln, optionale KI-Triage (Draft), BCF-Export"]
    GP7["Schritt 7 (M02 -> EventBus -> M07): Regel-Änderung via Form-Wizard (+ opt. KI-Plausibilitätscheck) -> Live-3D-Preview (PreviewReceipt) -> Release emittiert RuleReleasedEvent -> 'Refresh gefiltert' (nur VAL in < 3 s ohne Re-Parsing!)"]
    GP8["Schritt 8 (M07 + M08 + M09 + M10): Korrigiertes ARC-Modell Index 01 hochladen (opt. vorheriges WIP per Checkbox als WIP_checkpoint sichern) -> Auto-Vorschlag Issue 'Gelöst' -> 3. Instanz schließt Issue -> WIP -> Shared -> Published (Snapshot ARC_P2) -> 2-Schritt-Delta (ARC_S1 vs. ARC_P2 trennt CAD vs. Regel) -> Typst-PDFs (Issue & Mengen), Excel, MVD-IFC & OpenCDE-Sync"]

    GP0 --> GP1 --> GP2 --> GP3 --> GP4 --> GP5 --> GP6 --> GP7 --> GP8
```

### Verbindliche Abnahme-Assertions entlang des Golden Paths
1. **Immutability-Check:** `sha256(StoragePort.get_blob(arc_rev_00))` ist nach allen Mappings, Anreicherungen, `ifctester`-Läufen und MVD-IFC-Exporten bit-identisch mit dem Upload-Hash.
2. **Duplikat-GUID-Resilienz:** Die absichtlich doppelt vergebene `GlobalId` in `ARC` führt zu `health_report.codes` $\ni$ `DUPLICATE_GLOBAL_ID`, bricht den Import **nicht** ab und erhält zwei verschiedene deterministische `<slot_id>::ifcdup::...`-IDs.
3. **Single Geometry Truth & Traceability:** Das virtuelle Putz-Element in `L2` besitzt ein `.glb`-Server-Mesh, eine `<slot_id>::virt::<sha256>`-ID und liefert über `GET /api/v1/projects/{pid}/revisions/{rid}/elements/{stable_id}/trace` exakt `parent_stable_id`, `rule_id` und `rule_version`.
4. **DIN-277-Exaktheit (`UC-05`):** Für jedes Geschoss und getrennt nach `R` und `S` gilt exakt `KGF == BGF - NRF` und `NRF == sum(NUF1..7) + TF + VF`.
5. **2-Schritt-Delta-Trennung:** Zwischen `Snapshot A` (`ARC Rev 00`, `Lichte Raumhöhe >= 2.40 m`) und `Snapshot B` (`ARC Rev 01` mit verschobener Wand **und** verschärfter Regel `Lichte Raumhöhe >= 2.50 m`) weist das 2-Schritt-Delta die Wandverschiebung zu 100 % unter `delta_cad` und den neuen Raumhöhen-Befund zu 100 % unter `delta_rule` aus.

---

## 2. Contract-Test-Strategie an allen Modulgrenzen (Isolierte Modulentwicklung)

Damit jedes Modul `M01`–`M12` auf einem eigenen Feature-Branch **ohne fertige Nachbarmodule** entwickelt und verifiziert werden kann, gelten vier automatisierte Contract-Test-Ebenen:

| Test-Ebene | Geprüfter Vertrag | Werkzeug & Mechanismus | Wann ausgeführt? |
|---|---|---|---|
| **1. Schema- & IR-Contracts** | `contracts/rule-ir.schema.json` & `contracts/mcp-tools.schema.json` | `jsonschema` (Draft 2020-12) + `Pydantic v2`-Roundtrip gegen positive & negative Gold-Beispiele je Regeltyp (`loin_auto`, `mapping`, `enrichment_s1..s4`, `validation`, `mvd_filter`) | Bei jedem Commit in `M02`, `M04`, `M05`, `M06`, `M09`, `M11`, `M12` |
| **2. HTTP/OpenAPI-Contracts** | `contracts/openapi.yaml` (REST-Routen, Statuscodes, `ProblemDetails`, `Idempotency-Key`) | FastAPI-Schema-Diff + `schemathesis` / `pytest` Contract-Suite (Frontend `M12` generiert seine TypeScript-Typen direkt via `openapi-typescript` aus `contracts/openapi.yaml`!) | Bei jedem API- oder Frontend-PR |
| **3. FACT-Parquet-Contracts** | Spaltennamen, Polars-Datentypen, Sortierung (`stable_element_id ASC`) & Pflicht-Constraints von `L0`, `L0n`, `L1`, `L2`, `L3` | Zentrale `ParquetSchemaValidator`-Fixtures in `tests/contracts/parquet_fixtures.py`: Jedes Consumer-Modul (`M04`–`M09`) testet gegen statische Mini-Parquet-Fixtures seiner Vorgängerschicht, ganz ohne OCCT starten zu müssen! | Unit- & Modul-Tests in `< 5 s` |
| **4. Architektur- & Security-Invarianten** | DAG-Abhängigkeitsmatrix (`i > j`), Mandanten-Isolation (`RLS` + `StoragePort`), Determinismus (Run 1 == Run 2), Lizenz-Gate | `import-linter` (DAG), Cross-Tenant-Penetrationstest (`Tenant B` versucht Zugriff auf `Tenant A` DB-Row & Parquet-Key → `0 Rows` / `404`), Doppel-Run-Hash-Vergleich, SBOM-Check | Verpflichtender CI-Check vor jedem Merge in `main` |

---

## 3. Synthetische, Anonyme Test-Fixtures (`tests/fixtures/`)

Gemäß `AGENTS.md` §1 enthalten sämtliche Testdaten **keinerlei echte Personennamen, Bürodaten oder urheberrechtlich geschützte Kundenmodelle**. Stattdessen erzeugt ein deterministisches Generator-Skript (`scripts/generate_test_fixtures.py` auf Basis von `IfcOpenShell`) beim Test-Setup fünf kleine, exakt kontrollierte Referenz-IFCs mit bekannten geometrischen Sollwerten:

1. **`fixture_alpha_arc_v1.ifc` (`IFC4`, ~250 Elemente):** 2 Geschosse (`EG`, `OG1`), Außen-/Innenwände, Decken, Fenster (mit exakten Rohbaumaßen für `1/8`-Belichtungsprobe), Türen, Brüstungen (`0.85 m` und `1.10 m`), `IfcSpace`-Räume (`NUF 1..7`, `TF`, `VF` in `R` und Loggia in `S`) + `BGF`-`IfcSpatialZone` mit analytisch exakt bekannten Flächen (`BGF_EG_R = 200.00 m²`, `NRF_EG_R = 172.50 m²` → erwartete `KGF_EG_R = 27.50 m²`).
2. **`fixture_alpha_arc_v2_modified.ifc` (`IFC4`):** Revision `01` zu `v1` mit gezielt verschobener Innenwand und korrigiertem Rohr-Durchbruch (für Issue-Auto-Resolve & 2-Schritt-Delta).
3. **`fixture_alpha_tga_v1.ifc` (`IFC4`, ~80 Elemente):** Lüftungskanäle und Heizungsrohre im selben Projektkoordinatensystem mit exakt `3` definierten Durchdringungen (`2` davon im Abstand `120 mm` in derselben Wand → müssen zu `1` gemeinsamen `clash_zone_id` geclustert werden; `1` Oberflächenberührung mit `0.0 mm` Penetration → darf bei Toleranz `5 mm` **keinen** Clash melden).
4. **`fixture_edge_cases_cadwork_sim.ifc` (`IFC2X3`):** Enthält gezielt `2` Holzbalken mit identischer `GlobalId`, `1` `IfcMaterialLayerSet` ohne eigene `GlobalId`, `1` Bauteil ohne Geschosszuordnung und `1` offenes `IfcSpace`-Volumen (testet `stable_element_id`-Disambiguierung und alle Health-Check-Codes).
5. **`fixture_hanglage_site_lbo.ifc` (`IFC4`):** Geneigtes `IfcSite`-Gelände-Mesh ($z$ steigt von $+100.00\,\text{m}$ im Süden auf $+104.00\,\text{m}$ im Norden) + Baukörper mit Firsthöhe $+115.20\,\text{m}$ und Grundstücksgrenze in `2.80 m` vs. `6.50 m` Abstand (testet vertikalen `IfcSite`-Z-Raycast und Abstandsflächenregel `UC-06`).

---

## 4. Lokales Dev- & Integrations-Setup

```text
docker compose up --build                    # Startet Standard-Stack im Profil NBS_RESOURCE_PROFILE=local-16g (16-GB-RAM-Mac/Win zzgl. Swapfile)
docker compose --profile ci-stubs up         # Startet zusätzlich den eigenen MIT-OpenCDE-Stub & Mock-LLM-Server
```

- **OpenCDE-Verifikation in 2 Modi:**
  1. *CI & Standard-Dev (`--profile ci-stubs`):* `M10` testet automatisiert gegen `tests/stubs/opencde_stub/` (eigener FastAPI-Stub, `MIT`-kompatibel, prüft OAuth2-Handshake, Documents-Upload/-Download und BCF-2.1/3.0-Topic-Sync).
  2. *Lokaler Interop-Test gegen Referenzserver (manuell durch Entwickler, außerhalb des Repos):* Entwickler startet lokal in einem getrennten Verzeichnis eine Instanz von `Dataregium` (`AGPL-3.0`) und setzt in seiner lokalen `.env` (niemals committed!) `OPENCDE_TEST_BASE_URL=http://host.docker.internal:8090` → führt `uv run pytest tests/integration/test_m10_opencde_interop.py` aus.

---

## 5. Schrittweiser Meilenstein-Fahrplan für Stufe 3 (`MS-0` bis `MS-6`)

Die Umsetzung ab Stufe 3 folgt strikt der topologischen DAG-Ordnung, sodass jeder Meilenstein als kleiner, sofort testbarer Feature-Branch-PR (`AGENTS.md` §3) gemergt werden kann:

| Meilenstein | Enthaltene Module | Lieferergebnis & Verifizierbarer Durchstich | Parallelisierbarkeit |
|---|---|---|---|
| **`MS-0` Fundament** | `M00` Shared Kernel + Docker-Stack + CI-Gates + Test-Fixture-Generator | Lauffähiges `docker compose up`, PostgreSQL-RLS-Basis, `LocalVolumeStorageAdapter`, Valkey, `DeterministicMath`, `import-linter`, SBOM-Lizenzcheck & generierte Referenz-IFCs | 1 Initial-Branch (`feat/ms0-foundation`) |
| **`MS-1` Governance & Ingestion** | `M01` + `M02` + `M03` | Auth/RBAC, 2×2-Projekt-Setup, Verfasser/Liefertypen/15er-Plancodierung/LOIN-Matrix, vorinstalliertes DB-Wörterbuch, Regel-IR-Validator **parallel zu** IFC-Upload-Härtung, `stable_element_id`, Health-Check, `L0/L0n` & glTF-Server-Meshes | **3 parallele Branches:** `feat/m01-projects-auth`, `feat/m02-requirements-rules`, `feat/m03-occt-ingestion` |
| **`MS-2` Mapping & Kernmodule 1/2 (Polars)** | `M04` + `M05` (Stufe 1 & 4) + `M06` (Polars Semantik/LOIN/IDS) | Verfasser-Mapping + unabhängiger 4-fach-Zweitvalidator (`L1`), Merkmalsanreicherung & volle DIN 277 `R/S` (`L2`), LOIN-/AIA-/Basis-IDS-Prüfung (`L3`) in Sekunden | **2 parallele Branches:** `feat/m04-mapping-validator`, `feat/m05-m06-polars-core` |
| **`MS-3` 3D-Geometrie-Erweiterungen** | `M05` (Stufe 2 & 3) + `M06` (`ifctester`, 5 LBO-Regeln, 2-Modell-Clash) | Virtuelle 3D-Elemente (`::virt::`), Wand↔Raum-Kontaktfläche, In-Memory-`ifctester`, `IfcSite`-Z-Raycast & 2-Modell-Hard-Clash inkl. Durchbruchszonen | **2 parallele Branches:** `feat/m05-occt-enrichment`, `feat/m06-occt-lbo-clash` |
| **`MS-4` Staging-CDE, Issues & Split-Screen-UI** | `M07` + `M08` + `M12` (Kern-Views) | ISO-19650-Zyklen (`WIP -> Shared -> Published -> Archived`), Snapshots, `Refresh gefiltert`, 4-Stufen-Sammel-Issues + BCF sowie `Three.js` + `TanStack Table` Split-Screen & gemeinsame Regel-Liste (`Form` + `React Flow` + Live-3D-Preview) | **3 parallele Branches:** `feat/m07-staging-cde`, `feat/m08-issues-bcf`, `feat/m12-frontend-workspace` |
| **`MS-5` Delta, Exporte, KI & OpenCDE** | `M09` + `M10` + `M11` + `M12` (AI-Wizard & 4 Klick-Dummies) | 2-Schritt-Delta (`CAD` vs. `Regel`), Typst-PDFs (Issue & Mengen), Excel/CSV, MVD-IFC (`UC-04`), OpenCDE-Adapter, In-Process-MCP + LLM-Gateway (alle 3 KI-Modi inkl. Gemini) & 4 markierte Klick-Dummies | **3 parallele Branches:** `feat/m09-delta-exports`, `feat/m10-opencde`, `feat/m11-mcp-llm-wizard` |
| **`MS-6` Golden-Path-Abnahme & Benchmark** | Gesamtsystem (`M00`–`M12`) | Automatisierter Golden-Path-E2E-Test, 300-MB-/100k-Elemente-Benchmark (Entscheidungsgrundlage, ob reine Python/Polars/OCCT-Performance bereits alle Zielwerte hält), Cross-Tenant-Security-Audit & Release `v0.1.0` | 1 Stabilisierungs-Branch (`feat/ms6-golden-path-verify`) |
