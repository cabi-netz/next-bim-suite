# Konsolidierte Architektur-Baseline: `next-bim-suite` (Arbeitstitel: BimCore)

> **Status:** Verbindliche Single Source of Truth (Abschluss Stufe 1 — Analyse, Experten-Interview & Nachklärungen)  
> **Stand:** 27.12.2026 | **Ziel:** Vollständige, selbsttragende Ausgangsbasis für Stufe 2 (Software-Architektur unter `docs/architecture/`). Die inhomogenen Rohquellen in `res/` müssen in Stufe 2 **nicht** erneut durchgearbeitet werden.  
> **Datenschutz-Hinweis:** Alle Inhalte aus den internen Vorarbeiten wurden gemäß `AGENTS.md` anonymisiert (keine echten Personennamen, keine Namen fremder Prototypen).

---

## 0. Quellen-Hierarchie & Datenstand

Bei Konflikten zwischen den ausgewerteten Primärquellen gilt folgende verbindliche Rangfolge (Entscheidung `E-01`):

1. **MVP-Scope & Use-Case-Priorisierung:** `res/UseCases.xlsx` (führend)
2. **Produktvision, USP, Leitprinzipien, Governance & NFRs:** `res/BimCore_Vision-Konsolidierung_261120.docx` (führend)
3. **Modul-, UI-, Prozess- & Datenkatalog-Struktur:** `res/BimCore-Module.jpg` & `res/BimCore-Kernprozesse.jpg` (ergänzend, vollständig abgestimmt)
4. **Veraltete Vergleichsreferenz (verworfen):** `res/BimCore_Architektur_261127_1500.html` — **keine** valide Quelle (siehe Kapitel 5).

**Faktenhinweis zu `res/UseCases.xlsx`:** Die vorliegende Datei (Stand 27.12.2026) enthält exakt **ein Tabellenblatt** (`Anwendungsfälle`, 25 Zeilen, `A1:I26`) ohne Formeln. Ein separates Blatt `Anforderungen` (inkl. `PrioSum`/`Score` oder Machbarkeit) existiert in der Datei nicht; Spalte `G` (`Anforderungen`) ist durchgehend leer. Ein aktiver AutoFilter auf `MVP = falsch` blendete die 6 `MVP = wahr`-Zeilen aus — alle 25 Zeilen wurden vollständig ausgewertet. Die fehlende Anforderungs-Zuordnung je MVP-Use-Case wurde in Abschnitt 2.1 transparent aus der konsolidierten Produktvision und dem Experten-Interview abgeleitet.

---

## 1. Konsolidierte Produktvision, Zielgruppen & Nicht-Funktionale Anforderungen

### 1.1 Vision, Zielgruppen & USP
- **Kernmission:** Einstiegsschwelle für BIM bei professionellen Baubeteiligten radikal senken und BIM-Mehrwerte (Mengenermittlung, Planungskoordination, AIA-/IDS-Prüfung, Flächen-/Bauteillisten, Bauordnungs-Vorprüfung) auch ohne tiefes BIM-Spezialwissen nutzbar machen.
- **Zwei verpflichtende Kernmodule ab Version 1:**
  1. **Modellanreicherung** (deterministische Veredelung von Rohmodellen in bis zu 4 Stufen).
  2. **Modellprüfung & kollaboratives Issue-Management** (semantisch & 3D-geometrisch).
- **Zentraler USP (Kombination statt Einzellösung):** Nahtlose Verbindung aus Standard-Mapping, deterministischer Modellanreicherung, geometrischer/semantischer Prüfung, Power-BI-artiger Auswertung und Kollaboration in einer preisgünstigen, radikal einfach bedienbaren Web-Plattform (Anspruch: deutlich höherer Gesamtnutzen als isolierte Prüf-Expertensoftware wie Solibri).
- **Zielgruppen:**
  - *Primär:* Architekten, Entwurfsverfasser, Fachplaner (Tragwerk, TGA, Brandschutz u. a.) mit und ohne tiefes BIM-Spezialwissen sowie BIM-Koordinatoren und Kalkulatoren/AVA-Planer.
  - *Perspektivisch:* Prüfsachverständige, Prüfingenieure und Bauaufsichtsbehörden.
- **UX-Leitbild „5-Sekunden-Einstieg“:** Startseite mit ≤ 50 Wörtern Erklärung, ≤ 5-sekündigem Erklärvideo und einem zentralen `.ifc`-Upload-Feld. Nach Upload analysiert das System das Modell, wendet bekannte Bürostandards selbstlernend an und führt unmittelbar in Anreichern, Prüfen oder den Projekt-Workflow.

### 1.2 Verbindliche Architektur-Leitprinzipien
1. **Arbeiten im nativen Bürostandard → Universeller interner Standard:** Autoren bleiben in ihrem gewohnten CAD-/Bürostandard. Die Plattform übersetzt Quelldaten regelbasiert in einen separaten internen Namespace (auf Basis von buildingSMART **bSDD** & **UCM**), sodass Regeln projektübergreifend wiederverwendbar bleiben und Exporte in beliebige Zielstandards rückgemappt werden können.
2. **Non-Destructive Data Ownership:** Original-IFCs und native CAD-Dateien werden niemals verändert (Immutability). Alle Mappings, Anreicherungen, virtuellen Geometrien und Prüfbefunde liegen als transparente, versionierte Layer über dem Originalmodell. Die Plattform korrigiert keine Modelle automatisch — die alleinige Korrekturhoheit liegt beim Autor.
3. **100 % Determinismus bei KI-Assistenz (Human-in-the-Loop):** KI wirkt ausschließlich beratend als Beschleuniger (AIA-/Text-to-Rule, Mapping-Vorschlag, Befund-Triage/Gruppierung, AVA-Vorschlag) — stets mit Konfidenz-Prozentwert, menschlicher Prüfung und Überschreibbarkeit. Die eigentliche Regelausführung (Mapping, Anreicherung, Prüfung) erfolgt **zu 100 % deterministisch und reproduzierbar** (identisches Modell + identische Regeln = garantiert identisches Ergebnis).
4. **Einheitliche deterministische Regel-IR (Herzstück):** Alle Eingabewege (Form-/Baukasten-Wizard, visueller Node-Editor, KI-Assistent über MCP, IDS-/JSON-/Excel-Import, System-Regelpakete) kompilieren auf **eine einzige, versionierte, maschinenlesbare JSON-Regel-IR** mit JSON-Schema und statischem Plausibilitäts-Validator.
5. **1:1-Traceability & Eltern-Verknüpfung:** Jedes angereicherte Merkmal, jedes virtuelle Bauteil, jede Kontaktfläche und jeder Mengenbaustein ist lückenlos mit seinem originären Eltern-Element und der erzeugenden Regel verknüpft (bei Klick auf virtuelle Elemente öffnet die zugrundeliegende Regel als Pop-up).
6. **Zero Bottlenecks (Sandbox-Self-Check & Quality Gate):** Rohmodelle landen zunächst in einer privaten Autoren-Sandbox und werden dort (auch gegen freigegebene Fachreferenzen anderer Gewerke) selbst geprüft. Erst nach bestandenem Self-Check (oder explizitem Autor-Override) erfolgt die Freigabe ohne Neu-Upload als unveränderlicher historischer Snapshot.
7. **Progressive Disclosure (Komplexität gezielt verbergen):** Zwei umschaltbare Projekt-Profile lösen den Zielkonflikt zwischen 5-Sekunden-Einstieg und Enterprise-Governance:
   - *Schnellstart-/Single-User-Profil (Default):* Sofortiger `.ifc`-Upload mit sinnvollen Defaults, Namenskonvention nur als Hinweis, `Gelöst = Geschlossen`.
   - *Projekt-/Governance-Profil:* Strikte Namenskonvention mit Korrektur-Dialog, Liefergegenstands-Matrix, Sandbox-Quality-Gate und 4-stufiger Multi-User-Issue-Lifecycle mit 3. Instanz.

