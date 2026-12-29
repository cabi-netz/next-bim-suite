# Konsolidierte Architektur-Baseline: `next-bim-suite` (Arbeitstitel: BimCore)

> **Status:** Verbindliche, konsistenzgeprüfte Single Source of Truth (Stufe 1 abgeschlossen & entschlackt)  
> **Stand:** 27.12.2026 | **Ziel:** Vollständige, selbsttragende Ausgangsbasis für Stufe 2 (`docs/architecture/`). Die Rohquellen in `res/` müssen in Stufe 2 **nicht** erneut durchgearbeitet werden.  
> **Datenschutz:** Alle Inhalte aus den internen Vorarbeiten wurden gemäß `AGENTS.md` anonymisiert (keine echten Personennamen, keine Namen fremder Prototypen).

---

## 0. Quellen-Hierarchie, Prüfsummentabelle & Datenstand

Bei Konflikten zwischen den ausgewerteten Primärquellen gilt folgende Rangfolge (`E-01`):
1. **MVP-Scope & Priorisierung:** `res/UseCases.xlsx` (führend)
2. **Produktvision, USP, Leitprinzipien, Governance & NFRs:** `res/BimCore_Vision-Konsolidierung_261120.docx` (führend)
3. **Modul-, UI-, Prozess- & Datenkatalog:** `res/BimCore-Module.jpg` & `res/BimCore-Kernprozesse.jpg` (ergänzend, abgestimmt)
4. **Veraltete Vergleichsreferenz (verworfen):** `res/BimCore_Architektur_261127_1500.html` (siehe Kap. 5).

Da `res/` laut `.gitignore` nicht versioniert wird, dokumentieren diese Prüfsummen den exakt ausgewerteten Quellenstand:

| Quelldatei in `res/` | Rolle | Größe | Lokal geändert | SHA-256 |
|---|---|---:|---|---|
| `UseCases.xlsx` | Führend (MVP-Scope) | 15.335 B | 2026-12-27 19:50 | `33146b9728b02a13701a681f933506b2b12ac0eb2583bcda1f5eefe5b46c9330` |
| `BimCore_Vision-Konsolidierung_261120.docx` | Führend (Vision & Prinzipien) | 28.075 B | 2026-12-24 13:14 | `f065e68858c9014c1b1a0b98133b72c2cc651cc9b53180114d21fb4cf1d4bed6` |
| `BimCore-Module.jpg` | Ergänzend (Modul-/Datenkatalog) | 242.629 B | 2026-12-24 13:12 | `d1ead2b71a5368010eaaa42b684afaf02acc54c7f9d9e10c5b06d0f43f346beb` |
| `BimCore-Kernprozesse.jpg` | Ergänzend (Kernprozesse) | 233.974 B | 2026-12-24 13:13 | `051255348583f179b51117cdfb66466a92fffc9352bd862893f0bccb37c43570` |
| `BimCore_Architektur_261127_1500.html` | Verworfen (nur Abgrenzung) | 62.052 B | 2026-12-24 13:14 | `04efbab37ae1758ea1f0370a3ab795525561b6ebea0d831bbabc3b4f61f39084` |

**Befund zu `res/UseCases.xlsx`:** Die Datei enthält exakt **ein Tabellenblatt** (`Anwendungsfälle`, 25 Datenzeilen `Zeile 2–26`, `A1:I26`) ohne Formeln; ein zweites Blatt `Anforderungen` existiert nicht und Spalte `G` (`Anforderungen`) ist leer. Ein aktiver AutoFilter (`MVP = falsch`) blendete die 6 `MVP = wahr`-Zeilen (`Zeilen 3–7, 12`) aus — alle 25 Zeilen wurden vollständig extrahiert; die Anforderungen je MVP-Use-Case in Kap. 2.1 sind transparent aus `.docx` und dem Interview abgeleitet.

---

## 1. Produktvision, Leitprinzipien & Nicht-Funktionale Anforderungen

### 1.1 Vision, Zielgruppen & USP
- **Mission & USP:** Einstiegsschwelle für BIM radikal senken und BIM-Mehrwerte ohne Spezialwissen nutzbar machen durch die nahtlose Kombination aus **Standard-Mapping, Kernmodul 1 (Modellanreicherung in 4 Stufen), Kernmodul 2 (semantische & 3D-geometrische Modellprüfung + Issue-Management), Power-BI-artiger Auswertung und Kollaboration** zu günstigen Lizenzen (deutlich höherer Gesamtnutzen als isolierte Prüfwerkzeuge wie Solibri).
- **Zielgruppen:** *Primär:* Architekten, Entwurfsverfasser, Fachplaner (Tragwerk, TGA, Brandschutz), BIM-Koordinatoren, Kalkulatoren/AVA-Planer. *Perspektivisch:* Prüfingenieure/Sachverständige & Bauaufsichtsbehörden.
- **UX-Rahmen „5-Sekunden-Einstieg“:** Startseite mit ≤ 50 Wörtern Erklärung, ≤ 5 s Video und einem zentralen `.ifc`-Upload-Feld → wendet bekannte, freigegebene Bürostandard-Profile direkt an (oder schlägt bei neuen Strukturen Mappings vor) und führt unmittelbar in Anreichern, Prüfen oder den Projekt-Workflow.

### 1.2 Verbindliche Architektur-Leitprinzipien
1. **Nativer Bürostandard → Universeller interner Standard:** Autoren modellieren unverändert in ihrem Bürostandard; die Plattform übersetzt regelbasiert in einen separaten internen Namespace (Basis buildingSMART **bSDD** & **UCM**) und mappt beim Export bei Bedarf in externe Zielstandards zurück.
2. **Non-Destructive Data Ownership:** Original-IFCs (`L0 Raw`) und native CAD-Dateien werden niemals verändert (Immutability; Statussteuerung rein über Metadaten und Status-Bestandteil im Datei-Identifier ohne Ordner-Verschieben). Alle Mappings, Anreicherungen und Prüfbefunde liegen als versionierte Layer darüber; die Korrekturhoheit bleibt allein beim Autor.
3. **Operationalisierter 100-%-Determinismus bei KI-HITL:**
   - *KI-Grenze:* KI dient nur beratend (AIA-/Text-to-Rule, Mapping-Vorschlag, Befund-Triage inkl. Ersteinschätzung *Mangel / wohl keiner / Frage*, optionale Regel-Plausibilität) — immer mit Konfidenz-%, menschlicher Freigabe und Überschreibbarkeit.
   - *Determinismus-Vertrag:* **Gleicher Datei-`SHA-256` + gleiches Snapshot-Manifest (gepinnte Versionen von Mapping-Profil, Regelsätzen und Wörterbuch-Snapshot) + gleicher Engine-Container-Digest + gleiche Toleranz-/Rundungsparameter = exakt identisches Ergebnis.**
   - *Absicherung:* Kanonische Sortierung nach `stable_element_id` vor allen Float-Aggregationen, feste interne Quantisierung und definierte Ausgaberundung (z. B. Längen `mm` / `0,01 m`, Flächen `0,01 m²`, Volumen `0,01 m³`), Toleranzen als Regel-IR-Parameter. „Selbstlernendes Mapping“ speichert Vorschläge erst nach Nutzerfreigabe als **versioniertes Mapping-Profil**.
4. **Einheitliche deterministische JSON-Regel-IR & gemeinsame Regel-Liste (`E-16`, `E-22`):** Alle Eingabewege (Form-Wizard, Node-Editor, interner KI-Assistent, IDS-/JSON-/Excel-Import, System-Regelpakete) erzeugen **eine** versionierte JSON-Regel-IR (mit JSON-Schema, statischem Validator und Feld `editor_mode: "simple" | "node_based"`). Während **IDS** nur ein **rein semantisches Subset** abbildet, umfasst die Regel-IR Semantik **und 3D-Geometrie**, Mapping, 4-Stufen-Anreicherung und MVD-Filter. **UX & Einbahnstraße:** Alle Regeln stehen in **derselben Übersichtsliste** (gekennzeichnet als Typ `einfach` oder `node-basiert`); im Eingabeformular kann von `einfach` zu `node-basiert` gewechselt werden — dieser Wechsel ist **nicht umkehrbar** (erspart fragile Graph-zu-Formular-Rückübersetzung bei voller Übersichtlichkeit).
5. **1:1-Traceability & Definition `stable_element_id`:** Jedes abgeleitete Merkmal/Element ist fest mit seinem Eltern-Element und der erzeugenden Regel verknüpft (Klick auf virtuelle Elemente öffnet die Regel als Pop-up). Die kanonische **`stable_element_id`** ist für originäre Elemente (`L0`) die IFC-`GlobalId` und für abgeleitete/virtuelle Elemente (`L2`) deterministisch `virt_<sha256(parent_stable_id + rule_id + rule_version + sub_key)>`.
6. **Zero Bottlenecks (Sandbox-Self-Check & Snapshots):** Uploads landen technisch immer zuerst in einer privaten Autoren-Sandbox zum Self-Check (inkl. Prüfung gegen freigegebene Fachreferenzen anderer Gewerke). Die Freigabe erfolgt ohne Neu-Upload als unveränderlicher Snapshot (zusätzlich sind manuelle Zwischen-Snapshots jederzeit per Klick möglich).
7. **Orthogonale 2×2-Projektsteuerung (`Single/Multi-User` × `Schnellstart/Governance`, `E-19`):**

