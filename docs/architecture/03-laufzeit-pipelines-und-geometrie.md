# 03 – Laufzeit-Pipelines, Determinismus & 3D-Geometrie-Algorithmen

> Dieses Kapitel beschreibt die End-to-End-Ausführungspipelines vom IFC-Upload über Plancodierung, Model-Health-Check, Server-Mesh-Generierung, Verfasser-Mapping mit unabhängiger Zweitvalidierung, 4-Stufen-Anreicherung und Prüfung bis hin zu `Refresh gefiltert`, Gruppen-Sharding und den geometrischen Algorithmen für `UC-01`, `UC-05` und `UC-06`.

---

## 1. Pipeline-Überblick & Stufengenaues `Refresh gefiltert`

Die Verarbeitungs-Pipeline ist als gerichteter azyklischer Stufen-Graph (`INGEST -> MAP -> MOD -> VAL`) ausgelegt. Jede Stufe liest ausschließlich unveränderliche Artefakte vorheriger Stufen und erzeugt neue, versionierte Artefakte.

```mermaid
sequenceDiagram
    autonumber
    actor Author as Modellautor
    participant API as M07 Staging-CDE (FastAPI)
    participant SP as M00 StoragePort
    participant VK as Valkey Priority Queue
    participant OCCT as M03/M05/M06 OCCT-Worker
    participant PY as M04/M05/M06 Polars-Engine

    Author->>API: POST /projects/{pid}/uploads (IFC / IFCZIP + opt. save_previous_wip_as_snapshot)
    API->>API: Plancodierung gegen M02 prüfen (+ opt. vorheriges WIP als Snapshot sichern)
    API->>SP: via M03.upload_guard: Stream/Entpacken -> file_sha256 verifizieren -> put_immutable_blob
    API->>VK: Enqueue INGEST Job (slot_id, revision_id)
    API-->>Author: 202 Accepted (revision_id, cde_state="WIP", sse_url)

    VK->>OCCT: Start INGEST (isoliert, RAM- & Timeout-Cap)
    OCCT->>SP: Schreibe L0 Raw, L0n, HealthReport, OCCT-BVH, glTF-Server-Meshes
    OCCT-->>VK: INGEST Done

    VK->>PY: Start MAP (Verfasser-Mapping + 4-fach-Zweitvalidator)
    PY->>SP: Schreibe L1 Mapped + ClassificationReport
    alt Neue Struktur-Abweichung oder Zweitvalidator-Error (HITL erforderlich)
        PY-->>API: Pause mit Status "awaiting_mapping_review"
        API-->>Author: SSE: Klassifizierungs-Report mit 3D-Highlight zur Freigabe
    else Sauberes bekanntes Profil (Dark Processing)
        PY->>PY: Start MOD Stufe 1 (Polars Merkmale)
        PY->>OCCT: Start MOD Stufe 2 & 3 (Virtuelle 3D-Objekte & Wand<->Raum)
        OCCT->>PY: Start MOD Stufe 4 (Mengenbausteine & volle DIN 277 R/S)
        PY->>SP: Schreibe L2 Enriched
        PY->>PY: Start VAL Semantik / LOIN / Basis-IDS (Polars)
        PY->>OCCT: Start VAL Komplexe IDS (ifctester) + 5 LBO + 2-Modell-Clash vs. Shared
        OCCT->>SP: Schreibe L3 Validated
        OCCT-->>API: Publish RevisionValidatedEvent -> M08 Issue-Abgleich
        API-->>Author: SSE: Run Complete -> Split-Screen sofort bereit
    end
```