### 1.3 Nicht-Funktionale Anforderungen (NFA) & Zielgrößen

| Dimension | Prototyp-Ziel (Stufe S) | Produkt-Ausbauziel (Stufe L) | Architektonische Absicherung |
|---|---|---|---|
| **IFC-Dateigröße** | bis ~300 MB pro Fachmodell | 1 GB+ pro Fachmodell | Streaming-/Worker-Parsing, S3-Blob-Storage, einmalige Geometrie-Materialisierung |
| **Bauteilanzahl** | bis ~100.000 Elemente | 500.000+ Elemente | Spaltenorientierter FACT-Speicher (`Parquet / Polars / DuckDB`) |
| **Multi-Modell** | 2–4 Fachmodelle parallel | 5–10+ Fachmodelle parallel | Koordinaten-/Einheiten-Normalisierung & BVH-Spatial-Index |
| **Nutzer & Mandanten** | 5–20 gleichzeitige Nutzer, 1–5 Pilot-Mandanten | Hunderte Nutzer, 50+ Mandanten | PostgreSQL mit `tenant_id` & Row-Level-Security (RLS) ab Tag 1 |
| **Live-Update-Latenz** | **Sekundenbereich** (nach Regel-/Filteränderung) | Sekundenbereich | Inkrementelles DAG-Re-Run (`Refresh gefiltert`) auf vorberechnetem Attribut-/Geometrie-Cache (Polars/Rust) |
| **Voll-Batch-Durchlauf** | Deutlich < 60 Min (Ziel: wenige Minuten bei 300 MB) | **≤ 60 Minuten** für ganze Großprojekte | Prioritäts-Queue mit automatischer Gruppen-/Geschoss-Aufteilung (*kleinste Gruppe zuerst*) + explizites Shared-Boundary-Handling für geschossübergreifende Bauteile |
| **Fehlertoleranz (IFC)** | Robust gegen reale, fehlerhafte IFCs | Robust gegen reale, fehlerhafte IFCs | Prozessisolierte C++/OCCT-Worker (kein API-Crash bei Segfaults) + automatischer **IFC-Model-Health-Check** nach Upload |
| **Revisionssicherheit** | Immutability, Snapshots, KI-/Freigabe-Audit-Log | Vollständige Revisionssicherheit | Unveränderliche Blobs, eingefrorene Snapshot-Referenzen, lückenloses Audit-Log |
| **Lizenz-Compliance** | Kommerzielle Closed-Source-SaaS-Fähigkeit | Kommerzielle SaaS-Fähigkeit | MIT / Apache-2.0 / BSD / MPL-2.0 + streng prozessisolierte LGPL-2.1/3.0 zulässig; **GPL & AGPL strikt verboten** |
| **Betrieb / Portabilität** | Dual-Mode: EU-VPS/Container-Web-Hosting **und** 1:1 lokal | EU-Cloud-SaaS (Managed DB/S3, Worker-Auto-Scaling) + Self-Hosting-Bundle | 100 % containerisierter 12-Factor-Stack (`docker compose up` mit Caddy/Traefik-HTTPS) ohne Vendor-Lock-In |

---

## 2. Bereinigte Use-Case- & Anforderungsmatrix

**Scope-Status-Legende:**
- **`Prototyp-Kern (voll)`:** Vollständig produktiv im Prototyp implementiert (End-to-End, 100 % deterministisch).
- **`Prototyp-Kern (Beispiel-Szenario)`:** Echter, deterministischer Code auf voller Ziel-Architektur/Regel-IR, aber zur Risikominderung bewusst auf definierte Beispiel-Szenarien begrenzt.
- **`Klick-Dummy / Stub-Mock`:** Sichtbare, klickbare UI/Schnittstelle mit Mock-Daten bzw. Simulations-Feedback, ohne produktive Backend-/Drittsystem-Logik.
- **`Später`:** Architektonisch anschlussfähig (kein Verbaut-Sein), aber im Prototyp nicht umgesetzt.
- **`Out-of-Scope`:** Nicht Bestandteil von `next-bim-suite` (oder langfristig ausgeschlossen).

### 2.1 Priorisierte MVP-Use-Cases (alle 6 `MVP = wahr` aus `UseCases.xlsx`)

> *Hinweis:* Da Spalte `G` (`Anforderungen`) in `res/UseCases.xlsx` leer ist und kein zweites Tabellenblatt existiert, sind die technischen/fachlichen Anforderungen in der rechten Spalte **transparent aus `.docx` und dem Experten-Interview abgeleitet**.

| # | Use Case (Name aus `UseCases.xlsx`) | Verbreitung | Typ | Prio | Original-Anmerkung | Prototyp-Status & exakter Zuschnitt | Abgeleitete Kernanforderungen *(aus Vision & Interview)* |
|---:|---|---:|---|---:|---|---|---|
| 1 | **Planungskoordination** | 80–85 % | Modell | **10** | *(keine)* | **`Prototyp-Kern (Beispiel-Szenario)`:** **2-Modell-Hard-Clash** (Architektur-Wände/Decken vs. TGA-Kanäle/Rohre im gemeinsamen Projektkoordinatensystem, konfigurierbare Toleranz in mm) → Gruppierung pro Durchbruchszone, 3D-Highlight, Durchbruchsfreigabe über Issue-Status & BCF-Export. *(Später: Soft-Clashes, komplexe Georeferenzierungs-Reprojektion, automatische Durchbruchs-Vorschläge.)* | Multi-Modell-Viewer & Multi-Modell-Verknüpfung; Koordinaten-/Einheiten-Normalisierung; BVH-Broadphase (Rust/`parry3d`) + OCCT/Mesh-Narrowphase; Befund-Gruppierung; 4-Stufen-Issue-Lifecycle; BCF 2.1/3.0 & OpenCDE-Sync. |
| 2 | **Mengenermittlung** | 85–90 % | Daten | **9** | *neutrale Aufbereitung* | **`Prototyp-Kern (voll)`:** Neutrale Mengen-/Massenermittlung aus Rohmodell + angereicherten Elementen/Kontaktflächen/Mengenbausteinen inkl. strukturierter **Fenster-, Tür- & Ausstattungslisten** (Rohbaumaße, Feuerwiderstand, Schallschutz, U-Werte, Beschläge). *(AVA-Positionszuordnung & GAEB als `Klick-Dummy / Stub-Mock`.)* | Standard-Mapping; Anreicherung Stufe 1–4 mit 1:1-Traceability; vordefinierte Merkmals-Aggregationen (z. B. gewichtete Summen); Power-BI-artige Split-Screen-Tabellen mit speicherbaren Presets; Excel-, CSV- & druckbarer PDF-Export. |
| 3 | **Bauherren-Richtlinien (AIA/IDS-Prüfung)** | 80–90 % | Vorschrift | **9** | *(keine)* | **`Prototyp-Kern (voll)`:** Vollständige Prüfung auf Namenskonventionen, Klassifizierungen und Pflichtattribute (z. B. DIN-276-Kostengruppe, Attribut „Tragend“ nicht leer) über standardkonformes **IDS (`ifctester`)** sowie eigene deterministische Regel-IR. | IDS-Import/Export; AIA-Freitext-zu-Regel-Übersetzung via KI/MCP (HITL + 3D-Preview); Namenskonventions-Prüfung & Plancodierung beim Upload; Liefergegenstands-Matrix; Self-Check & Quality Gate; PDF-/Excel-/BCF-Berichte. |
| 4 | **Design Transfer (MVD)** | 85–90 % | Modell | **8** | *z. B. Unterstützung für Behörde-Portal* | **`Prototyp-Kern (Beispiel-Szenario)`:** **Schema-erhaltender MVD-Filter- & Zielstandard-Export** (IFC4 → IFC4 bzw. IFC2x3 → IFC2x3) mit MVD-FilterRules (Filter nach Element-Quelle `originär` vs. `angereichert`, Klassen-/Pset-Filter & Ziel-Mapping) — erzeugtes IFC z. B. manuell für Fachplaner oder Behördenportale nutzbar. *(Später: Cross-Schema-Konvertierung 2x3↔4↔4.3, direkte Behördenportal-/XBau-API.)* | MVD-FilterRules in Master-Data; Rück-Mapping aus internem Namespace in externe Zielstandards; verlustarmes IFC-Filtern & Property-/Proxy-Serialisierung via IfcOpenShell; Nachvollziehbarkeit originär vs. angereichert. |
| 5 | **Flächenlisten** | 85–90 % | Daten | **6** | *nur DIN277* | **`Prototyp-Kern (voll)`:** Automatisierte Flächenberechnung nach **DIN 277** (inkl. Nutzungsarten-Zuordnung) sowie digitales Raumbuch inkl. Ausstattungsmerkmalen. *(Später: WoFlV, GIF-Mietflächen.)* | `IfcSpace`-Validierung im Model-Health-Check (geschlossene Volumina/Flächen); DIN-277-Mapping & Aggregationsregeln; Verknüpfung Raum ↔ Ausstattung/Öffnungen; Split-Screen-Ansicht (3D-Raum-Highlight ↔ Tabelle); Excel- & PDF-Export. |
| 6 | **Bauordnungsrecht-Bebauungsplan (LBO / B-Plan)** | 65–75 % | Vorschrift | **5** | *für MVP nur Beispiel ausarbeiten* | **`Prototyp-Kern (Beispiel-Szenario)`:** **5 einfache, klar definierte LBO-Regeln** (semantisch / einfach-geometrisch, z. B.: 1. Mindest-Raumhöhe in Aufenthaltsräumen ≥ 2,40 m, 2. Belichtung Fensterfläche ≥ 1/8 Raumgrundfläche, 3. Mindest-Türlichte/Durchgangsbreite, 4. Mindest-Brüstungshöhe bei Absturzhöhe, 5. Mindest-Treppenlaufbreite bzw. Pflicht-Feuerwiderstandsklasse an Treppenraumwänden) inkl. **Transparenz-Katalog** (automatisch vs. manuell geprüft). *(Später: vollständige MBO/SächsBO-Regelpakete > 40 Regeln, Abstandsflächen 0,4 H gegen Grundstücksgrenzen, 35-m-Rettungswege.)* | Einheitliche Regel-IR (Auswahl → Messung/Rechnung → Grenzwert); Relationen `IfcSpace ↔ IfcWindow/IfcDoor/IfcWall`; Befundausgabe mit Bauteil, Messwert & Grenzwert; ehrlicher Transparenz-Katalog je Regelpaket; offenes JSON-Regelpaket-Format für spätere Erweiterungen. |