| Kollaboration \ Strenge | **`Schnellstart` (Default beim 5-Sek.-Einstieg)** | **`Governance` (Strenge Projekt-/AIA-Steuerung)** |
|---|---|---|
| **`Single-User`** *(Einzelplaner)* | Sandbox aktiv; Namenskonvention nur Hinweis; keine Pflicht-Liefermatrix; Quality Gate warnt (1-Klick-Snapshot möglich); Issue `Gelöst = Geschlossen`. | Sandbox aktiv; Pflicht-Korrektur-Dialog bei Namensfehlern; Liefer-/Meilenstein-Matrix aktiv; hartes Quality Gate (0 Fehler oder auditierter Override); Issue `Gelöst = Geschlossen`. |
| **`Multi-User`** *(Projektteam)* | Private Sandbox (verborgen bis Freigabe); Namenskonvention nur Hinweis; Quality Gate als Warnung vor Team-Freigabe; 4-Stufen-Lifecycle mit **3. Instanz**. | Private Sandbox; Pflicht-Namenskonvention; verbindliche Liefer-/Meilenstein-Matrix; hartes Quality Gate (0 Fehler oder auditierter Override); 4-Stufen-Lifecycle mit **3. Instanz**. |

### 1.3 Nicht-Funktionale Anforderungen (NFA), Zielgrößen & Hardware-Profile

| Dimension | Prototyp-Ziel (Stufe S) | Produkt-Ausbauziel (Stufe L) | Herkunft & architektonische Absicherung |
|---|---|---|---|
| **IFC-Größe & Elemente** | bis ~300 MB / ~100.000 Elemente | 1 GB+ / 500.000+ Elemente | *Entscheidung `E-06`* · Worker-Parsing, `StoragePort`, Parquet + **Polars** |
| **Multi-Modell** | 2–4 Fachmodelle parallel | 5–10+ Fachmodelle parallel | *Entscheidung `E-06`* · Transformationssicht `L0n` & C++/OCCT-BVH-Index |
| **Nutzer & Mandanten** | 5–20 gleichzeitige Nutzer, 1–5 Mandanten | Hunderte Nutzer, 50+ Mandanten | *Entscheidung `E-06`/`E-09`* · PostgreSQL-RLS **und** Tenant-Scoped `StoragePort` |
| **Live-Update (Semantik / Attribute / Mengen)** | **Sekundenbereich** *(Quelle `.docx`; Einschätzung Ziel: `p95 < 5 s` bei 100k Elem.)* | Sekundenbereich | *Quelle `.docx` / Einschätzung* · Inkrementelles DAG-Re-Run (`Refresh gefiltert`) in **Polars** ohne Re-Parsing |
| **Live-Update (Geometrie)** | Asynchroner Worker-Teillauf mit Live-Progress *(Zielwert per Benchmark in Stufe 3)* | Horizontal skalierter Worker-Pool | *Architektur-Abgrenzung* · Gruppen-Priorisierung (*kleinste Gruppe zuerst*) + BVH-Vorfilter |
| **Voll-Batch-Durchlauf** | **≤ 60 Minuten** *(Richtwert für ~300 MB per Benchmark in Stufe 3)* | **≤ 60 Minuten** für Großprojekte | *Quelle `.docx`* · Prioritäts-Queue (*kleinste Gruppe zuerst*) + Shared-Boundary-Handling für geschossübergreifende Bauteile |
| **Fehlertoleranz & Upload-Härtung** | Robust gegen defekte & manipulierte IFCs/IFCZIPs | Multi-Tenant-Produktivhärtung | *Security-Baseline* · Prozessisolierte C++/OCCT-Worker (Crash-/OOM-Schutz), Limits für Dateigröße, `.ifczip`-Entpack-Ratio, Entity-Count, RAM & Timeouts + **Model-Health-Check** |
| **Revisionssicherheit** | Immutability, Snapshot-Manifeste, Audit-Log | Vollständige Revisionssicherheit | *Quelle `.docx`* · `SHA-256`-Blobs, eingefrorene Manifeste, KI- & Freigabe-Audit-Log |
| **Lizenz-Compliance** | Kommerzielle SaaS- & Self-Hosting-Fähigkeit | Automatisierter CI-SBOM-/Lizenz-Check | *Entscheidung `E-08`* · Permissive Lizenzen (`MIT, Apache-2.0, BSD, ISC, PostgreSQL, Zlib`) frei; `LGPL-2.1/3.0` & `MPL-2.0` mit erfüllten Verbreitungspflichten (Lizenztexte, NOTICE, Source-Offer, dynamische Austauschbarkeit); **GPL & AGPL strikt verboten** |
| **Betrieb / Portabilität** | Dual-Mode: EU-VPS/Container-Web-Hosting **und** 1:1 lokal (`docker compose up`) | EU-Cloud-SaaS (Managed DB/EU-S3, Worker-Scaling) + **optionales Self-Hosting-Bundle** | *Entscheidung `E-10`/`E-15`* · 12-Factor-Container-Stack mit Caddy/Traefik-HTTPS & `StoragePort` (Docker-Volume → EU-S3) |

**Indikative Hardware-Profile *(Einschätzung vor Benchmark in Stufe 3)*:**
1. *Lokal-Dev / Laptop (KI-Modi 1 & 2):* Ab 16 GB RAM (32 GB empfohlen für ~300-MB-IFCs in OCCT), 4–8 CPU-Cores, SSD.
2. *EU-VPS Prototyp-Hosting (KI-Modi 1 & 2):* ~8 vCPU, 24–32 GB RAM, NVMe-SSD.
3. *Self-Hosted-LLM-Knoten (KI-Modus 3 produktiv):* Separater/zugeschalteter GPU-Host (Richtwert ≥ 16–24 GB VRAM für strukturierte JSON-Regelgenerierung via vLLM/Ollama).

---

## 2. Bereinigte Use-Case- & Scope-Matrix (`UC-01` bis `UC-25`)

**Scope-Status:** `Prototyp-Kern (voll)` (End-to-End produktiv) · `Prototyp-Kern (Beispiel-Szenario)` (echter deterministischer Code auf voller Ziel-Architektur, fachlich begrenzter Beispiel-Scope) · `Klick-Dummy / Stub-Mock` (klickbares UI mit Mock-Feedback ohne Produktiv-Backend) · `Später` (anschlussfähig zurückgestellt) · `Out-of-Scope`.

### 2.1 Priorisierte MVP-Use-Cases (alle 6 `MVP = wahr` aus `UseCases.xlsx`)

> *Hinweis:* Die rechte Spalte ist aufgrund der leeren Spalte `G` in `UseCases.xlsx` **transparent aus `.docx` und dem Experten-Interview abgeleitet**.

