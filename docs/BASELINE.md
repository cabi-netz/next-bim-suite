# Konsolidierte Architektur-Baseline: `next-bim-suite` (Arbeitstitel: BimCore)

> **Status:** Verbindliche, konsistenzgeprüfte Single Source of Truth (Abschluss Stufe 1 inkl. Review-Einarbeitung `R-01` bis `R-26`)  
> **Stand:** 27.12.2026 | **Ziel:** Vollständige, selbsttragende Ausgangsbasis für Stufe 2 (Software-Architektur unter `docs/architecture/`). Die inhomogenen Rohquellen in `res/` müssen in Stufe 2 **nicht** erneut durchgearbeitet werden.  
> **Datenschutz-Hinweis:** Alle Inhalte aus den internen Vorarbeiten wurden gemäß `AGENTS.md` anonymisiert (keine echten Personennamen, keine Namen fremder Prototypen).

---

## 0. Quellen-Hierarchie, Prüfsummentabelle & Datenstand

Bei Konflikten zwischen den ausgewerteten Primärquellen gilt folgende verbindliche Rangfolge (Entscheidung `E-01`):

1. **MVP-Scope & Use-Case-Priorisierung:** `res/UseCases.xlsx` (führend)
2. **Produktvision, USP, Leitprinzipien, Governance & NFRs:** `res/BimCore_Vision-Konsolidierung_261120.docx` (führend)
3. **Modul-, UI-, Prozess- & Datenkatalog-Struktur:** `res/BimCore-Module.jpg` & `res/BimCore-Kernprozesse.jpg` (ergänzend, vollständig abgestimmt)
4. **Veraltete Vergleichsreferenz (verworfen):** `res/BimCore_Architektur_261127_1500.html` — **keine** valide Quelle (siehe Kapitel 5).

Da `res/` gemäß `.gitignore` nicht in Git versioniert wird, sichern folgende Metadaten und SHA-256-Prüfsummen die eindeutige Rückverfolgbarkeit des ausgewerteten Quellenstands:

| Quelldatei in `res/` | Rolle | Größe | Lokal geändert | SHA-256 |
|---|---|---:|---|---|
| `UseCases.xlsx` | Führend (MVP-Scope) | 15.335 B | 2026-12-27 19:50 | `33146b9728b02a13701a681f933506b2b12ac0eb2583bcda1f5eefe5b46c9330` |
| `BimCore_Vision-Konsolidierung_261120.docx` | Führend (Vision & Prinzipien) | 28.075 B | 2026-12-24 13:14 | `f065e68858c9014c1b1a0b98133b72c2cc651cc9b53180114d21fb4cf1d4bed6` |
| `BimCore-Module.jpg` | Ergänzend (Modul-/Datenkatalog) | 242.629 B | 2026-12-24 13:12 | `d1ead2b71a5368010eaaa42b684afaf02acc54c7f9d9e10c5b06d0f43f346beb` |
| `BimCore-Kernprozesse.jpg` | Ergänzend (Kernprozesse) | 233.974 B | 2026-12-24 13:13 | `051255348583f179b51117cdfb66466a92fffc9352bd862893f0bccb37c43570` |
| `BimCore_Architektur_261127_1500.html` | Verworfen (nur Abgrenzung) | 62.052 B | 2026-12-24 13:14 | `04efbab37ae1758ea1f0370a3ab795525561b6ebea0d831bbabc3b4f61f39084` |

**Faktenhinweis zu `res/UseCases.xlsx`:** Die Datei enthält exakt **ein Tabellenblatt** (`Anwendungsfälle`, 25 Datenzeilen `Zeile 2–26`, Bereich `A1:I26`) ohne Formeln. Ein separates Blatt `Anforderungen` (inkl. `PrioSum`/`Score` oder Machbarkeit) existiert in der Datei nicht; Spalte `G` (`Anforderungen`) ist durchgehend leer. Ein aktiver AutoFilter auf `MVP = falsch` blendete die 6 `MVP = wahr`-Zeilen (`Zeilen 3–7, 12`) optisch aus — alle 25 Zeilen wurden vollständig ausgewertet. Die Anforderungs-Zuordnung je MVP-Use-Case in Abschnitt 2.1 wurde transparent aus `.docx` und dem Experten-Interview abgeleitet.

---

## 1. Konsolidierte Produktvision, Zielgruppen & Nicht-Funktionale Anforderungen

### 1.1 Vision, Zielgruppen & USP
- **Kernmission:** Einstiegsschwelle für BIM bei professionellen Baubeteiligten radikal senken und BIM-Mehrwerte (Mengenermittlung, Planungskoordination, AIA-/IDS-Prüfung, Flächen-/Bauteillisten, Bauordnungs-Vorprüfung) auch ohne tiefes BIM-Spezialwissen nutzbar machen.
- **Zwei verpflichtende Kernmodule ab Version 1:**
  1. **Modellanreicherung** (deterministische Veredelung von Rohmodellen in 4 Stufen).
  2. **Modellprüfung & kollaboratives Issue-Management** (semantisch & 3D-geometrisch).
- **Zentraler USP (Kombination statt Einzellösung):** Nahtlose Verbindung aus Standard-Mapping, deterministischer Modellanreicherung, geometrischer/semantischer Prüfung, Power-BI-artiger Auswertung und Kollaboration in einer preisgünstigen, radikal einfach bedienbaren Web-Plattform (Anspruch: deutlich höherer Gesamtnutzen als isolierte Prüf-Expertensoftware wie Solibri).
- **Zielgruppen:**
  - *Primär:* Architekten, Entwurfsverfasser, Fachplaner (Tragwerk, TGA, Brandschutz u. a.) mit und ohne tiefes BIM-Spezialwissen sowie BIM-Koordinatoren und Kalkulatoren/AVA-Planer.
  - *Perspektivisch:* Prüfsachverständige, Prüfingenieure und Bauaufsichtsbehörden.
- **UX-Leitbild „5-Sekunden-Einstieg“:** Startseite mit ≤ 50 Wörtern Erklärung, ≤ 5-sekündigem Erklärvideo und einem zentralen `.ifc`-Upload-Feld. Nach Upload analysiert das System das Modell, wendet freigegebene Bürostandard-Profile an (bzw. schlägt bei neuen Strukturen Mappings zur Bestätigung vor) und führt unmittelbar in Anreichern, Prüfen oder den Projekt-Workflow.

### 1.2 Verbindliche Architektur-Leitprinzipien
1. **Arbeiten im nativen Bürostandard → Universeller interner Standard:** Autoren bleiben in ihrem gewohnten CAD-/Bürostandard. Die Plattform übersetzt Quelldaten regelbasiert in einen separaten internen Namespace (auf Basis von buildingSMART **bSDD** & **UCM**), sodass Regeln projektübergreifend wiederverwendbar bleiben und Exporte in beliebige Zielstandards rückgemappt werden können.
2. **Non-Destructive Data Ownership:** Original-IFCs (`L0 Raw`) und native CAD-Dateien werden niemals verändert (Immutability; Statusführung rein über Metadaten/Identifier ohne physisches Verschieben). Alle Mappings, Anreicherungen, virtuellen Geometrien und Prüfbefunde liegen als transparente, versionierte Layer über dem Originalmodell. Die Plattform korrigiert keine Modelle automatisch — die alleinige Korrekturhoheit liegt beim Autor.
3. **Operationalisierter 100-%-Determinismus bei KI-Assistenz (Human-in-the-Loop):**
   - *KI-Grenze:* KI wirkt ausschließlich beratend als Beschleuniger (AIA-/Text-to-Rule, Mapping-Vorschlag, Befund-Triage/Gruppierung inkl. Ersteinschätzung *Mangel / wohl keiner / Frage*, optionale Regel-Plausibilitätsprüfung) — stets mit Konfidenz-Prozentwert, menschlicher Freigabe und Überschreibbarkeit.
   - *Determinismus-Vertrag:* **Gleicher Eingabedatei-Hash (`SHA-256`) + gleiches Snapshot-Manifest (gepinnte Versionen von Mapping-Profil, Regelsätzen und Wörterbuch/bSDD-Ausschnitt) + gleicher Engine-Container-Digest + gleiche Toleranz-/Rundungsparameter liefern garantiert exakt identische Ergebnisse.**
   - *Technische Umsetzung:* Kanonische Sortierung (`stable_element_id`) vor allen parallelen Float-Aggregationen, feste interne Quantisierung und definierte Ausgaberundung (z. B. Längen `mm` / `0,01 m`, Flächen `0,01 m²`, Volumen `0,01 m³`), Toleranzen als explizite Regel-IR-Parameter. „Selbstlernendes Mapping“ bedeutet: Erkannte Abweichungen erzeugen *Vorschläge*, die erst nach Nutzerbestätigung als **versioniertes Mapping-Profil** gespeichert werden; die Pipeline führt ausschließlich freigegebene Profilversionen aus.
4. **Einheitliche deterministische Regel-IR als Obermenge (Semantik + Geometrie + Anreicherung):** Alle Eingabewege (Form-/Baukasten-Wizard, visueller Node-Editor, KI-Assistent über internen MCP-Server, strukturierter Import aus IDS/JSON/Excel, System-Regelpakete) kompilieren auf **eine einzige, versionierte, maschinenlesbare JSON-Regel-IR** mit JSON-Schema und statischem Validator. Während buildingSMART **IDS** standardbedingt nur ein **rein alphanumerisches/semantisches Subset** abbilden kann, umfasst die JSON-Regel-IR als Obermenge sowohl semantische und **3D-geometrische Prüfregeln** als auch Mapping-, Anreicherungs- (Stufe 1–4) und MVD-Filterregeln (`E-16`).
5. **1:1-Traceability & stabile abgeleitete Identitäten:** Jedes angereicherte Merkmal, jedes virtuelle Bauteil, jede Kontaktfläche und jeder Mengenbaustein ist lückenlos mit seinem originären Eltern-Element und der erzeugenden Regel verknüpft und erhält eine deterministisch abgeleitete ID (`virt_<sha256(parent_stable_id + rule_id + rule_version + sub_key)>`). Bei Klick auf virtuelle Elemente öffnet die zugrundeliegende Regel als Pop-up.
6. **Zero Bottlenecks (Sandbox-Self-Check & Quality Gate):** Rohmodelle landen technisch immer zuerst in einer privaten Autoren-Sandbox und werden dort (auch gegen freigegebene Fachreferenzen anderer Gewerke) geprüft. Die Freigabe erfolgt ohne Neu-Upload als unveränderlicher historischer Snapshot (zusätzlich sind manuelle Zwischen-Snapshots jederzeit per Klick möglich).
7. **Orthogonale Projektsteuerung (Progressive Disclosure — 2×2-Matrix aus Kollaboration × Governance-Strenge, `E-19`):** Um Einzelnutzer wie Projektteams flexibel zu bedienen, sind Teilnehmermodus und Governance-Strenge unabhängig voneinander konfigurierbar:

