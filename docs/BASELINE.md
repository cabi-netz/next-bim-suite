# Architektur-Baseline: `next-bim-suite` (aka BimCore)

> **Status:** Verbindliche, bereinigte Single Source of Truth für Stufe 2 (`docs/architecture/`) und Folgephasen | **Stand:** 29.12.2026  
> **Geltungsbereich:** Dieses Dokument enthält sämtliche Produkt-, Fach-, Scope- und Architekturvorgaben in vollständig konsolidierter, selbsttragender Form. Ältere Rohunterlagen in `res/` sind hiermit obsolet; die historische Quellenherkunft und das Entscheidungsprotokoll sind bei Bedarf zur Reproduzierbarkeit in [BASELINE_PROVENANCE.md](BASELINE_PROVENANCE.md) dokumentiert.

---

## 1. Produktvision, Leitprinzipien & Nicht-Funktionale Anforderungen

### 1.1 Vision, Zielgruppen & USP
- **Mission & USP:** Einstiegsschwelle für BIM radikal senken und BIM-Mehrwerte ohne Spezialwissen nutzbar machen durch die nahtlose Kombination aus **strukturiertem Anforderungsmanagement, Standard-Mapping (inkl. unabhängiger Zweitvalidierung), Kernmodul 1 (Modellanreicherung in 4 Stufen), Kernmodul 2 (semantische & 3D-geometrische Modellprüfung + Issue-Management), Power-BI-artiger Auswertung und ISO-19650-konformer CDE-Kollaboration** zu günstigen Lizenzen (deutlich höherer Gesamtnutzen als isolierte Prüfwerkzeuge wie Solibri).
- **Zielgruppen:** *Primär:* Architekten, Entwurfsverfasser, Fachplaner (Tragwerk, TGA, Brandschutz, Freianlagen u. a.), BIM-Koordinatoren, Kalkulatoren/AVA-Planer. *Perspektivisch:* Prüfingenieure/Sachverständige & Bauaufsichtsbehörden.
- **UX-Rahmen „5-Sekunden-Einstieg“:** Startseite mit ≤ 50 Wörtern Erklärung, ≤ 5 s Video und einem zentralen `.ifc`-Upload-Feld → erkennt über Plancodierung/Metadaten den Verfasser, wendet dessen in der Datenbank hinterlegtes Mapping-Profil direkt an (oder schlägt bei neuen Strukturen Mappings vor) und führt unmittelbar in Anreichern, Prüfen oder den Projekt-Workflow.

### 1.2 Verbindliche Architektur-Leitprinzipien
1. **Nativer Bürostandard → Universeller interner Standard (Voraussetzung „Sauberes Arbeiten“):** Autoren modellieren ohne Umstellungszwang in ihrem gewohnten Bürostandard; die Plattform übersetzt regelbasiert in einen separaten internen Namespace (auf Basis von buildingSMART **bSDD** & **UCM**) und mappt beim Export bei Bedarf in externe Zielstandards zurück. **Wichtige Voraussetzung:** Das Prinzip setzt konsistentes, „sauberes Arbeiten“ innerhalb des jeweiligen Bürostandards voraus — strukturelle Modellierungs-Inkonsistenzen innerhalb einer Datei werden nicht durch ausufernde Sonderfall-Mappings kaschiert, sondern durch Model-Health-Check und unabhängige Mapping-Validierung als Autoren-Befund gemeldet. Mapping-Profile sind dem **Verfasser** zugeordnet und zentral in **PostgreSQL** gespeichert; auch der Wörterbuch-/Merkmalskatalog liegt zentral in der Plattform-DB (online synchronisierbar mit bSDD/UCM, inklusive vorinstalliertem DB-Basisbestand für Offline-Betrieb).
2. **Non-Destructive Data Ownership:** Original-IFCs (`L0 Raw`) und native CAD-Dateien werden niemals verändert (Immutability; Statussteuerung rein über Metadaten und Datei-Identifier ohne physisches Ordner-Verschieben). Alle Mappings, Anreicherungen und Prüfbefunde liegen als versionierte Layer darüber; die Korrekturhoheit bleibt allein beim Autor.
3. **Operationalisierter 100-%-Determinismus bei KI-HITL:**
   - *KI-Grenze:* KI dient ausschließlich beratend (AIA-/Text-to-Rule, Mapping-Vorschlag, Befund-Triage inkl. Ersteinschätzung *Mangel / wohl keiner / Frage*, optionale Regel-Plausibilität) — stets mit Konfidenz-%, menschlicher Freigabe und Überschreibbarkeit.
   - *Determinismus-Vertrag:* **Gleicher Datei-`SHA-256` + gleiches Snapshot-Manifest (gepinnte Versionen von Verfasser-Mapping-Profil, Anforderungs-/Regelsätzen und DB-Wörterbuchstand) + gleicher Engine-Container-Digest + gleiche Toleranz-/Rundungsparameter = exakt identisches Ergebnis.**
   - *Technische Absicherung:* Kanonische Sortierung nach `stable_element_id` vor allen Float-Aggregationen, feste interne Quantisierung und definierte Ausgaberundung (z. B. Längen `mm` / `0,01 m`, Flächen `0,01 m²`, Volumen `0,01 m³`), Toleranzen als Regel-IR-Parameter. Neu erkannte Bürostandard-Zuordnungen erzeugen zunächst *Vorschläge* und werden erst nach Freigabe als neue **Version des Verfasser-Mapping-Profils** in PostgreSQL aktiviert.
4. **Einheitliche deterministische JSON-Regel-IR & gemeinsame Regel-Übersichtsliste:** Alle Regel-Quellen (automatische Ableitung aus der LOIN-Erwartungsmatrix, Form-Wizard, Node-Editor, interner KI-Assistent, IDS-/JSON-/Excel-Import, System-Regelpakete) kompilieren auf **eine** versionierte JSON-Regel-IR (mit JSON-Schema, statischem Validator und Feld `editor_mode: "simple" | "node_based"`). Während buildingSMART **IDS** standardbedingt nur ein **rein semantisches Subset** abbildet, umfasst die Regel-IR Semantik **und 3D-Geometrie**, Mapping, 4-Stufen-Anreicherung und MVD-Filter. **UX & Einbahnstraße:** Alle Regeln stehen übersichtlich in **derselben Regel-Liste** (unterschieden nach Typ `einfach` und `node-basiert`); im Eingabeformular einer `einfach`-Regel kann aktiv auf `node-basiert` gewechselt werden — dieser Wechsel ist **nicht umkehrbar** (keine fragile Graph-zu-Formular-Rückübersetzung).
5. **1:1-Traceability & robuste `stable_element_id` für reale IFC-Dateien:** Jedes abgeleitete Merkmal/Element ist lückenlos mit seinem Eltern-Element und der erzeugenden Regel verknüpft (Klick auf virtuelle Elemente öffnet die Regel als Pop-up). Da IFC-`GlobalId`s nur dateiweit definiert sind, beim Kopieren von CAD-Dateien identisch in mehreren Modellen auftauchen, in fehlerhaften Exporten (z. B. einzelnen Holzbau-/CAD-Tools) sogar innerhalb einer Datei doppelt vorkommen können und Nicht-`IfcRoot`-Entitäten gar keine `GlobalId` besitzen, gilt für `stable_element_id`:
   - *Container-Scoping (verbindlich):* Immer mit dem logischen Modell-/Liefercontainer-Slot präfixiert (`<slot_id>::...`), sodass identische `GlobalId`s über mehrere Dateien niemals kollidieren.
   - *Reguläre `IfcRoot`-Elemente (verbindlich):* `<slot_id>::ifc::<GlobalId>`.
   - *Plattformgenerierte virtuelle Elemente in `L2` (verbindlich):* `<slot_id>::virt::<sha256(parent_stable_id + rule_id + rule_version + sub_key)>`.
   - *Doppelte `GlobalId` innerhalb derselben IFC-Datei (Anforderung verbindlich, Lösungsdetail offen für Stufe 2):* Wird im Model-Health-Check als Fehler gemeldet, darf aber **kein Game-Stopper / kein Import-Abbruch** sein *(erster Lösungsansatz als Idee für `ADR-004`: deterministische Disambiguierung über kanonische Bauteil-Signatur aus Klasse, Spatial-Parent, quantisiertem BBox-Zentrum und Namen)*.
   - *IFC-Entitäten ohne `GlobalId` / Nicht-`IfcRoot` (Anforderung verbindlich, Lösungsdetail offen für Stufe 2):* Niemals instabile STEP-Zeilennummern (`#123`) verwenden *(erster Lösungsansatz als Idee für `ADR-004`: deterministischer Pfad relativ zum besitzenden `IfcRoot`-Element bzw. Ressourcen-Schlüssel)*.