| ID | `xlsx`-Zl. | Use Case (`UseCases.xlsx`) | Verbr. | Typ | Prio | Anmerkung (`xlsx`) | Verbindlicher Prototyp-Status & Zuschnitt | Abgeleitete Kernanforderungen *(aus Vision & Interview)* |
|---|---:|---|---:|---|---:|---|---|---|
| **UC-01** | 7 | **Planungskoordination** | 80–85 % | Modell | **10** | — | **`Prototyp-Kern (Beispiel-Szenario)`:** **2-Modell-Hard-Clash** (Architektur-Wände/Decken vs. TGA-Kanäle/Rohre im gemeinsamen Projektkoordinatensystem, Toleranz in mm) → Gruppierung pro Durchbruchszone, 3D-Highlight, Sammel-Issue (N→1) & BCF. *(Später: Soft-Clashes, Georeferenzierungs-Reprojektion, Durchbruchs-Vorschläge.)* | Multi-Modell-Viewer (Server-Meshes); Transformationssicht `L0n`; C++/OCCT-BVH + Narrowphase; Befund-Gruppierung; 4-Stufen-Issue-Lifecycle; BCF 2.1/3.0 & OpenCDE-Sync. |
| **UC-02** | 4 | **Mengenermittlung** | 85–90 % | Daten | **9** | *neutrale Aufbereitung* | **`Prototyp-Kern (voll)`:** Neutrale Mengen-/Massenermittlung aus `L0`–`L2` inkl. **Fenster-, Tür- & Ausstattungslisten** (Rohbaumaße, Feuerwiderstand, Schallschutz, U-Werte, Beschläge). *(AVA-Zuordnung & GAEB als `Klick-Dummy`.)* | Standard-Mapping; Anreicherung Stufe 1–4 mit 1:1-Traceability; Merkmals-Aggregationen (gewichtete Summen); Split-Screen-Tabellen mit Presets; eigenständige Mengen-Reports (Excel, CSV, Typst-PDF). |
| **UC-03** | 6 | **Bauherren-Richtlinien (AIA/IDS)** | 80–90 % | Vorschrift | **9** | — | **`Prototyp-Kern (voll)`:** Prüfung auf Namenskonventionen, Klassifizierung & Pflichtattribute (z. B. DIN-276-Kostengruppe, „Tragend“ nicht leer) über hybriden IDS-Pfad (`E-16`, `E-22`). | Standard-IDS-Facetten → Regel-IR in Polars (Sekunden-Läufe auf `L1/L2`); komplexe IDS-Facetten & Konformitätsabnahme via In-Memory-IfcOpenShell-Patcher + `ifctester`; IDS-Import/Export; Plancodierung; Liefer-/Meilenstein-Matrix; Issue-Reports. |
| **UC-04** | 3 | **Design Transfer (MVD)** | 85–90 % | Modell | **8** | *z. B. Unterstützung für Behörde-Portal* | **`Prototyp-Kern (Beispiel-Szenario)`:** **Schema-erhaltender MVD-Filter- & Zielstandard-Export** (IFC4→IFC4 bzw. IFC2x3→IFC2x3 auf `L0`-Basis) mit Filter `originär` vs. `angereichert`, Klassen-/Pset-Filter & Rück-Mapping. *(Später: Cross-Schema 2x3↔4↔4.3, direkte XBau-API.)* | MVD-FilterRules in Master-Data; Rück-Mapping in externe Zielstandards; In-Memory-IfcOpenShell-Patching auf unveränderten `L0`-Originaleinheiten/-koordinaten. |
| **UC-05** | 5 | **Flächenlisten** | 85–90 % | Daten | **6** | *nur DIN277* | **`Prototyp-Kern (voll)`:** **Volle DIN 277:2021-08** (**BGF, KGF, NRF = NUF 1–7 + TF + VF**), jeweils nach **Regelfall (`R`) / Sonderfall (`S`)**, plus digitales Raumbuch (`E-21`). `NRF`-Räume und `BGF`-Flächenobjekte (`IfcSpace`/`IfcSpatialZone`) inkl. Pflichtmerkmal **Raumumschließung (`R`/`S`)** werden modellseitig vorausgesetzt (AIA-Check inkl. `BGF ≥ ∑ NRF`), **`KGF = BGF − NRF`** wird deterministisch berechnet. *(Später: WoFlV, GIF, geometrische BGF-Hüllableitung.)* | `IfcSpace`/`IfcSpatialZone`-Health-Check; AIA-Pflichtcheck für Umschließung (`R`/`S`) & Nutzungsart; Mengenbaustein `KGF = BGF − NRF` je Geschoss und `R`/`S`; Raum-Ausstattungs-Relationen; Split-Screen & Excel-/PDF-Mengenreport. |
| **UC-06** | 12 | **Bauordnungsrecht-Bebauungsplan** | 65–75 % | Vorschrift | **5** | *für MVP nur Beispiel ausarbeiten* | **`Prototyp-Kern (Beispiel-Szenario)`:** **5 LBO/B-Plan-Regeln** (`E-18`): (1) Belichtung Aufenthaltsräume: Fensterfläche ≥ 1/8 Netto-Raumgrundfläche (`IfcSpace ↔ IfcWindow`), (2) Lichte Raumhöhe ≥ 2,40 m (parametrisierbar), (3) Brüstungs-/Umwehrungshöhe ≥ 0,80/0,90/1,10 m nach Absturzhöhe, (4) Gebäudehöhe ≤ B-Plan-Parameter `max_building_height_m`, (5) 2D-Grenzabstand/Baufenster `max(3,0 m, faktor * H)` (z. B. `0,4 H`) gegen `IfcSite`-Linien oder Projekt-Polygon. **Geländebezug:** Vertikaler **Z-Raycast auf `IfcSite`-Terrain-Mesh** (Hanglagen-fähig) + Fallback auf feste Projekt-Geländekote; juristische Sonderfälle (Abgrabungen, Giebel-Drittelung) im **Transparenz-Katalog** abgegrenzt. | Geometrie-fähige Regel-IR; Projektparameter (Bundesland, Gebäudeklasse, B-Plan-Höhe, Referenz-Geländekote, Grenzpolygon); Z-Raycast auf `IfcSite`; Befund mit Bauteil, Messwert & Grenzwert; ehrlicher Transparenz-Katalog. |

### 2.2 Zurückgestellte Use Cases (alle 19 `MVP = falsch`, Prio 1 aus `UseCases.xlsx`)

| ID | `xlsx`-Zl. | Use Case (`UseCases.xlsx`) | Verbr. | Typ | Prio | Anm. | Status | Anschlussfähigkeit |
|---|---:|---|---:|---|---:|---|---|---|
| **UC-07** | 2 | **2D-Planableitung** | 90–95 % | Modell | 1 | *zu anwenderspezifisch* | `Out-of-Scope` | Aufgabe der CAD-Autorensoftware. |
| **UC-08** | 8 | **Raumprogramm-Soll-Ist-Abgleich** | 70–80 % | Vorschrift | 1 | — | `Später` | Auf Regel-IR + DIN-277-Raumbuch aufsetzbar. |
| **UC-09** | 9 | **Visualisierung** | 70–75 % | Modell | 1 | — | `Out-of-Scope` | Kein Rendering-/Vermarktungstool. |
| **UC-10** | 10 | **TGA-Komponentenlisten** | 65–75 % | Daten | 1 | — | `Später` | Über Mapping- & Tabellen-Presets erweiterbar. |
| **UC-11** | 11 | **Brandschutz-Entfluchtungsvorschriften** | 65–75 % | Vorschrift | 1 | — | `Später` | Später über offenes JSON-Regelformat (+ 35-m-Rettungsweg-Graph) erweiterbar. |
| **UC-12** | 13 | **Bestandsmodellierung (Scan-to-BIM)** | 55–65 % | Modell | 1 | — | `Out-of-Scope` | Keine Punktwolken-Rekonstruktion. |
| **UC-13** | 14 | **Barrierefreiheits-Vorschriften (DIN 18040)** | 55–65 % | Vorschrift | 1 | — | `Später` | Später über Bewegungsflächen-/Tür-/Rampen-Regelpakete erweiterbar. |
| **UC-14** | 15 | **Produktionsstücklisten (BOM)** | 50–60 % | Daten | 1 | — | `Später` | Ausbaustufe Auswertungsmodul. |
| **UC-15** | 16 | **Produktions-Fertigungsmodell (LOD 400 / CAM)** | 40–50 % | Modell | 1 | — | `Out-of-Scope` | Nicht Kernzielgruppe. |
| **UC-16** | 17 | **Produzierbarkeit-Fertigungsvorschriften (DfMA)** | 40–50 % | Vorschrift | 1 | — | `Später` | Späteres Regelpaket. |
| **UC-17** | 18 | **Facility-Management-Modell (As-Built)** | 35–45 % | Modell | 1 | — | `Später` | Später via MVD-Export. |
| **UC-18** | 19 | **FM-Bestandsdatenlisten (CAFM / COBie)** | 35–45 % | Daten | 1 | — | `Später` | Exporter-Erweiterung (COBie). |
| **UC-19** | 20 | **Transport-Logistikvorschriften** | 35–45 % | Vorschrift | 1 | — | `Später` | Über Regel-IR (Maße/Gewichte) nachrüstbar. |
| **UC-20** | 21 | **Ökobilanzierung (LCA / CO₂ / Materialpass)** | 30–40 % | Daten | 1 | — | `Später` | Über Mengenbasis + Ökobaudat/EPD nachrüstbar. |
| **UC-21** | 22 | **Wartungs-Montage-Betriebsvorschriften** | 30–40 % | Vorschrift | 1 | — | `Später` | Freiraum-Geometrieprüfung (Phase 2+). |
| **UC-22** | 23 | **Bauablauf-Baustellenlogistikmodell (4D-BIM)** | 25–35 % | Modell | 1 | — | `Out-of-Scope` | Keine 4D-Terminsimulation. |
| **UC-23** | 24 | **Arbeitssicherheits-Baustellenvorschriften** | 25–35 % | Vorschrift | 1 | — | `Später` | Späteres Regelpaket. |
| **UC-24** | 25 | **Technisches Simulationsmodell (Energie/CFD)** | 20–30 % | Modell | 1 | — | `Out-of-Scope` | Keine physikalische Simulation. |
| **UC-25** | 26 | **Baufortschritts-Abrechnungslisten** | 20–30 % | Daten | 1 | — | `Später` | Spätere Status-Auswertung. |

