# ADR-001: Modularer Monolith (`Python/FastAPI + Polars + Typst`) & Prozessisolierte `OCCT`-Worker

- **Status:** Entschieden (Verbindlich)
- **Datum:** 30.12.2026
- **Betroffene Module:** `M00`–`M11`

---

## 1. Kontext & Problemstellung
`next-bim-suite` soll von einem kleinen Team (1–3 Personen) mit minimalem Betriebsaufwand entwickelt und sowohl lokal (`docker compose up`) als auch auf einem einzelnen EU-VPS (~8 vCPU, 24–32 GB RAM) betrieben werden. Gleichzeitig müssen IFC-Dateien bis ~300 MB (~100.000 Elemente) fehlertolerant geparst, tabellarische Semantik-/Mengen-Neuberechnungen (`Refresh gefiltert`) im Sekundenbereich (`p95 < 5 s`) ausgeführt, hochwertige druckbare PDF-Reports generiert und C++-Geometrieoperationen (`IfcOpenShell / OpenCascade OCCT`) ohne Risiko von API-Gesamtabstürzen (Segfaults / OOM bei defekten BReps) isoliert werden.

## 2. Entscheidung
1. **Modularer Backend-Monolith in Python 3.12+ (`FastAPI`, `Pydantic v2`):** Alle 11 Backend-Domänen (`M01`–`M11`) leben in einer gemeinsamen Codebasis mit strikt azyklischen Modulgrenzen (`Mi -> Mj` nur für `i > j`, durch `import-linter` erzwungen).
2. **Vorkompilierte Rust-Engines statt verfrühtem Eigenbau:**
   - **`Polars`** als spaltenorientierte Lazy-/DAG-Engine auf Parquet für Mapping (`M04`), Merkmals-/Mengenanreicherung (`M05` Stufe 1 & 4), Semantik-/LOIN-/Basis-IDS-Prüfung (`M06`) und 2-Schritt-Delta (`M09`).
   - **`Pydantic v2`** (Rust-Kern `pydantic-core`) für Vertrags- und `RuleIR`-Validierung.
   - **`Typst`** (`Apache-2.0`) für schnellen, deterministischen PDF-Satz getrennter Issue- und Mengen-Reports (`M09`).
   - **Eigene Rust/PyO3-Crates werden im Prototyp NICHT vorab gebaut**, sondern erst nach dem Benchmark in `MS-6` (`OPN-01`) punktuell ergänzt, falls ein konkreter Hot-Loop außerhalb von Polars/OCCT nachweislich limitiert.
3. **Zwei getrennte Worker-Pools über `Valkey`:**
   - `worker-tabular`: Python/Polars/Typst/OpenCDE-Hintergrundjobs.
   - `worker-occt`: Prozessisolierte `IfcOpenShell / OCCT / ifctester / bcf`-Worker mit 3 Ressourcen-Profilen (`local-16g` für 16-GB-RAM-Mac/Windows zzgl. SSD-Swapfile ohne offenes CAD: `concurrency=1`, geschossweises Chunk-Streaming, Cgroup `8 GiB` RAM zzgl. bis zu `12 GiB` Swapfile = `memswap_limit 20 GiB` ohne `RLIMIT_AS`; `vps-24g`: `11 GiB`; `vps-32g`: `14 GiB`), Einzel-Bauteil-Timeout (`90 s`), Job-Timeout und Prozess-Recycling (`max_tasks_per_child = 25`).

## 3. Verworfene Alternativen
| Alternative | Grund der Ablehnung |
|---|---|
| **Verteilte Microservices (je Modul eigener HTTP/gRPC-Service + Message-Broker-Mesh)** | Unverhältnismäßiger Deployment-, Netzwerk-, Schema-Sync- und Debugging-Overhead für ein 1–3-Personen-Team ohne Mehrwert auf einem Single-VPS oder Laptop. |
| **In-Process-Ausführung von `IfcOpenShell / OCCT` direkt im `FastAPI`-Webprozess** | Ein einziger C++-Segfault oder 15-GB-Speicherpeak eines fehlerhaften CSG-Solids würde den gesamten Webserver inkl. aller aktiven Nutzersitzungen sofort beenden (`RSK-01`). |
| **Eigener Rust/PyO3-Geometrie- & Regel-Kernel ab Tag 1** | Erzwingt ab Tag 1 eine 4-Sprachen-Build-Matrix (`Python + TypeScript + C++/OCCT + eigenes Rust-Cargo`), verlangsamt die Domänen-Iteration erheblich, obwohl Polars, Pydantic v2, Typst und C++-OCCT bereits native Performance liefern. |
| **Headless Chromium / Puppeteer oder LaTeX für PDF-Reporting** | Headless-Browser benötigen hunderte MB RAM und liefern instabile Seitenumbrüche bei 200-seitigen Raumbüchern; LaTeX-Container sind > 1 GB groß und anfällig für Escaping-Fehler. `Typst` kompiliert hunderte Tabellenseiten deterministisch in Millisekunden. |

## 4. Konsequenzen
- **Positiv:** Schnelle Feature-Entwicklung in einer klaren Python/TS-Toolchain; harte Fehlertoleranz gegen kaputte IFC-Geometrie; nahtloser späterer Schnitt einzelner Worker-Queues auf dedizierte Knoten.
- **Trade-off / Absicherung:** Da Module im selben Prozessraum laufen, muss Disziplin gegen Quer-Imports technisch über `import-linter` und den verpflichtenden `TenantContext` abgesichert werden.