| Kollaboration \ Strenge | **`Schnellstart` (Default beim 5-Sek.-Einstieg)** | **`Governance` (Strenge Projekt-/AIA-Steuerung)** |
|---|---|---|
| **`Single-User`** *(Einzelplaner)* | Sandbox aktiv (nur eigener Nutzer); Namenskonvention nur Hinweis; keine Pflicht-Liefermatrix; Quality Gate warnt, erlaubt 1-Klick-Snapshot; Issue `Gelöst = Geschlossen`. | Sandbox aktiv; Pflicht-Korrektur-Dialog bei Namensfehlern; Liefergegenstands-/Meilenstein-Matrix aktiv; hartes Quality Gate (0 Meilenstein-Fehler oder auditierter Override); Issue `Gelöst = Geschlossen`. |
| **`Multi-User`** *(Projektteam)* | Private Autoren-Sandbox (vor anderen Gewerken verborgen bis Freigabe); Namenskonvention nur Hinweis; Quality Gate als Warnung vor Team-Freigabe; 4-Stufen-Issue-Lifecycle mit **3. Instanz**. | Private Autoren-Sandbox; Pflicht-Namenskonvention; verbindliche Liefer-/Meilenstein-Matrix; hartes Quality Gate (Freigabe gesperrt bis 0 Fehler oder auditierter Override); 4-Stufen-Issue-Lifecycle mit **3. Instanz**. |

### 1.3 Nicht-Funktionale Anforderungen (NFA), Zielgrößen & Hardware-Profile

| Dimension | Prototyp-Ziel (Stufe S) | Produkt-Ausbauziel (Stufe L) | Herkunft & architektonische Absicherung |
|---|---|---|---|
| **IFC-Dateigröße** | bis ~300 MB pro Fachmodell | 1 GB+ pro Fachmodell | *Entscheidung `E-06`* · Streaming-/Worker-Parsing, Storage-Adapter, einmalige Geometrie-Materialisierung |
| **Bauteilanzahl** | bis ~100.000 Elemente | 500.000+ Elemente | *Entscheidung `E-06`* · Spaltenorientierter FACT-Speicher (`Parquet` + **Polars**) |
| **Multi-Modell** | 2–4 Fachmodelle parallel | 5–10+ Fachmodelle parallel | *Entscheidung `E-06`* · Koordinaten-/Einheiten-Transformation & BVH-Spatial-Index |
| **Nutzer & Mandanten** | 5–20 gleichzeitige Nutzer, 1–5 Pilot-Mandanten | Hunderte Nutzer, 50+ Mandanten | *Entscheidung `E-06`* · Durchgängige Mandanten-Isolation über PostgreSQL-RLS **und** Storage-/FACT-Namespaces (`R-06`) |
| **Live-Update (Semantik / Attribute / Mengen)** | **Sekundenbereich** *(Quelle `.docx`; Einschätzung Zielwert: `p95 < 5 s` bei 100k Elementen)* | Sekundenbereich | *Quelle `.docx` / Einschätzung* · Inkrementelles DAG-Re-Run (`Refresh gefiltert`) in Polars/Rust ohne Re-Parsing |
| **Live-Update (Geometrie-Regeln)** | Asynchroner Worker-Teillauf mit Live-Progress *(Zielwert per Benchmark in Stufe 3)* | Asynchroner Worker-Teillauf mit horizontalem Scaling | *Präzisierung `R-10`* · Gruppen-Priorisierung (*kleinste Gruppe zuerst*) + BVH-Vorfilterung |
| **Voll-Batch-Durchlauf** | **≤ 60 Minuten** *(konkreter Richtwert für ~300 MB per Benchmark in Stufe 3)* | **≤ 60 Minuten** für ganze Großprojekte | *Quelle `.docx`* · Prioritäts-Queue (*kleinste Gruppe zuerst*) + explizites Shared-Boundary-Handling für geschossübergreifende Bauteile |
| **Fehlertoleranz & Upload-Härtung** | Robust gegen defekte & manipulierte IFCs/IFCZIPs | Robust im Multi-Tenant-Produktivbetrieb | *Präzisierung `R-05`/`R-15`* · Prozessisolierte C++/OCCT-Worker (Crash-/OOM-Schutz), harte Limits für Dateigröße, `.ifczip`-Entpack-Ratio, RAM & Job-Timeouts + automatischer **IFC-Model-Health-Check** |
| **Revisionssicherheit** | Immutability, vollständige Snapshot-Manifeste, Audit-Log | Vollständige Revisionssicherheit | *Quelle `.docx` / `R-08`* · Unveränderliche Blobs, eingefrorene Manifeste, lückenloses KI- & Freigabe-Audit-Log |
| **Lizenz-Compliance** | Kommerzielle Closed-Source-SaaS- & Self-Hosting-Fähigkeit | Automatisierte CI-SBOM-/Lizenz-Governance | *Entscheidung `E-08` / `R-05`* · Permissive Lizenzen (`MIT, Apache-2.0, BSD, ISC, PostgreSQL, Zlib`) frei; `LGPL-2.1/3.0` & `MPL-2.0` unter Erfüllung aller Verbreitungspflichten (Lizenztexte, NOTICE, Source-Offer, dynamische Austauschbarkeit); **GPL & AGPL strikt verboten** |
| **Betrieb / Portabilität** | Dual-Mode: EU-VPS/Container-Web-Hosting **und** 1:1 lokal (`docker compose up`) | EU-Cloud-SaaS (Managed DB/S3, Worker-Auto-Scaling) + **optionales Self-Hosting-Bundle** | *Entscheidung `E-10` / `E-15`* · Containerisierter 12-Factor-Stack mit Caddy/Traefik-HTTPS & Storage-Adapter (Volume lokal/VPS → EU-S3 im Ausbau) |

**Indikative Hardware-Profile *(Einschätzung vor Benchmark in Stufe 3, `R-20`)*:**
1. **Lokal-Dev / Laptop (KI-Modi 1 & 2):** Ab 16 GB RAM (32 GB empfohlen für ~300-MB-IFCs in OCCT), 4–8 CPU-Cores, lokale SSD.
2. **EU-VPS Prototyp / Pilot-Web-Hosting (KI-Modi 1 & 2):** ~8 vCPU, 24–32 GB RAM, NVMe-SSD (Container-Host für API, Polars, PostgreSQL, Valkey, OCCT-Worker & Caddy/Traefik).
3. **Self-Hosted-LLM-Knoten (KI-Modus 3 produktiv):** Zugeschalteter oder externer GPU-Host (Richtwert ≥ 16–24 GB VRAM für zuverlässige strukturierte JSON-Regelgenerierung via vLLM/Ollama).

---

## 2. Bereinigte Use-Case- & Anforderungsmatrix (`UC-01` bis `UC-25`)

**Scope-Status-Legende:**
- **`Prototyp-Kern (voll)`:** Vollständig produktiv im Prototyp implementiert (End-to-End, 100 % deterministisch).
- **`Prototyp-Kern (Beispiel-Szenario)`:** Echter, deterministischer Code auf voller Ziel-Architektur/Regel-IR, zur Risikominderung bewusst auf definierte Beispiel-Szenarien begrenzt.
- **`Klick-Dummy / Stub-Mock`:** Sichtbare, klickbare UI/Schnittstelle mit Mock-Daten bzw. Simulations-Feedback, ohne produktive Backend-/Drittsystem-Logik.
- **`Später`:** Architektonisch anschlussfähig, im Prototyp nicht umgesetzt.
- **`Out-of-Scope`:** Nicht Bestandteil von `next-bim-suite`.

### 2.1 Priorisierte MVP-Use-Cases (alle 6 `MVP = wahr` aus `UseCases.xlsx`)

> *Hinweis:* Da Spalte `G` (`Anforderungen`) in `res/UseCases.xlsx` leer ist, sind die Anforderungen in der rechten Spalte **transparent aus `.docx` und dem Experten-Interview abgeleitet**.