### 2.2 Zurückgestellte Use Cases (alle 19 `MVP = falsch`, Prio 1 aus `UseCases.xlsx`)

| # | Use Case (Name aus `UseCases.xlsx`) | Verbreitung | Typ | Prio | Anmerkung aus `UseCases.xlsx` | Status | Hinweis zur späteren Anschlussfähigkeit |
|---:|---|---:|---|---:|---|---|---|
| 7 | **2D-Planableitung** | 90–95 % | Modell | 1 | *zu anwenderspezifisch* | `Out-of-Scope` | Bleibt Aufgabe der CAD-Autorensoftware (3D-Geschoss-Grundrisse/Schnitte im Viewer dienen nur der Prüfung). |
| 8 | **Raumprogramm-Soll-Ist-Abgleich** | 70–80 % | Vorschrift | 1 | — | `Später` | Direkt auf derselben Regel-IR + DIN-277-Raumbuch aufsetzbar (z. B. Fläche, Höhe, vertikale Nachbarschaft). |
| 9 | **Visualisierung** | 70–75 % | Modell | 1 | — | `Out-of-Scope` | Kein Rendering-/Vermarktungstool; 3D-Viewer dient Analyse, Prüfung und Ortsbezug. |
| 10 | **TGA-Komponentenlisten** | 65–75 % | Daten | 1 | — | `Später` | Direkt über Mapping- & Auswertungs-Presets erweiterbar. |
| 11 | **Brandschutz-Entfluchtungsvorschriften** | 65–75 % | Vorschrift | 1 | — | `Später` | Trotz hoher Gewichtung in `.docx` gemäß `UseCases.xlsx` aus dem MVP entfernt; spätere Integration von MBO/SächsBO-Regelpaketen (inkl. 35-m-Rettungsweg-Graph) über offenes JSON-Regelformat möglich. |
| 12 | **Bestandsmodellierung (Scan-to-BIM)** | 55–65 % | Modell | 1 | — | `Out-of-Scope` | Keine Punktwolken-Rekonstruktion vorgesehen. |
| 13 | **Barrierefreiheits-Vorschriften (DIN 18040)** | 55–65 % | Vorschrift | 1 | — | `Später` | Wie #11 später über 3D-Bewegungsflächen-/Rampen-Regelpakete erweiterbar. |
| 14 | **Produktionsstücklisten (BOM)** | 50–60 % | Daten | 1 | — | `Später` | Spätere Ausbaustufe auf Basis des Auswertungsmoduls. |
| 15 | **Produktions-Fertigungsmodell (LOD 400 / CAM)** | 40–50 % | Modell | 1 | — | `Out-of-Scope` | Nicht Kernzielgruppe. |
| 16 | **Produzierbarkeit-Fertigungsvorschriften (DfMA)** | 40–50 % | Vorschrift | 1 | — | `Später` | Später als branchenspezifisches Regelpaket abbildbar. |
| 17 | **Facility-Management-Modell (As-Built)** | 35–45 % | Modell | 1 | — | `Später` | Spätere Übergabe via MVD-Export. |
| 18 | **FM-Bestandsdatenlisten (CAFM / COBie)** | 35–45 % | Daten | 1 | — | `Später` | Über Exporter-Erweiterung (COBie/Excel) nachrüstbar. |
| 19 | **Transport-Logistikvorschriften** | 35–45 % | Vorschrift | 1 | — | `Später` | Über Regel-IR (Abmessungen/Gewichte) nachrüstbar. |
| 20 | **Ökobilanzierung (LCA / CO₂ / Materialpass)** | 30–40 % | Daten | 1 | — | `Später` | Über Mengenbasis + Ökobaudat/EPD-Anbindung nachrüstbar. |
| 21 | **Wartungs-Montage-Betriebsvorschriften** | 30–40 % | Vorschrift | 1 | — | `Später` | Erfordert Freiraum-Geometrieprüfung (Phase 2+). |
| 22 | **Bauablauf-Baustellenlogistikmodell (4D-BIM)** | 25–35 % | Modell | 1 | — | `Out-of-Scope` | Keine 4D-Terminplan-Simulation. |
| 23 | **Arbeitssicherheits-Baustellenvorschriften** | 25–35 % | Vorschrift | 1 | — | `Später` | Später als Regelpaket abbildbar. |
| 24 | **Technisches Simulationsmodell (Energie/CFD)** | 20–30 % | Modell | 1 | — | `Out-of-Scope` | Keine physikalische Simulation. |
| 25 | **Baufortschritts-Abrechnungslisten** | 20–30 % | Daten | 1 | — | `Später` | Spätere Erweiterung der Status-Auswertung. |

### 2.3 Detail-Scope aller Funktions-, Anreicherungs- & Peripherie-Bausteine

