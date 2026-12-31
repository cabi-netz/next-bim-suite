# ADR-004: Single Geometry Truth, Finaler `stable_element_id`-Algorithmus, Unabhängige Mapping-Zweitvalidierung & 2-Schritt-Delta

- **Status:** Entschieden (Verbindlich)
- **Datum:** 30.12.2026
- **Betroffene Module:** `M03`, `M04`, `M05`, `M06`, `M07`, `M09`, `M12`

---

## 1. Kontext & Problemstellung
Vier klassische Fehlerquellen untergraben in bestehenden BIM-Werkzeugen das Vertrauen der Planer:
1. **Geometrie-Divergenz:** Nutzt der Browser einen anderen IFC-Geometrie-Kernel (z. B. `web-ifc`) als das Prüf-Backend (`OCCT`), weichen Öffnungsabzüge und Koordinaten zwischen 3D-Ansicht und Prüfbefund voneinander ab.
2. **Reale IFC-ID-Defekte:** IFC-`GlobalId`s sind nur dateiweit definiert (kollidieren bei kopierten CAD-Vorlagen über Gewerke hinweg), kommen in fehlerhaften Exporten einzelner Werkzeuge (z. B. im Holzbau/`cadwork`) sogar innerhalb derselben Datei mehrfach vor, und Nicht-`IfcRoot`-Entitäten besitzen gar keine `GlobalId` (während STEP-Zeilennummern `#123` bei jedem Speichern wechseln).
3. **Blinde Mapping-Fehler:** Ein Tippfehler oder falsch zugeordneter Büro-Layer im Mapping kann horizontale Decken zu Wänden oder `mm` zu `m` machen, ohne dass die Mapping-Engine selbst ihren eigenen Fehler bemerkt.
4. **Vermischte Revisions-Deltas:** Ändern sich zwischen zwei Projektständen sowohl das CAD-Modell als auch Plattform-Regeln, bleibt unklar, wer eine Mengen- oder Befundänderung verursacht hat.

## 2. Entscheidung
1. **Single Geometry Truth (Server-OCCT-Meshes):** Ausschließlich die isolierten `IfcOpenShell / OCCT`-Worker erzeugen BReps, BVH-Bäume, abgeleitete Volumina/Flächen und die gechunkten `glTF 2.0` (`.glb`) Viewer-Meshes (lokaler Projekt-Ursprung gegen `Float32`-Jitter, `batch_id -> stable_element_id`). `Three.js` im Frontend rendert exakt diese Server-Meshes (inkl. virtueller `L2`-Meshes).
2. **Finaler, STEP-zeilenunabhängiger `stable_element_id`-Algorithmus:**
   - *Container-Scoping (immer):* Präfix `<slot_id>::...` des logischen Modell-Container-Slots.
   - *Eindeutiges `IfcRoot`:* `<slot_id>::ifc::<GlobalId>`.
   - *Doppelte `GlobalId` in derselben Datei (Health-Befund `DUPLICATE_GLOBAL_ID` bzw. `EXACT_GEOMETRY_CLONE`, **kein Import-Abbruch!**):* `<slot_id>::ifcdup::<GlobalId>::<sig_hash12>` (mit `sig_hash12 = sha256(ifc_class | spatial_parent | name | object_type | tag | l0n_bbox_or_NO_GEOM)[:12]`; bei 100 % identischem Klon am selben mm-Ort zusätzlich `#1`, `#2` nach kanonisch sortiertem `properties_l0`-Hash). Da keinerlei STEP-Zeilennummer eingeht, bleibt die ID selbst bei umsortiertem Re-Export stabil.
   - *Nicht-`IfcRoot` ohne `GlobalId`:* Besitzpfad relativ zum Eltern-`IfcRoot` (`<parent_stable_id>::sub::<IfcClass>::<canonical_path_key>`) bzw. für geteilte Ressourcen `<slot_id>::res::<IfcClass>::<sha256(natural_key)[:16]>` — **niemals `#123`**.
   - *Virtuelles `L2`-Element:* `<slot_id>::virt::<sha256(parent_stable_id + "\x1f" + rule_id + "\x1f" + rule_version + "\x1f" + sub_key)>`.
3. **Deterministischer `MappingSuggester` + Unabhängiger 4-fach-Zweitvalidator für das Mapping (`M04`):** Erzeugt auch im Modus `1. Ohne KI` regelbasierte Mapping-Vorschläge aus IFC-Standardklassen/-Psets und Wörterbuch-Begriffen und prüft `L1` ohne Rückgriff auf die Mapping-Regellogik gegen `L0n` und `DataDictionaries` auf (1) `GEOM_SIGNATURE` (OBB-Proportionen, Vertikalität, Manifold), (2) `VALUE_UNIT_RANGE` (Einheiten, Wertebereiche, Geometrie-Quercheck), (3) `COVERAGE_GAP` (ungemappte Cluster) und (4) `TARGET_COLLISION` (widersprüchliche Mehrfachzuweisung).
4. **Ursachengenaues 2-Schritt-Delta (`M09`):** Berechnet zwischen Snapshot A `(Models_A, Governance_A)` und Snapshot B `(Models_B, Governance_B)` über den synthetischen Zwischenlauf $S_{B,A} = (\text{Models}_B, \text{Governance}_A)$ getrennt $\Delta_{\text{CAD}} = S_{B,A} - S_A$ (eigene + `Shared`-Referenzmodell-Änderungen) und $\Delta_{\text{Regel}} = S_B - S_{B,A}$ (reine Mapping-/Regel-/Toleranzänderung; Match über `stable_element_id`, bei Engine-Wechsel mit `engine_digest_changed`-Hinweis, bei `GLOBAL_ID_CHURN_DETECTED` optionaler `heuristic_geometry_fingerprint`-Fallback).

## 3. Verworfene Alternativen
| Alternative | Grund der Ablehnung |
|---|---|
| **Clientseitiges IFC-Parsing im Browser via `web-ifc` + Server-OCCT parallel** | Doppelte Ladezeit großer IFCs im Browser-RAM (300-MB-Tab-Crash auf 16-GB-Laptops) und unvermeidliche Geometrie-Abweichungen zwischen `web-ifc` und `OCCT`. |
| **Harter Import-Abbruch bei doppelter `GlobalId` oder Nutzung von `#STEP_ID`** | Import-Abbruch sperrt reale Holzbau-/Bestandsmodelle aus (Verstoß gegen `BASELINE.md` §1.2.5); `#STEP_ID` bricht jede Nachvollziehbarkeit beim nächsten Speichern im CAD. |
| **KI-basierte Plausibilitätsprüfung als einziger Mapping-Check** | Nicht deterministisch und im Modus `1. Ohne KI` nicht verfügbar; der 4-fach-Zweitvalidator funktioniert zu 100 % deterministisch und offline. |
| **Direkter 1-Schritt-Diff `Snapshot B minus Snapshot A`** | Vermischt CAD-Planungsänderungen untrennbar mit Regel-/Mapping-Updates und führt in Projektbesprechungen zu falschen Schuldzuweisungen. |

## 4. Konsequenzen
- **Positiv:** Pixel- und millimetergenaue Übereinstimmung zwischen 3D-Viewer, Mengen und Prüfbefunden; hohe Robustheit gegenüber fehlerhaften Praxis-IFCs; revisionssichere Ursachenanalyse.
- **Trade-off / Absicherung:** Server-Meshes belegen zusätzlichen Blob-Speicher (~15–30 % der Roh-IFC-Größe als komprimierte `.glb`-Chunks), was auf Volume/S3 kostengünstig ist und den Browser drastisch entlastet.
