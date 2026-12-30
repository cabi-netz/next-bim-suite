# 06 – Traceability-Matrix, Explizite Prototyp-Annahmen & Risiko-Register

> Dieses Kapitel stellt die lückenlose Rückverfolgbarkeit (Traceability) sämtlicher Use Cases (`UC-01` bis `UC-25`) und Fachbausteine aus [BASELINE.md](../BASELINE.md) auf die Architektur-Artefakte sicher und dokumentiert alle expliziten Prototyp-Annahmen (`ASM`), technischen Risiken (`RSK`) sowie offenen Punkte für Stufe 3 (`OPN`).

---

## 1. Vollständige Traceability-Matrix (`BASELINE.md` → Architektur)

### 1.1 Die 6 priorisierten Kern-Anwendungsfälle (`UC-01` bis `UC-06`)

| Use Case | Prio | Verbindlicher Scope | Primäre Module | FACT/DIM-Datenstrukturen | API- & Schema-Contracts | Maßgebliche ADRs | Abnahme-Nachweis (Stufe 3) |
|---|---:|---|---|---|---|---|---|
| **`UC-01` Planungskoordination** *(2-Modell-Hard-Clash vs. `Shared`)* | **10** | `Prototyp-Kern (Beispiel-Szenario)` | `M03`, `M06`, `M07`, `M08`, `M10`, `M12` | `elements_l0n`, `occt_bvh.cache`, `findings_l3`, `clash_zones_l3`, `issues` | `rule-ir` (`validate_two_model_hard_clash`), `POST /projects/{project_id}/revisions/{revision_id}/runs`, `/projects/{project_id}/issues`, `POST /projects/{project_id}/exports` (`bcf_2_1`/`bcf_3_0`) | `ADR-001`, `ADR-004`, `ADR-007` | `fixture_alpha_arc_v1` vs. `fixture_alpha_tga_v1` (Toleranz `5 mm`, Durchbruchszonen-Cluster, BCF 2.1/3.0) |
| **`UC-02` Mengenermittlung** *(neutral + Fenster/Türen/Ausstattung)* | **9** | `Prototyp-Kern (voll)` *(GAEB/AVA: `Stub-Mock`)* | `M04`, `M05`, `M09`, `M12` | `elements_l1`, `properties_l1`, `elements_l2`, `properties_l2`, `contact_surfaces_l2`, `quantity_blocks_l2` | `rule-ir` (`enrichment_s1..s4`), `GET /projects/{project_id}/revisions/{revision_id}/analytics/quantities`, `POST /projects/{project_id}/exports` (`quantity_report_pdf`/`quantity_excel`/`quantity_csv`) | `ADR-001`, `ADR-003`, `ADR-004` | Exakter Soll-Ist-Abgleich auf `fixture_alpha_arc_v1` (Rohbaumaße, U-Wert, Brandschutz, Malerfläche, PDF/Excel/CSV) |
| **`UC-03` Bauherren-Richtlinien (AIA/IDS)** *(Plancodierung, LOIN, IDS-Hybrid)* | **9** | `Prototyp-Kern (voll)` | `M02`, `M06`, `M07`, `M09`, `M12` | `authors_disciplines`, `delivery_types`, `naming_conventions`, `loin_expectation_entries`, `rules`, `findings_l3` | `rule-ir` (`validate_loin_presence`, `validate_semantic_or_ids`), `/projects/{project_id}/requirements/*`, `/projects/{project_id}/rules/*`, `POST /projects/{project_id}/exports` (`ids_semantic_subset`) | `ADR-002`, `ADR-003` | 15-teilige Plancodierung, Fremdelement-Warnung, Polars-IDS `< 3 s` + In-Memory-`ifctester`-Konformitätstest |
| **`UC-04` Design Transfer (MVD)** *(schema-erhaltend auf `L0` + Rück-Mapping)* | **8** | `Prototyp-Kern (Beispiel-Szenario)` | `M02`, `M03`, `M04`, `M09` | `blobs/ifc/{sha256}.ifc` (`L0`), `properties_l1`, `properties_l2`, `rules` (`mvd_filter`) | `rule-ir` (`filter_mvd_export`), `POST /projects/{project_id}/exports` (`mvd_ifc_schema_preserving`) | `ADR-002`, `ADR-003`, `ADR-004` | IFC4→IFC4 & IFC2x3→IFC2x3 Export (`originär` vs. `angereichert`), Original-Koordinaten/-Einheiten erhalten, `L0`-Blob unverändert |
| **`UC-05` Flächenlisten** *(volle DIN 277:2021-08 `BGF, KGF, NRF` nach `R/S` + Raumbuch)* | **6** | `Prototyp-Kern (voll)` | `M03`, `M04`, `M05`, `M06`, `M09`, `M12` | `elements_l0n` (`IfcSpace`/`IfcSpatialZone`), `properties_l1` (`Din277EnclosureType`), `quantity_blocks_l2` | `rule-ir` (`enrich_s4_quantity_block` / `din277_2021`), `GET /projects/{project_id}/revisions/{revision_id}/analytics/din277`, `POST /projects/{project_id}/exports` (`din277_report_pdf`) | `ADR-003`, `ADR-004` | Geschoss- & `R/S`-genaue Identität `KGF = BGF - NRF`, AIA-Vorabcheck `BGF >= sum(NRF)`, Raumbuch-PDF/Excel |
| **`UC-06` Bauordnungsrecht / B-Plan** *(5 Regeln inkl. `IfcSite`-Z-Raycast & Transparenz-Katalog)* | **5** | `Prototyp-Kern (Beispiel-Szenario)` | `M01`, `M02`, `M03`, `M06`, `M12` | `projects` (LBO-Parameter), `terrain_ifcsite.glb`, `transparency_catalog_entries`, `findings_l3` | `rule-ir` (`validate_lbo_geometric`), `GET /transparency-catalog`, `GET /projects/{project_id}/revisions/{revision_id}/findings` | `ADR-003`, `ADR-004` | `fixture_hanglage_site_lbo.ifc` (1/8-Belichtung, Raumhöhe 2.40 m, Brüstung, Z-Raycast Höhe & `0.4 H` Grenzabstand) |