6. **Normgerechte CDE-Container-Zyklen (ISO 19650) getrennt vom inhaltlichen Modellstatus:**
   - *CDE-Container-Zustand (4 Lebenszyklus-Phasen auf der CDE):* **`Work in Progress (WIP)`** (private Arbeitsumgebung des Autors für Self-Check gegen aktuelle `Shared`-Referenzen anderer Gewerke) → **`Shared`** (Autoren-Freigabe ohne Neu-Upload nach bestandenem Quality Gate bzw. auditiertem Override; friert Snapshot ein und wird Koordinationsreferenz) → **`Published`** (offizielle Meilenstein-/Lieferfreigabe durch Projektkoordinator; im Single-User per 1-Klick) → **`Archived`** (automatische Historisierung abgelöster Revisionen desselben Modell-Slots für Revision & Delta).
   - *Inhaltlicher Modellstatus (unabhängig davon):* Beschreibt als Bestandteil der Plancodierung und Metadaten den fachlichen Reifegrad/Zweck der Modellinhalte (z. B. Vorabzug, Entwurf, Bauantrag, Ausführung) unabhängig davon, in welchem der vier CDE-Container-Zustände sich die Datei gerade befindet.
7. **Orthogonale 2×2-Projektsteuerung (`Single/Multi-User` × `Schnellstart/Governance`):**

| Kollaboration \ Strenge | **`Schnellstart` (Default beim 5-Sek.-Einstieg)** | **`Governance` (Strenge Projekt-/AIA-Steuerung)** |
|---|---|---|
| **`Single-User`** *(Einzelplaner)* | Container startet in `WIP`; Plancodierung nur Hinweis; keine Pflicht-Liefermatrix; Quality Gate warnt (1-Klick-Übergang nach `Shared`/`Published` & Snapshot); Issue `Gelöst = Geschlossen`. | Container startet in `WIP`; Pflicht-Korrektur-Dialog bei Plancodierungsfehlern; LOIN-/Meilenstein-Matrix aktiv; hartes Quality Gate vor `Shared` (0 Fehler oder auditierter Override); Issue `Gelöst = Geschlossen`. |
| **`Multi-User`** *(Projektteam)* | `WIP` vor anderen Gewerken verborgen bis `Shared`; Plancodierung nur Hinweis; Quality Gate als Warnung vor `WIP → Shared`; `Shared → Published` durch Koordinator; 4-Stufen-Issue-Lifecycle mit **3. Instanz**. | `WIP` verborgen bis `Shared`; Pflicht-Plancodierung; verbindliche LOIN-/Meilenstein-Matrix; hartes Quality Gate bei `WIP → Shared` (0 Fehler oder auditierter Override); `Shared → Published` durch Koordinator; 4-Stufen-Lifecycle mit **3. Instanz**. |

### 1.3 Nicht-Funktionale Anforderungen (NFA), Zielgrößen & Hardware-Profile

| Dimension | Prototyp-Ziel (Stufe S) | Produkt-Ausbauziel (Stufe L) | Architektonische Absicherung |
|---|---|---|---|
| **IFC-Größe & Elemente** | bis ~300 MB / ~100.000 Elemente | 1 GB+ / 500.000+ Elemente | Worker-Parsing, `StoragePort`, Parquet + **Polars** |
| **Multi-Modell** | 2–4 Fachmodelle parallel | 5–10+ Fachmodelle parallel | Transformationssicht `L0n` & C++/OCCT-BVH-Index |
| **Nutzer & Mandanten** | 5–20 gleichzeitige Nutzer, 1–5 Mandanten | Hunderte Nutzer, 50+ Mandanten | PostgreSQL-RLS **und** Tenant-Scoped `StoragePort` über alle Speicher |
| **Live-Update (Semantik / Attribute / Mengen)** | **Sekundenbereich** *(Einschätzung Zielwert: `p95 < 5 s` bei 100k Elem.)* | Sekundenbereich | Inkrementelles DAG-Re-Run (`Refresh gefiltert`) in **Polars** ohne Re-Parsing |
| **Live-Update (Geometrie)** | Asynchroner Worker-Teillauf mit Live-Progress *(Zielwert per Benchmark in Stufe 3)* | Horizontal skalierter Worker-Pool | Gruppen-Priorisierung (*kleinste Gruppe zuerst*) + BVH-Vorfilter |
| **Voll-Batch-Durchlauf** | **≤ 60 Minuten** *(Richtwert für ~300 MB per Benchmark in Stufe 3)* | **≤ 60 Minuten** für Großprojekte | Prioritäts-Queue (*kleinste Gruppe zuerst*) + Shared-Boundary-Handling für geschossübergreifende Bauteile |
| **Fehlertoleranz & Upload-Härtung** | Robust gegen defekte & manipulierte IFCs/IFCZIPs | Multi-Tenant-Produktivhärtung | Prozessisolierte C++/OCCT-Worker (Crash-/OOM-Schutz), Limits für Dateigröße, `.ifczip`-Entpack-Ratio, Entity-Count, RAM & Timeouts + **Model-Health-Check** |
| **Revisionssicherheit** | Immutability, Snapshot-Manifeste, `Archived`-Journal, Audit-Log | Vollständige Revisionssicherheit | `SHA-256`-Blobs, eingefrorene Manifeste, lückenloses KI- & Freigabe-Audit-Log |
| **Lizenz-Compliance** | Kommerzielle SaaS- & Self-Hosting-Fähigkeit | Automatisierter CI-SBOM-/Lizenz-Check | Permissive Lizenzen (`MIT, Apache-2.0, BSD, ISC, PostgreSQL, Zlib`) frei; `LGPL-2.1/3.0` & `MPL-2.0` mit erfüllten Verbreitungspflichten (Lizenztexte, NOTICE, Source-Offer, dynamische Austauschbarkeit); **GPL & AGPL im Produkt strikt verboten** |
| **Betrieb / Portabilität** | Dual-Mode: EU-VPS/Container-Web-Hosting **und** 1:1 lokal (`docker compose up`) | EU-Cloud-SaaS (Managed DB/EU-S3, Worker-Scaling) + **optionales Self-Hosting-Bundle** | 12-Factor-Container-Stack mit Caddy/Traefik-HTTPS & `StoragePort` (Docker-Volume → EU-S3) |

