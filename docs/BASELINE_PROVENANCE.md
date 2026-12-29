# Historie, Quellen-Provenienz & Entscheidungsprotokoll: `next-bim-suite` (aka BimCore)

> **Rolle dieses Dokuments:** Historischer Herkunfts-, Konfliktauflösungs- und Entscheidungsnachweis zur Reproduzierbarkeit der Quellenkonsolidierung aus `res/` (Stand: 29.12.2026).  
> **Wichtig für Stufe 2+:** Alle inhaltlichen Festlegungen wurden vollständig in die quellenbereinigte [BASELINE.md](BASELINE.md) und [CONTEXT.md](CONTEXT.md) überführt. **Verbindliche Arbeitsgrundlage (Single Source of Truth) ab Stufe 2 ist ausschließlich [BASELINE.md](BASELINE.md)** — weder `res/` noch diese Provenienz-Datei müssen für den Architekturentwurf erneut durchgearbeitet werden.  
> **Datenschutz:** Alle Angaben aus den Vorarbeiten sind gemäß `AGENTS.md` anonymisiert (keine Personennamen, keine Namen fremder Prototypen).

---

## 1. Ausgewertete Rohquellen in `res/` & Quellen-Hierarchie

Die Rohquellen liegen versioniert im Ordner `res/`. Bei Widersprüchen zwischen den Vorarbeiten galt folgende verbindliche Rangfolge (`E-01`):

1. **`res/UseCases.xlsx` (führend für MVP-Scope & Use-Case-Priorisierung):** Enthält exakt ein Tabellenblatt (`Anwendungsfälle`, 25 Datenzeilen `Zeile 2–26`, `A1:I26`) ohne Formeln. Ein zweites Blatt `Anforderungen` existiert nicht; Spalte `G` (`Anforderungen`) ist leer. Ein gesetzter AutoFilter (`MVP = falsch`) blendete die 6 `MVP = wahr`-Zeilen (`Zeilen 3–7, 12`) aus — alle 25 Zeilen wurden vollständig extrahiert und die Anforderungen je MVP-Use-Case aus Vision und Experten-Interview abgeleitet.
2. **`res/BimCore_Vision-Konsolidierung_261120.docx` (führend für Produktvision, USP, Leitprinzipien, Governance & NFRs):** 11 Seiten konsolidierte Produktvision aus 4 internen Quellbeiträgen und 1 Team-Abstimmung.
3. **`res/BimCore-Module.jpg` & `res/BimCore-Kernprozesse.jpg` (ergänzend für Modul-, UI-, Prozess- & Datenkatalog):** Whiteboard-/Miro-Skizzen inkl. Haftnotizen.
4. **`res/BimCore_Architektur_261127_1500.html` (veraltete Vergleichsreferenz, verworfen):** Keine valide Anforderungs- oder Architekturquelle (siehe Abschnitt 3).

### Quellen-Zuordnungstabelle der 25 Use Cases (`UC-01` bis `UC-25` ↔ `res/UseCases.xlsx`)