### 1.2 Architektonische Anschlussfähigkeit zurückgestellter Use Cases (`UC-07` bis `UC-25`)
- **Über JSON-Regel-IR, LOIN-Matrix & Polars-Presets ohne DB-/Kernel-Umbau erweiterbar (`Später`):** `UC-08` (Raumprogramm-Soll-Ist via `quantity_blocks_l2` vs. Ziel-Tabelle), `UC-10` (TGA-Listen via Stufe-4-Presets), `UC-11` & `UC-13` (Brandschutz/Barrierefreiheit via zusätzliche OCCT-Graph-Operatoren in `RuleIR`), `UC-14` & `UC-16` (BOM/DfMA), `UC-17` & `UC-18` (As-Built/COBie-Exporter in `M09`), `UC-19`..`UC-21` & `UC-23` (Freiraum-Proxies knüpfen direkt an Stufe-2-`volume_proxy` + Stufe-6-Clash an), `UC-25` (Baufortschritt via Snapshot-Zeitreihe).
- **Bewusst außerhalb der Systemgrenze (`Out-of-Scope`):** `UC-07`, `UC-09`, `UC-12`, `UC-15`, `UC-22`, `UC-24` (keine Kopplung oder Altlasten im Datenmodell).

### 1.3 Vollständigkeits-Check aller Fach-, Querschnitts- & Klick-Dummy-Bausteine (`BASELINE.md` §2.3)