### 2.3 Verbindlicher Scope der Querschnitts-, Anreicherungs- & Peripherie-Bausteine

| Baustein / Feature | Prototyp-Status | Verbindliche Abgrenzung |
|---|---|---|
| **Anreicherung Stufe 1 (Merkmale) & Stufe 4 (Mengenbausteine)** | `Prototyp-Kern (voll)` | Deterministische Berechnung/Gruppierung (z. B. „Malerfläche“, `KGF = BGF − NRF`) in Polars mit Regelpriorisierung & 1:1-Traceability. |
| **Anreicherung Stufe 2 (Virtuelle 3D-Bauteile)** | `Prototyp-Kern (Beispiel-Szenario)` | Wenige generische Extrusions-/Offset-Typen (Schicht/Putz, Rand-Profil/Sockelleiste, Volumen-Proxy) mit Server-Mesh, `virt_`-Hash-ID & Regel-Pop-up. |
| **Anreicherung Stufe 3 (Kontaktflächen)** | `Prototyp-Kern (Beispiel-Szenario)` | Nur **Wand ↔ Raum** (`IfcSpace ↔ IfcWall` inkl. Öffnungsabzug für Türen/Fenster → speist „Malerfläche“); weitere Paarungen architektonisch vorbereitet. |
| **Projektkontext, Bundesland & Pflichtparameter** | `Prototyp-Kern (voll)` | Optionales Bundesland (schlägt passende Regelpakete als Projektkopie vor) + Abfrage fehlender Pflichtparameter (z. B. Gebäudeklasse, B-Plan-Werte; `E-20`). |
| **Mapping, Wörterbuch & Model-Health-Check** | `Prototyp-Kern (voll)` | Versionierte Mapping-Profile, Klassifizierungs-Report, lokal gepinntes Basis-Wörterbuch (Offline-fähig) + optionaler bSDD/UCM-Sync; Upload-Health-Check (GlobalId-Stabilität, Spatial-Struktur, Einheiten, `IfcSpace`-Volumina, Solids). |
| **3D-Viewer & Power-BI-Split-Screen** | `Prototyp-Kern (voll)` | `Three.js` auf Server-Meshes (`IfcOpenShell/OCCT` als **Single Geometry Truth**) gekoppelt mit `TanStack Table`; Geschoss-Grundrisse, Schnittebenen per Klick, Perspektiv/Orthogonal, Modellbaum, Röntgen, Messlinien. |
| **Form-Wizard, 3D-Selection & Live-3D-Preview** | `Prototyp-Kern (voll)` | Gemeinsame Regel-Übersichtsliste (Typ `einfach` vs. `node-basiert`); Formular für Typ `einfach` (Semantik + Geometrie) mit **nicht umkehrbarem Wechsel zu `node-basiert`**, 3D-Selection-Filtervorschlägen, Plausibilitätscheck & verpflichtendem **Live-3D-Preview**. |
| **Visueller Node-Editor** | `Prototyp-Kern (Beispiel-Szenario)` | ~10–15 deterministische Core-Nodes in `React Flow` für Regeln vom Typ `node-basiert` in derselben Regel-Liste und JSON-Regel-IR (`E-22`). |
| **Interner MCP-Server & `AI-Wizard` (HITL)** | `Prototyp-Kern (voll)` | **In-Process-MCP-Tool-Registry** rein für den internen `AI-Wizard` (`E-17`, `E-22`); alle 3 KI-Modi + Datenminimierung + Prompt-Injection-Schutz + HITL-Draft-Gate + Audit-Log. |
| **Sammel-Issues (N→1), KI-Triage & 4-Stufen-Lifecycle** | `Prototyp-Kern (voll)` | Bündelung von N Befunden zu 1 Issue, optionale KI-Ersteinschätzung (*Mangel / wohl keiner / Frage*), 4-Stufen-Lifecycle (`Aktiv → Gelöst → Re-Prüfung → Schließung`) gemäß 2×2-Matrix (`E-19`, `E-20`). |
| **Snapshots (Freigabe & manuell) & 2-Schritt-Delta** | `Prototyp-Kern (voll)` | Vollständige Snapshot-Manifeste bei Meilenstein-Freigabe & als manuelle Zwischen-Snapshots; 2-Schritt-Delta trennt **Planer-CAD- vs. Plattform-Regeländerung**. |
| **Getrennte Reports & Basis-Exporte** | `Prototyp-Kern (voll)` | Eigenständige **Issue-** und **Mengen-Reports** als druckbares PDF (**Typst**), Excel, CSV, BCF 2.1/3.0, JSON-Regelsätze, IDS (semantisches Subset) & MVD-IFC (`UC-04`). |
| **OpenCDE-Connector** | `Prototyp-Kern (Beispiel-Szenario)` | Standardkonformer buildingSMART OpenCDE-Adapter (Documents & BCF 3.0) gegen lokalen OpenCDE-Mock-Server (gekapseltes End-Modul). |
| **GAEB/AVA, CAD-Plugin-Preview, `.cset`-Tab, In-App-Notifications** | `Klick-Dummy / Stub-Mock` | (1) Mock-LV-Zuordnung & Dummy-GAEB-Export; (2) „In CAD selektieren“-Button mit simulierter `GlobalId`/Koordinaten-Payload (Regel-Pop-up virtuell echt); (3) Migrations-Wizard/`.cset`-Vorschau-Tab; (4) In-App-Notification-Feed statt SMTP. |
| **Externe MCP-Clients, CAD-Eingabeart-Doku, Regel-Teamzuweisung** | `Später` | Externe MCP-Clients erst später per Admin-Opt-In (`E-17`); im Prototyp nur technische Herkunft (`L0`/`L1`/`L2`) statt CAD-interner Eingabeart (`E-20`). |
| **Echtes CAD-Plugin, Billing-UI, 2D-CAD-Symbole, XBau, `.cset`-Parser, `iFrame`, Python-SDK, IFC-Converter, `.rvt`, eigene Rust-Crates ohne Benchmark** | `Später` | Bewusst zurückgestellt; eigene PyO3-Rust-Crates werden erst bei per Benchmark nachgewiesenem Engpass eingeführt (`E-22`). |

---

## 3. Fachmodule, Datenarchitektur, Kernprozesse & Schnittstellen

### 3.1 Modulschnitt (Frontend & Modularer Backend-Monolith)
- **Web-Frontend (`TypeScript + React`):** (1) `3D-Visual` (`Three.js` auf Server-Meshes), (2) `Matrix-Table` (`TanStack Table`), (3) `Issue-Management UI`, (4) `Form-Editor multidim`, (5) `Node-Editor` (`React Flow`), (6) `AI-Wizard`, (7) Übergreifende Views (5-Sek.-Start, Delta, Exporte/Klick-Dummies, Projekt-/Admin-Setup).
- **Backend-Kern (`Python 3.12+ / FastAPI + Polars`) & prozessisolierte Worker** *(Detail-Scope siehe Kap. 2)*:
  1. `2.1` *Projects, Mandants & User Manager:* Mandanten, AuthN/RBAC, Projektkontext, 2×2-Profil, KI-Policy.
  2. `2.2` *Staging-CDE & Modellverwalter:* Immutability (Status im Datei-Identifier), Plancodierung, Sandbox, Meilenstein-Gate, Snapshots.
  3. `2.2b` *OpenCDE Connector:* Gekapselter Adapter für OpenCDE Documents & BCF 3.0.
  4. `2.4a` *Ingestion, Health-Check & Mesh-Builder (isolierter `IfcOpenShell/OCCT`-Worker):* Limits, IFC-Parsing, Health-Diagnose, `L0 Raw` + `L0n`, C++-BVH (`ifcopenshell.geom.tree`) & Server-Viewer-Meshes.
  5. `2.3` *Requirements & Master-Data:* System-/Projekt-Regelsets, gepinntes Wörterbuch (+ bSDD/UCM), Liefer-/Meilenstein-Matrix, `Draft → 3D-Preview → Release`, Transparenz-Katalog, Regel-IR-Validator & IDS-Adapter.
  6. `2.4b` *Rule-based Mapping:* Übersetzung `L0 → L1` über gepinnte Profile + Klassifizierungs-Report.
  7. `2.5` *Rule-based Modification (Kernmodul 1):* Stufe 1 & 4 in Polars; Stufe 2 & 3 über OCCT-Worker.
  8. `2.6a` *Rule-based Validation (Kernmodul 2):* Semantik in Polars, komplexe IDS/Abnahme über In-Memory-`ifctester`, 5 LBO-Regeln & 2-Modell-Clash über OCCT-Worker.
  9. `2.6b` *Issue Management:* Gruppierung, Sammel-Issues (N→1), 4-Stufen-Lifecycle, In-App-Feed, BCF 2.1/3.0.
  10. `2.7` *Analytics, Delta & Exporter:* Polars-Aggregationen, 2-Schritt-Delta, Typst-PDF, Excel/CSV, MVD-IFC auf `L0`-Basis, IDS/JSON, GAEB-Dummy.
  11. `KI-Schicht` *In-Process-MCP & LLM-Gateway:* Interne Tools für `AI-Wizard`, Policy-Router (Modi 1–3), PII-/Prompt-Injection-Guard, HITL-Draft-Gate, Audit-Log.