| Baustein / Feature | Verbindlicher Status im Prototyp | Exakte Ausprägung / Abgrenzung |
|---|---|---|
| **Anreicherung Stufe 1 (Merkmalsanreicherung)** | `Prototyp-Kern (voll)` | Regelbasierte Berechnung/Ergänzung von Attributen mit Regelpriorisierung & 1:1-Traceability. |
| **Anreicherung Stufe 2 (Virtuelle 3D-Bauteile)** | `Prototyp-Kern (Beispiel-Szenario)` | Wenige generische Typen nach Extrusions-/Offset-Prinzip (z. B. Flächen-Schicht/Putz, Rand-Profil/Sockelleiste, Volumen-Proxy) mit 3D-Geometrie, 1:1-Traceability & Regel-Pop-up. |
| **Anreicherung Stufe 3 (Kontaktflächen)** | `Prototyp-Kern (Beispiel-Szenario)` | Nur **Wand ↔ Raum** (`IfcSpace ↔ IfcWall` inkl. Öffnungsabzug für Türen/Fenster → speist Mengenbaustein „Malerfläche“); Architektur für weitere Paarungen vorbereitet. |
| **Anreicherung Stufe 4 (Mengenbausteine)** | `Prototyp-Kern (voll)` | Deterministische Gruppierung/Aggregation von Mengen verschiedener Bauteile/Kontaktflächen (z. B. „Malerfläche“) mit 1:1-Traceability. |
| **Mapping & Standardisierung** | `Prototyp-Kern (voll)` | Selbstlernende Übersetzung Bürostandard → interner Namespace (bSDD/UCM), speicherbare Profile, 3D-gestützte Bestätigung, verpflichtender Klassifizierungs-Report, Modus ohne KI (Wörterbücher). |
| **IFC-Model-Health-Check & Normalisierung** | `Prototyp-Kern (voll)` | Automatische Diagnose nach Upload (doppelte GlobalIds, fehlende Spatial-Struktur, Einheiten, offene `IfcSpace`-Volumina, defekte Solids). |
| **3D-Viewer & Power-BI-Split-Screen** | `Prototyp-Kern (voll)` | Interaktive Kopplung 3D-Modell (`Three.js`/`web-ifc`) ↔ dynamische Tabellen (`TanStack Table`), Geschoss-Grundrisse, Schnittebenen per Klick, Perspektiv/Orthogonal, Modellbaum, Röntgen, Messlinien. |
| **Form-/Baukasten-Wizard + 3D-Selection** | `Prototyp-Kern (voll)` | Geführter Editor + Kontext-Start aus 3D-Selection mit automatischen Filtervorschlägen + verpflichtender **Live-3D-Model-Preview** & Plausibilitäts-Validator vor Draft-Freigabe. |
| **Visueller Node-Editor** | `Prototyp-Kern (Beispiel-Szenario)` | Kuratierter Core-Satz (~10–15 deterministische Nodes in React Flow), 1:1 serialisierbar in die gemeinsame JSON-Regel-IR. |
| **KI-Assistent (HITL) auf Basis MCP-Server** | `Prototyp-Kern (voll)` | Einheitlicher MCP-Server als kontrollierte Tool-Schicht für internen AI-Wizard & externe KI-Clients; alle 3 KI-Modi per Projekt-Policy + striktes Privacy- & HITL-Draft-Gate + Audit-Log. |
| **Snapshot-Delta-Vergleich** | `Prototyp-Kern (voll)` | Visueller (3D) & tabellarischer Versionsvergleich zwischen eingefrorenen Snapshots; eindeutige Trennung **Planer-CAD-Änderung vs. Plattform-Regeländerung**. |
| **Basis-Exporte (PDF, Excel, CSV, IDS, JSON, BCF)** | `Prototyp-Kern (voll)` | Ausdruckbares PDF (Typst), Excel/CSV-Tabellen, IDS, JSON-Regelsätze, BCF 2.1/3.0 (zusätzlich zu Schema-erhaltendem MVD-IFC). |
| **Interne Staging-CDE & 4-Stufen-Issue-Lifecycle** | `Prototyp-Kern (voll)` | Immutability, Namensprüfung, Sandbox, Quality Gate (mit Override), Snapshot-Freeze, 4-Stufen-Lifecycle (`Aktiv → Gelöst → Re-Prüfung → Schließung`, 3. Instanz), Progressive Disclosure (2 Projekt-Profile). |
| **OpenCDE-Connector** | `Prototyp-Kern (Beispiel-Szenario)` | Echter buildingSMART OpenCDE-Adapter (Documents & BCF 3.0) gegen lokalen OpenCDE-Mock-Server im Docker-Stack. |
| **GAEB-I/O & 1:n-AVA-Positionszuordnung** | `Klick-Dummy / Stub-Mock` | Klickbarer UI-Screen mit Mock-LV-Positionen, simulierter KI-Konfidenz und Dummy-GAEB-Export. |
| **One-Button-CAD-Plugin-Preview** | `Klick-Dummy / Stub-Mock` | Sichtbarer „In CAD selektieren“-Button zeigt simulierte `GlobalId`/Koordinaten-Payload; bei virtuellen Elementen öffnet sich bereits **echt** das Regel-Pop-up. |
| **Migrations-Wizard / Solibri-`.cset`-Import-Tab** | `Klick-Dummy / Stub-Mock` | Klickbarer Migrations-Tab mit Vorschau (IDS, JSON, Excel & Freitext via KI/MCP sind voll echt). |
| **Benachrichtigungen (Issue-Lifecycle)** | `Klick-Dummy / Stub-Mock` | In-App-Notification-Feed statt echtem SMTP-/E-Mail-Server (Lifecycle-Logik im Backend ist voll echt). |
| **Echtes One-Button-CAD-Desktop-Plugin** | `Später` | Separate Desktop-Middleware für Revit, Archicad, Allplan. |
| **Self-Service-Billing / Subscription-UI** | `Später` | Mandanten/Nutzer im Prototyp über Admin/Seed angelegt; Datenmodell sieht `Subscriptions` vor. |
| **2D-CAD-Modellzeichnungen-Overlay** | `Später` | Aufwändige Achsraster/Grundrisssymbole/Beschriftungen (3D-Grundrisse & Schnitte sind im Prototyp echt). |
| **Behördenportal-API / XBau-Direktversand** | `Später` | MVD-IFC-Export deckt manuelle Übergabe bereits ab. |
| **Solibri-`.cset`-Parser, `iFrame`, Python-SDK, CAD-IFC-Converter, natives `.rvt`** | `Später` | OpenAPI/REST-API ist im Prototyp direkt aus Python abfragbar. |

---

## 3. Konsolidierte Fachmodule, Datenarchitektur, Kernprozesse & Schnittstellen

### 3.1 Fachmodule & UI-Bausteine (vereint aus `.docx` & `BimCore-Module.jpg`)

**Web-Frontend (TypeScript + React):**
1. **`3D-Visual`** (`Three.js` / `web-ifc`, MPL-2.0): Interaktiver 3D-Viewer, Multi-Modell-Darstellung, Geschoss-Grundrisse, Schnittebenen per Klick, Modellbaum, Röntgen, Messlinien, Befund-/Delta-Highlighting, 3D-Selection für Regelerstellung.
2. **`Matrix-Table`** (`TanStack Table`): Power-BI-artige Split-Screen-Tabellen, Mengen-/DIN-277-Flächenlisten, Liefergegenstands- & Anforderungsmatrix, speicherbare Filter-/Spalten-Presets.
3. **`Issue-Management UI`**: Gruppierte Befundlisten, 3D-Viewpoint-Verknüpfung, 4-Stufen-Lifecycle-Steuerung, In-App-Notification-Feed, CAD-Plugin-Preview-Button / Regel-Pop-up.
4. **`Form-Editor multidim`**: Geführter Baukasten-/Matrix-Editor inkl. Kontext-Filtervorschlägen aus 3D-Selection und verpflichtendem Live-3D-Model-Preview.
5. **`Node-Editor`** (`React Flow`, MIT): Kuratierter Core-Satz (~10–15 Nodes), bidirektional auf dieselbe JSON-Regel-IR abgebildet.
6. **`AI-Wizard`**: Chat-/Assistenten-Oberfläche (spricht ausschließlich über den MCP-Server mit Konfidenz-% & Draft-Bestätigung).
7. **Übergreifende Views:** 5-Sekunden-Startseite, Delta-Vergleichs-View, Reporting-/Export-Dialog (inkl. Migrations-Wizard-Tab & GAEB-Dummy), Projekt-/Admin-Verwaltung.

