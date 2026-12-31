# ADR-007: Dual-Mode Container-Deployment & Lizenz-/SBOM-Compliance (inkl. Self-Hosting-Bundle & Externer Dev-Abgrenzung `Dataregium`)

- **Status:** Entschieden (Verbindlich)
- **Datum:** 30.12.2026
- **Betroffene Module:** Gesamtsystem (`M00`–`M12`, speziell `M03`, `M09`, `M10`)

---

## 1. Kontext & Problemstellung
`next-bim-suite` soll kommerziell sowohl als **EU-gehostete Web-Plattform (Cloud-SaaS)** als auch als **optionales Self-Hosting-Bundle** für Büros und Behörden vertrieben werden können. Dies stellt zwei harte Anforderungen:
1. **Betriebliche Einfachheit (Dual-Mode):** Ein einziger, deklarativer Container-Stack ohne Cloud-proprietäre Lock-In-Dienste muss lokal wie auf einem EU-VPS laufen und später nahtlos auf Managed DB / Managed EU-S3 skalieren.
2. **Kompromisslose Lizenz-Reinheit:** Jegliche `GPL`- oder `AGPL`-Abhängigkeit im Produkt (insbesondere `AGPL-3.0` im Netzwerkbetrieb oder bei Bundle-Auslieferung) würde proprietären Vertrieb gefährden. Gleichzeitig nutzt der OpenBIM-Sektor `LGPL`-Kerntechnologien (`IfcOpenShell`, `OCCT`, `ifctester`, `bcf`), und der offizielle buildingSMART-nahe OpenCDE-Referenzserver (`Dataregium` / `Dataspatium`) steht unter `AGPL-3.0`.

## 2. Entscheidung
1. **12-Factor Dual-Mode Docker-Compose-Stack:**
   - 6 klar geschnittene Services (`proxy` Caddy, `api`, `worker-tabular`, `worker-occt`, `postgres`, `valkey`), rein über Umgebungsvariablen konfiguriert und mit 3 Ressourcen-Profilen (`local-16g` für 16-GB-RAM-Mac/Windows zzgl. SSD-Swapfile ohne offenes CAD mit `concurrency=1` & Chunk-Streaming, `vps-24g` für 24 GB / 8 vCPU, `vps-32g` für 32 GB / 8 vCPU) ausgeliefert.
   - Skalierung von Stufe S (Single EU-VPS ~8 vCPU / 24–32 GB RAM oder Self-Hosting-Bundle) auf Stufe L erfolgt ohne Codeänderung durch Umschalten von `StoragePort` auf EU-S3, Managed PostgreSQL und horizontale Replikation von `worker-occt`.
2. **Strikte 3-Klassen-Lizenz-Governance & Automatisierter CI-SBOM-Gate:**
   - **Klasse A – Permissiv (`MIT, Apache-2.0, BSD-2/3-Clause, ISC, PostgreSQL, PSF, Zlib`):** Frei einsetzbar (`FastAPI`, `Pydantic`, `Polars`, `Typst`, `React`, `Three.js`, `React Flow`, `TanStack Table`, `PostgreSQL`, `Valkey`, `Caddy`).
   - **Klasse B – Schwaches Copyleft mit erfüllten Pflichten (`LGPL-2.1 / LGPL-3.0`, `MPL-2.0`):** `IfcOpenShell`, `OCCT`, `ifctester` und `bcf` werden **unmodifiziert** als dynamisch geladene Shared-Libraries/Wheels im isolierten `worker-occt`-Prozess genutzt. Sowohl im Web-UI (`/about/licenses`) als auch im Self-Hosting-Bundle liegen `THIRD_PARTY_NOTICES.md`, vollständige Lizenztexte, Versions-/Quellcode-Bezugsangaben (Source-Offer) und eine dokumentierte Anleitung zum Austausch der dynamischen LGPL-Pakete bei.
   - **Klasse C – Strikt verboten im Produkt (`GPL-*`, `AGPL-*`, `SSPL-*`):** Automatisierter CycloneDX-SBOM- & Lizenz-Check in der CI-Pipeline bricht jeden PR ab, der ein Paket der Klasse C einführt.
3. **Saubere juristische & technische Abgrenzung des OpenCDE-Referenzservers (`Dataregium`, `AGPL-3.0`):**
   - `M10` (`OpenCDE Connector`) wird zu 100 % eigenständig auf Basis der offenen **buildingSMART OpenCDE OpenAPI-Spezifikationen** (Foundation 1.0, Documents 1.0, BCF 2.1/3.0) entwickelt.
   - `Dataregium` wird **weder** als Git-Submodul noch in `docker-compose.yml`, Container-Images, CI-Runnern oder gehosteten Umgebungen mitgeliefert. Entwickler starten es bei Bedarf rein extern in einem separaten lokalen Verzeichnis und testen `M10` ausschließlich über Standard-HTTP.
   - Für automatisierte CI-Tests und gehostete Online-Demos enthält das Repo unter `tests/stubs/opencde_stub/` einen kleinen, komplett selbst geschriebenen FastAPI-Contract-Stub.

## 3. Verworfene Alternativen
| Alternative | Grund der Ablehnung |
|---|---|
| **Kubernetes (K8s / Helm) als Pflicht-Plattform ab Prototyp** | Massiver Betriebs- und Kosten-Overhead für ein 1–3-Personen-Team und eine hohe Hürde für kleinere Planungsbüros beim Self-Hosting-Bundle. |
| **Aufnahme von `Dataregium` (`AGPL-3.0`) in das Produkt-`docker-compose.yml`** | Erzeugt unnötiges Auslieferungs- und Kombinationsrisiko bei gehosteten Demos und Self-Hosting-Bundles; der eigene schmale OpenAPI-Stub für CI + externe Dev-Prüfung gegen `Dataregium` ist zu 100 % lizenzsicher. |
| **Einsatz von `PyMuPDF` (`AGPL-3.0`) oder `MinIO` (`AGPL-3.0`) oder `Redis Stack` (`RSALv2/SSPL`)** | Verstoß gegen das GPL/AGPL/SSPL-Verbot; vollständig ersetzt durch permissive Alternativen (`Typst`/`pypdf` unter `Apache-2.0`/`BSD`, `StoragePort`, `Valkey` unter `BSD-3-Clause`). |

## 4. Konsequenzen
- **Positiv:** Uneingeschränkte kommerzielle Verwertbarkeit als Cloud-SaaS und als On-Premises/Self-Hosting-Bundle; reproduzierbare Ein-Befehl-Installation (`docker compose up`).
- **Trade-off / Absicherung:** Jede neue Python- oder npm-Abhängigkeit muss in Stufe 3 den automatisierten Lizenz-Check in `.github/workflows/pr-check.yml` passieren.