| ID | `xlsx`-Zeile | Name in `UseCases.xlsx` | Verbreitung | Typ | Prio | `MVP` (`xlsx`) | Original-Anmerkung (`xlsx`) | Konsolidierter Status in `BASELINE.md` |
|---|---:|---|---:|---|---:|---|---|---|
| **UC-01** | 7 | Planungskoordination | 80–85 % | Modell | 10 | `wahr` | — | `Prototyp-Kern (Beispiel-Szenario)`: 2-Modell-Hard-Clash |
| **UC-02** | 4 | Mengenermittlung | 85–90 % | Daten | 9 | `wahr` | *neutrale Aufbereitung* | `Prototyp-Kern (voll)` (GAEB/AVA = `Klick-Dummy`) |
| **UC-03** | 6 | Bauherren-Richtlinien | 80–90 % | Vorschrift | 9 | `wahr` | — | `Prototyp-Kern (voll)` (inkl. LOIN-Matrix & IDS-Hybrid) |
| **UC-04** | 3 | Design Transfer (MVD) | 85–90 % | Modell | 8 | `wahr` | *z.B. Unterstützung für Behörde-Portal* | `Prototyp-Kern (Beispiel-Szenario)`: schema-erhaltend |
| **UC-05** | 5 | Flächenlisten | 85–90 % | Daten | 6 | `wahr` | *nur DIN277* | `Prototyp-Kern (voll)`: volle DIN 277:2021-08 (`BGF/KGF/NRF`, `R/S`) |
| **UC-06** | 12 | Bauordnungsrecht-Bebauungsplan | 65–75 % | Vorschrift | 5 | `wahr` | *für MVP nur Beispiel ausarbeiten* | `Prototyp-Kern (Beispiel-Szenario)`: 5 LBO/B-Plan-Regeln + Z-Raycast |
| **UC-07** | 2 | 2D-Planableitung | 90–95 % | Modell | 1 | `falsch` | *zu anwenderspezifisch* | `Out-of-Scope` |
| **UC-08** | 8 | Raumprogramm-Soll-Ist-Abgleich | 70–80 % | Vorschrift | 1 | `falsch` | — | `Später` |
| **UC-09** | 9 | Visualisierung | 70–75 % | Modell | 1 | `falsch` | — | `Out-of-Scope` |
| **UC-10** | 10 | TGA-Komponentenlisten | 65–75 % | Daten | 1 | `falsch` | — | `Später` |
| **UC-11** | 11 | Brandschutz-Entfluchtungsvorschriften | 65–75 % | Vorschrift | 1 | `falsch` | — | `Später` |
| **UC-12** | 13 | Bestandsmodellierung | 55–65 % | Modell | 1 | `falsch` | — | `Out-of-Scope` |
| **UC-13** | 14 | Barrierefreiheits-Vorschriften | 55–65 % | Vorschrift | 1 | `falsch` | — | `Später` |
| **UC-14** | 15 | Produktionsstücklisten | 50–60 % | Daten | 1 | `falsch` | — | `Später` |
| **UC-15** | 16 | Produktions-Fertigungsmodell | 40–50 % | Modell | 1 | `falsch` | — | `Out-of-Scope` |
| **UC-16** | 17 | Produzierbarkeit-Fertigungsvorschriften | 40–50 % | Vorschrift | 1 | `falsch` | — | `Später` |
| **UC-17** | 18 | Facility-Management-Modell | 35–45 % | Modell | 1 | `falsch` | — | `Später` |
| **UC-18** | 19 | FM-Bestandsdatenlisten | 35–45 % | Daten | 1 | `falsch` | — | `Später` |
| **UC-19** | 20 | Transport-Logistikvorschriften | 35–45 % | Vorschrift | 1 | `falsch` | — | `Später` |
| **UC-20** | 21 | Ökobilanzierung | 30–40 % | Daten | 1 | `falsch` | — | `Später` |
| **UC-21** | 22 | Wartungs-Montage-Betriebsvorschriften | 30–40 % | Vorschrift | 1 | `falsch` | — | `Später` |
| **UC-22** | 23 | Bauablauf-Baustellenlogistikmodell | 25–35 % | Modell | 1 | `falsch` | — | `Out-of-Scope` |
| **UC-23** | 24 | Arbeitssicherheits-Baustellenvorschriften | 25–35 % | Vorschrift | 1 | `falsch` | — | `Später` |
| **UC-24** | 25 | Technisches Simulationsmodell | 20–30 % | Modell | 1 | `falsch` | — | `Out-of-Scope` |
| **UC-25** | 26 | Baufortschritts-Abrechnungslisten | 20–30 % | Daten | 1 | `falsch` | — | `Später` |

---

## 2. Historisches Konflikt- & Lücken-Auflösungsregister (`.docx` vs. `.xlsx` vs. `.jpg`)