| ID | `xlsx`-Zeile | Use Case (`UseCases.xlsx`) | Verbreitung | Typ | Prio | Original-Anmerkung | Prototyp-Status & exakter Zuschnitt | Abgeleitete Kernanforderungen *(aus Vision & Interview)* |
|---|---:|---|---:|---|---:|---|---|---|
| **UC-01** | 7 | **Planungskoordination** | 80–85 % | Modell | **10** | *(keine)* | **`Prototyp-Kern (Beispiel-Szenario)`:** **2-Modell-Hard-Clash** (Architektur-Wände/Decken vs. TGA-Kanäle/Rohre im gemeinsamen Projektkoordinatensystem, konfigurierbare Toleranz in mm) → Gruppierung pro Durchbruchszone, 3D-Highlight, Sammel-Issue & BCF-Export. *(Später: Soft-Clashes, komplexe Georeferenzierungs-Reprojektion, automatische Durchbruchs-Vorschläge.)* | Multi-Modell-Viewer (Server-Meshes); Koordinaten-/Einheiten-Transformationssicht; BVH-Broadphase (Rust/`parry3d`) + OCCT-Narrowphase; Befund-Gruppierung (N Befunde → 1 Issue); 4-Stufen-Issue-Lifecycle; BCF 2.1/3.0 & OpenCDE-Sync. |
| **UC-02** | 4 | **Mengenermittlung** | 85–90 % | Daten | **9** | *neutrale Aufbereitung* | **`Prototyp-Kern (voll)`:** Neutrale Mengen-/Massenermittlung aus Rohmodell + angereicherten Elementen/Kontaktflächen/Mengenbausteinen inkl. strukturierter **Fenster-, Tür- & Ausstattungslisten** (Rohbaumaße, Feuerwiderstand, Schallschutz, U-Werte, Beschläge). *(AVA-Positionszuordnung & GAEB als `Klick-Dummy / Stub-Mock`.)* | Standard-Mapping; Anreicherung Stufe 1–4 mit 1:1-Traceability; Merkmals-Aggregationen (z. B. gewichtete Summen); Power-BI-artige Split-Screen-Tabellen mit speicherbaren Presets; getrennte Mengen-Reports als Excel, CSV & druckbares PDF. |
| **UC-03** | 6 | **Bauherren-Richtlinien (AIA/IDS-Prüfung)** | 80–90 % | Vorschrift | **9** | *(keine)* | **`Prototyp-Kern (voll)`:** Vollständige Prüfung auf Namenskonventionen, Klassifizierungen und Pflichtattribute (z. B. DIN-276-Kostengruppe, Attribut „Tragend“ nicht leer) über **IDS-Import→Regel-IR** (Sekunden-Läufe auf `L1/L2`) + In-Memory-`ifctester`-Abnahme (`E-16`). | Hybrider IDS-Pfad (`E-16`); IDS-Import/Export (semantisches Subset); AIA-Freitext-zu-Regel via internem MCP-Assistenten (HITL + 3D-Preview); Plancodierung beim Upload; Liefer-/Meilenstein-Matrix; Self-Check & Quality Gate; Issue-Reports (PDF/Excel/BCF). |
| **UC-04** | 3 | **Design Transfer (MVD)** | 85–90 % | Modell | **8** | *z. B. Unterstützung für Behörde-Portal* | **`Prototyp-Kern (Beispiel-Szenario)`:** **Schema-erhaltender MVD-Filter- & Zielstandard-Export** (IFC4 → IFC4 bzw. IFC2x3 → IFC2x3 auf Basis der unveränderten `L0`-Originaleinheiten/-koordinaten) mit Filterung nach Element-Quelle (`originär` vs. `angereichert`), Klassen-/Pset-Filter & Rück-Mapping — erzeugtes IFC z. B. manuell für Fachplaner oder Behördenportale nutzbar. *(Später: Cross-Schema 2x3↔4↔4.3, direkte XBau-API.)* | MVD-FilterRules in Master-Data; Rück-Mapping aus internem Namespace in externe Zielstandards; In-Memory-IfcOpenShell-Patching auf Basis `L0` (Originalkoordinaten/-einheiten bleiben erhalten); Herkunftsfilter `originär` vs. `angereichert`. |
| **UC-05** | 5 | **Flächenlisten** | 85–90 % | Daten | **6** | *nur DIN277* | **`Prototyp-Kern (voll)`:** **Volle DIN 277:2021-08** (**BGF**, **KGF** und **NRF = NUF 1–7 + TF + VF**), jeweils getrennt nach **Regelfall (`R`)** und **Sonderfall (`S`)**, sowie digitales Raumbuch inkl. Ausstattungsmerkmalen (`E-21`). Einzelräume (`NRF`) und Brutto-Flächenobjekte (`BGF` als `IfcSpace`/`IfcSpatialZone`) inkl. Pflichtmerkmal **Raumumschließung (`Regelfall`/`Sonderfall`)** werden modellseitig vorausgesetzt, per AIA-Check geprüft (`BGF ≥ ∑ NRF`) und **`KGF = BGF − NRF`** deterministisch abgeleitet. *(Später: WoFlV, GIF-Mietflächen, geometrische BGF-Hüllableitung ohne BGF-Spaces.)* | `IfcSpace`/`IfcSpatialZone`-Validierung im Model-Health-Check; AIA-Pflichtmerkmal-Prüfung für Raumumschließung (`R`/`S`) & Nutzungsart; deterministische Ableitung `KGF = BGF − NRF` je Geschoss und `R`/`S`; Verknüpfung Raum ↔ Ausstattung/Öffnungen; Split-Screen & Excel-/PDF-Mengenreport. |
| **UC-06** | 12 | **Bauordnungsrecht-Bebauungsplan (LBO / B-Plan)** | 65–75 % | Vorschrift | **5** | *für MVP nur Beispiel ausarbeiten* | **`Prototyp-Kern (Beispiel-Szenario)`:** **5 auf LBO / B-Plan zugeschnittene Regeln** (`E-18`): (1) Belichtung Aufenthaltsräume: Fensterfläche ≥ 1/8 Netto-Raumgrundfläche (`IfcSpace ↔ IfcWindow`), (2) Lichte Raumhöhe Aufenthaltsräume ≥ 2,40 m (parametrisierbar je Bundesland/Gebäudeklasse), (3) Brüstungs-/Umwehrungshöhe ≥ 0,80 / 0,90 / 1,10 m nach Absturzhöhe, (4) Maximale Gebäudehöhe ≤ B-Plan-Parameter `max_building_height_m`, (5) Vereinfachter 2D-Grenzabstand / Baufenster (`max(3,0 m, faktor * H)`, z. B. `0,4 H`, gegen `IfcSite`-Grenzlinien oder Projekt-Grenzpolygon). **Geländebezug:** Vertikaler **Z-Raycast auf `IfcSite`-Gelände-Mesh** (Hanglagen-fähig) mit automatischem Fallback auf feste Projekt-Geländekote; juristische Sonderfälle (Abgrabungen, Giebel-Drittelung) im **Transparenz-Katalog** abgegrenzt. *(Später: volle MBO/SächsBO-Pakete > 40 Regeln.)* | Geometrie-fähige Regel-IR; Projektparameter (Bundesland, Gebäudeklasse, B-Plan-Maximalhöhe, Referenz-Geländekote, Grenz-/Baufenster-Polygon); Z-Raycast auf `IfcSite`-Terrain; Relationen `IfcSpace ↔ IfcWindow/IfcWall`; Befund mit Bauteil, Messwert & Grenzwert; ehrlicher Transparenz-Katalog. |

### 2.2 Zurückgestellte Use Cases (alle 19 `MVP = falsch`, Prio 1 aus `UseCases.xlsx`)

| ID | `xlsx`-Zeile | Use Case (`UseCases.xlsx`) | Verbreitung | Typ | Prio | Anmerkung (`xlsx`) | Status | Hinweis zur späteren Anschlussfähigkeit |
|---|---:|---|---:|---|---:|---|---|---|
| **UC-07** | 2 | **2D-Planableitung** | 90–95 % | Modell | 1 | *zu anwenderspezifisch* | `Out-of-Scope` | Bleibt Aufgabe der CAD-Autorensoftware (3D-Grundrisse/Schnitte im Viewer dienen nur der Prüfung). |
| **UC-08** | 8 | **Raumprogramm-Soll-Ist-Abgleich** | 70–80 % | Vorschrift | 1 | — | `Später` | Direkt auf Regel-IR + DIN-277-Raumbuch aufsetzbar (Fläche, Höhe, vertikale Nachbarschaft). |
| **UC-09** | 9 | **Visualisierung** | 70–75 % | Modell | 1 | — | `Out-of-Scope` | Kein Rendering-/Vermarktungstool; 3D-Viewer dient Analyse, Prüfung und Ortsbezug. |
| **UC-10** | 10 | **TGA-Komponentenlisten** | 65–75 % | Daten | 1 | — | `Später` | Direkt über Mapping- & Auswertungs-Presets erweiterbar. |
| **UC-11** | 11 | **Brandschutz-Entfluchtungsvorschriften** | 65–75 % | Vorschrift | 1 | — | `Später` | Gemäß `UseCases.xlsx` aus dem MVP entfernt; spätere Integration von MBO/SächsBO-Regelpaketen (inkl. 35-m-Rettungsweg-Graph) über offenes JSON-Regelformat möglich. |
| **UC-12** | 13 | **Bestandsmodellierung (Scan-to-BIM)** | 55–65 % | Modell | 1 | — | `Out-of-Scope` | Keine Punktwolken-Rekonstruktion vorgesehen. |
| **UC-13** | 14 | **Barrierefreiheits-Vorschriften (DIN 18040)** | 55–65 % | Vorschrift | 1 | — | `Später` | Später über 3D-Bewegungsflächen-/Türbreiten-/Rampen-Regelpakete erweiterbar. |
| **UC-14** | 15 | **Produktionsstücklisten (BOM)** | 50–60 % | Daten | 1 | — | `Später` | Spätere Ausbaustufe auf Basis des Auswertungsmoduls. |
| **UC-15** | 16 | **Produktions-Fertigungsmodell (LOD 400 / CAM)** | 40–50 % | Modell | 1 | — | `Out-of-Scope` | Nicht Kernzielgruppe. |
| **UC-16** | 17 | **Produzierbarkeit-Fertigungsvorschriften (DfMA)** | 40–50 % | Vorschrift | 1 | — | `Später` | Später als branchenspezifisches Regelpaket abbildbar. |
| **UC-17** | 18 | **Facility-Management-Modell (As-Built)** | 35–45 % | Modell | 1 | — | `Später` | Spätere Übergabe via MVD-Export. |
| **UC-18** | 19 | **FM-Bestandsdatenlisten (CAFM / COBie)** | 35–45 % | Daten | 1 | — | `Später` | Über Exporter-Erweiterung (COBie/Excel) nachrüstbar. |
| **UC-19** | 20 | **Transport-Logistikvorschriften** | 35–45 % | Vorschrift | 1 | — | `Später` | Über Regel-IR (Abmessungen/Gewichte) nachrüstbar. |
| **UC-20** | 21 | **Ökobilanzierung (LCA / CO₂ / Materialpass)** | 30–40 % | Daten | 1 | — | `Später` | Über Mengenbasis + Ökobaudat/EPD-Anbindung nachrüstbar. |
| **UC-21** | 22 | **Wartungs-Montage-Betriebsvorschriften** | 30–40 % | Vorschrift | 1 | — | `Später` | Erfordert Freiraum-Geometrieprüfung (Phase 2+). |
| **UC-22** | 23 | **Bauablauf-Baustellenlogistikmodell (4D-BIM)** | 25–35 % | Modell | 1 | — | `Out-of-Scope` | Keine 4D-Terminplan-Simulation. |
| **UC-23** | 24 | **Arbeitssicherheits-Baustellenvorschriften** | 25–35 % | Vorschrift | 1 | — | `Später` | Später als Regelpaket abbildbar. |
| **UC-24** | 25 | **Technisches Simulationsmodell (Energie/CFD)** | 20–30 % | Modell | 1 | — | `Out-of-Scope` | Keine physikalische Simulation. |
| **UC-25** | 26 | **Baufortschritts-Abrechnungslisten** | 20–30 % | Daten | 1 | — | `Später` | Spätere Erweiterung der Status-Auswertung. |

### 2.3 Detail-Scope aller Funktions-, Anreicherungs- & Peripherie-Bausteine