**Indikative Hardware-Profile *(Einschätzung vor Benchmark in Stufe 3)*:**
1. *Lokal-Dev / Laptop (KI-Modi 1 & 2):* Ab 16 GB RAM zzgl. SSD-Swapfile (ohne parallel geöffnetes CAD; 32 GB RAM empfohlen für ~300-MB-IFCs in OCCT), 4–8 CPU-Cores, SSD.
2. *EU-VPS Prototyp-Hosting (KI-Modi 1 & 2):* ~8 vCPU, 24–32 GB RAM, NVMe-SSD.
3. *Self-Hosted-LLM-Knoten (KI-Modus 3 produktiv):* Separater/zugeschalteter GPU-Host (Richtwert ≥ 16–24 GB VRAM für strukturierte JSON-Regelgenerierung via vLLM/Ollama).

---

## 2. Anwendungsfälle & Verbindlicher Prototyp-Scope (`UC-01` bis `UC-25`)

**Scope-Status:** `Prototyp-Kern (voll)` (End-to-End produktiv) · `Prototyp-Kern (Beispiel-Szenario)` (echter deterministischer Code auf voller Ziel-Architektur, fachlich begrenzter Beispiel-Scope) · `Klick-Dummy / Stub-Mock` (klickbares UI mit Mock-Feedback ohne Produktiv-Backend) · `Später` (architektonisch anschlussfähig zurückgestellt) · `Out-of-Scope`.

### 2.1 Die 6 priorisierten Kern-Anwendungsfälle im Prototyp

| ID | Anwendungsfall | Typ | Prio | Verbindlicher Prototyp-Status & Zuschnitt | Technische & fachliche Kernanforderungen |
|---|---|---|---:|---|---|
| **UC-01** | **Planungskoordination** | Modell | **10** | **`Prototyp-Kern (Beispiel-Szenario)`:** **2-Modell-Hard-Clash** (Architektur-Wände/Decken vs. TGA-Kanäle/Rohre im gemeinsamen Projektkoordinatensystem, Toleranz in mm) → Gruppierung pro Durchbruchszone, 3D-Highlight, Sammel-Issue (N→1) & BCF. *(Später: Soft-Clashes, Georeferenzierungs-Reprojektion, Durchbruchs-Vorschläge.)* | Multi-Modell-Viewer (Server-Meshes); Transformationssicht `L0n`; C++/OCCT-BVH + Narrowphase; Befund-Gruppierung; 4-Stufen-Issue-Lifecycle; BCF 2.1/3.0 & OpenCDE-Sync. |
| **UC-02** | **Mengenermittlung** | Daten | **9** | **`Prototyp-Kern (voll)`:** Neutrale Mengen-/Massenermittlung aus `L0`–`L2` inkl. **Fenster-, Tür- & Ausstattungslisten** (Rohbaumaße, Feuerwiderstand, Schallschutz, U-Werte, Beschläge). *(AVA-Zuordnung & GAEB als `Klick-Dummy`.)* | Verfasser-Mapping + Zweitvalidierung; Anreicherung Stufe 1–4 mit 1:1-Traceability; Merkmals-Aggregationen (gewichtete Summen); Split-Screen-Tabellen mit Presets; eigenständige Mengen-Reports (Excel, CSV, Typst-PDF). |
| **UC-03** | **Bauherren-Richtlinien (AIA/IDS)** | Vorschrift | **9** | **`Prototyp-Kern (voll)`:** Prüfung auf erweiterbare Plancodierung, erwartete/fremde Elementarten je Liefertyp, Klassifizierung & Pflichtattribute (z. B. DIN-276-Kostengruppe, „Tragend“ nicht leer) über LOIN-Matrix + hybriden IDS-Pfad. | LOIN-Erwartungsmatrix generiert Standard-AIA/IDS-Regeln automatisch; Standard-IDS-Facetten in Polars (Sekunden-Läufe auf `L1/L2`), komplexe IDS-Facetten & Konformitätsabnahme via In-Memory-IfcOpenShell-Patcher + `ifctester`; IDS-Import/Export; Issue-Reports. |
| **UC-04** | **Design Transfer (MVD)** | Modell | **8** | **`Prototyp-Kern (Beispiel-Szenario)`:** **Schema-erhaltender MVD-Filter- & Zielstandard-Export** (IFC4→IFC4 bzw. IFC2x3→IFC2x3 auf `L0`-Basis) mit Filter `originär` vs. `angereichert`, Klassen-/Pset-Filter & Rück-Mapping (auch manuell für Fachplaner/Behördenportale nutzbar). *(Später: Cross-Schema 2x3↔4↔4.3, direkte XBau-API.)* | MVD-FilterRules in Master-Data; Rück-Mapping in externe Zielstandards; In-Memory-IfcOpenShell-Patching auf unveränderten `L0`-Originaleinheiten/-koordinaten (strikte Trennung von BCF- und GAEB-Ausgaben). |
| **UC-05** | **Flächenlisten** | Daten | **6** | **`Prototyp-Kern (voll)`:** **Volle DIN 277:2021-08** (**BGF, KGF, NRF = NUF 1–7 + TF + VF**), jeweils getrennt nach **Regelfall (`R`) / Sonderfall (`S`)**, plus digitales Raumbuch. `NRF`-Räume und `BGF`-Flächenobjekte (`IfcSpace`/`IfcSpatialZone`) inkl. Pflichtmerkmal **Raumumschließung (`R`/`S`)** werden modellseitig vorausgesetzt (AIA-Check inkl. `BGF ≥ ∑ NRF`), **`KGF = BGF − NRF`** wird deterministisch berechnet. *(Später: WoFlV, GIF, geometrische BGF-Hüllableitung.)* | `IfcSpace`/`IfcSpatialZone`-Health-Check; AIA-Pflichtcheck für Umschließung (`R`/`S`) & Nutzungsart; Mengenbaustein `KGF = BGF − NRF` je Geschoss und `R`/`S`; Raum-Ausstattungs-Relationen; Split-Screen & Excel-/PDF-Mengenreport. |
| **UC-06** | **Bauordnungsrecht-Bebauungsplan** | Vorschrift | **5** | **`Prototyp-Kern (Beispiel-Szenario)`:** **5 LBO/B-Plan-Regeln**: (1) Belichtung Aufenthaltsräume: Fensterfläche ≥ 1/8 Netto-Raumgrundfläche (`IfcSpace ↔ IfcWindow`), (2) Lichte Raumhöhe ≥ 2,40 m (parametrisierbar), (3) Brüstungs-/Umwehrungshöhe ≥ 0,80/0,90/1,10 m nach Absturzhöhe, (4) Gebäudehöhe ≤ B-Plan-Parameter `max_building_height_m`, (5) 2D-Grenzabstand `max(3,0 m, faktor * H)` (z. B. `0,4 H`) gegen `IfcSite`-Linien oder Projekt-Polygon. **Geländebezug:** Vertikaler **Z-Raycast auf `IfcSite`-Terrain-Mesh** (Hanglagen-fähig) + Fallback auf feste Projekt-Geländekote; juristische Sonderfälle (Abgrabungen, Giebel-Drittelung) im **Transparenz-Katalog** abgegrenzt. | Geometrie-fähige Regel-IR; Projektparameter (Bundesland, Gebäudeklasse, B-Plan-Höhe, Referenz-Geländekote, Grenzpolygon); Z-Raycast auf `IfcSite`; Befund mit Bauteil, Messwert & Grenzwert; ehrlicher Transparenz-Katalog; offenes JSON-Regelformat für spätere Landesbauordnungs-Pakete. |

