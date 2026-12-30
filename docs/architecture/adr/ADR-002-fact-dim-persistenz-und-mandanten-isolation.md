# ADR-002: FACT/DIM-Persistenz (`StoragePort`, PostgreSQL+RLS, Parquet, Valkey), LOIN-/Wörterbuch-DB & Mandanten-Isolation

- **Status:** Entschieden (Verbindlich)
- **Datum:** 30.12.2026
- **Betroffene Module:** `M00`, `M01`, `M02`, `M03`, `M04`, `M07`, `M09`

---

## 1. Kontext & Problemstellung
BIM-Modelle mit 100.000+ Elementen und Millionen Einzelmerkmalen (`L0`–`L3`) erzeugen bei naiver Speicherung in relationalen EAV-Tabellen (`entity_attribute_value`) massive Join-Latenzen, Index-Bloat und langsame Snapshot-Vergleiche. Umgekehrt benötigen Governance-Daten (Mandanten, 2×2-Projektprofile, Verfasser-Mapping-Profile, LOIN-Erwartungsmatrix, zentraler Wörterbuchkatalog, CDE-Container-Zustände, Issues, Audit-Log) strikte ACID-Transaktionen und Mandanten-Isolation. Zusätzlich verbietet die Lizenz-Policy `AGPL-3.0`-Object-Stores (wie aktuelles MinIO) und `SSPL`-Caches (wie neuere Redis-Versionen).

## 2. Entscheidung
1. **Strikte `FACT / DIM`-Aufgabenteilung:**
   - **`DIM / AUX` in `PostgreSQL 16+`:** Speichert alle transaktionalen Stammdaten inklusive der **verfasserzugeordneten Mapping-Profile**, der **LOIN-Erwartungsmatrix** und des **zentralen Wörterbuch-/Merkmalskatalogs** (online synchronisierbar mit buildingSMART bSDD/UCM + vorinstallierter DB-Basisbestand für 100 % Offline-Fähigkeit).
   - **`FACT` in `Parquet` (`zstd`, sortiert nach `stable_element_id`) + `Polars`:** Speichert die unveränderlichen analytischen Modellschichten `L0 Raw`, `L0n` (je `revision_id`) sowie `L1 Mapped`, `L2 Enriched`, `L3 Validated` (je `pipeline_run_id`).
   - **`RAW / BLOB` hinter einem abstrakten `StoragePort` (`M00`):** Speichert Original-IFCs (`SHA-256`), glTF-Server-Meshes, OCCT-BVH-Caches und Exporte — im Prototyp/Single-VPS auf einem **Docker-Dateisystem-Volume (`LocalVolumeStorageAdapter`)**, im Cloud-Ausbau per reiner Konfiguration auf **Managed EU-S3 (`S3CompatibleStorageAdapter`)**.
   - **Queue & Cache in `Valkey 8` (`BSD-3-Clause`):** Ersetzt Redis lizenzsauber für Prioritäts-Queues und SSE-PubSub.
2. **Durchgängige Mandanten-Isolation über alle Speicher:**
   - PostgreSQL erzwingt `ENABLE + FORCE ROW LEVEL SECURITY` auf `tenant_id = current_setting('app.current_tenant_id')::uuid`.
   - `StoragePort` akzeptiert keinen Aufruf ohne `TenantContext`, verbietet Client-Pfade und erzwingt physisch das Präfix `tenants/{tenant_id}/projects/{project_id}/...` (im EU-S3-Ausbau zusätzlich abgesichert über Prefix-IAM-Policies).

## 3. Verworfene Alternativen
| Alternative | Grund der Ablehnung |
|---|---|
| **Alle IFC-Elemente & Psets als EAV-/JSONB-Zeilen in PostgreSQL** | Bei 100k Elementen × 30 Properties = 3 Mio. Zeilen pro Revision und Layer explodieren DB-Größe und Snapshot-/Delta-Abfragen; Parquet + Polars ist für spaltenweise Scans und Joins um Größenordnungen schneller und speichersparender. |
| **MinIO als lokaler S3-Container im Produkt-Stack** | MinIO steht unter `AGPL-3.0` und verstößt direkt gegen das verbindliche GPL/AGPL-Verbot (`BASELINE.md` §1.3). Ein schmaler `StoragePort` auf Docker-Volume (lokal/VPS) → Managed EU-S3 (Ausbau) ist lizenzfrei und wartungsärmer. |
| **Wörterbücher & Mapping-Profile nur als lose JSON-Dateien im Dateisystem** | Verhindert mandantenweite Wiederverwendung über Projekte hinweg, transaktionale Versionierung, RLS-Schutz und strukturierten bSDD/UCM-Online-Sync. |
| **Neo4j / dedizierte Graph-DB für IFC-Beziehungen** | Zusätzliche Datenbank-Infrastruktur (RAM, Backup, Lizenzfragen bei Enterprise); die ~8 benötigten IFC-Beziehungstypen lassen sich flach in `relationships_l0.parquet` und OCCT-BVH hochperformant auswerten. |

## 4. Konsequenzen
- **Positiv:** Millisekunden- bis Sekunden-Scans auf 100k Elementen ohne DB-Bloat; Zero-Copy-Wiederverwendung unveränderter Layer bei `Refresh gefiltert` und Snapshots; 100 % permissive Infrastruktur-Lizenzen.
- **Trade-off / Absicherung:** Da PostgreSQL und `StoragePort` zwei getrennte Speicher sind, schreibt jeder Upload/Pipeline-Run zuerst atomar die Dateien im `StoragePort` und schaltet erst danach den Status in PostgreSQL sichtbar (Vermeidung verwaister DB-Referenzen; Cleanup-Job räumt abgebrochene Temp-Dateien auf).