| Baustein aus `BASELINE.md` §2.3 | Abgedeckt in Kapitel / Blueprint / Contract |
|---|---|
| Anforderungsmanagement (4 Teile: Verfasser, Liefertypen, Plancodierung inkl. 15er-Vorlage, LOIN-Matrix inkl. Fremdelement-Check & Auto-Regeln) | Kap. 02 §2.2.B · Blueprint `M02` · `openapi.yaml` (`/requirements/*`) · `ADR-003` |
| Projektkontext, Bundesland & Pflichtparameter | Kap. 02 §2.2.A · Blueprint `M01` · `openapi.yaml` (`/projects/*`) |
| Verfasser-Mapping in PostgreSQL & zentraler DB-Wörterbuchkatalog (+ bSDD/UCM-Sync + Offline-Basis) | Kap. 02 §2.2.B/C · Blueprints `M02` & `M04` · `ADR-002` |
| Unabhängige deterministische Mapping-Zweitvalidierung (4 Prüfdimensionen) | Kap. 03 §4.2 · Blueprint `M04` · `ADR-004` |
| IFC-Model-Health-Check, `L0 Raw` unverändert + `L0n` & `stable_element_id` (inkl. Duplikat-GUID & Nicht-`IfcRoot`) | Kap. 02 §3–4 · Kap. 03 §2.3 · Blueprint `M03` · `ADR-004` |
| Anreicherung Stufe 1–4 (inkl. `::virt::`-Meshes, Regel-Pop-up & `IfcSpace <-> IfcWall`) | Kap. 03 §5 · Blueprint `M05` · `rule-ir.schema.json` |
| 3D-Viewer (`Three.js` auf Server-Meshes) & Power-BI-Split-Screen (`TanStack Table`) | Kap. 03 §3 · Blueprint `M12` · `ADR-004` |
| Gemeinsame Regel-Liste (`simple -> node_based` Einbahnstraße), Node-Editor (~12 Core-Nodes) & Pflicht-Live-3D-Preview | Kap. 01 §3.2 · Kap. 02 §2.2.B · Blueprints `M02` & `M12` · `rule-ir.schema.json` · `ADR-003` |
| In-Process-MCP-Registry & anbieterneutrales LLM-Gateway (3 KI-Modi inkl. Gemini, PII-/Injection-/Draft-Gate) | Kap. 04 §3 · Blueprint `M11` · `mcp-tools.schema.json` · `ADR-005` |
| ISO-19650-Staging-CDE (`WIP -> Shared -> Published -> Archived`), Snapshots & 2-Schritt-Delta | Kap. 02 §2.2.D/E & §5 · Blueprints `M07` & `M09` · `ADR-004` |
| Sammel-Issues (N→1), KI-Triage, 4-Stufen-Lifecycle (2×2-Matrix) & getrennte Reports (Typst-PDF, Excel, CSV, BCF) | Kap. 04 §2 · Blueprints `M08` & `M09` · `openapi.yaml` |
| OpenCDE-Connector + externer lokaler `Dataregium`-Test + eigener FastAPI-Stub | Kap. 04 §7 · Kap. 05 §4 · Blueprint `M10` · `ADR-007` |
| 4 Klick-Dummies (GAEB/AVA, CAD-Plugin-Select, `.cset`-Migrations-Tab, In-App-Notification-Feed) | Blueprints `M01`, `M02`, `M08`, `M09`, `M12` (jeweils mit `is_stub_mock: true` im API-/UI-Vertrag gekennzeichnet) |

---

## 2. Explizite Prototyp-Annahmen (`ASM-01` bis `ASM-10`)

Wo `BASELINE.md` und `CONTEXT.md` Detail-Schwellenwerte bewusst der technischen Ausgestaltung in Stufe 2 überlassen haben, trifft diese Architektur folgende explizit gekennzeichnete, pragmatische Prototyp-Annahmen:

| ID | Thema | Getroffene Prototyp-Annahme (explizit als Annahme gekennzeichnet) | Begründung & Änderbarkeit |
|---|---|---|---|
| **`ASM-01`** | Upload- & `.ifczip`-Härtungslimits | **Annahme:** `max_upload_bytes = 350 MiB`, `.ifczip`-Entpack-Ratio `<= 15:1`, max. entpackte IFC-Größe `500 MiB`, max. `15 Mio.` STEP-Entities / `250k` `IfcRoot`-Elemente im Profil S. | Deckt das Ziel `~300 MB / ~100k Elemente` mit Sicherheitsmarge ab und schützt den 24–32-GB-Host zuverlässig vor Zip-Bomben; alle Werte sind Env-Variablen. |
| **`ASM-02`** | Server-Mesh-Tessellierung & Chunking | **Annahme:** OCCT-Tessellierung mit `5 mm` linearer und `0.5 rad` Winkel-Deflektion, gebündelt in `.glb`-Chunks à Zielgröße `2–5 MB` (max. 5.000 Bauteile) nach Subtraktion des lokalen Projekt-Ursprungs. | Verhindert `Float32`-Koordinatenflimmern in `Three.js` bei großen UTM-Koordinaten und hält RAM sowie Draw-Calls niedrig. |
| **`ASM-03`** | Kontaktflächen-Suchtoleranz & VOB-Übermessung (Stufe 3) | **Annahme:** Wand↔Raum-Suchspalt $\varepsilon = 25\,\text{mm}$ (kompensiert Modellierungs-Ungenauigkeiten von `IfcSpace` zur Rohbau-/Bekleidungsfläche); Öffnungsabzug Default `min_deduction_area_m2 = 0.0` (exakt netto), als Regel-IR-Parameter z. B. auf `2.5 m²` (VOB/C) umstellbar. | Verbindet physikalische Exaktheit im Default mit konfigurierbarer Baupraxis. |
| **`ASM-04`** | `IfcSite`-Z-Raycast-Raster (`UC-06`) | **Annahme:** Deterministisches horizontales Sampling-Raster `0.50 m` (als Regel-IR-Parameter zwischen `0.10 m` und `2.00 m` konfigurierbar). | Liefert auf Hanglagen Zentimeter-stabile Höhenwerte ohne unnötige Millionen-Raycast-Kosten. |
| **`ASM-05`** | Durchbruchszonen-Cluster-Radius (`UC-01`) | **Annahme:** Standard-Clusterradius `300 mm` innerhalb desselben Bauteils und Default-Penetrationstoleranz `5.0 mm` (beides als Regel-IR-Parameter einstellbar). | Bündelt Rohr + Dämmung + Nachbarleitung in einer Wandöffnung sinnvoll zu 1 Durchbruchs-Zone und ignoriert Null-Berührungen. |
| **`ASM-06`** | Heuristischer Delta-Fallback-Schwellenwert | **Annahme:** Nur aktiv bei `GLOBAL_ID_CHURN_DETECTED` (`> 40 %` neue GUIDs); Match erfordert identische `ifc_class`, identisches Geschoss, BBox-Zentrumsdistanz `<= 50 mm` und Volumenabweichung `<= 1 %`. | Verhindert falsche Positiv-Zuordnungen und markiert jeden Treffer transparent als `heuristic_geometry_fingerprint`. |
| **`ASM-07`** | Auswahl der ~12 Core-Nodes im `Node-Editor` | **Annahme:** Der Prototyp-Node-Editor (`Beispiel-Szenario`) umfasst exakt **12 deterministische Core-Nodes**: `ElementSelector`, `PropertyReader`, `GeometryMetric`, `SpatialRelation`, `ConstantValue`, `MathOp`, `CompareOp`, `BooleanLogic`, `ConditionalSwitch`, `GroupAggregate`, `VirtualGeometryGenerator`, `RuleOutput`. | Deckt Semantik, Mengen, virtuelle Stufe-2-Geometrie und 3D-Prüfungen mit minimaler Lernkurve vollständig in `rule-ir.schema.json` ab. |
| **`ASM-08`** | Auth-Token-Laufzeiten & lokaler Schnellstart | **Annahme:** Access-Token `15 min`, Refresh-Token `7 Tage`; automatischer lokaler Demo-Login (`NBS_LOCAL_QUICKSTART_AUTO_AUTH`) ist nur auf `localhost` aktivierbar und auf Nicht-Loopback-Hosts technisch blockiert. | Erfüllt den lokalen 5-Sekunden-Einstieg ohne Sicherheitsrisiko beim EU-VPS-Web-Deployment. |
| **`ASM-09`** | Soft-Delete-Quarantänefrist | **Annahme:** Gelöschte Projekte verbleiben `7 Tage` in Soft-Delete-Quarantäne vor dem endgültigen `StoragePort`-Purge (sofortiger Purge durch `system_admin` per `force=true` möglich). | Schützt vor versehentlichem Datenverlust im Prototyp-Testbetrieb bei voller DSGVO-Löschfähigkeit. |
| **`ASM-10`** | Vorinstallierter Offline-DB-Wörterbuchbestand | **Annahme:** Der mitgelieferte Offline-Seed (`bSDD/UCM Core Base v1`) enthält die kanonischen Hochbau-/TGA-/DIN-277-/LBO-Kernklassen (~40 Klassen) und ~120 Standardmerkmale inkl. Einheiten, Wertebereichen und Geometrie-Signatur-Profilen. | Garantiert 100 % Funktionsfähigkeit aller Use Cases `UC-01`..`UC-06` im Offline-Betrieb (`KI-Modus 1 & 3`) ab erstem `docker compose up`. |