### 2.2 Zurückgestellte & ausgeschlossene Anwendungsfälle (`UC-07` bis `UC-25`)

- **`Später` (architektonisch über offenes JSON-Regelformat, LOIN-Matrix und Auswertungs-Presets anschlussfähig):** `UC-08` Raumprogramm-Soll-Ist-Abgleich · `UC-10` TGA-Komponentenlisten · `UC-11` Brandschutz-Entfluchtungsvorschriften (inkl. voller MBO/SächsBO-Regelpakete > 40 Regeln & 35-m-Rettungsweg-Graph) · `UC-13` Barrierefreiheits-Vorschriften (DIN 18040) · `UC-14` Produktionsstücklisten (BOM) · `UC-16` Produzierbarkeit/DfMA-Vorschriften · `UC-17` Facility-Management-Modell (As-Built) · `UC-18` FM-Bestandsdatenlisten (CAFM/COBie) · `UC-19` Transport-/Logistikvorschriften · `UC-20` Ökobilanzierung (LCA/CO₂/Materialpass) · `UC-21` Wartungs-/Montage-/Betriebsfreiräume · `UC-23` Arbeitssicherheits-/Baustellenvorschriften · `UC-25` Baufortschritts-/Abrechnungslisten.
- **`Out-of-Scope` (keine Plattform-Aufgabe):** `UC-07` 2D-Planableitung · `UC-09` Photorealistische Visualisierung/Rendering · `UC-12` Bestandsmodellierung (Scan-to-BIM) · `UC-15` Produktions-/CAM-Fertigungsmodell (LOD 400) · `UC-22` 4D-Bauablauf-/Baustellenlogistiksimulation · `UC-24` Physikalische Gebäudesimulation (Energie/CFD/Akustik).

### 2.3 Verbindlicher Scope der Fach-, Querschnitts- & Peripherie-Bausteine

| Baustein / Feature | Prototyp-Status | Verbindliche Ausprägung & Komplexitäts-Grenzen |
|---|---|---|
| **Strukturiertes Anforderungsmanagement (AIA / LOIN)** | `Prototyp-Kern (voll)` | Umfasst **4 verzahnte Kernbestandteile**: (1) **Verfasser / Disziplinen** (mit Vorlagen wie Architektur, Tragwerk, TGA-HLSK, TGA-Elektro, Brandschutz, Freianlagen; direkt verknüpft mit dem DB-Mapping-Profil des Verfassers), (2) **Liefertypen / Modellarten** je Verfasser (z. B. Architektur-Fachmodell, Raum-/Flächenmodell, Tragwerksmodell, TGA-Modell, Durchbruchsmodell, Koordinationsmodell), (3) **projektspezifisch erweiterbare Plancodierung** auf Basis definierter Norm-Minimalblöcke (Projekt, Verfasser/Disziplin, Liefertyp/Planart, räumlicher Bezug, inhaltlicher Status/Leistungsphase, Index, Dateiformat) inkl. mitgelieferter **15-teiliger Praxis-Vorlage** (`ProjektID`, `Projektbezeichnung`, `Baufeld`, `Gebäude/Haus`, `Fach-Disziplin / Verfasser`, `Leistungsphase`, `Planinhalt`, `Planart`, `Ansicht / Ebene`, `GeschossArt`, `PlanNr`, `Freitext`, `Index`, `Status`, `Dateiformat`), (4) **mehrdimensionale LOIN-Erwartungsmatrix** (`Liefertyp × Meilenstein/Use-Case → erwartete Elementarten & Pflichtmerkmale`), die auf fehlende Pflichtelemente prüft, vor **fachfremden Elementarten im Liefertyp** warnt und Standard-AIA/IDS-Prüfregeln automatisch in die Regel-IR generiert. |
| **Projektkontext, Bundesland & Pflichtparameter** | `Prototyp-Kern (voll)` | Optionales Bundesland (schlägt passende schreibgeschützte System-Regelpakete als bearbeitbare Projektkopie vor) + Abfrage fehlender Pflichtparameter (z. B. Gebäudeklasse, B-Plan-Maximalhöhe, Referenz-Geländekote, Grenzpolygon). |
| **Verfasser-Mapping & zentraler DB-Wörterbuchkatalog** | `Prototyp-Kern (voll)` | Versionierte, dem **Verfasser zugeordnete Mapping-Profile in PostgreSQL**; zentral in der Plattform-DB gespeicherter Wörterbuch-/Merkmalskatalog (in Online-Modi mit buildingSMART bSDD/UCM synchronisierbar, ergänzt um vorinstallierten DB-Basisbestand für Offline-Betrieb); verpflichtender Klassifizierungs-Report. |
| **Unabhängige Zweitvalidierung des Mappings** | `Prototyp-Kern (voll)` | **Rein deterministisches zweites Prüfverfahren** unabhängig von den Mapping-Regeln: prüft `L1` + Rohgeometrie auf (1) Geometrie-Signatur-Plausibilität zur Zielklasse (Orientierung, BBox-Proportionen, Volumen/Flächen-Verhältnis), (2) Wertebereichs- & Einheiten-Plausibilität, (3) Abdeckung ungemappter Elemente/Merkmale und (4) Kollisionsfreiheit im Zielschema (Warnungen + 3D-Highlight im Klassifizierungs-Report). |
| **IFC-Model-Health-Check & Transformationssicht** | `Prototyp-Kern (voll)` | Diagnose nach Upload (doppelte/instabile `GlobalId`s, fehlende Spatial-Struktur, Einheiten, offene `IfcSpace`-Volumina, defekte Solids); `L0 Raw` bleibt unverändert, Normalisierung als separate Transformationssicht `L0n`. |
| **Anreicherung Stufe 1 (Merkmale) & Stufe 4 (Mengenbausteine)** | `Prototyp-Kern (voll)` | Deterministische Berechnung/Gruppierung (z. B. „Malerfläche“, `KGF = BGF − NRF`) in Polars mit Regelpriorisierung & 1:1-Traceability. |
| **Anreicherung Stufe 2 (Virtuelle 3D-Bauteile)** | `Prototyp-Kern (Beispiel-Szenario)` | Wenige generische Extrusions-/Offset-Typen (Schicht/Putz, Rand-Profil/Sockelleiste, Volumen-Proxy) mit Server-Mesh, `virt_`-Hash-ID & Regel-Pop-up. |
| **Anreicherung Stufe 3 (Kontaktflächen)** | `Prototyp-Kern (Beispiel-Szenario)` | Nur **Wand ↔ Raum** (`IfcSpace ↔ IfcWall` inkl. Öffnungsabzug für Türen/Fenster → speist „Malerfläche“); Architektur für weitere Paarungen vorbereitet. |
| **3D-Viewer & Power-BI-Split-Screen** | `Prototyp-Kern (voll)` | `Three.js` auf Server-Meshes (`IfcOpenShell/OCCT` als **Single Geometry Truth**) gekoppelt mit `TanStack Table`; Geschoss-Grundrisse, Schnittebenen per Klick, Perspektiv/Orthogonal, Modellbaum, Röntgen, Messlinien. |
| **Gemeinsame Regel-Liste, Form-Wizard & Live-3D-Preview** | `Prototyp-Kern (voll)` | Eine gemeinsame Regel-Übersichtsliste (Typ `einfach` vs. `node-basiert`); Formular für `einfach` (Semantik + Geometrie) mit **nicht umkehrbarem Wechsel zu `node-basiert`**, 3D-Selection-Filtervorschlägen, statischem (+ optionalem KI-)Plausibilitätscheck & verpflichtendem **Live-3D-Preview** vor Freigabe. |
| **Visueller Node-Editor** | `Prototyp-Kern (Beispiel-Szenario)` | ~10–15 deterministische Core-Nodes in `React Flow` für Regeln vom Typ `node-basiert` in derselben Regel-Liste und JSON-Regel-IR. |
| **In-Process-MCP-Registry & `AI-Wizard` (HITL)** | `Prototyp-Kern (voll)` | **In-Process-MCP-Tool-Registry** rein für den internen `AI-Wizard` (kein eigener Netzwerk-Daemon) über ein **anbieterneutrales LLM-Gateway** (alle 3 KI-Modi: Ohne KI / EU-Cloud+AVV inkl. **Gemini**, Claude, OpenAI, Mistral / lokales LLM via vLLM/Ollama) + PII-/Prompt-Injection-Guard + HITL-Draft-Gate + Audit-Log. |
| **ISO-19650-Staging-CDE, Snapshots & 2-Schritt-Delta** | `Prototyp-Kern (voll)` | 4 Container-Zyklen (`WIP → Shared → Published → Archived`) getrennt vom inhaltlichen Modellstatus; Freigabe- & manuelle Zwischen-Snapshots; 2-Schritt-Delta trennt **Planer-CAD- vs. Plattform-Regeländerung**. |
| **Sammel-Issues (N→1), KI-Triage & 4-Stufen-Lifecycle** | `Prototyp-Kern (voll)` | Bündelung von N Befunden zu 1 Issue, optionale KI-Ersteinschätzung (*Mangel / wohl keiner / Frage*), 4-Stufen-Lifecycle (`Aktiv → Gelöst → Re-Prüfung → Schließung`) gemäß 2×2-Matrix. |
| **Getrennte Reports & Basis-Exporte** | `Prototyp-Kern (voll)` | Eigenständige **Issue-** und **Mengen-Reports** als druckbares PDF (**Typst**), Excel, CSV, BCF 2.1/3.0, JSON-Regelsätze, IDS (semantisches Subset) & MVD-IFC (`UC-04`). |
| **OpenCDE-Connector & Referenzserver-Testumgebung** | `Prototyp-Kern (Beispiel-Szenario)` | Eigener, lizenzsauber nach buildingSMART-OpenAPI (Foundation 1.0, Documents 1.0, BCF 2.1/3.0) implementierter Adapter (gekapseltes End-Modul). Der Open-Source-Referenzserver (`Dataregium`/`Dataspatium`, `AGPL-3.0`) wird **nur als externer, lokal separat startbarer Dev-Testserver** genutzt (nie mit dem Produkt gebundelt/gehostet), ergänzt um einen kleinen eigenen FastAPI-Contract-Stub für CI & Online-Demo. |
| **GAEB/AVA, CAD-Plugin-Preview, `.cset`-Tab, In-App-Notifications** | `Klick-Dummy / Stub-Mock` | (1) Mock-LV-Zuordnung & Dummy-GAEB-Export; (2) „In CAD selektieren“-Button mit simulierter `GlobalId`/Koordinaten-Payload (Regel-Pop-up virtuell echt); (3) Migrations-Wizard/`.cset`-Vorschau-Tab; (4) In-App-Notification-Feed statt SMTP. |
| **Zurückgestellte Erweiterungen** | `Später` | Externe MCP-Clients (später nur per Admin-Opt-In); CAD-interne Eingabeart-Doku & Regel-Teamzuweisung; echtes CAD-Desktop-Plugin; Billing-UI; 2D-CAD-Plangrafik-Symbole; direkte XBau-API; `.cset`-Parser; `iFrame`; Python-SDK; externer IFC-Converter; natives `.rvt`; eigene Rust/PyO3-Crates ohne vorherigen Benchmark-Nachweis. |