**Backend-Kern (Modularer Monolith in Python/FastAPI + Rust-Hot-Paths + prozessisolierte Geometrie-Worker):**
1. **Projects, Mandants & User Manager (`2.1`):** Mandantenfähigkeit (`tenant_id`/RLS), RBAC, Projektkontext (Ziel, Profil Schnellstart vs. Governance, KI-Policy-Modus), Admin/Seed-Verwaltung.
2. **CDE Modul & Modellverwalter (`2.2`):** Leichtgewichtige Staging-CDE (Immutability, Namenskonvention & Plancodierung, Private Sandbox, Quality Gate mit Override, historische Snapshot-Persistenz).
3. **OpenCDE Connector (`2.2b`):** buildingSMART OpenCDE Documents & BCF 3.0 Adapter (im Prototyp gegen lokalen OpenCDE-Mock-Server).
4. **Universal File Ingestion & Model-Health (`2.4a`):** Prozessisolierter `IfcOpenShell`/`OCCT`-Worker für IFC2x3/IFC4-Parsing, Model-Health-Diagnose, Einheiten-/Koordinaten-Normalisierung, Geometrie-/Mesh-/Spatial-Index-Materialisierung (BVH) in S3 & FACT-Speicher.
5. **Requirements & Master-Data Management (`2.3`):** Zentrale Stamm- vs. Projektdaten-Trennung (schreibgeschützte System-Regelpakete → bearbeitbare Projektkopien), bSDD/UCM-Katalog, Regel-Versionierung (`Draft → Review/Preview → Release`), Regelpriorisierung, Liefergegenstands-Tabelle, Transparenz-Katalog, JSON-Regel-IR-Validator.
6. **Rule-based Mapping (`2.4b`):** Deterministische Übersetzung Rohmodell → interner Standard-Namespace (separat von Ursprungsdaten), selbstlernende Bürostandard-Wiedererkennung, Klassifizierungs-Report, Wörterbuch-Modus (ohne KI).
7. **Rule-based Modification (`2.5` — Kernmodul 1):** Deterministische 4-Stufen-Anreicherung (Stufe 1 & 4 voll auf Polars/Rust-DAG; Stufe 2 generische Extrusions-/Offset-Typen & Stufe 3 Wand↔Raum-Kontaktflächen über isolierte OCCT-Worker) mit 1:1-Traceability & Regelpriorisierung.
8. **Rule-based Validation (`2.6a` — Kernmodul 2):** Deterministische Ausführung von IDS (`ifctester`), Regel-IR-Semantikprüfungen, 5 einfachen LBO-Regeln sowie 2-Modell-Hard-Clash (inkl. Prüfung gegen freigegebene Fachreferenzen).
9. **Issue Management (`2.6b`):** Befund-Gruppierung (manuell & KI-Triage-Vorschlag), 4-Stufen-Lifecycle (`Aktiv → Gelöst [Auto-Vorschlag / Warnhinweis-Hürde] → Re-Prüfung → Schließung`), 3.-Instanz-Governance, In-App-Notification-Feed, BCF 2.1/3.0.
10. **Analytics, Snapshot-Delta & Exporter (`2.7`):** Spaltenorientierte Aggregationen (Mengen, DIN 277), ursachengenauer Snapshot-Delta-Vergleich (CAD vs. Regel), **Typst**-PDF-Generator, Excel/CSV, Schema-erhaltender MVD-IFC-Exporter (inkl. Rück-Mapping in Zielstandards), IDS-/JSON-Export, GAEB/AVA-Dummy-Adapter.
11. **MCP Server & LLM-Gateway (`KI-Schicht`):** Kontrollierte Tool-Schnittstelle (für `AI-Wizard` & externe MCP-Clients), Projekt-Policy-Router für alle 3 KI-Modi (Ohne KI / EU-API+AVV / lokales LLM), Privacy-Guard (nur isolierte Metadaten-Auszüge), technisches HITL-Draft-Gate, vollständiges Audit-Log.

### 3.2 Logischer Datenkatalog & FACT/DIM-Persistenzmodell (`DATA/AUX`)
Die 11 Datenzylinder aus `BimCore-Module.jpg` definieren den **logischen Datenkatalog** (was gespeichert wird), nicht 11 separate Datenbank-Server. Technisch erfolgt eine saubere Trennung nach Datenklassen analog **FACT/DIM bzw. DATA/AUX** (Entscheidung `E-09`):

- **RAW / BLOB (`S3`-kompatibler Object Storage — lokal MinIO, Cloud EU-S3):**
  - Logische Entität: `Blob-Storage`
  - Inhalt: Unveränderliche Original-IFC-Dateien (`L0`-Quelle), vorberechnete 3D-Geometrie-/Mesh-/BRep-/Spatial-Index-Caches, generierte Export-Artefakte (MVD-IFC, PDF, Excel, BCF).
- **DIM / AUX / Governance (`PostgreSQL` mit Mandanten-Isolation via `tenant_id` & RLS):**
  - Logische Entitäten: `Mapping Rules / Rulesets`, `Derivation Rules / Rulesets`, `Validation Rules / Rulesets` (inkl. MVD-FilterRules & Draft/Release-Versionierung), `Use cases` (inkl. Liefertypen & Namenskonventionen), `Issues` (inkl. Viewpoints, Kommentare, Lifecycle-Historie), `Settings` (inkl. Projekt-Profil & KI-Policy), `Users` (inkl. Rollen), `Projects`, `Subscriptions` (Datenmodell vorbereitet), `Snapshots` (unveränderliche Versions-Manifeste), `Audit-Logs` (KI/MCP & Freigaben).
- **FACT / Analytische Modell-Daten (`Parquet` in S3 + In-Memory/Columnar Engine `Polars / DuckDB` + Index-Referenzen in PostgreSQL):**
  - Logische Entität: `Model-Data`
  - Inhalt: Hochvolumige Bauteil-Fakten, Attribute, Relationen, Mengen, Kontaktflächen und Prüfbefunde strukturiert in **4 logischen Non-Destructive Layer-Stadien** (entsprechen den 4 `Modell`-Zylindern in `BimCore-Kernprozesse.jpg` ohne Vollkopie der Rohdaten):
    - **`L0 Raw`:** Geparste, einheiten-/koordinaten-normalisierte Original-Elemente & GlobalIds + Model-Health-Report.
    - **`L1 Mapped`:** Übersetzte Klassen/Merkmale im separaten internen Namespace (Ursprungsdaten in `L0` bleiben unangetastet).
    - **`L2 Enriched`:** Deterministisch erzeugte Merkmale, virtuelle 3D-Elemente, Wand↔Raum-Kontaktflächen & Mengenbausteine mit `parent_element_id` & `rule_id` (1:1-Traceability).
    - **`L3 Validated`:** Deterministische Prüfergebnisse (Bauteil, Regel, Messwert, Grenzwert, Status, Clash-Gruppen) + optionale KI-Triage-Vorschläge.
- **Caching & Prioritäts-Queue (`Redis / Valkey`):**
  - Asynchrone Job-Queues mit Gruppen-Priorisierung (*kleinste Gruppe zuerst*), Progress-Streaming (SSE/WebSocket) und Hot-Cache für Sekunden-Re-Runs.

### 3.3 Konsolidierte End-to-End-Kernprozesse

```mermaid
flowchart LR
    U[IFC Upload] --> B[(S3 Blob immutable)]
    B --> P[Worker: Parsing, Health-Check, Normalisierung & Spatial-Index]
    P --> L0[(L0 Raw)]
    L0 --> M[Rule-based Mapping → interner Namespace]
    M --> L1[(L1 Mapped)]
    L1 --> REV{Abweichung / Review?}
    REV -->|Ja: HITL| MD[(Master Data Draft → 3D-Preview → Release)]
    MD -->|Refresh gefiltert| M
    REV -->|Nein: Dark Processing| MOD[Rule-based Modification: Stufe 1–4]
    MOD --> L2[(L2 Enriched)]
    L2 --> VAL[Rule-based Validation: IDS, Semantik, 5 LBO, 2-Modell-Clash]
    VAL --> L3[(L3 Validated)]
    L3 --> UI[3D-Split-Screen, Self-Check, Delta & Export]
    UI -->|Refresh gefiltert / Regel-Update| MOD
    UI -->|Quality Gate erfüllt / Override| SNAP[Freigabe ohne Neu-Upload → Snapshot & 4-Stufen-Issues]
    UI -->|MVD-Export| EXP[Rule-based Mapping → externer Standard / PDF / Excel / BCF]
```

