# Modul-Blueprint `M12`: Web-Frontend & Split-Screen Workspace (`TypeScript + React`)

## 1. Steckbrief & Prototyp-Scope
- **Modul-ID & Paketpfad:** `M12` · `src/frontend/`
- **Empfohlener Feature-Branch (Stufe 3):** `feat/m12-frontend-workspace` (Meilensteine `MS-4` & `MS-5`)
- **Prototyp-Einstufung:**
  - `Prototyp-Kern (voll)`:
    1. **5-Sekunden-Einstieg:** Startseite (`<= 50 Wörter`, `<= 5 s` Loop-Animation/Video, zentrales `.ifc`/`.ifczip`-Dropzone-Feld → Plancodierungs-Erkennung / Pflicht-Korrektur-Dialog in `Governance` → direkter Sprung in den Workspace).
    2. **`3D-Visual` (`Three.js` auf Server-Meshes):** Streaming der gechunkten `.glb`-Server-Meshes (`L0` + virtuelle `L2`-Meshes als **Single Geometry Truth**), Perspektiv-/Orthogonal-Kamera, Geschoss-Grundrisse, interaktive Schnittebenen per Flächen-Klick, Modellbaum, Röntgen-Modus (X-Ray), Punkt-zu-Punkt-Messlinien sowie **Regel-Pop-up beim Klick auf virtuelle `::virt::`-Elemente**.
    3. **`Matrix-Table` (`TanStack Table` im Power-BI-Split-Screen):** Bidirektionale Kopplung Tabelle ↔ 3D-Viewer (`contributing_stable_ids` selektieren/isolieren/färben Bauteile in Echtzeit) für Mengen (`UC-02`), Fenster-/Tür-/Ausstattungslisten, volle DIN 277 `R/S` (`UC-05`) und LOIN-Erwartungsmatrix.
    4. **`Form-Editor multidim` & Gemeinsame Regel-Übersichtsliste:** Eine gemeinsame Liste aller Projektregeln (Badge `einfach` vs. `node-basiert` + schreibgeschützte Einblendung aktiver Verfasser-Mapping-Regeln + 1-Klick-Übernahme vorgeschlagener System-Regelpakete), 3D-Selektion → Filtervorschlag, bewusster **Einbahnstraßen-Button `In Node-Editor umwandeln`** (mit Bestätigungs-Dialog), statischer (+ optionaler KI-)Plausibilitätscheck & verpflichtender **Live-3D-Preview-Button** vor `Release`.
    5. **`Issue-Management UI`, `AI-Wizard`, `Projekt-/Admin-Setup` (2×2-Profil, 2-stufiger KI-Modus, LBO-Parameter, Mandanten-Settings), CDE-Container-Board (`WIP/Shared/Published/Archived` getrennt vom inhaltlichen Modellstatus), Klassifizierungs-/Zweitvalidierungs-View (inkl. deterministischer `no_ai`-Mapping-Vorschläge & Mapping-3D-Preview) & 2-Schritt-Delta-View (`Delta_CAD` vs. `Delta_Regel`).**
  - `Prototyp-Kern (Beispiel-Szenario)`: **`Node-Editor` (`React Flow`, `MIT`)** mit den **12 deterministischen Core-Nodes** (`ASM-07`) für `node-basiert`-Regeln in derselben Regel-Liste.
  - `Klick-Dummy / Stub-Mock`: Die **4 klar als Vorschau/Prototyp-Mock gekennzeichneten UI-Elemente**: (1) GAEB/AVA-LV-Zuordnungs-Dialog, (2) „In CAD selektieren“-Button am Issue (zeigt simulierte `GlobalId`/Kamera-Payload), (3) Migrations-Wizard / `.cset`-Tab, (4) In-App-Notification-Glocke/Feed.
- **Erlaubte DAG-Abhängigkeiten:** Konsumiert ausschließlich die REST-/SSE-Endpunkte aus [openapi.yaml](../contracts/openapi.yaml) (`M01`–`M11`) sowie die JSON-Schemata (`rule-ir.schema.json`).
- **Explizite Nicht-Ziele:** Keinerlei clientseitiger IFC-Parser/Geometrie-Kernel (`kein web-ifc`), kein `iFrame`-Embedding (`Später`).