---

## 3. Systemarchitektur, Datenmodell, Kernprozesse & Schnittstellen

### 3.1 Modulschnitt (Frontend & Modularer Backend-Monolith)
- **Web-Frontend (`TypeScript + React`):** (1) `3D-Visual` (`Three.js` auf Server-Meshes), (2) `Matrix-Table` (`TanStack Table` für Split-Screen-Auswertungen & LOIN-Matrix), (3) `Issue-Management UI`, (4) `Form-Editor multidim` (LOIN-Matrix + `einfach`-Regelformular in gemeinsamer Regel-Liste), (5) `Node-Editor` (`React Flow` für `node-basiert`-Regeln), (6) `AI-Wizard`, (7) Übergreifende Views (5-Sek.-Start, CDE-Container-Übersicht `WIP/Shared/Published/Archived`, Klassifizierungs- & Zweitvalidierungs-Report, Delta-View, Exporte/Klick-Dummies, Projekt-/Admin-Setup).
- **Backend-Kern (`Python 3.12+ / FastAPI + Polars`) & prozessisolierte Worker** *(eigene Rust/PyO3-Crates erst benchmark-getrieben bei nachgewiesenem Engpass)*:
  1. `Projects, Mandants & User Manager`: Mandanten, AuthN/RBAC, Projektkontext (Bundesland, Pflichtparameter, 2×2-Profil, KI-Policy).
  2. `ISO-19650 Staging-CDE & Modellverwalter`: Immutability, erweiterbare Plancodierungs-Analyse (trennt Modell-Slot & inhaltlichen Modellstatus), Container-Lifecycle (`WIP → Shared → Published → Archived`), Meilenstein-Gate, Snapshots.
  3. `OpenCDE Connector`: Lizenzsauberer eigener Client/Adapter für OpenCDE Foundation, Documents & BCF (+ kleiner eigener FastAPI-Stub für CI/Online-Demo).
  4. `Ingestion, Health-Check & Mesh-Builder` *(isolierter `IfcOpenShell/OCCT`-Worker)*: Upload-Limits, IFC-Parsing, `stable_element_id`-Vergabe, Health-Diagnose, `L0 Raw` + `L0n`, C++-BVH (`ifcopenshell.geom.tree`) & Server-Viewer-Meshes (glTF/Fragmente).
  5. `Requirements & Master-Data Management`: Verfasser, Liefertypen, erweiterbares Plancodierungs-Schema (Norm-Minimalblöcke + 15-teiliges Praxis-Preset), LOIN-Erwartungsmatrix (inkl. Fremdelement-Check & Auto-Generierung von AIA/IDS-Regeln), zentraler DB-Wörterbuchkatalog (+ bSDD/UCM-Sync), System-/Projekt-Regelsets, gemeinsame Regel-Liste (`Draft → 3D-Preview → Release`), Transparenz-Katalog, Regel-IR-Validator & IDS-Adapter.
  6. `Rule-based Mapping & Independent Validator`: Deterministische Übersetzung `L0 → L1` über Verfasser-Mapping-Profile aus PostgreSQL **plus** unabhängiger deterministischer Zweitvalidator (Geometrie-Signatur, Wertebereiche/Einheiten, Abdeckung, Kollisionsfreiheit) + Klassifizierungs-Report.
  7. `Rule-based Modification` *(Kernmodul 1)*: Stufe 1 & 4 in **Polars**; Stufe 2 & 3 über isolierte OCCT-Worker.
  8. `Rule-based Validation` *(Kernmodul 2)*: LOIN-/Semantikregeln & Basis-IDS-Facetten in Polars, komplexe IDS-Facetten/Abnahme über In-Memory-`ifctester`, 5 LBO/B-Plan-Regeln & 2-Modell-Hard-Clash über OCCT-Worker (inkl. Prüfung gegen `Shared`-Referenzmodelle anderer Gewerke).
  9. `Issue Management`: Gruppierung, Sammel-Issues (N→1), 4-Stufen-Lifecycle, In-App-Feed, BCF 2.1/3.0.
  10. `Analytics, Delta & Exporter`: Polars-Aggregationen, 2-Schritt-Delta, **Typst**-PDF, Excel/CSV, MVD-IFC auf `L0`-Basis, IDS/JSON, GAEB-Dummy.
  11. `In-Process-MCP & Anbieterneutrales LLM-Gateway`: Interne MCP-Tool-Registry für `AI-Wizard`, Policy-Router (Modi 1–3; unterstützt u. a. Gemini, Claude, OpenAI, Mistral, vLLM/Ollama), PII-/Prompt-Injection-Guard, HITL-Draft-Gate, Audit-Log.