1. **Prozess 0 – Setup & Onboarding:** Admin/Seed richtet Mandant, Nutzer und Projekte (inkl. Profil *Schnellstart* vs. *Governance* und KI-Policy-Modus 1–3) ein. Im Schnellstart-Profil gelangt der Nutzer direkt zum 5-Sekunden-Upload.
2. **Prozess 1 – Master-Data & Regel-Lifecycle:** Verwaltung der 9 Stammdaten-Entitäten (`Requirements, Mappings, Modifications, FilterRules (MVD), Use Cases, User, Delivery Types, Project, Naming Convention`). Drei Eingabewege erzeugen zunächst ein `Draft` in der JSON-Regel-IR: **(W)** KI-Import unstrukturierter Dokumente via MCP, **(I)** strukturierter Import (IDS, JSON, Excel), **(M)** manuell über Form-Wizard oder Node-Editor (inkl. Kontext-Start aus 3D-Selection mit automatischen Filtervorschlägen). Verpflichtendes Gate **`Review & Release` mit Live-3D-Model-Preview** (zeigt getroffene Elemente & Plausibilitätswarnungen) vor Aktivierung.
3. **Prozess 2 – Upload, Model-Health, Dark Processing & Privater Self-Check:** Upload in private Autoren-Sandbox (Namensprüfung: Hinweis im Schnellstart, Korrektur-Dialog im Governance-Profil) → S3-Blob → isolierter Parsing-/Health-Check-/Geometrie-Worker (`L0`) → selbstlernendes Mapping (`L1`, Klassifizierungs-Report; bei Abweichungen optionaler HITL-Rücksprung zu Master-Data) → deterministische Anreicherung (`L2`) → deterministische Prüfung inkl. freigegebener Fachreferenzen (`L3`) → sofortige Aktualisierung von 3D-Split-Screen & Auswertungen. Bei Regeländerungen läuft **`Refresh gefiltert`** inkrementell im Sekundenbereich ohne Re-Parsing. Korrekturhoheit beim Autor: originäre Fehler im eigenen CAD (Preview-Button zeigt `GlobalId`/Koordinaten), virtuelle Elemente über Regel-Pop-up in BimCore.
4. **Prozess 3 – Quality-Gate-Freigabe & Kollaborativer 4-Stufen-Issue-Lifecycle (`Issue-Management → ?` geschlossen):** Bei null offenen Meilenstein-Fehlern (oder explizitem Autor-Override) schaltet das Prüfmodul die Freigabe **ohne Neu-Upload** frei → Modell wird teamweit sichtbar & als unveränderlicher Snapshot eingefroren. Nach Upload korrigierter Stände schlägt das Prüfmodul für behobene Mängel automatisch `Gelöst` vor (manuelles Übersteuern nur nach Warnhinweis-Hürde). *Single-User:* `Gelöst = Geschlossen`. *Multi-User:* In-App-Notification informiert Issue-Autor/Gesamtkoordinator (3. Instanz) → automatisierte `Re-Prüfung` → manuelle `Schließung`. Gewerkeübergreifende Befundgruppen werden als BCF-Issues (und via OpenCDE) geteilt.
5. **Prozess 4 – Auswertung, Ursachengenauer Delta-Vergleich & Externe Übergabe:** Auswertung im Split-Screen (3D ↔ Tabelle) über Standard- und Nutzer-Presets → Export als druckbares PDF (Typst), Excel/CSV oder BCF. Delta-Vergleich zweier Snapshots trennt exakt **Planer-CAD-Änderung vs. Plattform-Regeländerung**. Für externe Übergaben filtert der MVD-Exporter nach `originär`/`angereichert` und mappt schema-erhaltend in das gewünschte Ziel-IFC. AVA/GAEB-Übergabe als Klick-Dummy demonstrierbar.

### 3.4 Schnittstellen & Interoperabilitäts-Matrix

| Bereich | Input (Prototyp) | Output / Sync (Prototyp) | Status / Abgrenzung |
|---|---|---|---|
| **Modelle** | IFC2x3, IFC4 (Single- & Multi-Modell) | Schema-erhaltendes MVD-gefiltertes IFC (`originär` / `angereichert`, Ziel-Mapping) | `Prototyp-Kern` (Cross-Schema & `.rvt` = `Später`) |
| **Stammdaten & Regeln** | IDS, JSON-Regelsätze, Excel, Freitext/AIA (via KI/MCP) | IDS, JSON-Regelsätze, Excel | `Prototyp-Kern` (`.cset` = `Klick-Dummy`-Tab / Parser `Später`) |
| **Kollaboration & CDE** | BCF 2.1 / 3.0, OpenCDE (gegen lokalen Mock-Server) | BCF 2.1 / 3.0, OpenCDE Sync | `Prototyp-Kern` (CAD-Plugin = `Klick-Dummy`-Preview, echtes Plugin `Später`) |
| **KI & MCP** | MCP-Protokoll (interner AI-Wizard & externe MCP-Clients) | Read-Only Snapshot-Abfragen + Draft-Only Vorschläge (Regeln, Mapping, Triage) | `Prototyp-Kern (voll)` mit Privacy- & HITL-Gate |
| **Berichte & APIs** | REST / OpenAPI 3.1 | Druckbares PDF (Typst), Excel, CSV, OpenAPI 3.1 | `Prototyp-Kern` (`iFrame`, Python-SDK, IFC-Converter = `Später`) |
| **AVA & Kosten** | Dummy-LV-Struktur | Dummy-GAEB-Ausgabe | `Klick-Dummy / Stub-Mock` |
| **Behördenportale** | — | Manuell über MVD-IFC-Export | Direkte XBau-API = `Später` |

### 3.5 Rollen, Governance & KI-Datenschutz
- **Rollen (RBAC):** (1) *System- & Stammdaten-Admin*, (2) *Modellautor (Architekt/Fachplaner)*, (3) *Entwurfsverfasser / Projektkoordinator*, (4) *Issue-Autor / Gesamtkoordinator (3. Instanz)*. Alle Workflows bleiben im Single-User-Modus ohne Rollen-Overhead nutzbar.
- **3 verbindliche KI-Betriebsmodi ab Prototyp (je Projekt umschaltbar via OpenAI-kompatiblem LLM-Gateway):**
  1. **Ohne KI:** 100 % offline/deterministisch über Wörterbücher, bSDD-Mappings, Form-Wizard & Node-Editor.
  2. **EU-Rechenzentrum + AVV:** Konfigurierbare EU-LLM-API mit Zero-Data-Retention.
  3. **Eigenes / lokales LLM:** OpenAI-kompatibler Self-Hosted-Endpoint (z. B. Ollama/vLLM — auch im lokalen Docker-Betrieb lauffähig).
- **Verbindliche Privacy- & HITL-Guardrails ab Tag 1:** Niemals ganze IFC-Dateien, Rohgeometrie oder personenbezogene Nutzer-/Kundendaten an LLMs senden; MCP-Tools geben ausschließlich isolierte, minimierte Schema-/Attribut-/Befundgruppen-Auszüge heraus; jedes schreibende MCP-Tool erzeugt technisch ausschließlich `Draft`-Objekte (kein direkter Schreibzugriff auf produktive Regelsets/Freigaben); lückenloses Audit-Log aller KI-/MCP-Aufrufe.

---

## 4. Konflikt- & Lücken-Auflösungsregister (`.docx` vs. `.xlsx` vs. `.jpg`)