| # | Konflikt / Lücke zwischen den Rohquellen | Verbindliche Auflösung (integriert in `BASELINE.md`) |
|---|---|---|
| **K-1** | `.docx` forderte > 40 MBO/SächsBO-Regeln; `.xlsx` stufte Brandschutz (`UC-11`) & Barrierefreiheit (`UC-13`) auf `MVP = falsch` und LBO (`UC-06`) auf *„nur Beispiel“*. | `UseCases.xlsx` führt: 5 LBO/B-Plan-Regeln inkl. `IfcSite`-Z-Raycast & Transparenz-Katalog (`E-18`); `UC-11`/`UC-13` = `Später` (offenes JSON-Regelformat). |
| **K-2** | `UC-04` (`xlsx`-Zeile 3) nannte *„Unterstützung für Behörde-Portal“*; `.docx` Kap. 4 stellte Behördenportale zurück. | Keine direkte XBau-API im Prototyp (`Später`); schema-erhaltender MVD-IFC-Export auf `L0`-Basis ermöglicht manuelle Portal-Übergabe. |
| **K-3** | Modul-Divergenzen `.jpg` vs. `.docx` (`MCP`, `Node-Editor`, `Mapping`, Exporte, `.cset`, `iFrame`, CAD-Plugin). | Vereint: `Mapping`-Stufe + unabhängige Zweit-Validierung, In-Process-`MCP`, Core-`Node-Editor` in gemeinsamer Regel-Liste, `PDF/Excel/BCF/MVD-IFC`, 4 Klick-Dummies, Rest `Später`. |
| **K-4** | 11 DB-Zylinder & 4 `Modell`-Zylinder in `.jpg` vs. Overlay-Schichten & Snapshots in `.docx`. | 11 Zylinder = logischer Datenkatalog; technisch **FACT/DIM** (`StoragePort` + `PostgreSQL` + `Polars`); 4 `Modell`-Zylinder = Layer `L0–L3` (`E-09`). |
| **K-5** | Offene Stellen (`Issue-Management → ?`, `Model-Preview?`, `Refresh gefiltert`, leere Spalte `G` in `.xlsx`). | Geschlossen: ISO-19650-CDE-Zyklen (`WIP/Shared/Published/Archived`) + 4-Stufen-Issues; Pflicht-3D-Preview; stufengenaues `Refresh gefiltert`; LOIN-Anforderungsmanagement (`E-26`, `E-27`). |
| **K-6** | „5-Sekunden-Einstieg“ vs. strenge Multi-User-CDE-Governance. | Gelöst über die orthogonale **2×2-Projektmatrix** (`Single/Multi-User` × `Schnellstart/Governance`, `E-19`). |

---

## 3. Historische Abgrenzung zur veralteten Referenz `res/BimCore_Architektur_261127_1500.html`

Die HTML-Datei (Stand November 2026) wurde als veraltete Vorversion verworfen:
1. Berücksichtigte den späteren `UseCases.xlsx`-MVP-Zuschnitt (Dezember 2026), die Beispiel-Szenarien und die Klick-Dummies noch nicht.
2. Öffnete `MCP-1..5` ungefiltert für externe Bots (ersetzt durch In-Process-MCP gemäß `E-17`/`E-22`).
3. Fasste BCF und GAEB unsauber in `BCF_OUT` zusammen und ließ `Model-Health-Check`, unabhängige Mapping-Zweitvalidierung, LOIN-Anforderungsmanagement, ISO-19650-Container-Zyklen, Server-Meshes, Draft/3D-Preview, stufengenaues `Refresh gefiltert`, Multi-Modell-Clash und FACT/DIM aus.
4. Stufe 2 verzichtet bewusst auf einen separaten HTML-Diagramm-Viewer (`E-14`).

---

## 4. Vollständiges Entscheidungsprotokoll (`E-01` bis `E-28`)