---

## 3. Technisches Risiko-Register (`RSK-01` bis `RSK-10`)

| ID | Risiko | Wahrsch. / Impact | Architektonische Gegenmaßnahme |
|---|---|---|---|
| **`RSK-01`** | **OCCT-Segfault oder RAM-Spike** bei defekten Booleschen CSG-Körpern in großen 300-MB-IFCs | Hoch / Hoch | Prozessisolierter `OcctWorker` mit `12–14 GB` RAM-Cap, `90 s` Einzel-Bauteil-Timeout (Skip + Health-Befund statt Gesamtabbruch) und `max_tasks_per_child=25`. |
| **`RSK-02`** | **Abweichende Geometrie zwischen Viewer und Prüfung** führt zu Vertrauensverlust bei Planern | Mittel / Hoch | Verzicht auf Browser-IFC-Tessellierung; Server-OCCT-Meshes als **Single Geometry Truth** (`ADR-004`). |
| **`RSK-03`** | **Stillschweigend falsche Mengen durch fehlerhaftes Bürostandard-Mapping** | Hoch / Hoch | Verpflichtender **unabhängiger 4-fach-Zweitvalidator** (`M04`: Geometrie-Signatur, Wertebereich/Einheit, Abdeckung, Kollisionsfreiheit) + Klassifizierungs-Report mit 3D-Highlight. |
| **`RSK-04`** | **Kollidierende oder instabile IFC-`GlobalId`s** (kopierte CAD-Vorlagen, `cadwork`-Duplikate, Re-Exporte) | Hoch / Mittel | Slot-Präfix `<slot_id>::`, STEP-zeilenunabhängige Signatur-Disambiguierung `::ifcdup::` ohne Import-Abbruch + Health-Check `GLOBAL_ID_CHURN_DETECTED` (`ADR-004`). |
| **`RSK-05`** | **Nicht-deterministische Float-Rundungsdifferenzen** zwischen Läufen oder Threads | Mittel / Hoch | Kanonische Sortierung `.sort("stable_element_id")` vor jeder Aggregation, feste Quantisierung & `ROUND_HALF_EVEN`-Profil im `SnapshotManifest`. |
| **`RSK-06`** | **Geschossübergreifende Bauteile** gehen beim Geschoss-Sharding in Clash/Kontakt verloren | Mittel / Hoch | Dediziertes `CrossStoreyBoundarySet` + deterministische Deduplizierung über `finding_id` (Kap. 03 §7). |
| **`RSK-07`** | **Prompt-Injection oder PII-Abfluss** über präparierte IFC-Freitexte an Cloud-LLMs | Mittel / Hoch | `PiiRedactor`, XML-Datenkapselung, strikte Pydantic-Structured-Outputs ohne freie Tool-Loops, `Draft-Only`-Gate + technischer Kill-Switch für `no_ai` (`ADR-005`). |
| **`RSK-08`** | **Lizenz-Kontamination** durch versehentliches Einbinden von `GPL`/`AGPL`-Paketen oder Bundling von `Dataregium` | Niedrig / Kritisch | Verbot im Code/Container, eigener `MIT`-FastAPI-Stub für CI/Demo, externe Dev-Nutzung von `Dataregium` nur über HTTP, automatisierter SBOM-CI-Check (`ADR-007`). |
| **`RSK-09`** | **Mandanten-Datenleck im Dateisystem/Object-Store** vorbei an PostgreSQL-RLS | Niedrig / Kritisch | Zwingender `TenantContext` am `StoragePort`, keine Client-Pfade, erzwungenes `tenants/{tenant_id}/`-Prefix + automatisierte Cross-Tenant-Isolationstests (`ADR-002`). |
| **`RSK-10`** | **Juristische Fehlinterpretation automatisierter Bauordnungs-Prüfungen (`UC-06`)** als rechtsverbindlicher Bescheid | Mittel / Mittel | Zwingend mit jedem LBO-Befund verknüpfter **Transparenz-Katalog**, der automatisierten Prüfumfang und ausgeklammerte Sonderfälle (Abgrabungen, Giebel-Drittelung) im UI & PDF-Report offenlegt. |