| # | Konflikt / Lücke zwischen den Rohquellen | Verbindliche Auflösung |
|---|---|---|
| K-1 | **Bauordnung / Brandschutz / Barrierefreiheit:** `.docx` fordert > 40 MBO/SächsBO-Regeln (Rettungswege, Treppen, Brandschutz, Barrierefreiheit); `.xlsx` stuft Brandschutz & Barrierefreiheit auf `Prio 1 / MVP = falsch` und LBO auf *„nur Beispiel“*. | `UseCases.xlsx` führt beim MVP: **5 einfache LBO-Beispielregeln** inkl. Transparenz-Katalog im Prototyp; volle MBO/SächsBO-, Brandschutz- & Barrierefreiheits-Pakete sind `Später` (offenes JSON-Regelformat sichert Erweiterbarkeit). |
| K-2 | **Behördenportal / XBau:** `.xlsx` Zeile 3 erwähnt *„Unterstützung für Behörde-Portal“*; `.docx` Kap. 4 stellt Behördenportale zurück. | Keine direkte XBau-/Behörden-API im Prototyp (`Später`). Schema-erhaltender MVD-IFC-Export deckt die manuelle Übergabe an Fachplaner/Behördenportale ab. |
| K-3 | **Modul- & Schnittstellen-Divergenzen (`.jpg` vs. `.docx`):** `MCP Server` & `Node-Editor` nur in `.jpg`; `Mapping-Service`, `PDF`, `BCF`, `Delta-Vergleich` & `CAD-Plugin` fehlten in `.jpg`; Randpunkte `.cset`, `iFrame`, Python-SDK/Converter. | Vereint: `Mapping` als eigene Pipeline-Stufe; `MCP Server` als zentrale KI-Schicht; kuratierter `Node-Editor`, `PDF/Excel/BCF/MVD-IFC` & `Delta-Vergleich` im Kern; `CAD-Plugin-Preview`, `GAEB/AVA`, `.cset`-Tab & In-App-Notifications als Klick-Dummy; `.cset`-Parser, `iFrame`, Python-SDK, IFC-Converter & echtes CAD-Plugin = `Später`. |
| K-4 | **Persistenz-Widerspruch:** 11 DB-Zylinder & 4 `Modell`-Zylinder in `.jpg` vs. Overlay-Schichten & Snapshots in `.docx`. | Aufgelöst: Die 11 Zylinder bilden den **logischen Datenkatalog** (was gespeichert wird); technisch gilt **FACT/DIM bzw. DATA/AUX** (`S3` Blob, `PostgreSQL` DIM/AUX, `Parquet/Polars/DuckDB` FACT); die 4 `Modell`-Zylinder sind die 4 logischen Layer-Stadien (`L0–L3`) je Snapshot. |
| K-5 | **Offene Stellen (`.jpg` & `.xlsx`):** `Issue-Management → ?`, `Review and Release (Model-Preview?)`, unverbundenes `Refresh gefiltert`, leere Spalte `Anforderungen` / fehlendes Blatt 2 in `.xlsx`. | Alle geschlossen: Issue-Management = Sandbox + Quality-Gate + 4-Stufen-Lifecycle + BCF/OpenCDE; Model-Preview = verpflichtendes 3D-Review vor Draft-Freigabe; `Refresh gefiltert` = inkrementelles DAG-Re-Run; Anforderungsmatrix in Kap. 2.1 transparent abgeleitet. |
| K-6 | **UX-Spannungsfeld:** „5-Sekunden-Einstieg“ vs. strenge Multi-User-CDE-Governance. | Gelöst über **Progressive Disclosure** mit zwei umschaltbaren Projekt-Profilen (*Schnellstart* vs. *Governance*). |

---

## 5. Explizite Abgrenzung zur veralteten Referenz `res/BimCore_Architektur_261127_1500.html`

Die HTML-Datei aus `res/` ist eine **veraltete Vorversion** und wird **nicht** als Architektur- oder Anforderungsgrundlage verwendet. Konkret verworfen / überholt sind:
1. **Überholter Scope:** Bildet unreflektiert die `.docx`-Vollvision ab und ignoriert den verbindlichen `UseCases.xlsx`-MVP-Zuschnitt sowie die Beispiel-Szenarien und Klick-Dummies.
2. **Ungedeckte MCP-Altstruktur (Tab 04):** Die dort starr gezeichneten 5 Szenarien (`MCP-1` bis `MCP-5`) sind eine ältere Skizze ohne Vertragsebene; in Stufe 2 wird stattdessen eine saubere, schema-validierte **MCP-Tool-Spezifikation** (als Basis für den internen `AI-Wizard` & externe Clients inkl. Privacy-/Draft-Gate) entworfen.
3. **Fehlerhafte & unvollständige Datenflüsse:** Tab 01 routet `AVA` und `GAEB-LVs` fehlerhaft über `BCF_OUT`; zentrale Elemente (`Node-Editor`, `Universal File Ingestion/Health-Check`, Master-Data-Draft/3D-Preview-Release, `Refresh gefiltert`, Multi-Modell-Koordination, FACT/DIM-Persistenz) fehlen oder sind inkonsistent.
4. **Verzicht auf HTML-Viewer als Pflichtformat:** Gemäß Entscheidung `E-14` verzichtet Stufe 2 bewusst auf eine separate HTML-Diagramm-Datei zugunsten 100 % Git-diffbarer Markdown-/Mermaid-Dokumentation und maschinenlesbarer Contracts.

---

## 6. Vollständiges Entscheidungsprotokoll (Experten-Interview & Nachklärungen)