### 3.2 Logischer Datenkatalog, FACT/DIM-Persistenz & Mandanten-Isolation
Die 11 Zylinder aus `BimCore-Module.jpg` definieren den **logischen Datenkatalog**, technisch getrennt nach **FACT/DIM (`DATA/AUX`, `E-09`, `E-15`)** mit Mandanten-Isolation über **alle** Speicherklassen:

- **RAW / BLOB (`StoragePort`-Adapter — Prototyp lokal & Single-VPS auf Docker-Dateisystem-Volume; Cloud-Ausbau per Config auf Managed EU-S3):**
  - *Inhalt (`Blob-Storage`):* Unveränderliche Original-IFCs (`SHA-256`), Server-Viewer-Meshes, BRep-/BVH-Caches, Exporte (MVD-IFC, PDF, Excel, BCF).
  - *Mandanten-Isolation:* Erzwungener Pfad `tenants/<tenant_id>/projects/<project_id>/...` ausschließlich hinter einem zentralen **Tenant-Scoped Storage-Service** (keine Client-Pfade; Zugriff erst nach RLS-geprüfter Berechtigung in PostgreSQL; im S3-Ausbau getrennte IAM-Prefix-Policies).
- **DIM / AUX / Governance (`PostgreSQL` mit `tenant_id` & Row-Level-Security `RLS`):**
  - *Entitäten:* `Projects` (inkl. Bundesland, Pflichtparameter, 2×2-Profil, KI-Policy), `Users` & Rollen, `Subscriptions` (Schema vorbereitet), `Settings`, `Use cases`, `Milestones`, `DeliveryTypes`, `DeliveryMatrix`, `MilestoneUseCaseAssignments`, `Mapping Profiles`, `Derivation / Validation / MVD-Filter Rulesets` (JSON-Regel-IR, `Draft/Release`, Transparenz-Katalog), `DictionarySnapshots` (versionsgepinnt), `Issues`, `Snapshots` (Manifeste), `Audit-Logs`.
- **FACT / Analytische Modell-Daten (`Parquet` hinter demselben Tenant-Scoped `StoragePort` + `Polars`):**
  - *Die 4 Non-Destructive Layer-Stadien (`Model-Data` + Cross-Tenant-Isolationstests):*
    - **`L0 Raw` (strikt unverändert):** Original-Elemente, Original-`GlobalId`s, Original-Einheiten & Original-Koordinaten + Model-Health-Report. Separat daneben: abgeleitete **Transformationssicht (`L0n`)** mit SI-Einheitenfaktoren und Projekt-Koordinatentransformation.
    - **`L1 Mapped`:** Übersetzte Klassen/Merkmale im separaten internen Namespace (`L0` bleibt unangetastet).
    - **`L2 Enriched`:** Angereicherte Merkmale, virtuelle 3D-Elemente, Wand↔Raum-Kontaktflächen & Mengenbausteine (inkl. `KGF = BGF − NRF`) mit `parent_stable_id`, `rule_id`, `rule_version` & `virt_`-Hash-ID.
    - **`L3 Validated`:** Prüfbefunde (Bauteil, Regel, Messwert, Grenzwert, Einheit, Status, Clash-Zonen) + optionale KI-Triage-Entwürfe.
- **Snapshot-Manifest & 2-Schritt-Delta:**
  - *Manifest-Pflichtfelder:* `snapshot_id`, `tenant_id`, `project_id`, `milestone_id` (optional), Modell-`SHA-256`-Liste, gepinnte Versions-IDs aller aktiven Mapping-Profile, Regelsätze & `dictionary_snapshot_id`, Engine-Container-Digest, Zeitstempel, Nutzer, Typ (`milestone_release` | `manual_checkpoint`), optional `override_reason`.
  - *2-Schritt-Delta (Snapshot A `[Modell_A, Regeln_A]` vs. B `[Modell_B, Regeln_B]`):* Berechnet Zwischenstand `(Modell_B, Regeln_A)` → `Delta_CAD = (B, Regeln_A) − (A, Regeln_A)` und `Delta_Regel = (B, Regeln_B) − (B, Regeln_A)`. Match über `stable_element_id`; bei im Health-Check erkannter `GlobalId`-Instabilität optionales Typ+Geometrie-Fingerprint-Matching (explizit als *„heuristisch zugeordnet“* markiert).
- **Prioritäts-Queue & Cache (`Valkey`, `BSD-3-Clause`):** Gruppen-Priorisierung (*kleinste Gruppe zuerst*), SSE/WebSocket-Progress, Hot-Cache.

### 3.3 Konsolidierte End-to-End-Kernprozesse

```mermaid
flowchart LR
    U[IFC Upload] --> B[(StoragePort: Blob immutable)]
    B --> P[Worker: Parsing, Health-Check, L0n & Server-Meshes]
    P --> L0[(L0 Raw + L0n)]
    L0 --> M[Rule-based Mapping → interner Namespace]
    M --> L1[(L1 Mapped)]
    L1 --> REV{Neue Abweichung?}
    REV -->|Ja: HITL| MDP[Master-Data Draft → 3D-Preview → Release]
    MDP --> MDS[(PostgreSQL: Master Data)]
    REV -->|Nein: Dark Processing| MOD[Rule-based Modification: Stufe 1–4]
    MOD --> L2[(L2 Enriched)]
    L2 --> VAL[Rule-based Validation: Semantik/IDS, 5 LBO, 2-Modell-Clash]
    VAL --> L3[(L3 Validated)]
    L3 --> UI[3D-Split-Screen, Self-Check, Delta & Export]

    MDS -.->|Refresh gefiltert: Mapping| M
    MDS -.->|Refresh gefiltert: Anreicherung| MOD
    MDS -.->|Refresh gefiltert: Prüfung| VAL

    UI -->|Zwischen-Snapshot oder Quality Gate erfüllt| SNAP[(Snapshot-Manifest & 4-Stufen-Issues)]
    UI -->|Design Transfer auf L0 + L1/L2| EXP_IFC[Schema-erhaltender MVD-IFC-Export mit Rück-Mapping]
    UI -->|Reporting & Koordination| EXP_REP[Issue- & Mengen-Reports: PDF / Excel / CSV / BCF]
```

1. **Prozess 0 – Setup:** Admin/Seed legt Mandant, Nutzer & Projekt (Bundesland + Regelvorschlag, Pflichtparameter, 2×2-Profil, KI-Modus 1–3) an; im Schnellstart direkter 5-Sekunden-Upload ohne Vorab-Setup.
2. **Prozess 1 – Master-Data & Regel-Lifecycle:** Alle Regeln liegen in **einer gemeinsamen Übersichtsliste** (Typ `einfach` oder `node-basiert`). Drei Wege in ein `Draft` der JSON-Regel-IR: **(W)** unstrukturierte Dokumente via internem KI-Assistenten, **(I)** strukturierter Import (IDS, JSON, Excel), **(M)** manuell über Form-Wizard (`einfach`, mit nicht umkehrbarem Wechsel zu `node-basiert`) oder direkt im Node-Editor (`node-basiert`), inkl. 3D-Selection → Filtervorschläge. Statischer (optional KI-)Plausibilitätscheck + verpflichtender **Live-3D-Model-Preview** vor `Release`.
3. **Prozess 2 – Upload, Dark Processing & `Refresh gefiltert`:** Upload in Sandbox → `SHA-256`-Blob → OCCT-Worker (`L0 Raw`, `L0n`, Health-Check, BVH, Server-Meshes) → Mapping (`L1`, Klassifizierungs-Report; bei Abweichungen HITL-Dialog) → Anreicherung (`L2`) → Prüfung inkl. freigegebener Fachreferenzen (`L3`) → Split-Screen. Regeländerungen triggern **`Refresh gefiltert`** ab der frühesten betroffenen Stufe (`M`/`MOD`/`VAL`) ohne Re-Parsing.
4. **Prozess 3 – Quality Gate & Issue-Lifecycle:** Freigabe ohne Neu-Upload gemäß 2×2-Matrix → Snapshot-Manifest (manuelle Zwischen-Snapshots jederzeit möglich). Sammel-Issues (N→1); Auto-Vorschlag `Gelöst` nach Korrektur-Upload (manuelles Übersteuern nur mit Warnhinweis). *Single-User:* `Gelöst = Geschlossen`. *Multi-User:* In-App-Notification an 3. Instanz → `Re-Prüfung` → `Schließung` + BCF/OpenCDE.
5. **Prozess 4 – Auswertung, 2-Schritt-Delta & Export:** Split-Screen-Auswertung (Mengen, Fenster-/Türlisten, volle DIN 277) → getrennte **Issue- und Mengen-Reports** (Typst-PDF, Excel/CSV, BCF), 2-Schritt-Delta (CAD vs. Regel) & schema-erhaltender MVD-IFC-Export auf `L0`-Basis.