### Einstiegspunkte für `Refresh gefiltert` (Kein Re-Parsing!)
| Auslösende Änderung | Start-Stufe | Wiederverwendete Artefakte (Zero-Copy) | Typische Laufzeit (100k Elem.) |
|---|---|---|---|
| Änderung einer **Prüfregel** (`validation`) oder der **LOIN-Erwartungsmatrix** | **`VAL`** (`M06`) | `L0`, `L0n`, Server-Meshes, `L1`, `L2` komplett unverändert | Semantik/Polars: **`< 3 s`**; Geometrie-Teillauf: nur betroffene Bauteilklassen |
| Änderung einer **Anreicherungsregel** (`enrichment_s1..s4`) | **`MOD`** (`M05`) + abhängige **`VAL`**-Regeln | `L0`, `L0n`, Basis-Server-Meshes, `L1` komplett unverändert | Stufe 1 & 4 (Polars): **`< 5 s`**; Stufe 2/3: nur selektierte Eltern-Klassen |
| Änderung des **Verfasser-Mapping-Profils** oder **DB-Wörterbuchs** | **`MAP`** (`M04`) → **`MOD`** → **`VAL`** | `L0`, `L0n`, Basis-Server-Meshes, OCCT-BVH komplett unverändert | Polars-Pfad **`< 8 s`** (+ abhängige Geometrie-Regeln) |
| Neues **`Shared`-Referenzmodell** eines Nachbargewerks | **`VAL` (nur Clash-Regeln)** | Eigene `L0..L2` + eigene Semantik-`L3` unverändert | Asynchroner Clash-Teillauf gegen neuen Referenz-BVH |

---

## 2. Upload-Härtung, Plancodierungs-Analyse & Model-Health-Check (`M07` + `M03`)

