# ADR-003: LOIN-Erwartungsmatrix, Einheitliche JSON-Regel-IR, Gemeinsame Regel-Liste & IDS-Hybrid

- **Status:** Entschieden (Verbindlich)
- **Datum:** 30.12.2026
- **Betroffene Module:** `M02`, `M04`, `M05`, `M06`, `M09`, `M11`, `M12`

---

## 1. Kontext & Problemstellung
Regeln in `next-bim-suite` entstehen aus sehr unterschiedlichen Quellen: automatisch aus der mehrdimensionalen LOIN-Erwartungsmatrix (analog BIMQ), manuell im Formular-Wizard, visuell im `React Flow` Node-Editor, per KI-Text-to-Rule (`AI-Wizard`), aus System-Vorlagen (DIN 277, LBO) oder per Import (`IDS`, `JSON`, `Excel`). Gleichzeitig bildet der buildingSMART-Standard **IDS (Information Delivery Specification)** konstruktionsbedingt nur ein **rein semantisches Subset** ab, während `next-bim-suite` auch Mapping, 4-Stufen-Anreicherung, 3D-Geometrie (Clash, Z-Raycast, Abstandsflächen, Kontaktflächen) und MVD-Filter benötigt. Zudem scheitern bidirektionale Konvertierungen zwischen freien Node-Graphen und einfachen Formularen in der Praxis regelmäßig an nicht darstellbaren Verzweigungen.

## 2. Entscheidung
1. **Eine kanonische, versionierte JSON-Regel-IR (`contracts/rule-ir.schema.json`):** Sämtliche Regelquellen kompilieren in exakt dieselbe deterministische JSON-Zwischensprache (`RuleIR`), die vor Speicherung gegen JSON-Schema und einen statischen Typ-/Einheiten-Validator geprüft wird.
2. **Automatische Ableitung aus der LOIN-Erwartungsmatrix:** Jede freigegebene Zelle der Matrix (`Liefertyp × Meilenstein/Use-Case -> Pflicht-/Optionale/Fremde Elementarten & Pflichtmerkmale`) erzeugt deterministisch verknüpfte `RuleIR`-Regeln (`source_kind = 'loin_auto'`), inklusive automatischer Warn-/Fehlerregeln gegen fachfremde Elementarten im jeweiligen Liefertyp.
3. **Gemeinsame Regel-Übersichtsliste & Bewusste Einbahnstraße (`simple -> node_based`):**
   - Alle Regeln eines Projekts stehen in **einer gemeinsamen Regel-Liste**, klar gekennzeichnet durch `editor_mode: "simple" | "node_based"` (aktive Verfasser-Mapping-Regeln aus `M04` werden dort schreibgeschützt mit eingeblendet; System-Regelpakete können via `adopt-system` als sofort aktive `'released'`-Projektkopie übernommen werden und wechseln erst bei einer Bearbeitung in `'draft'`).
   - **Eindeutige Ausführungssemantik:** Bei `editor_mode == "simple"` sind `selector` + `operation` führend (`node_graph` entfällt); bei `editor_mode == "node_based"` ist allein `node_graph` (DAG der 12 Core-Nodes) führend, sodass echte Verzweigungen ohne Kastration auf flache Formularfelder ausführbar sind.
   - Im Formular einer `simple`-Regel kann der Nutzer aktiv in den visuellen Node-Editor wechseln; dabei wird der lineare `simple`-AST deterministisch in den äquivalenten `node_graph`-DAG expandiert und `editor_mode = "node_based"` gesetzt.
   - **Dieser Wechsel ist technisch nicht umkehrbar** (durch API-Validierung und PostgreSQL-Trigger abgesichert) — es gibt keine fragile Graph-zu-Formular-Rückübersetzung.
4. **Verpflichtender Live-3D-Preview vor `Release`:** Keine Projekt-Regel kann den Status `released` erreichen, ohne ein kryptografisch signiertes `PreviewReceipt` vorzulegen, dessen `rule_ir_sha256` exakt der aktuellen Regelversion entspricht.
5. **Schlanker IDS-Hybrid (`Polars` + In-Memory-`ifctester`):**
   - Standard-IDS-Facetten laufen für Sekunden-Feedback direkt in `Polars` auf `L1 + L2`.
   - Komplexe IDS-Facetten sowie formale buildingSMART-IDS-Konformitätsläufe nutzen einen **In-Memory-IfcOpenShell-Patcher** (injiziert `L1/L2` im RAM auf eine Kopie von `L0`, ohne den `L0`-Blob anzutasten) + `ifctester`.
   - Beim IDS-Export wird das semantisch darstellbare Subset exportiert; nicht in IDS abbildbare 3D-/Anreicherungsregeln werden im Export-Report transparent aufgelistet.

## 3. Verworfene Alternativen
| Alternative | Grund der Ablehnung |
|---|---|
| **buildingSMART IDS XML als alleiniges internes Regelformat** | IDS kann weder 3D-Geometrie (Clash, Z-Raycast, Grenzabstand) noch Berechnungsformeln (Stufe 1–4 Anreicherung, DIN 277 `KGF = BGF - NRF`) oder Verfasser-Mappings ausdrücken. |
| **Freier Python-/JavaScript-Code (`eval`) als Regelsprache** | Massives Sicherheitsrisiko (Remote Code Execution, besonders in Kombination mit KI-Regelvorschlägen) und Verlust der statischen Prüfbarkeit sowie des garantierten Determinismus. |
| **Bidirektionale Synchronisation `Node-Editor <-> Form-Wizard`** | Beliebige DAG-Verzweigungen lassen sich nicht verlustfrei in ein flaches Formular zurückfalten; führt zu korrupten UI-Zuständen und hoher Wartungskomplexität ohne Fachnutzen. |
| **Getrennte Silos für LOIN-Matrix und Prüfregeln** | Würde doppelte Pflege erzwingen und Widersprüche zwischen AIA-Tabelle und tatsächlichem Prüflauf erzeugen. |

## 4. Konsequenzen
- **Positiv:** Vollständige Sicherheit (kein `eval`), deterministische Ausführung über Polars und OCCT, 100 % IDS-Interoperabilität für Semantik bei gleichzeitiger 3D-Mächtigkeit.
- **Trade-off / Absicherung:** Vor dem Klick auf „In Node-Editor umwandeln“ zeigt das UI einen klaren Bestätigungshinweis (*„Einbahnstraße — optional vorher Duplikat als `einfach`-Regel behalten“*).