| ID | Themenblock | Verbindliche Entscheidung | Begründung / Trade-off |
|---|---|---|---|
| **E-01** | Quellen-Hoheit | `UseCases.xlsx` (1-Blatt-Stand) führt beim MVP-Scope; `.docx` führt bei Vision/Prinzipien; `.jpg` ergänzt Modul-/Prozesskatalog. | Löst Bauordnungs-/Scope-Konflikt eindeutig und nutzt die aktuellste MVP-Priorisierung. |
| **E-02** | Fachlicher Prototyp-Kern | **Voll-MVP** (alle 6 MVP-Use-Cases & alle 4 Anreicherungsstufen), kombiniert mit gezielten **Beispiel-Szenarien** für die komplexesten Bausteine (`E-03`). | Beweist den gesamten Plattform-USP (Anreicherung + Prüfung + Koordination + MVD) ohne unbegrenzten Geometrie-Scope. |
| **E-03** | Risiko-Reduzierung über Beispiel-Szenarien | (1) Planungskoordination: 2-Modell-Hard-Clash; (2) Anreicherung St. 2: wenige generische Extrusions-/Offset-Typen; (3) Anreicherung St. 3: nur Wand↔Raum (weitere vorbereitet); (4) Bauordnung: 5 einfache Regeln; (5) Design Transfer: schema-erhaltender MVD-Export; (6) Node-Editor: kuratierter Core-Satz (~10–15 Nodes); (7) OpenCDE: echter Adapter gegen lokalen Mock-Server. | 100 % reale Ziel-Architektur & Regel-IR bei drastisch reduziertem Edge-Case- und Zeitrisiko. |
| **E-04** | Peripherie & KI-Architektur | Basis-Exporte (PDF, Excel, BCF), Snapshot-Delta-Vergleich, Node-Editor, OpenCDE + 4-Stufen-Issue-Lifecycle und **KI-Assistent auf Basis MCP-Server** im Prototyp-Kern. | Einheitliche MCP-Schicht verhindert doppelte KI-Integration; volle End-to-End-Demonstrationsfähigkeit. |
| **E-05** | Klick-Dummies & Zurückstellungen | **Klick-Dummies:** GAEB/AVA-Zuordnung, One-Button-CAD-Plugin-Preview (Regel-Pop-up virtuell echt), Migrations-Wizard/`.cset`-Tab, In-App-Notification-Feed. **`Später`:** echtes CAD-Plugin, Billing-UI, 2D-CAD-Symbole, XBau-API, `.cset`-Parser, `iFrame`, Python-SDK, IFC-Converter, `.rvt`, 19 Non-MVP-Use-Cases. | Macht Produktvision im UI erlebbar ohne Desktop-SDK-, Billing- oder Drittsystem-Ballast. |
| **E-06** | Architekturstil & Zielgrößen | **Modularer Monolith + asynchrone Worker-Queues**; Zielgröße **S → L** (Prototyp: ~300 MB / 100k Elemente / 2–4 Fachmodelle / ~20 Nutzer; Ausbau: 1 GB+ / 500k+ / 50+ Mandanten). | Vermeidet Microservice-Overhead im Kleinteam, isoliert aber C++/BRep-Jobs und skaliert horizontal über Worker. |
| **E-07** | Tech-Stack & Rust | **Python 3.12+ (FastAPI, Pydantic v2) + Polars/DuckDB + Rust/PyO3-Hot-Paths + Typst (PDF)**; isolierte Worker mit **IfcOpenShell + OCCT + `ifctester` + `bcf`**; Frontend **TypeScript + React + Three.js/`web-ifc` + React Flow + TanStack Table**. | Reifstes OpenBIM-/IDS-/MCP-Ökosystem kombiniert mit Rust-Performance für Sekunden-Re-Runs, Broadphase & PDF. |
| **E-08** | Lizenz-Policy | MIT / Apache-2.0 / BSD / MPL-2.0 sowie streng prozessisolierte/dynamische LGPL-2.1/3.0 erlaubt; **GPL & AGPL strikt verboten**. | Ermöglicht IfcOpenShell/OCCT/`web-ifc` rechtssicher für kommerzielles Closed-Source-SaaS. |
| **E-09** | Persistenz-Topologie (FACT/DIM) | Technische Trennung nach Datenklassen analog **FACT/DIM bzw. DATA/AUX**: `S3`/MinIO (Blob/RAW), `PostgreSQL` (DIM/AUX + RLS), `Parquet/Polars/DuckDB` (FACT + Layer L0–L3), `Redis/Valkey` (Queue/Cache). | Löst das `.jpg`-11-Zylinder-Missverständnis sauber auf und trägt Sekunden-Re-Runs sowie Delta-Vergleiche. |
| **E-10** | Hosting & Betrieb (Dual-Mode) | **Dual-Mode Container-Deployment:** Ein einziger Docker-Stack mit HTTPS (`Caddy`/`Traefik`) läuft sowohl auf **EU-VPS / Container-Web-Hosting** (z. B. Hetzner/Coolify/EU-PaaS) **als auch 1:1 lokal (`docker compose up`)** ohne externen Hoster. Low-Ops für 1–3 Personen. *(Kein klassisches Shared-Webhosting.)* | Online-Demo & Pilotbetrieb sofort erreichbar, null Vendor-Lock-In, jederzeit lokal startbar. |
| **E-11** | KI-Modi & Datenschutz | Alle **3 KI-Modi ab Prototyp** per Projekt-Policy (Ohne KI / EU-API+AVV / lokales LLM via OpenAI-kompatiblem Adapter) + strikte Datenminimierung + technisches HITL-Draft-Gate + Audit-Log. | Erfüllt hohe Büro-Datenschutzanforderungen ab Tag 1 und erlaubt rein lokalen Offline-Betrieb. |
| **E-12** | 6 Risiko-Leitplanken | Verbindlich: (1) Einheitliche JSON-Regel-IR, (2) FACT/DIM + Non-Destructive Layering, (3) Inkrementelle DAG-Engine + Multi-Modell-Alignment + Shared-Boundary-Sharding, (4) IFC-Model-Health-Check + verpflichtender 3D-Live-Preview im HITL-Review, (5) Progressive Disclosure (2 Profile), (6) Unabhängige Architektur mit offenem JSON-Regelformat (keine Legacy-Abhängigkeit zum externen Browser-Prototyp aus Quellbeitrag 3). | Entschärft alle identifizierten Geometrie-, Qualitäts-, UX- und Legacy-Risiken strukturell. |
| **E-13** | Miro-Interpretation | Vollständige gemeinsame Interpretation von `BimCore-Module.jpg` & `BimCore-Kernprozesse.jpg` bestätigt (inkl. Mapping-Stufe, 3D-Selection → Filtervorschläge, Model-Preview, 4 Layer-Stadien, `Refresh gefiltert`, Issue-Lifecycle-Anschluss, Persistenz als logischer Datenkatalog). | Alle offenen Fragen/Haftnotizen der Whiteboard-Skizzen sind verbindlich geklärt. |
| **E-14** | Ergebnis-Formate Stufe 2 | **Reines Markdown- & Contract-Paket + zentrales Rahmen-Dokument** (`docs/architecture/README.md` mit Links): arc42-Doku mit C4/Mermaid, `adr/`, `modules/`, `contracts/` (Regel-IR JSON-Schema, OpenAPI 3.1, MCP-Tools JSON-Schema) — **ohne** separate HTML-Übersicht. | 100 % Git-/PR-diffbar, direkt ausführbar/validierbar als Umsetzungs-Blueprint für Stufe 3 (Implementierung). |

---

## 7. Verbindlicher Arbeitsauftrag & Lieferumfang für Stufe 2

Für Stufe 2 (Erstellung der Software-Architektur, idealerweise via `/goal`) sind **alle fachlichen, technischen und organisatorischen Entscheidungen geklärt — es bestehen keine offenen Blocker**.

**Zu erstellende Artefakte in Stufe 2 (unter `docs/architecture/`):**
1. **Rahmen-Dokument:** `docs/architecture/README.md` (Management-Übersicht, Lesepfad, direkte Links zu allen Kapiteln, ADRs, Modul-Blueprints und Contracts).
2. **arc42-inspirierte Architektur-Dokumentation (`docs/architecture/`):**
   - `01-systemkontext-und-c4.md` (Kontext-, Container- & Komponentensichten mit Mermaid-Diagrammen)
   - `02-datenarchitektur-fact-dim-layer.md` (Logisches & physisches FACT/DIM-Schema, S3/PostgreSQL/Parquet, Layer `L0–L3`, Snapshot-Manifeste, Delta-Algorithmik)
   - `03-laufzeit-pipelines-und-geometrie.md` (Upload/Health-Check, Dark Processing, `Refresh gefiltert`/DAG, Prioritäts-Sharding inkl. geschossübergreifender Bauteile, OCCT-Worker-Isolation, 2-Modell-Hard-Clash & Wand↔Raum-Kontaktflächen)
   - `04-querschnitt-security-ki-mcp-betrieb.md` (Mandanten-RLS, RBAC, 3 KI-Modi, MCP-Privacy-/Draft-Gate, Audit-Log, Dual-Mode-Docker-Deployment Web-Hosting & lokal, Lizenz-Compliance)
3. **Architecture Decision Records (`docs/architecture/adr/`):** Mindestens für Stack+Rust, FACT/DIM-Persistenz & Layering, Einheitliche Regel-IR, Prozessisolierte LGPL-Geometrie-Worker, MCP+HITL-Security-Grenze und Dual-Mode-Container-Betrieb.
4. **Eigenständige Modul-Blueprints (`docs/architecture/modules/`):** Klare Verantwortlichkeiten, Ein-/Ausgänge, Datenbesitz, Fehlerbehandlung und Prototyp-Scope (inkl. Beispiel-Szenarien & Klick-Dummies) je Kernmodul als direkte Implementierungsvorlage.
5. **Maschinenlesbare Schnittstellen-Contracts (`docs/architecture/contracts/`):**
   - `rule-ir.schema.json` (JSON-Schema für Mapping-, Modification-, Validation- & MVD-Filter-Regeln inkl. Node-Editor-Kompatibilität)
   - `openapi.yaml` (OpenAPI-3.1-Kernentwurf inkl. Staging-CDE, Snapshots, Issues, Delta, Exporte & OpenCDE-Anbindung)
   - `mcp-tools.schema.json` (JSON-Schema aller MCP-Read-/Draft-Tools inkl. Privacy- & HITL-Metadata)