### 3.2 Datenarchitektur (`FACT/DIM` bzw. `DATA/AUX`) & Mandanten-Isolation
Technisch werden die Datenklassen sauber nach **FACT/DIM** getrennt, mit durchgängiger Mandanten-Isolation über **alle** Speicher:

- **RAW / BLOB (`StoragePort`-Adapter — Prototyp lokal & Single-VPS auf Docker-Dateisystem-Volume; Cloud-Ausbau per Config auf Managed EU-S3):**
  - *Inhalt:* Unveränderliche Original-IFCs (`SHA-256`), Server-Viewer-Meshes, BRep-/BVH-Caches, Exporte (MVD-IFC, PDF, Excel, BCF).
  - *Mandanten-Isolation:* Erzwungener Pfad `tenants/<tenant_id>/projects/<project_id>/...` ausschließlich hinter einem zentralen **Tenant-Scoped Storage-Service** (keine Client-Pfade; Zugriff erst nach RLS-geprüfter Berechtigung in PostgreSQL; im S3-Ausbau getrennte IAM-Prefix-Policies).
- **DIM / AUX / Governance (`PostgreSQL` mit `tenant_id` & Row-Level-Security `RLS`):**
  - *Entitäten:* `Projects` (Bundesland, Pflichtparameter, 2×2-Profil, KI-Policy), `Users` & Rollen, `Subscriptions` (Schema vorbereitet), `Settings`, **`Authors/Disciplines`**, **`DeliveryTypes`**, **`NamingConventions`** (erweiterbare Segment-Listen + Minimalrollen-Mapping), `Use cases`, `Milestones`, **`LoinExpectationMatrix`** (Liefertyp × Meilenstein/Use-Case → erwartete/erlaubte Elementarten & Pflichtmerkmale), **`AuthorMappingProfiles`** (versioniert je Verfasser), **`DataDictionaries`** (zentral in DB gespeicherte Wörterbücher/bSDD-Snapshots mit Versions-Pinning), `Rulesets` (gemeinsame JSON-Regel-IR mit `editor_mode`, `Draft/Release`, Transparenz-Katalog), **`ModelContainers`** (Slot-ID, CDE-Status `WIP|Shared|Published|Archived`, inhaltlicher Modellstatus aus Plancodierung), `Issues`, `Snapshots` (Manifeste), `Audit-Logs`.
- **FACT / Analytische Modell-Daten (`Parquet` hinter demselben Tenant-Scoped `StoragePort` + `Polars`):**
  - *Die 4 Non-Destructive Layer-Stadien (+ automatisierte Cross-Tenant-Isolationstests):*
    - **`L0 Raw` (strikt unverändert):** Original-Elemente, `stable_element_id`, Original-Einheiten & Original-Koordinaten + Model-Health-Report. Separat daneben: abgeleitete **Transformationssicht (`L0n`)** mit SI-Einheitenfaktoren und Projekt-Koordinatentransformation.
    - **`L1 Mapped`:** Übersetzte Klassen/Merkmale im separaten internen Namespace (`L0` bleibt unangetastet) + Ergebnis des **unabhängigen Mapping-Zweitvalidators**.
    - **`L2 Enriched`:** Angereicherte Merkmale, virtuelle 3D-Elemente, Wand↔Raum-Kontaktflächen & Mengenbausteine (inkl. `KGF = BGF − NRF`) mit `parent_stable_id`, `rule_id`, `rule_version` & `virt_`-Hash-ID.
    - **`L3 Validated`:** Prüfbefunde (Bauteil, Regel, Messwert, Grenzwert, Einheit, Status, Clash-Zonen) + optionale KI-Triage-Entwürfe.
- **Snapshot-Manifest & 2-Schritt-Delta:**
  - *Manifest-Pflichtfelder:* `snapshot_id`, `tenant_id`, `project_id`, `container_slot_id`, `cde_state` (`Shared` | `Published` | `Archived` | `WIP_checkpoint`), `content_status_code` (aus Plancodierung), `milestone_id` (optional), Modell-`SHA-256`-Liste, gepinnte Versions-IDs von Verfasser-Mapping-Profil, LOIN-Matrix, Regelsätzen & DB-Wörterbuchstand, Engine-Container-Digest, Zeitstempel, Nutzer, optional `override_reason`.
  - *2-Schritt-Delta (Snapshot A `[Modell_A, Regeln_A]` vs. B `[Modell_B, Regeln_B]`):* Berechnet Zwischenstand `(Modell_B, Regeln_A)` → `Delta_CAD = (B, Regeln_A) − (A, Regeln_A)` und `Delta_Regel = (B, Regeln_B) − (B, Regeln_A)`. Match über `stable_element_id`; bei im Health-Check erkannter `GlobalId`-Instabilität optionales Typ+Geometrie-Fingerprint-Matching (als *„heuristisch zugeordnet“* markiert).
- **Prioritäts-Queue & Cache (`Valkey`, `BSD-3-Clause`):** Gruppen-Priorisierung (*kleinste Gruppe zuerst*), SSE/WebSocket-Progress, Hot-Cache.

### 3.3 Konsolidierte End-to-End-Kernprozesse

```mermaid
flowchart LR
    U[IFC Upload + Plancodierung] --> B[(StoragePort: Blob immutable / WIP)]
    B --> P[Worker: Parsing, Health-Check, L0n & Server-Meshes]
    P --> L0[(L0 Raw + L0n)]
    L0 --> M[Verfasser-Mapping + unabhängige Zweitvalidierung]
    M --> L1[(L1 Mapped + Klassifizierungs-Report)]
    L1 --> REV{Neue Abweichung / Zweitcheck-Warnung?}
    REV -->|Ja: HITL| MDP[Master-Data / Mapping Draft → 3D-Preview → Release]
    MDP --> MDS[(PostgreSQL: LOIN, Profile, Wörterbuch & Regeln)]
    REV -->|Nein: Dark Processing| MOD[Rule-based Modification: Stufe 1–4]
    MOD --> L2[(L2 Enriched)]
    L2 --> VAL[Validation: LOIN/IDS, Semantik, 5 LBO, 2-Modell-Clash vs. Shared]
    VAL --> L3[(L3 Validated)]
    L3 --> UI[3D-Split-Screen, Self-Check, Delta & Export]

    MDS -.->|Refresh gefiltert: Mapping| M
    MDS -.->|Refresh gefiltert: Anreicherung| MOD
    MDS -.->|Refresh gefiltert: Prüfung| VAL

    UI -->|Quality Gate erfüllt: WIP → Shared → Published / Auto-Archived| SNAP[(Snapshot-Manifest & 4-Stufen-Issues)]
    UI -->|Design Transfer auf L0 + L1/L2| EXP_IFC[Schema-erhaltender MVD-IFC-Export mit Rück-Mapping]
    UI -->|Reporting & Koordination| EXP_REP[Issue- & Mengen-Reports: PDF / Excel / CSV / BCF]
```

