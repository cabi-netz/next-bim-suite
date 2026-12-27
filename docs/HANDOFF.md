# Übergabe & aktueller Stand (HANDOFF)

> Für mich selbst und jede neue Antigravity-Sitzung. **Der neueste Stand steht immer ganz oben.**

---

## 27.12.2026 (Feinschliff): Dokumentation entschlackt & 3 Komplexitäts-Bremsen für Stufe 2 verankert

- **Stand (`fix/docs-entschlackung` / `main`):** PR #2 (Stufe 1 inkl. aller 26 Konsistenz-Review-Korrekturen) ist auf `main` (`d232c18`) gemergt, der lokale Branch `feat/architektur-prototyp` wurde aufgeräumt. Auf `fix/docs-entschlackung` liegt die gestraffte, redundanzfreie Fassung von [BASELINE.md](BASELINE.md) und [CONTEXT.md](CONTEXT.md) *(Live-Release: noch keines, Vor-Prototyp `v0.0.0`)*.
- **Gemacht:**
  - **Redundanzen & tote Verweise bereinigt:** Vierfache In-File-Wiederholungen in [BASELINE.md](BASELINE.md) ohne Informationsverlust von ~64,5 KB auf ~45,3 KB (44,2 KiB) gestrafft (passt jetzt vollständig in ein einzelnes 46-KB-KI-Lesefenster), nicht im Repo auflösbare Sitzungs-Kürzel entfernt und `stable_element_id` an kanonischer Stelle definiert (Kap. 1.2 #5).
  - **[CONTEXT.md](CONTEXT.md) auf kompakten Projektrahmen (~45 Zeilen) fokussiert** mit klarem Verweis auf `BASELINE.md` als Detail-SSOT.
  - **3 verbindliche Komplexitäts-Bremsen als Entscheidung `E-22` ergänzt:** (1) eigene Rust/PyO3-Crates erst benchmark-getrieben bei nachgewiesenem Engpass (zuerst Polars, Pydantic v2, Typst & `ifcopenshell.geom.tree` nutzen), (2) interner MCP-Server als In-Process-Tool-Registry & IDS-Polars-Übersetzung nur für Standard-Facetten (+ In-Memory-`ifctester` für komplexe Facetten/Abnahme), (3) **eine gemeinsame Regel-Übersichtsliste** (Typ `einfach` vs. `node-basiert`) mit **nicht umkehrbarem Wechsel** `einfach → node-basiert` im Eingabeformular (erspart komplexe Graph-Rückübersetzung bei voller Übersichtlichkeit).
- **Geprüft:**
  - Vollständiger Erhalt aller fachlichen Festlegungen (`UC-01`..`UC-25`, `SHA-256`-Quellentabelle, `K-1`..`K-6`, `E-01`..`E-22`, `ADR-001`..`ADR-007`), Dateigröße < 45 KB, Datenschutz-/Secret-Freiheit, relative Links und Markdown-Tabellensyntax automatisiert geprüft.
  - **Noch nicht geprüft:** Noch kein Anwendungscode/Tests unter `src/` und `tests/`; die vorab bestehenden uncommitteten Änderungen an `AGENTS.md` (`v1.2.0`) liegen weiterhin separat im Working Tree.
- **Entschieden:** Entscheidungsprotokoll `E-01` bis `E-22` in [BASELINE.md](BASELINE.md) Kapitel 6.
- **Als Nächstes:** Nach Merge dieses Feinschliff-PRs direkt **Stufe 2 (`/goal`)** starten — Software-Architektur unter `docs/architecture/` allein auf Basis von `docs/BASELINE.md` und `docs/CONTEXT.md` erstellen.

---

## 27.12.2026: Stufe 1 abgeschlossen (PR #2 gemergt in `main` `d232c18`)

- **Stand (`main`):** Vollanalyse aller validen Quellen in `res/`, Experten-Interview, 26-Punkte-Konsistenz-Review und Einarbeitung aller Entscheidungen `E-01` bis `E-21` in `docs/BASELINE.md` und `docs/CONTEXT.md` abgeschlossen und gemergt.

---

## 24.12.2026: Projektstart

- **Stand (`main` / Live):** Grundstruktur angelegt, noch kein Feature gebaut *(Live-Release: noch keines)*.
- **Gemacht:** Standard-Repo-Struktur, `.gitignore`, `pr-check.yml` und `pre-push`-Schutz eingerichtet.
- **Geprüft:** Setup-Grundchecks erledigt. **Noch nicht geprüft:** Erster Feature-Branch-PR.
- **Entschieden:** –
- **Als Nächstes:** Erstes kleines Feature auf einem Branch `feat/...` umsetzen.