| Baustein / Feature | Verbindlicher Status im Prototyp | Exakte Ausprägung / Abgrenzung |
|---|---|---|
| **Anreicherung Stufe 1 (Merkmalsanreicherung)** | `Prototyp-Kern (voll)` | Regelbasierte Berechnung/Ergänzung von Attributen mit Regelpriorisierung & 1:1-Traceability. |
| **Anreicherung Stufe 2 (Virtuelle 3D-Bauteile)** | `Prototyp-Kern (Beispiel-Szenario)` | Wenige generische Typen nach Extrusions-/Offset-Prinzip (z. B. Flächen-Schicht/Putz, Rand-Profil/Sockelleiste, Volumen-Proxy) mit Server-3D-Mesh, stabiler Hash-ID, 1:1-Traceability & Regel-Pop-up. |
| **Anreicherung Stufe 3 (Kontaktflächen)** | `Prototyp-Kern (Beispiel-Szenario)` | Nur **Wand ↔ Raum** (`IfcSpace ↔ IfcWall` inkl. Öffnungsabzug für Türen/Fenster → speist Mengenbaustein „Malerfläche“); Architektur für weitere Paarungen vorbereitet. |
| **Anreicherung Stufe 4 (Mengenbausteine)** | `Prototyp-Kern (voll)` | Deterministische Gruppierung/Aggregation von Mengen verschiedener Bauteile/Kontaktflächen (z. B. „Malerfläche“, DIN-277-`KGF = BGF − NRF`) mit 1:1-Traceability. |
| **Projektkontext, Bundesland & Pflichtparameter** | `Prototyp-Kern (voll)` | Projektanlage mit Ziel, optionalem **Bundesland** (schlägt passende Regelpakete als Projektkopie vor) sowie Abfrage fehlender Pflichtparameter beim Mapping/Setup (z. B. **Gebäudeklasse**, B-Plan-Maximalhöhe, Geländekote, Grenzpolygon; `E-20`). |
| **Mapping & Standardisierung** | `Prototyp-Kern (voll)` | Übersetzung Bürostandard → interner Namespace (bSDD/UCM), Vorschlagsspeicherung als **versioniertes Mapping-Profil**, 3D-Bestätigung, verpflichtender Klassifizierungs-Report, Modus ohne KI über lokal gebundeltes, versionsgepinntes Basis-Wörterbuch (`R-14`). |
| **IFC-Model-Health-Check & Transformationssicht** | `Prototyp-Kern (voll)` | Diagnose nach Upload (doppelte/instabile GlobalIds zum Vorgängerstand, fehlende Spatial-Struktur, Einheiten, offene `IfcSpace`-Volumina, defekte Solids); `L0` bleibt unverändert, Einheiten-/Koordinaten-Normalisierung als separate Transformationssicht (`R-12`). |
| **3D-Viewer & Power-BI-Split-Screen** | `Prototyp-Kern (voll)` | Kopplung 3D-Modell (`Three.js` auf serverseitig durch `IfcOpenShell/OCCT` erzeugten glTF/Fragment-Meshes als Single Geometry Truth, `R-13`) ↔ Tabellen (`TanStack Table`), Geschoss-Grundrisse, Schnittebenen, Perspektiv/Orthogonal, Modellbaum, Röntgen, Messlinien. |
| **Form-/Baukasten-Wizard, 3D-Selection & Plausibilität** | `Prototyp-Kern (voll)` | Geführter Editor (für semantische **und** geometrische Regeln) + Kontext-Start aus 3D-Selection mit Filtervorschlägen + statischer Regel-Validator (immer) & optionale KI-Plausibilitätsprüfung (Modi 2/3) + verpflichtender **Live-3D-Model-Preview** vor Freigabe (`E-20`). |
| **Visueller Node-Editor** | `Prototyp-Kern (Beispiel-Szenario)` | Kuratierter Core-Satz (~10–15 deterministische Nodes in React Flow), bidirektional 1:1 auf die JSON-Regel-IR abgebildet. |
| **KI-Assistent (HITL) über internen MCP-Server** | `Prototyp-Kern (voll)` | MCP-Server im Prototyp **rein tool-intern** für den eigenen `AI-Wizard` (`E-17`); alle 3 KI-Modi per Projekt-Policy + strikte Datenminimierung + Prompt-Injection-Schutz + HITL-Draft-Gate + Audit-Log. |
| **Befund-Gruppierung, Sammel-Issues & KI-Ersteinschätzung** | `Prototyp-Kern (voll)` | Erzeugung eines gemeinsamen **Sammel-Issues aus N zusammengehörigen Befunden**; optionales KI-Review liefert Zuständigkeitsvorschlag & Ersteinschätzung (*Mangel / wohl keiner / Frage*, `E-20`). |
| **Snapshots (Freigabe & manuell) & Delta-Vergleich** | `Prototyp-Kern (voll)` | Unveränderliche Snapshot-Manifeste bei Meilenstein-Freigabe **sowie optional als manuelle Zwischen-Snapshots** (`E-20`); 2-Schritt-Delta trennt **Planer-CAD-Änderung vs. Plattform-Regeländerung** (`R-08`). |
| **Getrennte Reports & Basis-Exporte** | `Prototyp-Kern (voll)` | Eigenständige, teilbare **Issue-Reports** und **Mengen-Reports** als druckbares PDF (**Typst**), Excel/CSV-Tabellen, BCF 2.1/3.0, JSON-Regelsätze sowie IDS-Export (für das semantische Regel-Subset) und schema-erhaltender MVD-IFC-Export (`E-20`). |
| **Interne Staging-CDE, Meilensteine & 4-Stufen-Issues** | `Prototyp-Kern (voll)` | Dateibasierte Immutability (Status über Metadaten & Status-Bestandteil im Datei-Identifier ohne Ordner-Verschieben, `E-20`), Liefer-/Meilenstein-Matrix, 2×2-Steuerung (`Single/Multi` × `Schnellstart/Governance`), 4-Stufen-Lifecycle (`Aktiv → Gelöst → Re-Prüfung → Schließung`). |
| **OpenCDE-Connector** | `Prototyp-Kern (Beispiel-Szenario)` | Echter buildingSMART OpenCDE-Adapter (Documents & BCF 3.0) gegen lokalen OpenCDE-Mock-Server im Docker-Stack. |
| **GAEB-I/O & 1:n-AVA-Positionszuordnung** | `Klick-Dummy / Stub-Mock` | Klickbarer UI-Screen mit Mock-LV-Positionen, simulierter KI-Konfidenz und Dummy-GAEB-Export. |
| **One-Button-CAD-Plugin-Preview** | `Klick-Dummy / Stub-Mock` | Sichtbarer „In CAD selektieren“-Button zeigt simulierte `GlobalId`/Koordinaten-Payload; bei virtuellen Elementen öffnet bereits **echt** das Regel-Pop-up. |
| **Migrations-Wizard / Solibri-`.cset`-Import-Tab** | `Klick-Dummy / Stub-Mock` | Klickbarer Migrations-Tab mit Vorschau (IDS, JSON, Excel & Freitext via KI/MCP laufen echt). |
| **Benachrichtigungen (Issue-Lifecycle)** | `Klick-Dummy / Stub-Mock` | In-App-Notification-Feed statt echtem SMTP-/E-Mail-Server (Lifecycle-Logik im Backend läuft echt). |
| **Externe MCP-Clients** | `Später` | Im Prototyp kein externer MCP-Zugang (`E-17`); bei späterer Öffnung Default `OFF`, in Modus „Ohne KI“ hart gesperrt, sonst nur per Admin-Opt-In. |
| **CAD-interne Datenherkunfts-Doku & Regel-Teamzuweisung** | `Später` | Unterscheidung *CAD-Automatismus vs. manuelle CAD-Eingabe* sowie Zuweisung einzelner Regeln an Teammitglieder (`E-20`); technische Herkunft `L0 originär / L1 gemappt / L2 angereichert` ist im Prototyp voll enthalten. |
| **Echtes CAD-Plugin, Billing-UI, 2D-CAD-Symbole, XBau-API, `.cset`-Parser, `iFrame`, Python-SDK, IFC-Converter, `.rvt`** | `Später` | Bewusst zurückgestellt zugunsten eines stabilen Kerns. |

---

## 3. Konsolidierte Fachmodule, Datenarchitektur, Kernprozesse & Schnittstellen

### 3.1 Fachmodule & UI-Bausteine (vereint aus `.docx` & `BimCore-Module.jpg`)

**Web-Frontend (TypeScript + React):**
1. **`3D-Visual`** (`Three.js`, optional mit UI-Helfern aus dem That-Open-/MPL-2.0-Ökosystem): Rendert primär die serverseitig durch `IfcOpenShell/OCCT` erzeugten Meshes (Single Geometry Truth für Originalbauteile, virtuelle Bauteile, Kontaktflächen & Clash-Zonen; `web-ifc` höchstens optional für clientseitige Vorschau, nicht als abweichende Prüfgeometrie); Multi-Modell-Ansicht, Geschoss-Grundrisse, Schnittebenen, Modellbaum, Röntgen, Messlinien, Befund-/Delta-Highlighting, 3D-Selection.
2. **`Matrix-Table`** (`TanStack Table`): Power-BI-artige Split-Screen-Tabellen, Mengen- & volle DIN-277-Flächenlisten (`BGF, KGF, NRF` nach `R/S`), Liefergegenstands-/Meilenstein-Matrix, speicherbare Presets.
3. **`Issue-Management UI`**: Gruppierte Befundlisten, Sammel-Issue-Erstellung (N → 1), 3D-Viewpoints, 4-Stufen-Lifecycle, In-App-Notification-Feed, CAD-Plugin-Preview-Button / Regel-Pop-up.
4. **`Form-Editor multidim`**: Geführter Editor für semantische **und** geometrische Regeln inkl. 3D-Selection-Filtervorschlägen, Plausibilitätscheck und verpflichtendem Live-3D-Model-Preview.
5. **`Node-Editor`** (`React Flow`, MIT): Kuratierter Core-Satz (~10–15 deterministische Nodes), bidirektional 1:1 auf die JSON-Regel-IR abgebildet.
6. **`AI-Wizard`**: Interner Assistent (spricht ausschließlich über den internen MCP-Server mit Konfidenz-% & Draft-Bestätigung).
7. **Übergreifende Views:** 5-Sekunden-Startseite, Delta-Vergleichs-View, Reporting-/Export-Dialog (getrennte Issue-/Mengen-Reports, Migrations-Wizard-Tab & GAEB-Dummy), Projekt-/Admin-Setup (inkl. Bundesland, Pflichtparameter & 2×2-Projektprofil).

