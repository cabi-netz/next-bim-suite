# ADR-006: Leichtgewichtige Authentifizierung (Dual-Mode Web + Lokal) & DSGVO-/PII-/Aufbewahrungskonzept

- **Status:** Entschieden (Verbindlich)
- **Datum:** 30.12.2026
- **Betroffene Module:** `M00`, `M01`, `M07`, `M08`, `M11`

---

## 1. Kontext & Problemstellung
Die Plattform benötigt im Web-Betrieb auf einem EU-VPS eine sichere, mandantenfähige Authentifizierung und rollenbasierte Zugriffskontrolle (4 RBAC-Rollen, Schutz privater `WIP`-Stände im Multi-User-Modus), muss aber ebenso **komplett offline per `docker compose up`** auf einem Laptop starten können — inklusive „5-Sekunden-Einstieg“ ohne Zwang zur Einrichtung eines externen Cloud-Identity-Providers (wie Auth0, Clerk oder eines schweren Keycloak-Clusters). Zudem enthalten reale IFC-Header und BCF-Issues personenbezogene Autoren- und Kontaktdaten (DSGVO).

## 2. Entscheidung
1. **Integrierte, Dual-Mode-fähige Auth-Engine in `M01` hinter `AuthProviderPort`:**
   - Passwortspeicherung lokal in PostgreSQL mittels **`Argon2id`**.
   - Sitzungssteuerung über kurzlebige, kryptografisch signierte Access-Tokens (`15 min`, im Browser als `HttpOnly; Secure; SameSite=Lax`-Cookie + CSRF-Schutz, für API-Clients als `Authorization: Bearer`) plus widerrufbare, rotierende Refresh-Tokens (`7 Tage`) in PostgreSQL.
   - **Lokaler Schnellstart-Schalter (`NBS_LOCAL_QUICKSTART_AUTO_AUTH`):** Nur bei Bindung auf `localhost`/`127.0.0.1` zulässig (auf öffentlichen Hosts beim Start technisch verweigert); meldet im lokalen Einzelplatz-Test automatisch den neutralen Standard-Nutzer (`Max Beispiel`, Mandant `Lokal`) an, durchläuft aber intern exakt denselben `TenantContext`- und PostgreSQL-RLS-Pfad wie der Web-Betrieb.
   - `AuthProviderPort` kapselt die Token-Ausstellung sauber, sodass OIDC/SAML für Konzernkunden in Stufe L ohne Umbau der Fachmodule ergänzt werden kann.
2. **DSGVO-konformes PII- & Löschkonzept:**
   - **Speicherminimierung & Anonymitätsgebot in Dev/Test:** Keine echten Personennamen in Code, Tests, Fixtures oder Logs (`AGENTS.md` §1); strukturiertes Logging filtert Authorization-Header, Cookies und E-Mail-Felder.
   - **Vollständige Projekt-/Mandanten-Löschung & unbegrenzte Bau-Revisionssicherheit während der Projektlaufzeit:** Solange ein Projekt aktiv existiert, unterliegen `Archived`-Stände und eingefrorene `Snapshots` keiner automatischen Löschfrist (Sicherung über mehrjährige Bau- und Gewährleistungszeiten). Erst nach bewusster Projekt-Löschung und 7-tägiger Soft-Delete-Quarantäne (`ASM-09`, sofortiger Admin-Purge möglich) löscht ein transaktionaler Purge-Worker sowohl alle PostgreSQL-Einträge (`CASCADE`) als auch rekursiv das gesamte `StoragePort`-Präfix `tenants/{tenant_id}/projects/{project_id}/` (inkl. unveränderlicher `L0`-Blobs, Parquet-Layer, Meshes und Exporte).
   - **Pseudonymisierter Tombstone bei Nutzer-Löschung (Art. 17 DSGVO):** Entfernt Name und E-Mail des Nutzers endgültig, erhält aber die fachliche Revisions-Integrität eingefrorener `SnapshotManifest`e und `AuditLog`-Einträge über eine anonyme Rollen-Kennung.

## 3. Verworfene Alternativen
| Alternative | Grund der Ablehnung |
|---|---|
| **Externer SaaS-Auth-Dienst (Auth0 / Clerk / Firebase Auth)** | Bricht Offline-Fähigkeit, Self-Hosting-Bundle und EU-Datensouveränität ohne Drittland-Abhängigkeit. |
| **Verpflichtender Keycloak-Container im Standard-Docker-Stack** | Verbraucht allein 1–2 GB zusätzlichen RAM und erhöht die Konfigurationskomplexität für ein 1–3-Personen-Low-Ops-Setup massiv. |
| **Abschalten von RLS / `TenantContext` im lokalen Single-User-Modus** | Erzeugt gefährliche Codepfad-Unterschiede („works locally without RLS, fails on VPS“); ein durchgängiger `TenantContext` hält Lokal- und Web-Modus 100 % identisch. |

## 4. Konsequenzen
- **Positiv:** Sofort lauffähig ohne Drittanbieter, minimaler RAM-Footprint, identischer Sicherheits-Codepfad lokal und auf dem EU-VPS, saubere DSGVO-Löschbarkeit trotz `L0`-Immutability während der Projektlaufzeit.
- **Trade-off / Absicherung:** Passwort-Reset erfolgt im Prototyp (ohne SMTP, da Notifications = In-App-Feed) durch den `system_admin` per Einmal-Reset-Link/CLI-Befehl; SMTP/OIDC folgt im SaaS-Ausbau.