### 3.4 Schnittstellen & Interoperabilität

| Bereich | Input (Prototyp) | Output / Sync (Prototyp) | Status / Abgrenzung |
|---|---|---|---|
| **Modelle** | IFC2x3, IFC4 (Single/Multi, `.ifczip` mit Limit) | Schema-erhaltendes MVD-IFC (`originär`/`angereichert`, Rück-Mapping auf `L0`) | `Prototyp-Kern` (Cross-Schema & `.rvt` = `Später`) |
| **Regeln** | IDS (Semantik), JSON-IR (Semantik+Geometrie), Excel, AIA/Text | IDS (semantisches Subset), JSON-Regelsätze (voll), Excel | `Prototyp-Kern` (`.cset` = `Klick-Dummy`-Tab) |
| **CDE & Issues** | BCF 2.1/3.0, OpenCDE (lokaler Mock-Server) | BCF 2.1/3.0, OpenCDE Sync | `Prototyp-Kern` (CAD-Plugin = `Klick-Dummy`-Preview) |
| **KI & MCP** | **In-Process-MCP** (`AI-Wizard` ↔ LLM-Gateway) | Minimierte Read-Auszüge + `Draft-Only`-Vorschläge | `Prototyp-Kern` (Externe MCP-Clients = `Später`) |
| **Reports & API** | REST / OpenAPI 3.1 | Getrennte Issue-/Mengen-PDFs (Typst), Excel, CSV; OpenAPI 3.1 | `Prototyp-Kern` (`iFrame`, Python-SDK, Converter = `Später`) |
| **AVA & Behörde** | Dummy-LV | Dummy-GAEB; Behördenübergabe manuell per MVD-IFC | GAEB = `Klick-Dummy`; XBau-API = `Später` |

### 3.5 Rollen, KI-Policy-Matrix & Security-Härtung
- **Rollen (RBAC):** (1) *System-/Stammdaten-Admin*, (2) *Modellautor*, (3) *Entwurfsverfasser / Projektkoordinator*, (4) *Issue-Autor / Gesamtkoordinator (3. Instanz)*.
- **KI-Policy-Matrix (`E-11`, `E-17`):**

| Projekt-KI-Modus | Interner `AI-Wizard` (In-Process-MCP) | Wörterbuch-Betrieb | Externe MCP-Clients *(Prototyp: `AUS`)* |
|---|---|---|---|
| **1. Ohne KI** | **Technisch gesperrt** (0 LLM-Calls; nur statischer Validator & Editoren). | Lokal gebundeltes, **versionsgepinntes Basis-Wörterbuch** (100 % offline). | **Technisch hart gesperrt** (auch später nicht aktivierbar). |
| **2. EU-Cloud + AVV** | Aktiv über EU-LLM-API (AVV; Zero-Data-Retention sofern vertraglich zugesichert). | Lokal gepinntes Wörterbuch + optionaler Online-bSDD-Sync beim Setup. | Prototyp: `AUS` *(Später: Default `OFF`, nur Admin-Opt-In + Warnung)*. |
| **3. Eigenes / lokales LLM** | Aktiv über OpenAI-kompatiblen Endpoint (vLLM/Ollama auf GPU-Host). | Lokal gepinntes Wörterbuch (Air-Gapped-fähig). | Prototyp: `AUS` *(Später: nur Admin-Opt-In)*. |

- **Security- & Privacy-Guardrails:** (1) *Datenminimierung & PII-Schutz:* Keine ganzen IFCs, keine Rohgeometrie und keine ungefilterten Personendaten (IFC-Header/Issue-Kommentare) an LLMs. (2) *Prompt-Injection-Abwehr:* Alle IFC-/Dokumenttexte als untrusted Data gekapselt; striktes Pydantic-Output-Schema statt freier Tool-Ketten. (3) *HITL-Draft-Gate & Audit-Log:* Schreibtools erzeugen technisch nur `Drafts` (Freigabe erst durch Nutzer nach 3D-Preview); lückenloses Audit-Log.

---

## 4. Konflikt- & Lücken-Auflösungsregister (`.docx` vs. `.xlsx` vs. `.jpg`)

| # | Konflikt / Lücke zwischen den Rohquellen | Verbindliche Auflösung |
|---|---|---|
| **K-1** | `.docx` fordert > 40 MBO/SächsBO-Regeln; `.xlsx` setzt Brandschutz (`UC-11`) & Barrierefreiheit (`UC-13`) auf `MVP = falsch` und LBO (`UC-06`) auf *„nur Beispiel“*. | `UseCases.xlsx` führt: **5 LBO/B-Plan-Regeln** inkl. `IfcSite`-Z-Raycast & Transparenz-Katalog (`E-18`); `UC-11`/`UC-13` = `Später` (offenes JSON-Regelformat). |
| **K-2** | `UC-04` (`xlsx`-Zl. 3) nennt *„Unterstützung für Behörde-Portal“*; `.docx` Kap. 4 stellt Behördenportale zurück. | Keine direkte XBau-API im Prototyp (`Später`); schema-erhaltender MVD-IFC-Export auf `L0`-Basis ermöglicht manuelle Portal-Übergabe. |
| **K-3** | Modul-Divergenzen `.jpg` vs. `.docx` (`MCP`, `Node-Editor`, `Mapping`, Exporte, `.cset`, `iFrame`, CAD-Plugin). | Vereint gemäß Kap. 2.3 & 3.1 (`Mapping`-Stufe, In-Process-`MCP`, Core-`Node-Editor`, `PDF/Excel/BCF/MVD-IFC`, 4 Klick-Dummies, Rest `Später`). |
| **K-4** | 11 DB-Zylinder & 4 `Modell`-Zylinder in `.jpg` vs. Overlay-Schichten & Snapshots in `.docx`. | 11 Zylinder = logischer Datenkatalog; technisch **FACT/DIM** (`StoragePort` + `PostgreSQL` + `Polars`); 4 `Modell`-Zylinder = Layer `L0–L3` (`E-09`). |
| **K-5** | Offene Stellen (`Issue-Management → ?`, `Model-Preview?`, `Refresh gefiltert`, leere Spalte `G` in `.xlsx`). | Geschlossen: Sandbox + Meilenstein-Gate + 4-Stufen-Issues; Pflicht-3D-Preview; stufengenaues `Refresh gefiltert`; abgeleitete Anforderungen in Kap. 2.1. |
| **K-6** | „5-Sekunden-Einstieg“ vs. strenge Multi-User-CDE-Governance. | Gelöst über die orthogonale **2×2-Projektmatrix** (`Single/Multi-User` × `Schnellstart/Governance`, `E-19`). |

---

## 5. Abgrenzung zur veralteten Referenz `res/BimCore_Architektur_261127_1500.html`

Die HTML-Datei (Stand November 2026) ist veraltet und **keine** Quelle: (1) berücksichtigt den späteren `UseCases.xlsx`-MVP-Zuschnitt, Beispiel-Szenarien und Klick-Dummies noch nicht; (2) öffnet `MCP-1..5` ungefiltert für externe Bots (ersetzt durch In-Process-MCP gemäß `E-17`/`E-22`); (3) fasst BCF und GAEB unsauber in `BCF_OUT` zusammen und lässt `Model-Health-Check`, Server-Meshes, Draft/3D-Preview, stufengenaues `Refresh gefiltert`, Multi-Modell-Clash und FACT/DIM aus; (4) Stufe 2 verzichtet bewusst auf einen HTML-Viewer (`E-14`).

---

## 6. Vollständiges Entscheidungsprotokoll (`E-01` bis `E-22`)