**Backend-Kern (Modularer Monolith in Python 3.12+/FastAPI + Polars + Rust/PyO3-Hot-Paths + prozessisolierte Geometrie-Worker):**
1. **Projects, Mandants & User Manager (`2.1`):** Mandantenfähigkeit, AuthN/RBAC, Projektkontext (Ziel, Bundesland, Gebäudeklasse/B-Plan-Parameter, 2×2-Steuerung `Single/Multi` × `Schnellstart/Governance`, KI-Policy 1–3), Admin/Seed-Setup.
2. **CDE Modul & Modellverwalter (`2.2`):** Leichtgewichtige Staging-CDE (Immutability mit Status im Metadaten-/Datei-Identifier, Namenskonvention & Plancodierung, Private Sandbox, Meilenstein-Quality-Gate mit auditiertem Override, Freigabe- & manuelle Zwischen-Snapshots).
3. **OpenCDE Connector (`2.2b`):** buildingSMART OpenCDE Documents & BCF 3.0 Adapter (im Prototyp gegen lokalen OpenCDE-Mock-Server).
4. **Universal File Ingestion, Model-Health & Mesh-Builder (`2.4a`):** Prozessisolierter `IfcOpenShell`/`OCCT`-Worker (Crash-/OOM-geschützt mit harten Upload-/RAM-/Timeout-Limits) für IFC2x3/IFC4-Parsing, Model-Health-Diagnose (inkl. GlobalId-Stabilität), Aufbau von `L0 Raw` (unverändert), Transformationssicht (`L0n`), BVH-Spatial-Index (`parry3d`) & streambaren Viewer-Meshes (glTF/Fragmente).
5. **Requirements & Master-Data Management (`2.3`):** Stamm- vs. Projektdaten-Trennung (schreibgeschützte System-Regelpakete → Projektkopien, Vorschlag nach Bundesland), lokal gepinntes Basis-Wörterbuch + optionaler Online-bSDD/UCM-Sync, Liefertypen/Meilensteine/Liefermatrix, Regel-Versionierung (`Draft → 3D-Preview → Release`), Regelpriorisierung, Transparenz-Katalog, JSON-Regel-IR-Validator (Semantik + Geometrie) & IDS-Übersetzer (`E-16`).
6. **Rule-based Mapping (`2.4b`):** Deterministische Übersetzung `L0 → L1` in separaten internen Namespace über gepinnte Mapping-Profile, Vorschlags-Erkennung bei neuen Bürostandards, Pflichtparameter-Abfrage, Klassifizierungs-Report, Wörterbuch-Modus (ohne KI).
7. **Rule-based Modification (`2.5` — Kernmodul 1):** Deterministische 4-Stufen-Anreicherung (Stufe 1 & 4 inkl. `KGF = BGF − NRF` auf **Polars**/Rust-DAG; Stufe 2 generische Extrusions-/Offset-Typen & Stufe 3 Wand↔Raum-Kontaktflächen über isolierte OCCT-Worker) mit deterministischen Hash-IDs, 1:1-Traceability & Regelpriorisierung.
8. **Rule-based Validation (`2.6a` — Kernmodul 2):** Deterministische Ausführung der JSON-Regel-IR auf `L1/L2` (semantische AIA/IDS-Regeln in Polars, 5 LBO/B-Plan-Regeln inkl. `IfcSite`-Z-Raycast sowie 2-Modell-Hard-Clash über OCCT/Rust-Worker, inkl. Prüfung gegen freigegebene Fachreferenzen) + optionaler In-Memory-`ifctester`-Konformitätslauf (`E-16`).
9. **Issue Management (`2.6b`):** Befund-Gruppierung, Sammel-Issues (N → 1), optionale KI-Ersteinschätzung, 4-Stufen-Lifecycle (`Aktiv → Gelöst [Auto-Vorschlag / Warnhinweis-Hürde] → Re-Prüfung → Schließung`), 3.-Instanz-Governance, In-App-Notification-Feed, BCF 2.1/3.0.
10. **Analytics, Snapshot-Delta & Exporter (`2.7`):** Spaltenorientierte Aggregationen in **Polars** (Mengen, volle DIN 277), 2-Schritt-Snapshot-Delta (CAD vs. Regel), **Typst**-PDF-Generator (getrennte Issue- & Mengen-Reports), Excel/CSV, Schema-erhaltender MVD-IFC-Exporter (auf Basis `L0` + Rück-Mapping), IDS- (semantisches Subset) & JSON-Regel-Export, GAEB/AVA-Dummy.
11. **Interner MCP Server & LLM-Gateway (`KI-Schicht`):** Ausschließlich intern gebundene MCP-Tool-Schicht für den `AI-Wizard` (`E-17`), Projekt-Policy-Router für alle 3 KI-Modi, Privacy- & Prompt-Injection-Guard, technisches HITL-Draft-Gate, vollständiges Audit-Log.

### 3.2 Logischer Datenkatalog, FACT/DIM-Persistenz & durchgängige Mandanten-Isolation
Die 11 Datenzylinder aus `BimCore-Module.jpg` definieren den **logischen Datenkatalog** (was gespeichert wird), nicht 11 getrennte Datenbank-Server. Technisch erfolgt die Trennung nach Datenklassen analog **FACT/DIM bzw. DATA/AUX** (`E-09`, `E-15`) mit **durchgängiger Mandanten-Isolation über alle Speicherklassen** (`R-06`):

- **RAW / BLOB (`Storage-Adapter / StoragePort` — im Prototyp lokal & auf Single-VPS auf gemountetem Docker-Dateisystem-Volume; im Cloud-Ausbau per Konfiguration auf Managed EU-S3, `E-15`):**
  - Logische Entität: `Blob-Storage`
  - Inhalt: Unveränderliche Original-IFC-Dateien (`SHA-256`-adressiert), serverseitig generierte Viewer-Meshes (glTF/Fragmente), BRep-/BVH-Spatial-Caches, generierte Export-Artefakte (MVD-IFC, PDF, Excel, BCF).
  - *Mandanten-Isolation (`R-06`):* Serverseitig erzwungener Pfad-Namensraum `tenants/<tenant_id>/projects/<project_id>/...` ausschließlich über einen zentralen **Tenant-Scoped Storage-Service** (keine Pfadübergabe durch Clients; Auflösung immer erst nach RLS-geprüfter Berechtigung in PostgreSQL; im S3-Ausbau zusätzlich getrennte IAM-Prefix-Policies).
- **DIM / AUX / Governance (`PostgreSQL` mit `tenant_id` & Row-Level-Security `RLS`):**
  - Logische Entitäten: `Projects` (inkl. Bundesland, Pflichtparameter, 2×2-Profil, KI-Policy), `Users` & Rollen, `Subscriptions` (Schema vorbereitet), `Settings`, `Use cases`, **`Milestones`**, **`DeliveryTypes`**, **`DeliveryMatrix`** & **`MilestoneUseCaseAssignments`** (`R-17`), `Mapping Rules / Profiles` (versioniert), `Derivation Rules / Rulesets`, `Validation Rules / Rulesets` & `MVD-FilterRules` (alle in der gemeinsamen JSON-Regel-IR mit `Draft/Release`-Status & Transparenz-Katalog), gepinnte `DictionarySnapshots` (lokales Wörterbuch / bSDD-Ausschnitt), `Issues` (inkl. Sammel-Befund-Links, Viewpoints, Kommentare, Lifecycle), `Snapshots` (unveränderliche Versions-Manifeste), `Audit-Logs`.
- **FACT / Analytische Modell-Daten (`Parquet`-Dateien hinter demselben Tenant-Scoped `StoragePort` + In-Memory-Engine `Polars`):**
  - Logische Entität: `Model-Data` *(Mandanten-Isolation identisch zu RAW/BLOB über den RLS-geprüften `StoragePort` + automatisierte Cross-Tenant-Tests, `R-06`)*
  - **Die 4 logischen Non-Destructive Layer-Stadien** (entsprechen den 4 `Modell`-Zylindern in `BimCore-Kernprozesse.jpg`):
    - **`L0 Raw` (strikt unverändert, `R-12`):** Original-Elemente, Original-`GlobalId`s, Original-Einheiten und Original-Koordinaten + Model-Health-Report. Daneben liegt eine abgeleitete **Transformationssicht (`L0n`)** mit SI-Einheitenfaktoren und Projekt-Koordinatentransformation für Geometrie- und Multi-Modell-Läufe.
    - **`L1 Mapped`:** Übersetzte Klassen/Merkmale im separaten internen Namespace auf Basis des gepinnten Mapping-Profils (`L0` bleibt unangetastet).
    - **`L2 Enriched`:** Deterministisch erzeugte Merkmale, virtuelle 3D-Elemente, Wand↔Raum-Kontaktflächen & Mengenbausteine (inkl. `KGF = BGF − NRF`) mit `parent_stable_id`, `rule_id`, `rule_version` und deterministischer Hash-ID (`R-08`).
    - **`L3 Validated`:** Deterministische Prüfergebnisse (Bauteil, Regel, Messwert, Grenzwert, Einheit, Status, Clash-Zonen) + optionale KI-Triage-/Ersteinschätzungs-Entwürfe.
- **Snapshot-Manifest & Delta-Mechanik (`R-08`):**
  - *Pflichtfelder jedes Snapshot-Manifests:* `snapshot_id`, `tenant_id`, `project_id`, `milestone_id` (optional bei Zwischen-Snapshot), Liste der Fachmodell-`SHA-256`-Hashes, exakt gepinnte Versions-IDs von Mapping-Profil, Anreicherungs-, Prüf- und MVD-Regelsätzen sowie `dictionary_snapshot_id`, Engine-/Worker-Container-Digest, Zeitstempel, auslösender Nutzer, Freigabetyp (`milestone_release` | `manual_checkpoint`) und ggf. `override_reason`.
  - *Ursachengenauer 2-Schritt-Delta-Vergleich:* Zwischen Snapshot A `(Modell_A, Regeln_A)` und Snapshot B `(Modell_B, Regeln_B)` berechnet die Engine bei geänderten Regeln den deterministischen Zwischenstand `(Modell_B mit Regeln_A)`: `Delta_CAD = (B, Regeln_A) − (A, Regeln_A)` und `Delta_Regel = (B, Regeln_B) − (B, Regeln_A)`. Primärer Match-Schlüssel ist `GlobalId` (bzw. deterministische `virt_`-Hash-ID); bei im Health-Check erkannter `GlobalId`-Instabilität greift ein optionales Typ+Geometrie-Fingerprint-Matching (im Report explizit als *„heuristisch zugeordnet“* gekennzeichnet).
- **Caching & Prioritäts-Queue (`Valkey`, `BSD-3-Clause`, `R-02`):**
  - Asynchrone Job-Queues mit Gruppen-Priorisierung (*kleinste Gruppe zuerst*), Progress-Streaming (SSE/WebSocket) und Hot-Cache für Sekunden-Re-Runs.

### 3.3 Konsolidierte End-to-End-Kernprozesse (`R-26`)

```mermaid
flowchart LR
    U[IFC Upload] --> B[(StoragePort: Blob immutable)]
    B --> P[Worker: Parsing, Health-Check, L0n-Transform & Server-Meshes]
    P --> L0[(L0 Raw + L0n)]
    L0 --> M[Rule-based Mapping → interner Namespace]
    M --> L1[(L1 Mapped)]
    L1 --> REV{Neue Abweichung?}
    REV -->|Ja: HITL| MDP[Master-Data Draft → 3D-Preview → Release]
    MDP --> MDS[(PostgreSQL: Master Data)]
    REV -->|Nein: Dark Processing| MOD[Rule-based Modification: Stufe 1–4]
    MOD --> L2[(L2 Enriched)]
    L2 --> VAL[Rule-based Validation: Semantik/IDS-IR, 5 LBO, 2-Modell-Clash]
    VAL --> L3[(L3 Validated)]
    L3 --> UI[3D-Split-Screen, Self-Check, Delta & Export]

    MDS -.->|Refresh gefiltert: Mapping geändert| M
    MDS -.->|Refresh gefiltert: Anreicherung geändert| MOD
    MDS -.->|Refresh gefiltert: Prüfregel geändert| VAL

    UI -->|Manueller Zwischen-Snapshot oder Quality Gate erfüllt| SNAP[(Snapshot-Manifest & 4-Stufen-Issues)]
    UI -->|Design Transfer auf L0 + L1/L2| EXP_IFC[Schema-erhaltender MVD-IFC-Export mit Rück-Mapping]
    UI -->|Berichte & Koordination| EXP_REP[Issue- & Mengen-Reports: PDF / Excel / CSV / BCF]
```

