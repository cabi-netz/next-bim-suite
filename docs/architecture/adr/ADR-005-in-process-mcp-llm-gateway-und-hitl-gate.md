# ADR-005: In-Process-MCP-Registry, Anbieterneutrales LLM-Gateway (3 KI-Modi inkl. Gemini), Prompt-Injection-Schutz & HITL-Draft-Gate

- **Status:** Entschieden (Verbindlich)
- **Datum:** 30.12.2026
- **Betroffene Module:** `M01`, `M02`, `M04`, `M08`, `M11`, `M12`

---

## 1. Kontext & Problemstellung
KI senkt die Einstiegshürde beim Übersetzen von Bauherren-Dokumenten (AIA) in Regeln, beim Vorschlagen neuer Bürostandard-Mappings und bei der Erst-Triage großer Befundmengen erheblich. Gleichzeitig fordern Bauherren, Behörden und Planungsbüros strikten Datenschutz (bis hin zum vollständigen KI-Verbot oder lokalen Air-Gapped-LLMs), 100 % deterministische Prüfergebnisse ohne „Halluzinationen“ im Prüfkern sowie Schutz vor Prompt-Injection über manipulierte IFC-Freitexte und Schutz vor Anbieter-Lock-In.

## 2. Entscheidung
1. **Strikte Entkopplung (`M11` als optionales Blatt-Modul):** Kein einziges Kernmodul (`M01`–`M10`) importiert `M11`. Die KI rechnet niemals selbst Mengen oder Prüfbefunde aus, sondern erzeugt ausschließlich strukturierte Entwürfe (`Drafts`).
2. **In-Process-MCP-Tool-Registry statt externem MCP-Netzwerkserver:** Die Read- und Draft-Tools (`contracts/mcp-tools.schema.json`) sind als reine Python-In-Process-Registry in `M11` gekapselt (0 Netzwerk-Hop, kein exponierter TCP-Port, volle Durchsetzung des `TenantContext` und der Projekt-Policy; externe MCP-Clients bleiben im Prototyp komplett deaktiviert).
3. **Anbieterneutrales LLM-Gateway für alle 3 Projekt-KI-Modi (2-stufige Governance):** Der `system_admin` legt mandantenweit fest, welche KI-Modi rechtlich zulässig sind (`tenants.allowed_ai_policy_modes`); der `project_coordinator` wählt innerhalb dieses Rahmens den Modus je Projekt (Default: `no_ai`, `ASM-11`):
   - **Modus 1 (`no_ai`):** Technischer Kill-Switch (`NullLlmTransport`, 0 ausgehende Calls, externe MCP-Freigabe dauerhaft gesperrt); alle deterministischen Editoren, der statische `RuleIR`-Validator und der Mapping-Zweitvalidator arbeiten uneingeschränkt mit dem vorinstallierten DB-Wörterbuch.
   - **Modus 2 (`eu_cloud_avv`):** Einheitlicher Adapter (`LlmProviderPort` mit nativen Structured-JSON-Outputs) für EU-gehostete Modelle mit AVV — namentlich **Google Gemini (Vertex AI EU)**, **Anthropic Claude (EU/Vertex EU)**, **OpenAI / Azure OpenAI EU** und **Mistral EU**.
   - **Modus 3 (`local_llm`):** Derselbe `LlmProviderPort` gegen selbst gehostete Open-Weights-Modelle via **vLLM / Ollama** (OpenAI-kompatible JSON-Schema-Grammar auf dediziertem GPU-Host).
4. **Dreifache Sicherheits-Schranke (PII-Guard + Injection-Sanitizer + HITL-Draft-Gate):**
   - `PiiRedactor` entfernt vor jedem Aufruf IFC-Header-Personen/Organisationen, E-Mails, Telefonnummern und Freitext-Namen und erlaubt nur minimierte Schema-/Attribut-Auszüge (niemals Voll-IFCs oder Rohgeometrie).
   - Alle Modell-/Dokument-Strings werden als `<untrusted_bim_data>` gekapselt; freie autonome Tool-Schleifen sind deaktiviert; Antworten müssen gegen strikte Pydantic-v2-/JSON-Schemas validieren.
   - Die 4 Schreib-/Beratungs-Tools (`propose_rule_draft`, `propose_author_mapping_draft`, `propose_issue_triage_draft` sowie `propose_rule_plausibility_review` für den beratenden KI-Regel-Plausibilitätscheck ohne Schreibrecht auf `rule_ir`) legen technisch ausschließlich Datensätze mit `status = 'draft'`, `confidence_pct` (`0..100`) und Begründung an. Vor Aktivierung sind menschliche Freigabe und bei Regeln (sowie bei Mapping-Profilen, sobald ein Modell vorliegt) zwingend der **Live-3D-Preview** (`PreviewReceipt`) erforderlich; jeder Vorgang wird im `AuditLog` protokolliert.

## 3. Verworfene Alternativen
| Alternative | Grund der Ablehnung |
|---|---|
| **Fest verdrahtetes SDK nur eines einzelnen Cloud-LLM-Anbieters** | Erzeugt Vendor-Lock-In, verhindert den Wechsel zwischen Gemini, Claude, OpenAI, Mistral und lokalem vLLM/Ollama und blockiert Self-Hosting-Kunden. |
| **Separater MCP-HTTP/SSE-Microservice im Prototyp** | Erhöht Angriffsfläche (Auth-/Token-Delegation, offene Ports, Policy-Bypass-Risiko) ohne Mehrwert, solange externe MCP-Clients im Prototyp `AUS` sind. |
| **Direkte LLM-Auswertung von Prüfregeln („LLM bewertet das IFC-Modell“)** | Verletzt den 100-%-Determinismus-Vertrag fundamental, skaliert nicht auf 100.000 Bauteile und wäre im Modus `no_ai` unbrauchbar. |
| **Automatisches Aktivieren von KI-Mappings ab hoher Konfidenz (z. B. `> 95 %`)** | Selbst ein einzelnes fehlaktiviertes Mapping verletzt die Reproduzierbarkeit; jede Profil-Version erfordert explizite menschliche Freigabe. |

## 4. Konsequenzen
- **Positiv:** Volle Modell-Wahlfreiheit (inkl. Gemini & lokalem vLLM), rechtssichere Erfüllung strenger Bauherren-/Behördenvorgaben, deterministischer Kern bleibt 100 % KI-frei.
- **Trade-off / Absicherung:** Da lokale kleinere Modelle (Modus 3) bei komplexen `RuleIR`-Schemata häufiger Syntaxfehler machen als große Cloud-Modelle, führt `M11` maximal `1` deterministischen Schema-Repair-Retry mit den Fehlermeldungen des statischen `RuleIR`-Validators durch und weist ungültige Entwürfe sonst sauber ab.