1. **Prozess 0 – Projekt- & AIA-Setup:** Admin/Koordinator richtet Projekt (Bundesland + Regelpaket-Vorschlag, Pflichtparameter, 2×2-Profil, KI-Modus 1–3) sowie im Governance-Betrieb Verfasser, Liefertypen, erweiterbare Plancodierung und LOIN-Erwartungsmatrix ein (im Schnellstart-Profil sofortiger 5-Sekunden-Upload mit Standard-Defaults ohne Vorab-Setup).
2. **Prozess 1 – Master-Data & Regel-Lifecycle:** Aus der LOIN-Matrix werden Standard-AIA/IDS-Regeln automatisch abgeleitet; weiterführende Regeln entstehen in **einer gemeinsamen Regel-Übersichtsliste** (Typ `einfach` oder `node-basiert`) auf drei Wegen als `Draft` in der JSON-Regel-IR: **(W)** unstrukturierte Dokumente via internem KI-Assistenten, **(I)** strukturierter Import (IDS, JSON, Excel), **(M)** manuell über Form-Wizard (`einfach`, mit nicht umkehrbarem Wechsel zu `node-basiert`) oder direkt im Node-Editor (`node-basiert`), inkl. 3D-Selection → Filtervorschläge. Statischer (optional KI-)Plausibilitätscheck + verpflichtender **Live-3D-Model-Preview** vor `Release`.
3. **Prozess 2 – Upload in `WIP`, Mapping-Zweitvalidierung, Dark Processing & `Refresh gefiltert`:** Upload legt den Container als `WIP` an und liest aus der Plancodierung automatisch Verfasser, Liefertyp/Slot und inhaltlichen Modellstatus aus → `SHA-256`-Blob → OCCT-Worker (`L0 Raw`, `L0n`, `stable_element_id`, Health-Check, BVH, Server-Meshes) → Verfasser-Mapping aus PostgreSQL + **unabhängige deterministische Zweitvalidierung** (`L1`, Klassifizierungs-Report; bei Abweichungen HITL-Dialog) → Anreicherung (`L2`) → Prüfung gegen LOIN/Regeln & aktuelle `Shared`-Referenzmodelle anderer Gewerke (`L3`) → Split-Screen. Regel-/Matrix-Änderungen triggern **`Refresh gefiltert`** ab der frühesten betroffenen Stufe (`M`/`MOD`/`VAL`) ohne Re-Parsing.
4. **Prozess 3 – ISO-19650-Freigabe (`WIP → Shared → Published → Archived`) & Issue-Lifecycle:** Nach erfülltem Quality Gate (oder auditiertem Override gemäß 2×2-Matrix) gibt der Autor den Container ohne Neu-Upload von `WIP` nach **`Shared`** frei (Snapshot-Manifest wird eingefroren; eine vorherige `Shared`-Revision im selben Slot wechselt automatisch auf **`Archived`**). Der Koordinator erteilt die Abnahme auf **`Published`** (manuelle Zwischen-Snapshots in `WIP` sind jederzeit möglich). Einzelbefunde werden zu **Sammel-Issues (N→1)** gebündelt; Auto-Vorschlag `Gelöst` nach Korrektur-Upload (Übersteuern nur mit Warnhinweis). *Single-User:* `Gelöst = Geschlossen`. *Multi-User:* In-App-Notification an 3. Instanz → `Re-Prüfung` → `Schließung` + BCF/OpenCDE.
5. **Prozess 4 – Auswertung, 2-Schritt-Delta & Export:** Split-Screen-Auswertung (Mengen, Fenster-/Türlisten, volle DIN 277) → getrennte **Issue- und Mengen-Reports** (Typst-PDF, Excel/CSV, BCF), 2-Schritt-Delta (CAD vs. Regel) & schema-erhaltender MVD-IFC-Export auf `L0`-Basis (strikt getrennt von BCF- und GAEB-Ausgaben).

### 3.4 Schnittstellen & Interoperabilität

| Bereich | Input (Prototyp) | Output / Sync (Prototyp) | Status / Abgrenzung |
|---|---|---|---|
| **Modelle** | IFC2x3, IFC4 (Single/Multi, `.ifczip` mit Limit) | Schema-erhaltendes MVD-IFC (`originär`/`angereichert`, Rück-Mapping auf `L0`) | `Prototyp-Kern` (Cross-Schema & `.rvt` = `Später`) |
| **AIA & Regeln** | LOIN-Matrix, IDS (Semantik), JSON-IR (Semantik+Geometrie), Excel, AIA/Text | IDS (semantisches Subset inkl. LOIN-Export), JSON-Regelsätze (voll), Excel | `Prototyp-Kern` (`.cset` = `Klick-Dummy`-Tab) |
| **CDE & Issues** | BCF 2.1/3.0, OpenCDE (Foundation 1.0, Documents 1.0, BCF 2.1/3.0) | BCF 2.1/3.0, OpenCDE Sync (lokaler Dev-Test gegen externen Referenzserver `Dataregium`; CI/Demo über eigenen FastAPI-Stub) | `Prototyp-Kern` (CAD-Plugin = `Klick-Dummy`-Preview) |
| **KI & MCP** | **In-Process-MCP** (`AI-Wizard` ↔ anbieterneutrales LLM-Gateway) | Minimierte Read-Auszüge + `Draft-Only`-Vorschläge | `Prototyp-Kern` (Externe MCP-Clients = `Später`) |
| **Reports & API** | REST / OpenAPI 3.1 | Getrennte Issue-/Mengen-PDFs (Typst), Excel, CSV; OpenAPI 3.1 | `Prototyp-Kern` (`iFrame`, Python-SDK, Converter = `Später`) |
| **AVA & Behörde** | Dummy-LV | Dummy-GAEB; Behördenübergabe manuell per MVD-IFC | GAEB = `Klick-Dummy`; XBau-API = `Später` |

### 3.5 Rollen, KI-Policy-Matrix & Security-Härtung
- **Rollen (RBAC):** (1) *System-/Stammdaten-Admin*, (2) *Modellautor (Verfasser)*, (3) *Entwurfsverfasser / Projektkoordinator* (pflegt LOIN/Plancodierung, gibt `Shared → Published` frei), (4) *Issue-Autor / Gesamtkoordinator (3. Instanz)*.
- **KI-Policy-Matrix & Wörterbuch-Datenhaltung:**