---

## 2. Öffentliche Verträge & Typ-Generierung (Contracts-First)
- Alle API-DTOs werden automatisiert per `openapi-typescript` aus `docs/architecture/contracts/openapi.yaml` nach `src/frontend/src/api/generated-schema.d.ts` generiert (Manuelles Duplizieren abweichender Feldnamen ist verboten!).
- SSE-Client konsumiert `/revisions/{id}/runs/{run_id}/events` und lädt fertiggestellte Geschoss-/Ergebnisgruppen progressiv nach (*kleinste Gruppe zuerst*).

---

## 3. Interne Komponenten & Paketstruktur
```text
src/frontend/src/
├── api/                        # openapi-typescript Client, SSE-Hook & ProblemDetails-Toast-Handler
├── store/                      # Leichtgewichtiger Cross-Selection-Store (selectedStableElementIds, activeSlicePlane, activeRevisionIds)
├── features/
│   ├── quickstart/             # 5-Sek.-Landingpage (<= 50 Wörter) + Upload-Dropzone (inkl. WIP-Snapshot-Checkbox) + Governance-Plancodierungs-Modal
│   ├── project_admin_setup/    # Projekt- & Mandanten-Setup (2x2-Matrix, 2-stufiger KI-Modus, Bundesland/adopt-system, LBO-Parameter, Settings)
│   ├── viewer3d/               # Three.js Canvas, glTF-Chunk-Streamer, BatchId->stable_element_id Picker, Schnittebenen, X-Ray, Messlinie, Virt-Regel-Popup
│   ├── split_matrix/           # TanStack Table (Virtual Scrolling fuer 100k Zeilen), DIN-277-Matrix, Fenster-/Türlisten, 3D-Sync
│   ├── requirements_loin/      # Verfasser, Liefertypen, 15er-Plancodierungs-Konfigurator, LOIN-Erwartungsmatrix
│   ├── rules_unified/          # Gemeinsame Regel-Liste (inkl. Read-Only-Mapping-Sicht) + Form-Editor ('simple') + Einbahnstraße + Live-3D-Preview-Bar
│   ├── node_editor/            # React Flow Canvas mit exakt 12 deterministischen Core-Nodes -> RuleIR.node_graph (allein führend bei 'node_based')
│   ├── mapping_review/         # Verfasser-Mapping-Editor (inkl. deterministischer Vorschläge fuer 'no_ai' & Preview) + 4-fach-Zweitvalidierungs-Report
│   ├── cde_snapshots_delta/    # ISO-19650-Board (WIP/Shared/Published/Archived + content_status_code Badge), Quality-Gate-Dialog & 2-Schritt-Delta-Split
│   ├── issues_bcf/             # Sammel-Issue-Bundler (N->1), 4-Stufen-Workflow (inkl. 3. Instanz) & BCF-I/O
│   ├── ai_wizard/              # Slide-over Panel (nur sichtbar bei ai_policy_mode != 'no_ai'!) fuer alle 4 KI-Workflows inkl. Regel-Plausibilitätscheck
│   └── stub_mocks/             # Klar mit 'Prototyp-Vorschau'-Badge versehene 4 Klick-Dummies (GAEB, CAD-Select, .cset-Tab, Notification-Feed)
└── App.tsx
```

---

## 4. State-Hoheit & Performance-Architektur im Browser
- **100k-Elemente-Budget im Browser:**
  - `TanStack Table` nutzt Zeilen-Virtualisierung (`@tanstack/react-virtual`), sodass Tabellen mit 100.000 Bauteilen flüssig mit 60 FPS scrollen.
  - `Three.js` hält pro geladenem `.glb`-Chunk gebündelte BufferGeometries mit `batch_id`-Vertex-Attribut und einem Custom-Highlight/Visibility-ShaderUniformBuffer (statt 100.000 einzelner `THREE.Mesh`-Szenenknoten). Damit erfolgt das Hervorheben, Isolieren oder Röntgen-Schalten von 20.000 gefilterten Bauteilen per GPU-Buffer-Update in `< 16 ms`!