| ID | Thema | Verbindliche Entscheidung *(Detailausprägung siehe Kap. 1–3)* | Kernbegründung |
|---|---|---|---|
| **E-01** | Quellen-Hoheit | `UseCases.xlsx` führt beim MVP-Scope, `.docx` bei Vision/Prinzipien, `.jpg` ergänzt Katalog. | Klare Konfliktauflösung auf aktuellem Stand. |
| **E-02** | Prototyp-Kern | Voll-MVP (`UC-01`..`UC-06` + 4 Anreicherungsstufen) mit Beispiel-Szenarien (`E-03`). | Beweist kompletten USP auf Ziel-Architektur. |
| **E-03** | Beispiel-Szenarien | 2-Modell-Clash (`UC-01`), generische Extrusion/Offset (St. 2), Wand↔Raum (St. 3), 5 LBO-Regeln (`E-18`), schema-erhaltendes MVD-IFC (`UC-04`), ~10–15 Core-Nodes, OpenCDE-Mock. | Begrenzt Geometrie-, Editor- & Drittsystem-Aufwand. |
| **E-04** | Peripherie & KI | PDF/Excel/CSV/BCF/IDS/JSON, 2-Schritt-Delta, Node-Editor, OpenCDE, 4-Stufen-Issues & interner MCP-Assistent im Kern. | Durchgängige End-to-End-Kette. |
| **E-05** | Klick-Dummies | 4 Klick-Dummies (GAEB/AVA, CAD-Preview, `.cset`-Tab, In-App-Feed); `UC-07`..`UC-25` & Rest `Später`/`Out-of-Scope` (Kap. 2.2/2.3). | Zeigt Vision ohne SDK-/Billing-Ballast. |
| **E-06** | Stil & Skalierung | Modularer Monolith + prozessisolierte Worker; `S` (~300 MB / 100k Elem. / ~20 Nutzer) → `L` (1 GB+ / 500k+ / 50+ Mandanten). | Kleinteam-tauglich, isoliert C++/OCCT-Crashes. |
| **E-07** | Tech-Stack | Python 3.12+ (FastAPI, Pydantic v2), **Polars**, **Typst**, `IfcOpenShell/OCCT/ifctester/bcf`-Worker (Server-Meshes), React/TS (`Three.js`, `React Flow`, `TanStack Table`). | Reifstes OpenBIM-Ökosystem + vorkompilierte Rust-Speed. |
| **E-08** | Lizenzen | Permissiv frei; `LGPL-2.1/3.0` & `MPL-2.0` mit erfüllten Verbreitungspflichten (NOTICE, Source-Offer, Austauschbarkeit + CI-SBOM); **GPL & AGPL verboten**. | Rechtssicher für SaaS & Self-Hosting-Bundle. |
| **E-09** | FACT/DIM | BLOB/RAW & Parquet-FACT (`StoragePort` mit Tenant-Prefix), DIM/AUX (`PostgreSQL` mit RLS), Queue/Cache (`Valkey`, `E-15`). | Saubere Datentrennung & Mandanten-Isolation. |
| **E-10** | Dual-Mode-Hosting | Ein Docker-Stack mit Caddy/Traefik-HTTPS für **EU-VPS/Container-Web-Hosting** und **1:1 lokal (`docker compose up`)**; Ausbau inkl. Self-Hosting-Bundle. | Online-fähig, lokal ohne Hoster startbar, Low-Ops. |
| **E-11** | KI & Privacy | Alle 3 KI-Modi ab Prototyp + PII-Minimierung + Prompt-Injection-Schutz + HITL-Draft-Gate + Audit-Log (Kap. 3.5). | Büro-Datenschutz ab Tag 1 inkl. Offline-Modus. |
| **E-12** | Leitplanken | JSON-Regel-IR, unverändertes `L0` + Snapshot-Manifeste, Polars-DAG + Shared-Boundary-Sharding, Health-Check + 3D-Preview, 2×2-Matrix, unabhängige Architektur. | Strukturelle Absicherung aller Hauptrisiken. |
| **E-13** | Miro-Abgleich | Interpretation beider `.jpg`-Skizzen bestätigt (3D-Selection → Filtervorschläge, Model-Preview, `L0–L3`, stufengenaues `Refresh gefiltert`). | Alle offenen Whiteboard-Stellen geklärt. |
| **E-14** | Stufe-2-Formate | Markdown- & Contract-Paket unter `docs/architecture/` mit `README.md` (arc42 + Mermaid, `adr/`, `modules/`, `contracts/`), ohne HTML-Viewer. | 100 % Git-diffbar & direkt für Sprints nutzbar. |
| **E-15** | Storage & Valkey | `StoragePort` (Docker-Volume lokal/VPS → Managed EU-S3 im Ausbau); **Valkey (`BSD-3-Clause`)** als einziger Queue-/Cache-Server. | Frei von AGPL/SSPL und ohne Zusatz-Container lokal. |
| **E-16** | Regel-IR & IDS | Regel-IR umfasst Semantik **und** Geometrie; IDS ist rein semantisches Subset (Standard-Facetten in Polars auf `L1/L2`, Rest/Abnahme via In-Memory-`ifctester`). | Sekunden-Updates auf `L1/L2` ohne `ifctester`-Nachbau. |
| **E-17** | Interner MCP | MCP-Server im Prototyp ausschließlich tool-intern für `AI-Wizard` (keine externen MCP-Clients). | Verhindert Umgehung der Projekt-KI-Modi. |
| **E-18** | 5 LBO-Regeln | 5 Regeln in `UC-06` mit Z-Raycast auf `IfcSite`-Gelände + Referenzkoten-Fallback & Transparenz-Katalog. | Exakt in `UC-06` und Hanglagen-tauglich. |
| **E-19** | 2×2-Matrix | Orthogonale Achsen `Single/Multi-User` × `Schnellstart/Governance` (Kap. 1.2). | Entkoppelt Teamgröße von Governance-Strenge. |
| **E-20** | `.docx`-Abgleich | Bundesland, Pflichtparameter, Sammel-Issues + KI-Triage, Zwischen-Snapshots, Status-Identifier, Plausibilität & getrennte Reports im Kern; CAD-Eingabeart & Regel-Zuweisung `Später`. | Lückenlose `.docx`-Abdeckung ohne Ballast. |
| **E-21** | Volle DIN 277 | `BGF, KGF, NRF` nach `Regelfall/Sonderfall` aus modellseitigen `NRF`- & `BGF`-Objekten (AIA-geprüft) + `KGF = BGF − NRF`. | Normexakt ohne Wandquerschnitts-Heuristik. |
| **E-22** | Komplexitäts-Bremsen & Regel-Liste | (1) Eigene Rust/PyO3-Crates erst **benchmark-getrieben bei Bedarf**; (2) MCP **in-process** & IDS-Polars nur für Basis-Facetten; (3) **eine gemeinsame Regel-Liste** (Typ `einfach` vs. `node-basiert`) mit **nicht umkehrbarem Wechsel** `einfach → node-basiert` im Formular. | Intuitive Gesamtübersicht aller Regeln ohne 4-Toolchain-Zwang, Netzwerk-Overhead & fragile Graph-Rückübersetzung. |

---

## 7. Verbindlicher Arbeitsauftrag & Lieferumfang für Stufe 2

Für Stufe 2 (empfohlen via `/goal`) bestehen **keine offenen Blocker**. Unter strikter Beachtung der Komplexitäts-Bremsen (`E-22`) sind unter `docs/architecture/` zu erstellen:

1. **Rahmen-Dokument:** `docs/architecture/README.md` (Architektur-Überblick, Lesepfad, direkte Links zu allen Kapiteln, ADRs, Modul-Blueprints und Contracts).
2. **arc42-inspirierte Architektur-Dokumentation (`docs/architecture/`):**
   - `01-systemkontext-und-c4.md` (Kontext-, Container- & Komponentensichten in Mermaid)
   - `02-datenarchitektur-fact-dim-layer.md` (FACT/DIM-Schema, `StoragePort`/PostgreSQL/Parquet/Polars, Mandanten-Isolation über alle Speicher, `L0 Raw` + `L0n`, Layer `L1–L3`, `stable_element_id`, Snapshot-Manifeste, 2-Schritt-Delta, Liefer-/Meilenstein-Matrix)
   - `03-laufzeit-pipelines-und-geometrie.md` (Upload/Health-Check/Limits, Dark Processing, stufengenaues `Refresh gefiltert`, Determinismus/Rundung, Gruppen-Sharding inkl. geschossübergreifender Bauteile, OCCT-Worker-Isolation & Server-Mesh-Pipeline, 2-Modell-Hard-Clash, Wand↔Raum-Kontaktflächen, `IfcSite`-Z-Raycast & DIN-277-Ableitung)
   - `04-querschnitt-security-ki-mcp-betrieb.md` (AuthN/AuthZ, RBAC & 2×2-Matrix, 3 KI-Modi, In-Process-MCP mit PII-/Prompt-Injection-/Draft-Gate, DSGVO-/Löschkonzept, Dual-Mode-Docker-Stack + Hardware-Profile, Lizenz-/SBOM-Compliance)