| Projekt-KI-Modus | Interner `AI-Wizard` (In-Process-MCP + LLM-Gateway) | Wörterbuch- & Mapping-Datenhaltung (in PostgreSQL) | Externe MCP-Clients *(Prototyp: `AUS`)* |
|---|---|---|---|
| **1. Ohne KI** | **Technisch gesperrt** (0 LLM-Calls; nur statischer Validator, deterministische Mapping-Zweitprüfung & Editoren). | Verfasser-Mapping-Profile & vorinstallierter Basis-Wörterbuchbestand in der Plattform-DB (100 % offline-fähig). | **Technisch hart gesperrt** (auch später nicht aktivierbar). |
| **2. EU-Cloud + AVV** | Aktiv über anbieterneutrales LLM-Gateway (z. B. **Google Gemini / Vertex AI EU**, Claude, OpenAI/Azure EU, Mistral EU; AVV, ZDR sofern vertraglich zugesichert). | Zentral online in der Plattform-DB + optionaler Online-Sync mit buildingSMART bSDD/UCM. | Prototyp: `AUS` *(Später: Default `OFF`, nur Admin-Opt-In + Warnung)*. |
| **3. Eigenes / lokales LLM** | Aktiv über anbieterneutrales LLM-Gateway gegen eigenen GPU-Server (z. B. vLLM/Ollama). | Zentral in der Plattform-DB (je nach Betrieb online im eigenen Netz oder Air-Gapped). | Prototyp: `AUS` *(Später: nur Admin-Opt-In)*. |

- **Security- & Privacy-Guardrails:** (1) *Datenminimierung & PII-Schutz:* Keine ganzen IFCs, keine Rohgeometrie und keine ungefilterten Personendaten (IFC-Header/Issue-Kommentare) an LLMs. (2) *Prompt-Injection-Abwehr:* Alle IFC-/Dokumenttexte als untrusted Data gekapselt; striktes Pydantic-Output-Schema statt freier Tool-Ketten. (3) *HITL-Draft-Gate & Audit-Log:* Schreibtools erzeugen technisch nur `Drafts` (Freigabe erst durch Nutzer nach 3D-Preview); lückenloses Audit-Log.

---

## 4. Verbindlicher Arbeitsauftrag & Lieferumfang für Stufe 2

Für Stufe 2 (empfohlen via `/goal`) bestehen **keine offenen Blocker**. Unter Beachtung der Komplexitäts-Grenzen (eigene Rust/PyO3-Crates erst nach Benchmark; In-Process-MCP; gemeinsame Regel-Liste `einfach → node-basiert` nicht umkehrbar; Verzicht auf separaten HTML-Diagramm-Viewer) sind unter `docs/architecture/` zu erstellen:

1. **Rahmen-Dokument:** `docs/architecture/README.md` (Architektur-Überblick, Lesepfad, direkte Links zu allen Kapiteln, ADRs, Modul-Blueprints und Contracts).
2. **arc42-inspirierte Architektur-Dokumentation (`docs/architecture/`):**
   - `01-systemkontext-und-c4.md` (Kontext-, Container- & Komponentensichten in Mermaid)
   - `02-datenarchitektur-fact-dim-layer.md` (FACT/DIM-Schema, `StoragePort`/PostgreSQL/Parquet/Polars, Mandanten-Isolation über alle Speicher, Verfasser/Liefertypen/erweiterbare Plancodierung/LOIN-Matrix/DB-Wörterbücher, ISO-19650-Container-Zustände vs. inhaltlicher Modellstatus, `L0 Raw` + `L0n`, Layer `L1–L3`, `stable_element_id` inkl. Lösung für Datei-Duplikate & Nicht-`IfcRoot`, Snapshot-Manifeste, 2-Schritt-Delta)
   - `03-laufzeit-pipelines-und-geometrie.md` (Upload/Plancodierung/Health-Check/Limits, Verfasser-Mapping + unabhängige deterministische Zweitvalidierung, Dark Processing, stufengenaues `Refresh gefiltert`, Determinismus/Rundung, Gruppen-Sharding inkl. geschossübergreifender Bauteile, OCCT-Worker-Isolation & Server-Mesh-Pipeline, 2-Modell-Hard-Clash, Wand↔Raum-Kontaktflächen, `IfcSite`-Z-Raycast & volle DIN-277-Ableitung)
   - `04-querschnitt-security-ki-mcp-betrieb.md` (AuthN/AuthZ, RBAC & 2×2-Matrix, anbieterneutrales LLM-Gateway für 3 KI-Modi inkl. Gemini, In-Process-MCP mit PII-/Prompt-Injection-/Draft-Gate, DSGVO-/Löschkonzept, Dual-Mode-Docker-Stack + Hardware-Profile, Lizenz-/SBOM-Compliance inkl. sauberer externer Dev-Abgrenzung des AGPL-OpenCDE-Referenzservers)
3. **Verbindliche ADRs (`docs/architecture/adr/`):**
   - `ADR-001`: Modularer Monolith (Python/FastAPI + Polars + Typst; eigene Rust/PyO3-Crates erst benchmark-getrieben) & prozessisolierte OCCT-Worker
   - `ADR-002`: FACT/DIM-Persistenz (`StoragePort` Volume→EU-S3, PostgreSQL+RLS, Parquet, Valkey), LOIN-/Wörterbuch-Datenhaltung & durchgängige Mandanten-Isolation
   - `ADR-003`: LOIN-Erwartungsmatrix, einheitliche JSON-Regel-IR (Semantik + Geometrie), gemeinsame Regel-Liste (`einfach` → `node-basiert` nicht umkehrbar) & schlanker IDS-Hybrid (`Polars` + In-Memory-`ifctester`)
   - `ADR-004`: Single Geometry Truth (Server-OCCT-Meshes), finaler `stable_element_id`-Algorithmus (inkl. Datei-Duplikaten & Nicht-`IfcRoot`), unabhängige Mapping-Zweitvalidierung & 2-Schritt-Delta
   - `ADR-005`: In-Process-MCP-Registry, anbieterneutrales LLM-Gateway (3 KI-Modi inkl. Gemini), Prompt-Injection-Schutz & HITL-Draft-Gate
   - `ADR-006`: Leichtgewichtige Authentifizierung (Dual-Mode Web + Lokal) & DSGVO-/PII-/Aufbewahrungskonzept
   - `ADR-007`: Dual-Mode Container-Deployment & Lizenz-/SBOM-Compliance (inkl. Self-Hosting-Bundle & externer Dev-Abgrenzung `Dataregium`)
4. **Eigenständige Modul-Blueprints (`docs/architecture/modules/`):** Verantwortlichkeiten, Schnittstellen, Datenbesitz, Limits/Fehlerbehandlung und Prototyp-Scope (Voll / Beispiel-Szenario / Klick-Dummy) je Modul.
5. **Maschinenlesbare Schnittstellen-Contracts (`docs/architecture/contracts/`):**
   - `rule-ir.schema.json` (JSON-Schema für LOIN-abgeleitete Regeln, semantische & geometrische Prüfregeln, Mapping, 4-Stufen-Anreicherung & MVD-Filter inkl. `editor_mode` [`simple` | `node_based`], Toleranzen/Rundung & Node-Graph-Darstellung)
   - `openapi.yaml` (OpenAPI-3.1-Entwurf für Auth, Anforderungsmanagement [Verfasser, Liefertypen, Plancodierung, LOIN-Matrix], ISO-19650-Staging-CDE [`WIP/Shared/Published/Archived`], Mapping-Zweitvalidierung, Snapshots, Issues, 2-Schritt-Delta, Exporte & OpenCDE)
   - `mcp-tools.schema.json` (JSON-Schema der internen MCP-Read-/Draft-Tools inkl. PII-Minimierung & HITL-Draft-Metadaten)