---

## 4. Offene-Punkte-Register für Stufe 3 & Produkt-Ausbau (`OPN-01` bis `OPN-06`)

> Keiner dieser Punkte blockiert den Architekturabschluss oder den Start von Stufe 3; sie markieren geplante Verifikations- und Produkt-Entscheidungen entlang des Fahrplans.

| ID | Offener Punkt | Ziel-Zeitpunkt | Verantwortlich / Entscheidungskriterium |
|---|---|---|---|
| **`OPN-01`** | **Empirischer 300-MB-/100k-Elemente-Benchmark** (Ingest-, Clash- & Kontaktflächen-Laufzeit auf 8-vCPU/32-GB-Zielprofil) | Stufe 3 / `MS-6` | Entscheidet evidenzbasiert, ob Python + Polars + C++/OCCT alle Zielwerte (`Voll-Batch <= 60 min`, `Semantik-Refresh < 5 s`) direkt erfüllt oder ob gezielt ein einzelner Hot-Loop als Rust/PyO3-Crate ausgelagert wird (`ADR-001`). |
| **`OPN-02`** | **Vertraglicher AVV-/ZDR-Abschluss für KI-Modus 2** vor erstem Einsatz mit realen Projektdaten auf EU-VPS | Vor Live-Betrieb KI-Modus 2 | Produktverantwortlicher wählt initial freigeschaltete EU-Endpunkte (z. B. Vertex AI EU Frankfurt/Belgien für Gemini, Azure OpenAI EU, Mistral EU) mit unterzeichnetem AVV. |
| **`OPN-03`** | **Fachlich-redaktionelle Abnahme der Transparenz-Katalog-Texte** für die 5 Beispiel-LBO-Regeln (`UC-06`) | Stufe 3 / `MS-3` | Abgleich der Hinweistexte (MBO / SächsBO-Beispielwerte) mit Fachplaner-Feedback. |
| **`OPN-04`** | **Kuratiertes bSDD-Domain-Auswahlset für Online-Sync** (`M02`) | Stufe 3 / `MS-1` | Festlegung, welche offiziellen buildingSMART-bSDD-Domains (z. B. `ifc-4.3`, `DIN 276/277`-nahe Klassifikationen) per 1-Klick im Admin-UI synchronisierbar angeboten werden. |
| **`OPN-05`** | **Kunden-Pilotfeedback zu den 4 Klick-Dummies** (GAEB/AVA, CAD-Plugin-Select, `.cset`-Migration, Notification-Feed) | Nach `v0.1.0`-Demo | Priorisierung, welcher der 4 Klick-Dummies in Stufe 4 zuerst zum echten Produktmodul ausgebaut wird. |
| **`OPN-06`** | **Managed EU-S3 & OIDC-SSO Aktivierung** für Multi-Mandanten-SaaS-Ausbau (Stufe L) | Nach Prototyp (Stufe L) | Umstellung `StoragePort` von `LocalVolume` auf EU-S3 inkl. IAM-Prefix-Policies sowie `AuthProviderPort` auf OIDC. |