### 2.1 Harte Schutz-Limits gegen defekte oder manipulierte Uploads (Stufe S)
Jeder Upload durchläuft vor und während des Parsings fünf technisch erzwungene Schutzschranken:
1. **HTTP-Stream-Limit:** `max_upload_size_bytes = 367_001_600` (`350 MiB` im Prototyp S; konfigurierbar je Profil S/L). Streaming-Hashing (`SHA-256`) ohne Voll-Pufferung im API-RAM.
2. **`.ifczip`-Zip-Bomb-Schutz & kanonischer `file_sha256`:** Max. `1` enthaltene `.ifc`-Datei, keine verschachtelten Archive, `uncompressed_bytes / compressed_bytes <= 15.0`, `max_uncompressed_bytes <= 524_288_000` (`500 MiB`). Überschreitung bricht beim Streaming-Entpacken sofort mit `413 IFCZIP_RATIO_EXCEEDED` ab. **`file_sha256` ist stets der SHA-256-Hash des entpackten `.ifc`-Byte-Streams** (sodass `.ifc` und `.ifczip` derselben Datei exakt denselben Determinismus-Anker besitzen; der Archiv-Hash wird zusätzlich in `upload_archive_sha256` protokolliert).
3. **STEP-Header & Schema-Check:** Akzeptiert im Prototyp exakt `IFC2X3` und `IFC4` (inkl. `IFC4 ADD1/ADD2 TC1`). Unbekannte Schemata (z. B. `IFC4X3` vor Ausbau) liefern klar `422 UNSUPPORTED_IFC_SCHEMA`.
4. **Entity- & Rekursions-Guard:** Max. `15.000.000` STEP-Instanzen gesamt, max. `250.000` `IfcRoot`-Elemente (Stufe S), max. Verschachtelungstiefe `64` in Aggregations-/Booleschen CSG-Bäumen (verhindert Stack-Overflow in OCCT).
5. **Worker-Prozess-Sandboxing, Chunk-Streaming & Swapfile-fähige Ressourcen-Profile:**
   - **Kein `RLIMIT_AS`:** Auf eine Deckelung des virtuellen Adressraums (`RLIMIT_AS`) wird bewusst verzichtet, weil `RLIMIT_AS` den reservierten virtuellen Adressraum (`VSZ`) statt des realen physischen RAM-Verbrauchs (`RSS`) begrenzt und dadurch sowohl Memory-Mapped Parquet-Scans in Polars / Allocator-Arenas als auch die Auslagerung großer Modelle ins Betriebssystem-Swapfile auf 16-GB-RAM-Rechnern (`local-16g` zzgl. Swapfile) blockieren würde.
   - Stattdessen steuern drei Cgroup-Ressourcen-Profile (`local-16g` zzgl. Swapfile, `vps-24g`, `vps-32g`, Details in [Kap. 04 §6](04-querschnitt-security-ki-mcp-betrieb.md#6-dual-mode-betrieb-hardware-profile--skalierungspfad)) Prozess-Parallelität (`concurrency = 1` auf `local-16g` und `vps-24g`), physisches RAM-Limit (`mem_limit`: `8 GiB` / `11 GiB` / `14 GiB`) sowie ein explizites Swap-Budget (auf `local-16g`: `8 GiB` physisches RAM zzgl. bis zu `12 GiB` Swapfile → Docker `memswap_limit = 20 GiB` als RAM+Swap-Gesamtlimit). Zudem schreibt `M03` glTF-Chunks und Parquet-Batches geschossweise gestreamt auf Disk, statt alle 100.000 Meshes gleichzeitig im RAM zu puffern.
   - Wall-Clock-Timeout: `25 min` (bzw. `45 min` bei Swap-Nutzung in `local-16g`) für 300-MB-Ingest; **`90 s` Einzel-Bauteil-Tessellierungs-Timeout** mit Skip + Health-Befund `INVALID_SOLID_OR_TESSELLATION_FAIL` statt Gesamtabbruch oder endlosem Swap-Thrashing!

### 2.2 Erweiterbare Plancodierungs-Analyse (`M07` gegen `M02`)
1. Der Dateiname wird anhand des aktiven `NamingConvention`-Schemas (`separator` + Segment-Regexes, z. B. 15-teiliges Praxis-Preset `PRAXIS_15`) zerlegt und auf die 7 Norm-Minimalrollen gemappt.
2. **Ermittlung des Container-Slots:** `slot_code = slugify(author_code + "-" + spatial_ref_code + "-" + delivery_type_code)` (im 5-Sekunden-Schnellstart ohne passendes Namensschema: Fallback über IFC-Header `IfcApplication`/`IfcOrganization` + `IfcBuilding.Name` → Vorschlag eines Default-Slots).
3. **Verhalten gemäß 2×2-Matrix:**
   - *`Schnellstart`:* Abweichungen vom Namensschema erzeugen lediglich einen gelben Hinweis-Banner; Upload startet sofort in `WIP`.
   - *`Governance`:* Verletzt der Dateiname Pflichtsegmente oder unbekannte Codes, öffnet die API/UI vor Anlage der Revision einen **Pflicht-Korrektur-Dialog** (`422 NAMING_CONVENTION_VIOLATION` mit Segment-Diagnose), bis Plancodierung bzw. Zuordnung korrigiert sind.

### 2.3 Verbindlicher Model-Health-Check-Katalog (`health_report.json`)
| Health-Code | Schweregrad | Prüfbedingung | Systemreaktion |
|---|---|---|---|
| `DUPLICATE_GLOBAL_ID` | `error_recoverable` | `GlobalId` kommt `> 1×` in derselben IFC-Datei vor (unterschiedliche Bauteil-Signatur) | **Kein Abbruch!** Deterministische Disambiguierung via `::ifcdup::<GlobalId>::<sig_hash12>`; als Autoren-Befund ausgewiesen |
| `EXACT_GEOMETRY_CLONE` | `error_recoverable` | Doppelte `GlobalId` mit identischer Klasse, Namen und identischer mm-Bounding-Box am selben Ort | Disambiguierung via `#1/#2` über kanonische `properties_l0`-Sortierung; Hinweis auf doppelt exportiertes Bauteil |
| `EMPTY_OR_MALFORMED_GLOBAL_ID` | `error_recoverable` | Fehlende oder nicht 22-stellige `GlobalId` auf `IfcRoot` | Disambiguierung analog `::ifcdup::__INVALID__::<sig_hash12>`; Befund im Report |
| `GLOBAL_ID_CHURN_DETECTED` | `warning` | Gegenüber Vorgänger-Revision im selben Slot sind `> 40 %` aller `GlobalId`s neu bei ähnlicher Bauteilanzahl (`± 15 %`) | Aktiviert im 2-Schritt-Delta den Hinweis + optionalen Geometrie-Fingerprint-Fallback |
| `MISSING_SPATIAL_HIERARCHY` | `error_recoverable` | Physische Bauteile ohne Zuordnung zu `IfcBuildingStorey` / `IfcSite` | Gruppierung im Fallback-Bucket `__UNASSIGNED_STOREY__`; Sharding bleibt stabil |
| `UNIT_INCONSISTENCY_OR_MISSING` | `error_recoverable` | Fehlende `IfcUnitAssignment` oder ungewöhnliche Skalierung (z. B. mm als m deklariert → Wanddicke `300 m`) | Plausibilitätswarnung vor Mapping; SI-Faktor in `L0n` protokolliert |
| `OPEN_IFCSPACE_MANIFOLD` | `warning` | `IfcSpace`-Körper ist nicht geschlossen (`is_closed_manifold = false`) | Relevant für `UC-05` (DIN 277) & Stufe 3 (Wand↔Raum); Fallback auf Footprint/Extrusion dokumentiert |
| `INVALID_SOLID_OR_TESSELLATION_FAIL` | `error_recoverable` | OCCT meldet defektes BRep oder Einzel-Timeout | Bauteil bleibt semantisch in `L0..L3` erhalten (`has_geometry = false`), 3D-Befund im Health-Report |

---

## 3. Server-Mesh-Pipeline & Single Geometry Truth (`M03`)

- **Ein einziger Geometrie-Kernel (`IfcOpenShell / OCCT`):** Das Frontend lädt **niemals** eigene WASM-IFC-Tessellierer (kein `web-ifc`), weil unterschiedliche Boolesche Öffnungsabzüge zwischen Browser und Backend zu Widersprüchen zwischen 3D-Ansicht und Prüfbefund führen würden.
- **Tessellierungs-Parameter (deterministisch fixiert):** Lineare Deflektion `5 mm` (`0.005 m`), Winkeldeflektion `0.5 rad`, Weltkoordinaten aus `L0n` (lokaler Projekt-Ursprung zur Vermeidung von `Float32`-Jitter bei großen UTM-Koordinaten: der globale UTM-Offset $(X_0, Y_0, Z_0)$ des Projekts wird in `project_crs_transform_json` gehalten und vor `Float32`-glTF-Serialisierung subtrahiert!).
- **Chunking für `Three.js`:** Bauteile werden geschoss- und klassenweise in binäre **`glTF 2.0` (`.glb`) Chunks** à Zielgröße `2–5 MB` (max. ~5.000 Elemente pro Chunk) gebündelt. Jeder Mesh-Primitive trägt ein `batch_id`-Attribut, das über `mesh_manifest.json` O(1) auf `stable_element_id` abbildet (ermöglicht Klick-Selektion, Röntgen-Transparenz, Farb-Theming und Schnittebenen ohne 100.000 einzelne Draw-Calls).
- **Separates Terrain-Mesh (`terrain_ifcsite.glb` + OCCT-BVH):** Alle `IfcSite`-/Gelände-Repräsentationen werden zusätzlich als dedizierter Triangulations-BVH für den vertikalen Z-Raycast (`UC-06`) abgelegt.

---

## 4. Verfasser-Mapping & Unabhängiger 4-fach-Zweitvalidator (`M04`)

### 4.1 Schritt 1: Deterministisches Verfasser-Mapping & Regelbasierter `MappingSuggester` (`L0/L0n -> L1`)
- `M04` lädt das über `authors_disciplines.active_mapping_profile_id` verknüpfte, in PostgreSQL freigegebene `AuthorMappingVersion`-Profil und den gepinnten `DataDictionary`-Stand. Alle Mapping-Regeln (`RuleIR` mit `rule_stage = 'mapping'`) werden in Polars vektorisiert nach `execution_priority ASC, rule_code ASC` ausgewertet und schreiben in den **separaten internen Namespace** (`bimcore.class.*`, `bimcore.prop.*`), ohne `L0` zu berühren.
- **Rein deterministische Mapping-Vorschläge (auch im Modus `1. Ohne KI`):** Für unbekannte Verfasser oder neu auftauchende Pset-/Klassen-Cluster erzeugt der `DeterministicMappingSuggester` in `M04` ohne jeden LLM-Aufruf passende `Draft`-Mapping-Regeln durch exakten/normierten Abgleich gegen bekannte buildingSMART-IFC2x3/IFC4-Standardklassen und Standard-Psets (`IfcWall` + `Pset_WallCommon.*`, `Qto_*BaseQuantities.*`) sowie Synonyme im DB-Wörterbuch. Der optionale KI-Assistent (`M11`) ergänzt lediglich unscharfe Büro-Sonderbezeichnungen.
- **Freigabe mit 3D-/Klassifizierungs-Preview:** Sobald mindestens eine Modell-Revision für das Profil/den Verfasser existiert, setzt die Freigabe einer neuen Profilversion ein `PreviewReceipt` aus `POST .../mapping-preview` voraus (Vorab-Anlage ohne Modell in Prozess 0 wird beim ersten Upload automatisch verifiziert).

### 4.2 Schritt 2: Unabhängiger Deterministischer Zweitvalidator (4 Prüfdimensionen)
Vollständig entkoppelt von den Mapping-Regeln prüft der Zweitvalidator das erzeugte `L1` direkt gegen `L0n`-Geometrie-Invarianten und `dictionary_entries`:

1. **`GEOM_SIGNATURE` (Geometrie-Signatur vs. Zielklasse):**
   - Vergleicht `axis_verticality`, sortierte OBB-Ausdehnungen $(e_1 \le e_2 \le e_3)$, `footprint_area_m2` und `volume_to_surface_ratio` aus `elements_l0n` mit `geom_signature_profile_json` der Zielklasse:
     - *Beispiel `Wall`:* Hauptebene vertikal (`axis_verticality <= 0.25` der Wandnormalen), Dicke $e_1 \in [0.03\,\text{m}, 1.80\,\text{m}]$, Höhe $\ge 0.25\,\text{m}$. Wird eine horizontale Bodenplatte versehentlich als `Wall` gemappt → `MAPPING_GEOM_MISMATCH`.
     - *Beispiel `Slab`:* Hauptnormale vertikal (`axis_verticality >= 0.85`), Dicke $e_1 \in [0.04\,\text{m}, 2.50\,\text{m}]$.
     - *Beispiel `Space`:* `footprint_area_m2 >= 0.20` und `clear_height_m >= 0.50`.
2. **`VALUE_UNIT_RANGE` (Wertebereichs- & Einheiten-Plausibilität):**
   - Prüft jedes gemappte numerische/ Aufzählungs-Merkmal in `properties_l1` gegen `[plausible_min, plausible_max]` und `allowed_enum_json` des Wörterbuchs sowie geometrische Quer-Checks (z. B. gemapptes Attribut `NetFloorArea` weicht um `> 10 %` von der OCCT-`footprint_area_m2` ab, oder `U-Wert = 1200 W/(m²K)` durch Faktor-1000-Fehler).
3. **`COVERAGE_GAP` (Abdeckungsanalyse):**
   - Meldet alle physischen `IfcProduct`-Gruppen (`IfcClass + PredefinedType + Layer`), die kein Zielklassen-Mapping erhalten haben (`is_mapped = false`), sowie Zielklassen mit `0 %` Trefferquote bei Pflichtmerkmalen.
4. **`TARGET_COLLISION` (Zielschema-Kollisionsfreiheit):**
   - Prüft auf mehrdeutige Schreibzugriffe: Treffen zwei verschiedene Quell-Psets oder zwei gleichrangige Mapping-Regeln für dasselbe `(stable_element_id, target_property_key)` unterschiedliche Werte, wird `MAPPING_TARGET_COLLISION` (`severity = error`) ausgelöst.

---

## 5. 4-Stufen-Modellanreicherung (`M05`) & Volle DIN 277:2021-08 (`UC-05`)

- **Stufe 1 – Merkmalsberechnung (`Polars`, `voll`):** Topologisch sortierter Ausdrucks-DAG auf `L0n + L1` (Formeln, Konditionale `if/then/else`, Lookups, String-Verkettung). Bei überlappenden Regeln auf dasselbe Zielmerkmal gewinnt deterministisch die höhere `execution_priority` (Tie-Breaker: lexikografisch kleinere `rule_id`). Jede geschriebene Zeile in `properties_l2` speichert `parent_stable_id`, `rule_id` und `rule_version`.
- **Stufe 2 – Virtuelle 3D-Bauteile (`OcctWorker`, `Beispiel-Szenario`):** Drei generische, parametrisierte Operatoren auf Eltern-BReps:
  1. `layer_offset` (Flächen-Extrusion entlang Flächennormale um Dicke $d$, z. B. Putz-/Dämmschicht auf Wandflächen),
  2. `edge_profile` (Sweep eines Rechteckprofils $b \times h$ entlang unterer Raum-/Wandkanten abzüglich Türöffnungen, z. B. Sockelleiste),
  3. `volume_proxy` (parametrisierter Bounding-/Freiraum-Quader relativ zur Bauteil-OBB).
  Erzeugt `stable_element_id = <slot_id>::virt::<sha256(...)>` und eigene Server-Meshes (`virtual_meshes/virt_chunk_*.glb`), sodass ein Klick im Viewer unmittelbar das erzeugende Regel-Pop-up öffnet.
- **Stufe 3 – Kontaktflächen `IfcSpace <-> IfcWall` (`OcctWorker`, `Beispiel-Szenario`):**
  1. Broadphase über den C++-BVH: findet für jeden `IfcSpace` alle `IfcWall`-Kandidaten mit um $\varepsilon = 25\,\text{mm}$ erweiterter AABB-Überlappung.
  2. Narrowphase: projiziert koplanare/parallele Wand-Seitenflächen (Abstand $\le 25\,\text{mm}$, Normalen antiparallel $|\vec{n}_{\text{space}} \cdot \vec{n}_{\text{wall}} + 1| \le 0.05$) per 2D-Polygon-Clipping auf die Raumhüllfläche → `gross_contact_area_m2`.
  3. Öffnungsabzug: subtrahiert über `relationships_l0` (`voids_element` → `fills_element` für `IfcDoor`/`IfcWindow`, optional mit VOB-Übermessungsschwelle als Regelparameter, Default `0.0 m²` = exakter Nettoabzug) die Öffnungsschnittflächen → `net_contact_area_m2` (speist direkt z. B. das Stufe-1/4-Merkmal „Malerfläche Wand“).
- **Stufe 4 – Mengenbausteine & Volle DIN 277:2021-08 (`Polars`, `voll`):**
  - Aggregiert neutrale Bauteilmengen sowie Fenster-, Tür- und Ausstattungslisten (`UC-02`).
  - **Volle DIN 277:2021-08 (`UC-05`):**
    1. Setzt modellseitig `BGF`-Flächenobjekte (`IfcSpatialZone` oder dedizierte `BGF`-`IfcSpace`s) und `NRF`-Räume (`IfcSpace`) jeweils mit gemapptem Pflichtmerkmal `bimcore.prop.Din277EnclosureType` $\in \{\text{'R'}, \text{'S'}\}$ (**Regelfall `R`:** an allen Begrenzungsflächen vollständig umschlossen; **Sonderfall `S` gemäß DIN 277:2021-08:** konstruktiv mit dem Bauwerk verbunden, aber nicht an allen Begrenzungsflächen vollständig umschlossen — umfasst sowohl überdeckte Loggien als auch **nicht überdeckte** Balkone, Dachterrassen und Außentreppen) und Nutzungscode (`NUF 1`..`NUF 7`, `TF`, `VF`) voraus.
    2. In der Stufe `MOD` berechnet `M05` deterministisch je Geschoss $g$, je Umschließungsart $u \in \{\text{'R'}, \text{'S'}\}$ und als Projektsumme (nach kanonischer Sortierung über `stable_element_id`):
       $$\text{NRF}_{g,u} = \sum_{k=1}^{7} \text{NUF}_{k,g,u} + \text{TF}_{g,u} + \text{VF}_{g,u}, \qquad \text{KGF}_{g,u} = \text{BGF}_{g,u} - \text{NRF}_{g,u}$$
       Fehlen für $(g, u)$ modellseitig jegliche `BGF`-Objekte, setzt `M05` `KGF = null`; ist eine `BGF`-Zone vorhanden, aber fehlerhaft kleiner als `NRF` ($0 < \text{BGF}_{g,u} < \text{NRF}_{g,u}$), weist `M05` die negative Differenz $\text{BGF}_{g,u} - \text{NRF}_{g,u}$ zur sofortigen Fehlerdiagnose aus.
    3. Im unmittelbar anschließenden `VAL`-Lauf prüft `M06` (AIA-Check) das Vorhandensein der Pflichtmerkmale, geschlossene Volumina sowie die physikalische Invariante $\text{BGF}_{g,u} \ge \sum \text{NRF}_{g,u}$ (Befunde `DIN277_MISSING_BGF_ZONE` bzw. `DIN277_BGF_LESS_THAN_NRF`).

---

## 6. Modellprüfung (`M06`): IDS-Hybrid, 5 LBO-Regeln & 2-Modell-Hard-Clash

### 6.1 LOIN-Matrix & Schlanker IDS-Hybrid (`UC-03`)
1. **Polars-Fast-Path (~90 % aller AIA-/IDS-Prüfungen in Sekunden):** Aus der `LoinExpectationMatrix` abgeleitete Pflicht-/Fremdelement-Checks sowie Standard-IDS-Facetten (`Entity`, `Attribute`, `Property`, `Classification`, `Material` mit exakten Werten, Listen, Regex und numerischen Bounds) werden direkt auf `L1 + L2` in Polars ausgewertet.
2. **In-Memory-`ifctester`-Pfad (komplexe IDS-Facetten & offizieller buildingSMART-Konformitätslauf):** Für verschachtelte `PartOf`-Relationen oder formale IDS-Abnahme lädt ein `OcctWorker` das unveränderte `L0`-IFC **rein in-memory** in `IfcOpenShell`, injiziert flüchtig die freigegebenen `L1/L2`-Psets im RAM (ohne Schreibzugriff auf den `L0`-Blob!) und führt `ifctester` aus.

### 6.2 Die 5 LBO/B-Plan-Regeln inkl. `IfcSite`-Z-Raycast (`UC-06`, `Beispiel-Szenario`)
Alle 5 Regeln sind als offene `RuleIR`-Definitionen parametrisiert und im **Transparenz-Katalog** um juristische Sonderfälle ergänzt:
1. **Belichtung Aufenthaltsräume:** Für alle `IfcSpace` mit Nutzungskategorie Aufenthaltsraum wird über Raum-Öffnungs-/Raumgrenz-Relationen (Fallback: räumliche Nachbarschaft $\le 30\,\text{cm}$ der Fenster-BBox zur Außenwand des Raums) $\sum A_{\text{Rohbau/Fenster}} \ge \frac{1}{8} \cdot A_{\text{Netto-Raum}}$ (Faktor parametrisierbar, z. B. `0.125`) geprüft.
2. **Lichte Raumhöhe:** Prüft `clear_height_m >= min_clear_height_m` (Default `2.40 m`, parametrisierbar je Bundesland/Nutzung).
3. **Brüstungs- / Umwehrungshöhe nach Absturzhöhe:** Bestimmt an freien Deckenkanten / Fensterbrüstungen per vertikalem Downward-Raycast die Absturzhöhe $\Delta z_{\text{drop}}$ auf die nächsttiefer liegende begehbare Decke bzw. das Gelände und prüft die Oberkante von `IfcRailing` / Fensterbrüstung gegen gestaffelte Schwellenwerte (z. B. $\ge 0.80 / 0.90\,\text{m}$ bis $12\,\text{m}$ Absturzhöhe, $\ge 1.10\,\text{m}$ ab $12\,\text{m}$ Absturzhöhe — Schwellen als Regel-IR-Parameter).
4. **Max. Gebäudehöhe über Gelände (`Z-Raycast`):** Sampelt die höchsten Dach-/Attika-Punkte ($z_{\max}$) auf einem deterministischen `0.50 m`-Raster in $(x, y)$, schießt pro Punkt einen vertikalen Strahl $(0, 0, -1)$ auf `terrain_ifcsite.glb` (trifft der Strahl kein `IfcSite`-Dreieck → Fallback auf Projektparameter `reference_elevation_m`; fehlt auch dieser → Befund `MISSING_TERRAIN_REFERENCE`) und prüft $\max(z_{\text{roof}} - z_{\text{ground}}) \le \text{max\_building\_height\_m}$.
5. **2D-Grenzabstand / Abstandsfläche (`max(3.0 m, faktor * H)`):** Projiziert Außenwände auf die horizontale XY-Ebene, bestimmt je Wandabschnitt die lokale Wandhöhe $H = z_{\text{wall\_top}} - z_{\text{ground}}$ (via `IfcSite`-Z-Raycast am Wandfußpunkt), klappt die Abstandsfläche der Tiefe $T = \max(d_{\min}, f \cdot H)$ (z. B. $d_{\min} = 3.00\,\text{m}$, $f = 0.4$) orthogonal nach außen und prüft per 2D-Polygon-Schnitt gegen Grundstücksgrenzen aus `IfcSite` bzw. `site_boundary_geojson` (keine separate BauNVO-Baugrenzen-Prüfung im Prototyp; juristische Sonderfälle wie Giebel-Drittelung, Schmalseitenprivileg oder nachträgliche Abgrabungen sind explizit im verknüpften `transparency_catalog_entries`-Datensatz ausgewiesen).

### 6.3 2-Modell-Hard-Clash (`UC-01`, `Beispiel-Szenario`)
1. **Koordinations-Bezug:** Ein `WIP`-Modell (z. B. Architektur-Wände/Decken) wird gegen die aktuell freigegebenen **`Shared`-Revisionen** ausgewählter Nachbargewerke (z. B. TGA-Kanäle/Rohre) im gemeinsamen Projektkoordinatensystem (`L0n`) geprüft.
2. **Zweistufige Kollisionserkennung:**
   - *Broadphase:* C++-BVH-Schnitt (`ifcopenshell.geom.tree`) aller Kandidatenpaare $(a \in \text{Slot}_A, b \in \text{Slot}_B)$.
   - *Narrowphase:* Dreiecks-/BRep-Durchdringungstiefe $p_{\text{mm}}$; ein Befund entsteht nur bei $p_{\text{mm}} > \tau_{\text{clash\_mm}}$ (Regelparameter, z. B. `5.0 mm`), sodass reine Oberflächenberührungen keine Fehlalarme auslösen.
3. **Durchbruchszonen-Gruppierung:** Sich räumlich berührende oder innerhalb eines Suchradius $r_{\text{cluster}} = 300\,\text{mm}$ in derselben Wand/Decke liegende Einzel-Clashes (z. B. Rohr + Dämmung + Schelle durch dieselbe Wand) werden deterministisch per Connected-Components (sortiert nach `stable_element_id`) zu einer **`clash_zone_id`** gebündelt → direkte Vorlage für ein **Sammel-Issue (N→1)** in `M08`.

---

## 7. Gruppen-Sharding, Shared-Boundary-Handling & Determinismus-Garantien

1. **Priorisierung *„kleinste Gruppe zuerst“*:** Große Geometrie-Jobs werden entlang räumlicher Gruppen (`IfcBuildingStorey`) in Teil-Tasks zerlegt und in `Valkey` mit `priority_score = element_count_in_group ASC` eingereiht. Dadurch erscheinen erste Teilergebnisse kleiner Geschosse bereits nach wenigen Sekunden per SSE im 3D-Split-Screen, während das Untergeschoss mit dichter TGA-Technik parallel fertiggestellt wird.
2. **Shared-Boundary-Handling für geschossübergreifende Bauteile:** Mehrgeschossige Bauteile (durchgehende Fassaden, Aufzugsschächte, Steigleitungen, Stützen, deren Z-Spanne `> 1` Geschoss schneidet) werden über ihre `L0n`-Z-Ausdehnung automatisch in ein gemeinsames **`CrossStoreyBoundarySet`** aufgenommen und jedem geschnittenen Geschoss-Shard als Read-Only-Kollisionspartner beigestellt. Danach werden doppelte Paar-Befunde `(primary_stable_id, secondary_stable_id)` über die deterministische `finding_id` dedupliziert — so geht kein geschossübergreifender Clash verloren und keiner wird doppelt gezählt.
3. **Numerischer Determinismus-Vertrag:**
   - Keine parallele unsortierte Floating-Point-Reduktion (`par_sum` ohne feste Reihenfolge ist für Ergebnis-Exporte untersagt): Vor jeder Summenbildung sortiert Polars explizit `.sort("stable_element_id")`.
   - Interne Längen-Quantisierung auf `1 µm` (`round(val * 1_000_000)` als `Int64` bei Summationen sensibler Flächen/Volumina bzw. IEEE-754 `Float64` in strikt kanonischer Reihenfolge mit finaler `ROUND_HALF_EVEN`-Ausgaberundung gemäß `SnapshotManifest`).