- **Kein Persistieren fachlicher Wahrheit im `localStorage`:** Alle fachlichen Zustände liegen auf dem Server; im Browser-URL-State liegen nur View-Filter, aktives Projekt und selektierte Revisionen (teilbare Deep-Links).

---

## 5. UX-Invarianten & Edge-Cases
- **Sichtbare Trennung von CDE-Zustand und inhaltlichem Status:** Jede Modellkarte zeigt zwei getrennte Badges: z. B. `[CDE: WIP]` (Container-Phase) neben `[Inhalt: E – Entwurf]` (`content_status_code`).
- **Kontextabhängige Snapshot-Option beim Neu-Upload in `WIP`:** Im Upload-Dialog wird die Checkbox *„Vorherigen WIP-Stand als Zwischen-Snapshot sichern“* (`save_previous_wip_as_snapshot`) angezeigt. Sie ist **nur aktivierbar**, wenn der Ziel-Slot aktuell einen ungeteilten `WIP`-Stand besitzt (`slot.has_active_wip_revision === true`); andernfalls (Erst-Upload oder letzter Stand bereits `Shared`/`Published`) ist die Option **ausgegraut (`disabled`)**.
- **Einbahnstraßen-Schutz im UI:** Klickt der Nutzer in einer `einfach`-Regel auf *„Zu Node-Editor wechseln“*, erklärt ein Modal unmissverständlich, dass der Wechsel nicht rückgängig gemacht werden kann, und bietet eine Checkbox *„Vorher Kopie als `einfach`-Regel behalten“* an.
- **`Release`-Button-Sperre ohne frisches `PreviewReceipt`:** Der Button *„Regel freigeben“* ist im UI deaktiviert, solange kein `PreviewReceipt` mit `receipt.rule_ir_sha256 === currentDraftSha256` vorliegt.
- **Ausblendung im Modus `1. Ohne KI`:** Steht `project.ai_policy_mode === 'no_ai'`, werden alle `AI-Wizard`-Buttons im gesamten Workspace ausgeblendet (kein toter Button, der erst beim Klick fehlschlägt).
- **Transparenz-Katalog-Anzeige (`UC-06`):** Jeder LBO-/B-Plan-Befund blendet direkt im Befund-Detail den aufklappbaren Kasten *„Automatisierter Prüfumfang & juristische Abgrenzung“* ein.

---

## 6. Mock-Strategie für isolierte Parallelentwicklung
- Nutzt **`MSW` (Mock Service Worker)**, gespeist mit Contract-konformen Beispiel-Responses aus `contracts/openapi.yaml` sowie einem Mini-`.glb`-Testchunk (`tests/fixtures/frontend_sample_chunk.glb`), sodass das gesamte Frontend komplett unabhängig vom laufenden Python-Backend entwickelt und in Vitest/Playwright getestet werden kann.

---

## 7. Konkrete Test- & Abnahmekriterien (DoD)
- [ ] **5-Sekunden-Einstiegs-Test:** Landingpage hat nachweislich `<= 50` Wörter Erklärungstext und führt per Drag-and-Drop einer `.ifc`-Datei ohne Zwangs-Konfigurationsformular direkt in die `WIP`-3D-Split-Screen-Ansicht.
- [ ] **Bidirektionaler Split-Screen-Sync-Test:** Klick auf Zeile `NUF 1 – R` in der DIN-277-Tabelle isoliert/färbt exakt deren `contributing_stable_ids` im 3D-Canvas; Klick auf ein `::virt::`-Element im 3D-Canvas öffnet das Regel-Pop-up mit Eltern-Bauteil und erzeugender Regel.
- [ ] **Gemeinsame Regel-Liste & Einbahnstraßen-Test:** `simple`- und `node_based`-Regeln erscheinen in derselben Tabelle; nach Wechsel auf `node_based` öffnet die Regel dauerhaft im `React Flow`-Editor mit den 12 Core-Nodes; `Release` ist erst nach erfolgreichem Live-3D-Preview aktivierbar.
- [ ] **KI-Modus-1-UI-Test & Klick-Dummy-Kennzeichnung:** Bei `ai_policy_mode = 'no_ai'` existiert kein `AI-Wizard`-Trigger im DOM; alle 4 Klick-Dummies zeigen ihr explizites Vorschau-/Mock-Badge.