1. **Prozess 0 – Setup & Onboarding:** Admin/Seed richtet Mandant, Nutzer und Projekte (Ziel, optionales Bundesland mit Regelpaket-Vorschlag, Pflichtparameter, 2×2-Profil `Single/Multi` × `Schnellstart/Governance`, KI-Modus 1–3) ein. Im Schnellstart gelangt der Nutzer ohne Vorab-Konfiguration direkt zum 5-Sekunden-Upload.
2. **Prozess 1 – Master-Data & Regel-Lifecycle:** Pflege der Stammdaten-Entitäten (`Requirements, Mappings, Modifications, FilterRules (MVD), Use Cases, Milestones, Delivery Types, Delivery Matrix, Naming Convention`). Drei Eingabewege erzeugen ein `Draft` in der JSON-Regel-IR (semantisch oder geometrisch): **(W)** KI-Import unstrukturierter Dokumente via internem MCP, **(I)** strukturierter Import (IDS → semantische Regel-IR, JSON, Excel), **(M)** manuell über Form-Wizard oder Node-Editor (inkl. Kontext-Start aus 3D-Selection mit Filtervorschlägen). Nach statischer (und in Modus 2/3 optional KI-gestützter) Plausibilitätsprüfung erzwingt **`Review & Release` einen Live-3D-Model-Preview** vor Freigabe.
3. **Prozess 2 – Upload, Model-Health, Dark Processing & `Refresh gefiltert`:** Upload in private Sandbox (Namensprüfung gemäß Governance-Achse; Status über Datei-Identifier/Metadaten) → unveränderlicher Blob → isolierter OCCT-Worker erzeugt `L0 Raw`, `L0n`-Transform, Health-Report, BVH-Index & Server-Viewer-Meshes → Mapping (`L1`, Klassifizierungs-Report; bei unbekannten Strukturen optionaler HITL-Dialog inkl. Pflichtparameter-Abfrage wie Gebäudeklasse) → Anreicherung (`L2`) → Prüfung inkl. freigegebener Fachreferenzen (`L3`) → Aktualisierung von 3D-Split-Screen & Tabellen. Bei Regeländerungen startet **`Refresh gefiltert`** gezielt an der frühesten betroffenen Stufe (`Mapping`, `Modification` oder `Validation`) ohne Re-Parsing.
4. **Prozess 3 – Quality-Gate-Freigabe & Kollaborativer Issue-Lifecycle:** Gemäß 2×2-Matrix (Abschnitt 1.2) schaltet das Prüfmodul bei erfülltem Meilenstein-Gate (oder auditiertem Override) die Freigabe **ohne Neu-Upload** frei und friert das Snapshot-Manifest ein (manuelle Zwischen-Snapshots sind jederzeit möglich). Einzelbefunde lassen sich zu **Sammel-Issues (N → 1)** bündeln. Nach Korrektur-Upload schlägt das System für behobene Mängel `Gelöst` vor (manuelles Übersteuern nur mit Warnhinweis-Hürde). *Single-User:* `Gelöst = Geschlossen`. *Multi-User:* In-App-Notification an 3. Instanz → automatisierte `Re-Prüfung` → manuelle `Schließung` + BCF-/OpenCDE-Sync.
5. **Prozess 4 – Auswertung, 2-Schritt-Delta & Externe Übergabe:** Split-Screen-Auswertung (Mengen, Fenster-/Türlisten, volle DIN 277 `BGF/KGF/NRF` nach `R/S`) → getrennte **Issue- und Mengen-Reports** als druckbares PDF (Typst), Excel/CSV oder BCF. 2-Schritt-Delta trennt CAD- vs. Regeländerung. MVD-Exporter schreibt gefilterte (`originär`/`angereichert`) und rückgemappte Daten schema-erhaltend auf Basis der unveränderten `L0`-Koordinaten/-Einheiten als IFC aus.

### 3.4 Schnittstellen & Interoperabilitäts-Matrix

| Bereich | Input (Prototyp) | Output / Sync (Prototyp) | Status / Abgrenzung |
|---|---|---|---|
| **Modelle** | IFC2x3, IFC4 (Single- & Multi-Modell, inkl. `.ifczip` mit Entpack-Limit) | Schema-erhaltendes MVD-gefiltertes IFC (`originär` / `angereichert`, Rück-Mapping, Original-Einheiten/-Koordinaten) | `Prototyp-Kern` (Cross-Schema & `.rvt` = `Später`) |
| **Stammdaten & Regeln** | IDS (semantisches Subset), JSON-Regelsätze (Semantik + Geometrie), Excel, Freitext/AIA (via internem MCP) | IDS (semantisches Subset), JSON-Regelsätze (voll), Excel | `Prototyp-Kern` (`.cset` = `Klick-Dummy`-Tab / Parser `Später`) |
| **Kollaboration & CDE** | BCF 2.1 / 3.0, OpenCDE (gegen lokalen Mock-Server) | BCF 2.1 / 3.0, OpenCDE Sync | `Prototyp-Kern` (CAD-Plugin = `Klick-Dummy`-Preview, echtes Plugin `Später`) |
| **KI & MCP** | **Nur interner MCP-Transport** (`AI-Wizard` ↔ MCP-Server ↔ eigenes LLM-Gateway) | Read-Only Modell-/Befund-Auszüge + Draft-Only Vorschläge (Regeln, Mapping, Triage) | `Prototyp-Kern (voll)` · Externe MCP-Clients = `Später` (`E-17`) |
| **Berichte & APIs** | REST / OpenAPI 3.1 | Getrennte Issue- & Mengen-Reports als druckbares PDF (Typst), Excel, CSV; OpenAPI 3.1 | `Prototyp-Kern` (`iFrame`, Python-SDK, IFC-Converter = `Später`) |
| **AVA & Kosten** | Dummy-LV-Struktur | Dummy-GAEB-Ausgabe | `Klick-Dummy / Stub-Mock` |
| **Behördenportale** | — | Manuell über MVD-IFC-Export | Direkte XBau-API = `Später` |

### 3.5 Rollen, Governance, KI-Datenschutz & Security-Härtung
- **Rollen (RBAC):** (1) *System- & Stammdaten-Admin*, (2) *Modellautor (Architekt/Fachplaner)*, (3) *Entwurfsverfasser / Projektkoordinator*, (4) *Issue-Autor / Gesamtkoordinator (3. Instanz)*.
- **KI-Policy-Matrix (`KI-Modus × Interner AI-Wizard × Externe MCP-Clients`, `R-04` / `E-17`):**

| Projekt-KI-Modus | Interner `AI-Wizard` (über internen MCP-Server) | Offline-/Wörterbuch-Betrieb (`R-14`) | Externe MCP-Clients *(Prototyp: generell `AUS`)* |
|---|---|---|---|
| **1. Ohne KI** | **Technisch gesperrt** (kein LLM-Aufruf; nur statischer Validator, Wörterbuch & manuelle Editoren). | Voller Betrieb mit lokal gebundeltem, **versionsgepinntem Basis-Wörterbuch** (keine Online-bSDD-Abhängigkeit zur Laufzeit). | **Technisch hart gesperrt** (auch in späteren Ausbaustufen nicht aktivierbar). |
| **2. EU-Rechenzentrum + AVV** | Aktiv über konfigurierbare EU-LLM-API (AVV; Zero-Data-Retention, sofern vom Anbieter vertraglich zugesichert). | Lokal gepinntes Wörterbuch + optionaler Online-bSDD-Sync beim Setup. | Prototyp: `AUS`. *(Später: Default `OFF`, nur per Admin-Opt-In, Scoped-Token, `Draft-Only`, Audit-Log & Datenabfluss-Warnung.)* |
| **3. Eigenes / lokales LLM** | Aktiv über OpenAI-kompatiblen Self-Hosted-Endpoint (z. B. vLLM/Ollama auf eigenem GPU-Host). | Lokal gepinntes Wörterbuch (100 % Air-Gapped-fähig). | Prototyp: `AUS`. *(Später: wie Modus 2 nur per explizitem Admin-Opt-In.)* |

- **Verbindliche Privacy-, Prompt-Injection- & HITL-Guardrails (`R-15`):**
  1. *Datenminimierung & PII-Schutz:* Niemals ganze IFC-Dateien, Rohgeometrie oder personenbezogene Daten (z. B. Autorennamen aus IFC-Headern oder Freitext-Issue-Kommentaren) ungefiltert an LLMs senden; MCP-Read-Tools liefern nur minimierte Schema-/Klassen-/Befundgruppen-Auszüge.
  2. *Prompt-Injection-Abwehr:* Alle aus IFC-Attributen oder hochgeladenen Dokumenten stammenden Texte werden strikt als nicht vertrauenswürdige Daten gekapselt; LLM-Antworten werden gegen strikte Pydantic-/JSON-Schemas geparst (keine freien autonomen Tool-Schreibketten).
  3. *Technisches HITL-Draft-Gate & Audit-Log:* Schreibende MCP-Tools können technisch ausschließlich `Draft`-Objekte anlegen (Freigabe nur durch authentifizierten Nutzer nach 3D-Preview); jeder KI-/MCP-Aufruf wird revisionssicher protokolliert.

---

## 4. Konflikt- & Lücken-Auflösungsregister (`.docx` vs. `.xlsx` vs. `.jpg`)