3. **Verbindliche ADRs (`docs/architecture/adr/`):**
   - `ADR-001`: Modularer Monolith (Python/FastAPI + Polars + Typst; eigene Rust/PyO3-Crates erst benchmark-getrieben) & prozessisolierte OCCT-Worker
   - `ADR-002`: FACT/DIM-Persistenz (`StoragePort` Volume→EU-S3, PostgreSQL+RLS, Parquet, Valkey) & durchgängige Mandanten-Isolation
   - `ADR-003`: Einheitliche JSON-Regel-IR (Semantik + Geometrie), gemeinsame Regel-Liste (`einfach` → `node-basiert` nicht umkehrbar) & schlanker IDS-Hybrid (`Polars` + In-Memory-`ifctester`)
   - `ADR-004`: Single Geometry Truth (Server-OCCT-Meshes für Viewer), `stable_element_id` & Determinismus-/2-Schritt-Delta-Vertrag
   - `ADR-005`: In-Process-MCP-Registry, 3 KI-Modi, Prompt-Injection-Schutz & technisches HITL-Draft-Gate
   - `ADR-006`: Leichtgewichtige Authentifizierung (Dual-Mode Web + Lokal) & DSGVO-/PII-/Aufbewahrungskonzept
   - `ADR-007`: Dual-Mode Container-Deployment & Lizenz-/SBOM-Compliance (inkl. Self-Hosting-Bundle)
4. **Eigenständige Modul-Blueprints (`docs/architecture/modules/`):** Verantwortlichkeiten, Schnittstellen, Datenbesitz, Limits/Fehlerbehandlung und Prototyp-Scope (Voll / Beispiel-Szenario / Klick-Dummy) je Modul.
5. **Maschinenlesbare Schnittstellen-Contracts (`docs/architecture/contracts/`):**
   - `rule-ir.schema.json` (JSON-Schema für semantische & geometrische Prüfregeln, Mapping, 4-Stufen-Anreicherung & MVD-Filter inkl. `editor_mode` [`simple` | `node_based`], Toleranzen/Rundung & Node-Graph-Darstellung)
   - `openapi.yaml` (OpenAPI-3.1-Entwurf für Auth, Staging-CDE, Meilenstein-Matrix, Snapshots, Issues, 2-Schritt-Delta, Exporte & OpenCDE)
   - `mcp-tools.schema.json` (JSON-Schema der internen MCP-Read-/Draft-Tools inkl. PII-Minimierung & HITL-Draft-Metadaten)


<!-- markco-comments
{
  "version": 2,
  "comments": [
    {
      "id": "896c1ed1-e3a3-44c0-bfa6-af37cfe9a77a",
      "anchor": {
        "text": "(Arbeitstitel: BimCore)",
        "startLine": 0,
        "startChar": 55,
        "endLine": 0,
        "endChar": 78
      },
      "content": "aka statt Arbeitstitel",
      "author": "Michael Pescht",
      "createdAt": "2026-12-29T19:50:36.449Z"
    },
    {
      "id": "1012a53d-5e54-4bfa-bd42-3b7d754cba0d",
      "anchor": {
        "text": "Da `res/` laut `.gitignore` nicht versioniert wird, dokumentieren diese Prüfsummen den exakt ausgewerteten Quellenstand:",
        "startLine": 16,
        "startChar": 0,
        "endLine": 16,
        "endChar": 120
      },
      "content": "kann entfallen, da res/ jetzt nicht mehr in .gitignore",
      "author": "Michael Pescht",
      "createdAt": "2026-12-29T19:53:08.893Z"
    },
    {
      "id": "77217318-e361-4794-a81d-00409a34ad5d",
      "anchor": {
        "text": "Bei Konflikten zwischen den ausgewerteten Primärquellen gilt folgende Rangfolge (`E-01`):",
        "startLine": 10,
        "startChar": 0,
        "endLine": 10,
        "endChar": 89
      },
      "content": "das ist nur für die Historie interessant, was schon verarbeitet wurde. Generell soll BASELINE.md alle relevanten informatiuonen der genannten Quellen aus res/ in konsolidierter, bereinigter Form enthalten, so dass die Originalquellen mit dem Bestehen der BASELINE.md obsolet sind.",
      "author": "Michael Pescht",
      "createdAt": "2026-12-29T19:56:08.381Z"
    },
    {
      "id": "8e887823-e8fd-4703-bb66-fc5a88a75e24",
      "anchor": {
        "text": "Nativer Bürostandard → Universeller interner Standard",
        "startLine": 38,
        "startChar": 5,
        "endLine": 38,
        "endChar": 58
      },
      "content": "dieses Prinzip setzt auch \"sauberes Arbeiten\" voraus, um die Stufe des Mappings nicht unnötig kompliziert zu machen.",
      "author": "Michael Pescht",
      "createdAt": "2026-12-29T19:58:34.229Z"
    },
    {
      "id": "45e8d45a-8a49-4d18-a139-8bad449ae439",
      "anchor": {
        "text": "IFC-`GlobalId`",
        "startLine": 45,
        "startChar": 300,
        "endLine": 45,
        "endChar": 314
      },
      "content": "achtung: GlobalId muss nur je IFC-Datei eindeutig sein. Durch Kopieren einer CAD-Datei werden auch die UUIDs übernommen. Es kann vorkommen, dass die GlobalId auch je Datei nicht eindeutig ist (cadwork). Das ist ein Fehler, darf aber kein Gamestopper werden. Ein weiterer Fall ist, dass nicht alle Entitäten in IFC überhaupt eine GobalId haben. Diese Gegebenheiten müssen bei den Algorythmen zur Bestimmung der stable_element_id berücksichtigt werden.",
      "author": "Michael Pescht",
      "createdAt": "2026-12-29T20:07:36.157Z"
    },
    {
      "id": "6e063d4d-f573-42ca-b2d8-73b63c73f252",
      "anchor": {
        "text": "Sandbox-Self-Check",
        "startLine": 46,
        "startChar": 23,
        "endLine": 46,
        "endChar": 41
      },
      "content": "entsprechend BIM-Standards gelten vier Zyklen für informations-Container, die auf einer CDE gespeichert werden: work-in-progress, shared, published, archived. unabhängig davon ist der eigentliche Modellstatus, der als teil der Plancodierung auf die Modellinhalte bezogen ist.",
      "author": "Michael Pescht",
      "createdAt": "2026-12-29T20:12:13.778Z"
    },
    {
      "id": "1572d770-a852-4d14-8064-25b935457398",
      "anchor": {
        "text": "2.3 Verbindlicher Scope der Querschnitts-, Anreicherungs- & Peripherie-Bausteine",
        "startLine": 117,
        "startChar": 4,
        "endLine": 117,
        "endChar": 84
      },
      "content": "Anforderungsmanagement kommt hier noch zu kurz. Bisher wurden nur die Regeln erstellt, aber nicht die restlichen bestandteile des Anforderungsmanagements, vgl. BIMQ\n- welche liefertypen gibt es?\n- welche verfasser gibt es?\n- aus welchem Liefertyp erwarte ich welche Art Element?\n- welche restlichen Bestandteile der Plancodierung?\n- in 3.1 Modulschnitt teils schon erfasst",
      "author": "Michael Pescht",
      "createdAt": "2026-12-29T20:28:41.737Z"
    },
    {
      "id": "5b5eeead-b7d5-4283-8a71-1977413bdf80",
      "anchor": {
        "text": "**CDE & Issues** | BCF 2.1/3.0, OpenCDE (lokaler Mock-Server) | BCF 2.1/3.0, OpenCDE Sync | `Prototyp-Kern` (CAD-Plugin = `Klick-Dummy`-Preview) ",
        "startLine": 215,
        "startChar": 2,
        "endLine": 215,
        "endChar": 147
      },
      "content": "OpenCDE server (Referenzserver). Dieses Open-Source-Projekt setzt die buildingSMART-Spezifikationen (Foundation API 1.0, BCF API 2.1 und 3.0 sowie Documents API 1.0) um und lässt sich inklusive Demodaten (Dataspatium) in etwa 20 Minuten lokal auf dem eigenen Rechner starten. ggf. kann man das als Mock-CDE-Server nutzen",
      "author": "Michael Pescht",
      "createdAt": "2026-12-29T20:42:46.242Z"
    },
    {
      "id": "17b1bfef-d869-4fd7-bd5d-72b750be8b57",
      "anchor": {
        "text": "OpenAI-kompatiblen Endpoint",
        "startLine": 228,
        "startChar": 44,
        "endLine": 228,
        "endChar": 71
      },
      "content": "ist das auch mit anderen KIs wie Gemini nutzbar?",
      "author": "Michael Pescht",
      "createdAt": "2026-12-29T20:44:24.261Z"
    }
  ]
}
-->