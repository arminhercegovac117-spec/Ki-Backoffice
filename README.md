# ki-backoffice

KI-gestütztes Backoffice für kleine SHK- und Elektrobetriebe in Südbaden.

**Leistung:** Netzanmeldung von Wärmepumpen, PV-Anlagen und Wallboxen – der Betrieb schickt Fotos und Datenblätter, wir erledigen den Rest. Später: Vorbereitung der KfW-Förderbestätigungen.

**Status:** Validierung. Kein zahlender Pilot, daher noch kein Produktcode.

## Struktur
| Pfad | Inhalt |
|---|---|
| `AGENTS.md` | Arbeitsregeln für Claude Code und Codex |
| `docs/strategie/` | Businessplan, Analyse, Marktwahl |
| `docs/entscheidungen.md` | Entscheidungslog |
| `.github/ISSUE_TEMPLATE/` | Vorlagen für Recherche, Vertrieb, Entwicklung, Betrieb |

Code-Ordner (`apps/`, `services/`, `tests/`, `infra/`) entstehen erst nach Pilotzusage.

## Ablauf
Issue → Branch → Pull Request (Claude Code) → Review (Codex) → Merge (Armin).