| # | Konflikt / Lücke zwischen den Rohquellen | Verbindliche Auflösung |
|---|---|---|
| **K-1** | **Bauordnung / Brandschutz / Barrierefreiheit:** `.docx` fordert > 40 MBO/SächsBO-Regeln; `.xlsx` stuft Brandschutz (`UC-11`, Zeile 11) & Barrierefreiheit (`UC-13`, Zeile 14) auf `MVP = falsch` und LBO/B-Plan (`UC-06`, Zeile 12) auf *„nur Beispiel“*. | `UseCases.xlsx` führt beim MVP: **5 exakt auf `UC-06` (LBO/B-Plan) zugeschnittene Regeln** inkl. `IfcSite`-Z-Raycast & Transparenz-Katalog (`E-18`); `UC-11` & `UC-13` sind `Später` (offenes JSON-Regelformat sichert Erweiterbarkeit). |
| **K-2** | **Behördenportal / XBau:** `UC-04` (`UseCases.xlsx` Zeile 3) erwähnt *„Unterstützung für Behörde-Portal“*; `.docx` Kap. 4 stellt Behördenportale zurück. | Keine direkte XBau-/Behörden-API im Prototyp (`Später`). Schema-erhaltender MVD-IFC-Export auf `L0`-Basis deckt die manuelle Übergabe an Fachplaner/Behördenportale ab. |
| **K-3** | **Modul- & Schnittstellen-Divergenzen (`.jpg` vs. `.docx`):** `MCP Server` & `Node-Editor` nur in `.jpg`; `Mapping-Service`, `PDF`, `BCF`, `Delta-Vergleich` & `CAD-Plugin` fehlten in `.jpg`; Randpunkte `.cset`, `iFrame`, Python-SDK/Converter. | Vereint: `Mapping` als eigene Pipeline-Stufe; `MCP Server` im Prototyp als interne KI-Tool-Schicht (`E-17`); kuratierter `Node-Editor`, `PDF/Excel/BCF/MVD-IFC` & `2-Schritt-Delta` im Kern; `CAD-Plugin-Preview`, `GAEB/AVA`, `.cset`-Tab & In-App-Notifications als Klick-Dummy; `.cset`-Parser, `iFrame`, Python-SDK, IFC-Converter & echtes CAD-Plugin = `Später`. |
| **K-4** | **Persistenz-Widerspruch:** 11 DB-Zylinder & 4 `Modell`-Zylinder in `.jpg` vs. Overlay-Schichten & Snapshots in `.docx`. | Die 11 Zylinder bilden den **logischen Datenkatalog**; technisch gilt **FACT/DIM (`DATA/AUX`)** über `StoragePort` (Blob/Parquet mit Tenant-Prefix), `PostgreSQL` (DIM/AUX mit RLS) & **Polars** (FACT-Engine); die 4 `Modell`-Zylinder sind die 4 Non-Destructive Layer-Stadien (`L0–L3`). |
| **K-5** | **Offene Stellen (`.jpg` & `.xlsx`):** `Issue-Management → ?`, `Review and Release (Model-Preview?)`, unverbundenes `Refresh gefiltert`, leere Spalte `Anforderungen` in `.xlsx`. | Alle geschlossen: Issue-Management = Sandbox + Meilenstein-Gate + Sammel-Issues + 4-Stufen-Lifecycle + BCF/OpenCDE; Model-Preview = verpflichtendes 3D-Review vor Draft-Freigabe; `Refresh gefiltert` = bedingter DAG-Einstieg (`M`/`MOD`/`VAL`); Anforderungen in Kap. 2.1 abgeleitet. |
| **K-6** | **UX-Spannungsfeld:** „5-Sekunden-Einstieg“ vs. strenge Multi-User-CDE-Governance. | Gelöst über die **orthogonale 2×2-Projektsteuerung** (`Single/Multi-User` × `Schnellstart/Governance`, `E-19`). |

---

## 5. Explizite Abgrenzung zur veralteten Referenz `res/BimCore_Architektur_261127_1500.html`

Die HTML-Datei aus `res/` (Stand November 2026) ist eine **veraltete Vorversion** und wird **nicht** als Architektur- oder Anforderungsgrundlage verwendet. Konkret überholt sind:
1. **Älterer Scope-Stand:** Bildet die `.docx`-Vollvision ab und berücksichtigt den späteren `UseCases.xlsx`-MVP-Zuschnitt (Stand Dezember 2026), die Beispiel-Szenarien und die Klick-Dummies noch nicht.
2. **Überholte MCP-Skizze (Tab 04):** Öffnet `MCP-1` bis `MCP-5` direkt für externe KI-Clients/Bots; gemäß `E-17` wird der MCP-Server im Prototyp ausschließlich tool-intern für den `AI-Wizard` unter strikter Projekt-KI-Policy betrieben.
3. **Unsaubere & unvollständige Datenflüsse:** Tab 01 fasst BCF und GAEB-LVs fachlich unsauber in einem gemeinsamen Ausgabeknoten (`BCF_OUT`) zusammen; zentrale Bausteine (`Node-Editor`, `Model-Health-Check`, Server-Mesh-Pipeline, Master-Data-Draft/3D-Preview-Release, stufengenaues `Refresh gefiltert`, Multi-Modell-Koordination, FACT/DIM-Persistenz) fehlen.
4. **Verzicht auf HTML-Viewer als Pflichtformat:** Gemäß `E-14` verzichtet Stufe 2 auf eine separate HTML-Diagramm-Datei zugunsten 100 % Git-diffbarer Markdown-/Mermaid-Dokumentation und maschinenlesbarer Contracts.

---

## 6. Vollständiges Entscheidungsprotokoll (`E-01` bis `E-21`)

| ID | Themenblock | Verbindliche Entscheidung | Begründung / Trade-off |
|---|---|---|---|
| **E-01** | Quellen-Hoheit | `UseCases.xlsx` (1-Blatt-Stand) führt beim MVP-Scope; `.docx` führt bei Vision/Prinzipien; `.jpg` ergänzt Modul-/Prozesskatalog. | Löst Bauordnungs-/Scope-Konflikt eindeutig und nutzt die aktuellste MVP-Priorisierung. |
| **E-02** | Fachlicher Prototyp-Kern | **Voll-MVP** (alle 6 MVP-Use-Cases `UC-01`..`UC-06` & alle 4 Anreicherungsstufen), kombiniert mit gezielten **Beispiel-Szenarien** (`E-03`, präzisiert in `E-18`/`E-21`). | Beweist den gesamten Plattform-USP ohne unbegrenzten Geometrie-Scope. |
| **E-03** | Risiko-Reduzierung über Beispiel-Szenarien | (1) `UC-01`: 2-Modell-Hard-Clash; (2) Anreicherung St. 2: wenige generische Extrusions-/Offset-Typen; (3) Anreicherung St. 3: nur Wand↔Raum (weitere vorbereitet); (4) `UC-06`: 5 einfache LBO/B-Plan-Regeln (`E-18`); (5) `UC-04`: schema-erhaltender MVD-Export auf `L0`-Basis; (6) Node-Editor: kuratierter Core-Satz (~10–15 Nodes); (7) OpenCDE: echter Adapter gegen lokalen Mock-Server. | 100 % reale Ziel-Architektur & Regel-IR bei kontrolliertem Edge-Case-Risiko. |
| **E-04** | Peripherie & KI-Architektur | Getrennte Reports & Basis-Exporte (PDF, Excel, CSV, BCF, IDS, JSON), 2-Schritt-Snapshot-Delta, Node-Editor, OpenCDE + 4-Stufen-Issue-Lifecycle und **KI-Assistent auf Basis eines internen MCP-Servers** (`E-17`) im Prototyp-Kern. | Einheitliche interne MCP-Tool-Grenze; volle End-to-End-Demonstrationsfähigkeit. |
| **E-05** | Klick-Dummies & Zurückstellungen | **Klick-Dummies:** GAEB/AVA-Zuordnung, One-Button-CAD-Plugin-Preview (Regel-Pop-up virtuell echt), Migrations-Wizard/`.cset`-Tab, In-App-Notification-Feed. **`Später`/`Out-of-Scope`:** `UC-07`..`UC-25`, externe MCP-Clients, CAD-interne Datenherkunfts-Doku, Regel-Teamzuweisung, echtes CAD-Plugin, Billing-UI, 2D-CAD-Symbole, XBau-API, `.cset`-Parser, `iFrame`, Python-SDK, IFC-Converter, `.rvt`. | Macht Produktvision im UI erlebbar ohne Desktop-SDK-, Billing- oder Drittsystem-Ballast. |
| **E-06** | Architekturstil & Zielgrößen | **Modularer Monolith + asynchrone prozessisolierte Worker-Queues**; Zielgröße **S → L** (Prototyp: ~300 MB / 100k Elemente / 2–4 Fachmodelle / ~20 Nutzer; Ausbau: 1 GB+ / 500k+ / 50+ Mandanten). | Vermeidet Microservice-Overhead im Kleinteam; Prozessisolation schützt vor C++/OCCT-Crashes & OOM. |
| **E-07** | Tech-Stack, Rust & Single Geometry Truth | **Python 3.12+ (FastAPI, Pydantic v2) + Polars (primäre Tabular-/DAG-Engine) + Rust/PyO3-Hot-Paths + Typst (PDF)**; isolierte Worker mit **IfcOpenShell + OCCT + `ifctester` + `bcf`** (Server erzeugt Viewer-Meshes als Single Geometry Truth); Frontend **TypeScript + React + Three.js + React Flow + TanStack Table**; Queue/Cache **Valkey** (`E-15`). | Reifstes OpenBIM-Ökosystem + Rust-Performance, ohne doppelte Tabular-Engine und ohne Geometrie-Drift zwischen Server und Browser. |
| **E-08** | Lizenz-Policy | Permissive Lizenzen (`MIT, Apache-2.0, BSD, ISC, PostgreSQL, Zlib`) frei; `LGPL-2.1/3.0` & `MPL-2.0` zulässig unter strikter Erfüllung aller Verbreitungspflichten (insb. für Self-Hosting-Images & Frontend: dynamische Austauschbarkeit, Lizenztexte/NOTICE, Source-Offer, Veröffentlichung eigener Lib-Änderungen) + CI-SBOM-Check. **GPL & AGPL strikt verboten.** | Rechtssicher für Cloud-SaaS **und** optionales Self-Hosting-Bundle (`R-05`). |
| **E-09** | Persistenz-Topologie (FACT/DIM) | Technische Trennung nach **FACT/DIM (`DATA/AUX`)** mit durchgängiger Mandanten-Isolation: `StoragePort` (Blob/RAW & Parquet-FACT, Pfad `tenants/<tenant_id>/...`), `PostgreSQL` (DIM/AUX inkl. Meilenstein-Matrix & RLS), **Polars** (FACT-Verarbeitung Layer `L0–L3`), **Valkey** (Queue/Cache; präzisiert durch `E-15`). | Löst das `.jpg`-11-Zylinder-Bild sauber auf, wahrt Lizenz-Compliance und Mandantentrennung über alle Speicher. |
| **E-10** | Hosting & Betrieb (Dual-Mode) | **Dual-Mode Container-Deployment:** Ein Docker-Stack mit HTTPS (`Caddy`/`Traefik`) läuft sowohl auf **EU-VPS / Container-Web-Hosting** **als auch 1:1 lokal (`docker compose up`)** ohne externen Hoster; im Ausbau Managed DB/EU-S3 + **optionales Self-Hosting-Container-Bundle**. Low-Ops für 1–3 Personen. | Online-Pilotbetrieb sofort erreichbar, null Vendor-Lock-In, lokal ohne Cloud-Dienstleister startbar. |
| **E-11** | KI-Modi & Datenschutz | Alle **3 KI-Modi ab Prototyp** per Projekt-Policy (Ohne KI [lokal gepinntes Wörterbuch] / EU-API+AVV / lokales LLM via OpenAI-kompatiblem Adapter) + Datenminimierung/PII-Filter + Prompt-Injection-Schutz + HITL-Draft-Gate + Audit-Log. | Erfüllt strenge Büro-Datenschutzanforderungen ab Tag 1 und erlaubt Offline-Betrieb. |
| **E-12** | 6 Risiko-Leitplanken | Verbindlich: (1) Einheitliche JSON-Regel-IR (`E-16`), (2) FACT/DIM + unverändertes `L0` + vollständige Snapshot-Manifeste, (3) Inkrementelle Polars/Rust-DAG-Engine + Shared-Boundary-Sharding, (4) IFC-Model-Health-Check + verpflichtender 3D-Live-Preview im HITL-Review, (5) Orthogonale 2×2-Projektsteuerung (`E-19`), (6) Unabhängige Architektur mit offenem JSON-Regelformat. | Entschärft Geometrie-, Qualitäts-, Determinismus-, UX- und Legacy-Risiken strukturell. |
| **E-13** | Miro-Interpretation | Gemeinsame Interpretation von `BimCore-Module.jpg` & `BimCore-Kernprozesse.jpg` bestätigt (Mapping-Stufe, 3D-Selection → Filtervorschläge, Model-Preview, 4 Layer-Stadien, stufengenaues `Refresh gefiltert`, Issue-Lifecycle-Anschluss, Persistenz als logischer Datenkatalog). | Alle offenen Stellen und Haftnotizen der Whiteboard-Skizzen sind verbindlich geklärt. |
| **E-14** | Ergebnis-Formate Stufe 2 | **Reines Markdown- & Contract-Paket + zentrales Rahmen-Dokument** (`docs/architecture/README.md` mit Links): arc42-Doku mit C4/Mermaid, `adr/`, `modules/`, `contracts/` (Regel-IR JSON-Schema, OpenAPI 3.1, MCP-Tools JSON-Schema) — **ohne** separate HTML-Übersicht. | 100 % Git-/PR-diffbar und direkt als Umsetzungs-Blueprint nutzbar. |
| **E-15** | Lizenzkonformer Storage-Adapter & Valkey *(Review `R-01`, `R-02`)* | Kein AGPL-Object-Store: Schlanker **`StoragePort`-Adapter** nutzt im Prototyp (lokal & Single-VPS) ein gemountetes Docker-Dateisystem-Volume und schaltet für den Multi-Node-Cloud-Ausbau per Config auf Managed EU-S3 um. Als Queue/Cache wird verbindlich **Valkey (`BSD-3-Clause`)** festgelegt. | Pragmatischste Low-Ops-Lösung ohne Zusatz-Container im Prototyp und 100 % frei von AGPL/SSPL-Risiken. |
| **E-16** | Regel-IR als Obermenge & hybrider IDS-Pfad *(Review `R-03`)* | Die JSON-Regel-IR im Anforderungsmanagement bildet **semantische und geometrische** Regeln ab; **IDS** ist explizit nur das rein semantische Subset. IDS wird beim Import in die Regel-IR übersetzt (für Sekunden-Läufe auf `L1/L2` in Polars); für offizielle buildingSMART-Konformität & Sonderfacetten läuft `ifctester` gegen das im RAM mit `L1/L2` gepatchte `IfcOpenShell`-Modell. | Vereint Single-IR & Sekunden-Updates auf angereicherten Daten mit 100 % buildingSMART-IDS-Treue. |
| **E-17** | Interner MCP-Server im Prototyp *(Review `R-04`)* | Der MCP-Server wird im Prototyp **ausschließlich tool-intern** durch den eigenen `AI-Wizard` genutzt (kein externer MCP-Client-Zugang im Prototyp). | Verhindert technisch jedes Unterlaufen der 3 Projekt-KI-Modi durch externe Clients. |
| **E-18** | 5 LBO/B-Plan-Regeln & Hanglagen-Raycast *(Review `R-09`)* | Die 5 Regeln in `UC-06` decken Belichtung (≥ 1/8), Raumhöhe (≥ 2,40 m), Brüstungshöhe, B-Plan-Gebäudehöhe und 2D-Grenzabstand (`0,4 H`) ab. Höhen über Gelände nutzen vertikalen **Z-Raycast auf `IfcSite`-Gelände-Mesh** mit Fallback auf eine feste Projekt-Geländekote (juristische Sonderfälle im Transparenz-Katalog abgegrenzt). | 100 % treffsicher für `UC-06` ohne Übergriff auf Nicht-MVP-Use-Cases und Hanglagen-tauglich ohne Geometrie-Stau. |
| **E-19** | Orthogonale 2×2-Projektsteuerung *(Review `R-16`)* | Trennung in zwei unabhängige Projekt-Achsen: **Kollaboration (`Single-User` vs. `Multi-User`)** und **Governance-Strenge (`Schnellstart` vs. `Governance`)** gemäß 2×2-Matrix in Kap. 1.2. | Erlaubt sowohl Einzelplanern strenge AIA-/Bauantrags-Governance als auch Teams einen reibungslosen Schnellstart. |
| **E-20** | Einordnung ergänzter `.docx`-Anforderungen *(Review `R-18`)* | **In `Prototyp-Kern (voll)`:** Bundesland + Regelvorschlag, Pflichtparameter-Abfrage (z. B. Gebäudeklasse), Sammel-Issues (N → 1) + KI-Ersteinschätzung, manuelle Zwischen-Snapshots, Status über Metadaten/Datei-Identifier, statische + optionale KI-Regel-Plausibilität, getrennte Issue-/Mengen-Reports. **`Später`:** CAD-interne Eingabeart-Doku & Regel-Teamzuweisung. | Schließt alle fachlichen Lücken zu `.docx` bei minimalem Zusatzaufwand. |
| **E-21** | Volle DIN 277:2021-08 inkl. BGF/KGF *(Review `R-19`)* | `UC-05` umfasst volle DIN 277:2021-08 (**BGF, KGF, NRF = NUF 1–7 + TF + VF**, getrennt nach **Regelfall `R` / Sonderfall `S`**). Einzelräume (`NRF`) und Brutto-Flächenobjekte (`BGF` als `IfcSpace`/`IfcSpatialZone`) inkl. Merkmal `Regelfall/Sonderfall` werden modellseitig vorausgesetzt (per AIA geprüft, `BGF ≥ ∑ NRF`), **`KGF = BGF − NRF`** wird deterministisch berechnet. | 100 % normexakte DIN-277-Auswertung ohne fehleranfällige Wandquerschnitts-Heuristiken. |