| ID | Thema | Verbindliche Entscheidung | Kernbegründung |
|---|---|---|---|
| **E-01** | Quellen-Hoheit | `UseCases.xlsx` führt beim MVP-Scope, `.docx` bei Vision/Prinzipien, `.jpg` ergänzt Katalog. | Klare Konfliktauflösung auf aktuellem Stand. |
| **E-02** | Prototyp-Kern | Voll-MVP (`UC-01`..`UC-06` + 4 Anreicherungsstufen) mit Beispiel-Szenarien (`E-03`). | Beweist kompletten USP auf Ziel-Architektur. |
| **E-03** | Beispiel-Szenarien | 2-Modell-Clash (`UC-01`), generische Extrusion/Offset (St. 2), Wand↔Raum (St. 3), 5 LBO-Regeln (`E-18`), schema-erhaltendes MVD-IFC (`UC-04`), ~10–15 Core-Nodes, OpenCDE (`E-28`). | Begrenzt Geometrie-, Editor- & Drittsystem-Aufwand. |
| **E-04** | Peripherie & KI | PDF/Excel/CSV/BCF/IDS/JSON, 2-Schritt-Delta, Node-Editor, OpenCDE, 4-Stufen-Issues & interner MCP-Assistent im Kern. | Durchgängige End-to-End-Kette. |
| **E-05** | Klick-Dummies | 4 Klick-Dummies (GAEB/AVA, CAD-Preview, `.cset`-Tab, In-App-Feed); `UC-07`..`UC-25` & Rest `Später`/`Out-of-Scope`. | Zeigt Vision ohne SDK-/Billing-Ballast. |
| **E-06** | Stil & Skalierung | Modularer Monolith + prozessisolierte Worker; `S` (~300 MB / 100k Elem. / ~20 Nutzer) → `L` (1 GB+ / 500k+ / 50+ Mandanten). | Kleinteam-tauglich, isoliert C++/OCCT-Crashes. |
| **E-07** | Tech-Stack | Python 3.12+ (FastAPI, Pydantic v2), **Polars**, **Typst**, `IfcOpenShell/OCCT/ifctester/bcf`-Worker (Server-Meshes), React/TS (`Three.js`, `React Flow`, `TanStack Table`). | Reifstes OpenBIM-Ökosystem + vorkompilierte Rust-Speed. |
| **E-08** | Lizenzen | Permissiv frei; `LGPL-2.1/3.0` & `MPL-2.0` mit erfüllten Verbreitungspflichten (NOTICE, Source-Offer, Austauschbarkeit + CI-SBOM); **GPL & AGPL im Produkt verboten**. | Rechtssicher für SaaS & Self-Hosting-Bundle. |
| **E-09** | FACT/DIM | BLOB/RAW & Parquet-FACT (`StoragePort` mit Tenant-Prefix), DIM/AUX (`PostgreSQL` mit RLS), Queue/Cache (`Valkey`, `E-15`). | Saubere Datentrennung & Mandanten-Isolation. |
| **E-10** | Dual-Mode-Hosting | Ein Docker-Stack mit Caddy/Traefik-HTTPS für **EU-VPS/Container-Web-Hosting** und **1:1 lokal (`docker compose up`)**; Ausbau inkl. Self-Hosting-Bundle. | Online-fähig, lokal ohne Hoster startbar, Low-Ops. |
| **E-11** | KI & Privacy | Alle 3 KI-Modi ab Prototyp + PII-Minimierung + Prompt-Injection-Schutz + HITL-Draft-Gate + Audit-Log. | Büro-Datenschutz ab Tag 1 inkl. Offline-Modus. |
| **E-12** | Leitplanken | JSON-Regel-IR, unverändertes `L0` + Snapshot-Manifeste, Polars-DAG + Shared-Boundary-Sharding, Health-Check + 3D-Preview, 2×2-Matrix, unabhängige Architektur. | Strukturelle Absicherung aller Hauptrisiken. |
| **E-13** | Miro-Abgleich | Interpretation beider `.jpg`-Skizzen bestätigt (3D-Selection → Filtervorschläge, Model-Preview, `L0–L3`, stufengenaues `Refresh gefiltert`). | Alle offenen Whiteboard-Stellen geklärt. |
| **E-14** | Stufe-2-Formate | Markdown- & Contract-Paket unter `docs/architecture/` mit `README.md` (arc42 + Mermaid, `adr/`, `modules/`, `contracts/`), ohne HTML-Viewer. | 100 % Git-diffbar & direkt für Sprints nutzbar. |
| **E-15** | Storage & Valkey | `StoragePort` (Docker-Volume lokal/VPS → Managed EU-S3 im Ausbau); **Valkey (`BSD-3-Clause`)** als einziger Queue-/Cache-Server. | Frei von AGPL/SSPL und ohne Zusatz-Container lokal. |
| **E-16** | Regel-IR & IDS | Regel-IR umfasst Semantik **und** Geometrie; IDS ist rein semantisches Subset (Standard-Facetten in Polars auf `L1/L2`, Rest/Abnahme via In-Memory-`ifctester`). | Sekunden-Updates auf `L1/L2` ohne `ifctester`-Nachbau. |
| **E-17** | Interner MCP | MCP-Server im Prototyp ausschließlich tool-intern für `AI-Wizard` (keine externen MCP-Clients). | Verhindert Umgehung der Projekt-KI-Modi. |
| **E-18** | 5 LBO-Regeln | 5 Regeln in `UC-06` mit Z-Raycast auf `IfcSite`-Gelände + Referenzkoten-Fallback & Transparenz-Katalog. | Exakt in `UC-06` und Hanglagen-tauglich. |
| **E-19** | 2×2-Matrix | Orthogonale Achsen `Single/Multi-User` × `Schnellstart/Governance`. | Entkoppelt Teamgröße von Governance-Strenge. |
| **E-20** | `.docx`-Abgleich | Bundesland, Pflichtparameter, Sammel-Issues + KI-Triage, Zwischen-Snapshots, Status-Identifier, Plausibilität & getrennte Reports im Kern; CAD-Eingabeart & Regel-Zuweisung `Später`. | Lückenlose `.docx`-Abdeckung ohne Ballast. |
| **E-21** | Volle DIN 277 | `BGF, KGF, NRF` nach `Regelfall/Sonderfall` aus modellseitigen `NRF`- & `BGF`-Objekten (AIA-geprüft) + `KGF = BGF − NRF`. | Normexakt ohne Wandquerschnitts-Heuristik. |
| **E-22** | Komplexitäts-Bremsen | (1) Eigene Rust/PyO3-Crates erst **benchmark-getrieben**; (2) MCP **in-process** & IDS-Polars nur für Basis-Facetten; (3) gemeinsame Regel-Liste (`einfach` → `node-basiert` nicht umkehrbar). | Spart 4-Toolchain-Zwang, Netzwerk-Overhead & Graph-Rückbau. |
| **E-23** | DB-Mapping & „Sauberes Arbeiten“ | Mapping-Profile sind dem **Verfasser** zugeordnet und zentral in **PostgreSQL** gespeichert; auch der Wörterbuch-Katalog liegt zentral in der Plattform-DB (online mit bSDD/UCM-Sync, vorinstallierter DB-Basisbestand für Offline-Betrieb). „Arbeiten im Bürostandard“ setzt konsistentes, sauberes Modellieren voraus. | Klärt Online-/DB-Datenhaltung und schützt Mapping vor Ausuferung bei unsauberen Modellen. |
| **E-24** | Zweite Mapping-Validierung | Rein deterministisches, von den Mapping-Regeln unabhängiges Zweitverfahren prüft `L1` auf Geometrie-Signatur-Plausibilität, Wertebereiche/Einheiten, Abdeckung ungemappter Elemente & Zielschema-Kollisionsfreiheit. | Verhindert unbemerkte Fehl-Mappings 100 % deterministisch auch ohne KI. |
| **E-25** | `stable_element_id` bei IFC-Randfällen | Verbindlich: Slot-Prefix (`<slot_id>::...` gegen Datei-Kopien), reguläre `IfcRoot`-`GlobalId` und `virt_`-Hash; doppelte `GlobalId`s in einer Datei (z. B. `cadwork` = Befund, kein Abbruch) & Nicht-`IfcRoot` ohne `GlobalId` (keine STEP-IDs) sind als Anforderung gesetzt — Signatur-Disambiguierung bzw. Owner-Pfad als erster Lösungsansatz für Stufe 2 offen gehalten. | Verhindert Import-Abbrüche in der Praxis ohne vorschnelle Festlegung der Detailalgorithmik vor `ADR-004`. |
| **E-26** | ISO-19650-CDE-Zyklen vs. Modellstatus | Vier aktive CDE-Container-Zustände (`WIP → Shared [Quality Gate] → Published [Koordinator] → Archived [automatisch bei neuer Revision]`), strikt getrennt vom inhaltlichen Modellstatus in der Plancodierung. | Normgerechte Trennung von Container-Workflow und fachlichem Modellreifegrad. |
| **E-27** | Anforderungsmanagement (vgl. BIMQ) | Umfasst Verfasser, Liefertypen, LOIN-Erwartungsmatrix (`Liefertyp × Meilenstein/Use-Case → erwartete Elementarten & Merkmale`, inkl. Fremdelement-Warnung & automatischer Regel-/IDS-Generierung) sowie projektspezifisch erweiterbare Plancodierung (Norm-Minimalblöcke + 15-teilige Praxis-Vorlage). | Schließt die Lücke zwischen AIA-Struktur und ausführbaren Prüfregeln. |
| **E-28** | Anbieterneutrales LLM, OpenCDE-Testserver & Dokumentenschnitt | LLM-Gateway ist anbieterneutral (inkl. Google Gemini / Vertex AI EU, Claude, OpenAI/Azure EU, Mistral EU & vLLM/Ollama). OpenCDE-Referenzserver (`Dataregium`/`Dataspatium`, `AGPL-3.0`) dient ausschließlich als externer lokaler Dev-Testserver (+ eigener kleiner FastAPI-Stub für CI/Online-Demo). `BASELINE.md` & `CONTEXT.md` sind quellenbereinigt; Historie liegt in `BASELINE_PROVENANCE.md`. | Volle Modell-Flexibilität, 0 % AGPL-Infektion im Produkt und schlanke, selbsttragende SSOT für Stufe 2. |