---

## 7. Verbindlicher Arbeitsauftrag & Lieferumfang für Stufe 2

Nach Durchführung und vollständiger Einarbeitung des Konsistenz-Reviews (`R-01` bis `R-26`, Entscheidungen `E-15` bis `E-21`) sind **alle fachlichen und architektonischen Leitplanken für Stufe 2 konsistent geklärt**.

**Zu erstellende Artefakte in Stufe 2 (unter `docs/architecture/`, empfohlen via `/goal`):**
1. **Rahmen-Dokument:** `docs/architecture/README.md` (Management-Übersicht, Lesepfad, direkte Links zu allen Kapiteln, ADRs, Modul-Blueprints und Contracts).
2. **arc42-inspirierte Architektur-Dokumentation (`docs/architecture/`):**
   - `01-systemkontext-und-c4.md` (Kontext-, Container- & Komponentensichten mit Mermaid-Diagrammen)
   - `02-datenarchitektur-fact-dim-layer.md` (FACT/DIM-Schema, `StoragePort`/PostgreSQL/Parquet/Polars, Mandanten-Isolation über alle Speicher, unverändertes `L0` + `L0n`, Layer `L1–L3`, Snapshot-Manifeste, 2-Schritt-Delta & stabile `virt_`-IDs, Meilenstein-/Liefermatrix)
   - `03-laufzeit-pipelines-und-geometrie.md` (Upload/Health-Check/Limits, Dark Processing, stufengenaues `Refresh gefiltert`, Determinismus- & Rundungsregeln, Prioritäts-Sharding inkl. geschossübergreifender Bauteile, OCCT-Worker-Isolation, Server-Mesh-Pipeline für Viewer, 2-Modell-Hard-Clash, Wand↔Raum-Kontaktflächen, `IfcSite`-Z-Raycast & volle DIN-277-Ableitung)
   - `04-querschnitt-security-ki-mcp-betrieb.md` (AuthN/AuthZ, RBAC & 2×2-Projektmatrix, 3 KI-Modi, interner MCP-Server mit Privacy-/Prompt-Injection-/Draft-Gate, DSGVO/PII- & Löschkonzept, Dual-Mode-Docker-Deployment + Hardware-Profile, Lizenz-/SBOM-Compliance)
3. **Verbindliche Architecture Decision Records (`docs/architecture/adr/`):**
   - `ADR-001`: Modularer Monolith (Python/FastAPI + Polars + Rust/PyO3 + Typst) & prozessisolierte C++/OCCT-Worker
   - `ADR-002`: FACT/DIM-Persistenz (`StoragePort` Volume→S3, PostgreSQL+RLS, Parquet, Valkey) & durchgängige Mandanten-Isolation
   - `ADR-003`: Einheitliche deterministische JSON-Regel-IR (Semantik + Geometrie) & hybrider IDS-Pfad (`Polars` + In-Memory-`ifctester`)
   - `ADR-004`: Single Geometry Truth (Server-seitige OCCT-Mesh-Generierung für 3D-Viewer) & Determinismus-/Snapshot-Delta-Vertrag
   - `ADR-005`: Interner MCP-Server, 3 KI-Betriebsmodi, Prompt-Injection-Schutz & technisches HITL-Draft-Gate
   - `ADR-006`: Authentifizierung (AuthN/AuthZ für Dual-Mode Web + Lokal) & DSGVO-/PII-/Aufbewahrungskonzept (`R-25`)
   - `ADR-007`: Dual-Mode Container-Deployment & Lizenz-/SBOM-Compliance (inkl. Self-Hosting-Bundle, `R-05`)
4. **Eigenständige Modul-Blueprints (`docs/architecture/modules/`):** Klare Verantwortlichkeiten, Schnittstellen, Datenbesitz, Fehlerbehandlung/Limits und exakter Prototyp-Scope (Voll / Beispiel-Szenario / Klick-Dummy) je Kernmodul.
5. **Maschinenlesbare Schnittstellen-Contracts (`docs/architecture/contracts/`):**
   - `rule-ir.schema.json` (JSON-Schema für semantische **und** geometrische Prüfregeln, Mapping, 4-Stufen-Anreicherung & MVD-Filter inkl. Toleranz-/Rundungsparametern und Node-Editor-Mapping)
   - `openapi.yaml` (OpenAPI-3.1-Kernentwurf inkl. Auth, Staging-CDE, Meilenstein-Matrix, Snapshots, Issues, 2-Schritt-Delta, Exporte & OpenCDE-Anbindung)
   - `mcp-tools.schema.json` (JSON-Schema aller internen MCP-Read-/Draft-Tools inkl. PII-Minimierung & HITL-Draft-Metadaten)
