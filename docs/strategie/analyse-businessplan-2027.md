---
datum: 2026-12-05
quelle: "[[Businessplan_2027_KI_Backoffice.pdf]]"
status: Analyse
tags: [businessplan, ki-backoffice, analyse]
---

# Analyse: Businessplan 2027 – KI-Backoffice

## Urteil in einem Satz
Sauber gebauter Plan mit guten Sicherungen (Entscheidungstor, MVP-Grenze, Freigaben), aber **die Marktwahl ist nicht begründet, der Wettbewerb fehlt komplett und der Zeitplan ignoriert deinen Job**. Die Technik ist das kleinste Problem.

## Bewertung nach Abschnitt

| Abschnitt | Note | Kurzurteil |
|---|---|---|
| 01 Strategie | 3 | Service statt Lizenz ist richtig. Favorit Industrie/Großhandel widerspricht deinem Ziel "Handwerk". |
| 02 Markt | 2 | Entscheidungstor ist das Beste am Plan. 20 Gespräche in 2 Wochen sind neben Schicht/Job unrealistisch. |
| 03 Angebot | 3- | Preise ohne Wettbewerbsvergleich. Kundennutzen (910 €/Monat) zu dünn. Vertriebskanal unklar. |
| 04 Technik | 2 | Solide Architektur (IDs, keine stillen Fehler, untrusted input). Für jetzt viel zu früh. |
| 05 Entwicklung | 3 | Claude Code + Codex-Setup ist Werkzeug, kein Geschäft. Bindet Zeit vor dem ersten Kunden. |
| 06 Betrieb | 2 | AVV, TOM, Haftung richtig benannt. Berufshaftpflicht muss vor Pilot, nicht vor "Livebetrieb". |
| 07 Finanzen | 3 | Rechnung stimmt, aber Best Case. Deine Zeit mit 40 €/h, Vertrieb/Onboarding nicht drin. |
| 08 Aktion | 4 | Tag 1 beginnt mit "Repo erstellen". Genau das Muster von KI Lösung. |

## Problem 1: Alle drei Märkte sind schon besetzt

**Industrie/Großhandel – Auftragserfassung (Favorit)**
- Workist (Berlin) macht exakt deinen Datenfluss: Bestellung aus Postfach/PDF/Excel → Prüfung gegen Stammdaten → ERP per Connector/API/EDI. Wirbt mit 150+ Kunden.
- Dazu Esker, Conexiom, Rossum, ORDERFLOW.
- Einzige denkbare Lücke: **kleine Großhändler (ca. 50–300 Bestellungen/Monat)**, für die diese Anbieter zu groß/teuer sind. Ungeprüft – in Gesprächen klären, was die zahlen würden und ob sie Workist kennen.

**Handwerk – Angebotsmanagement**
- Branchensoftware baut KI selbst ein: "Das Programm" (Synatos) erstellt Angebote per Spracheingabe, Sage 50 Handwerk hat KI-Angebote über MCP, dazu Plancraft, Hero, ToolTime.
- Agenturen bieten "Angebot aus Aufmaß" als Dienstleistung an.
- Lücke: nicht die Software, sondern **die Arbeit, die keiner macht** – Angebote nachfassen, Anfragen-Postfach sortieren, Rechnung/Mahnung, Fördermittel-/Dokumentenkram.

**Hausverwaltung – Anfragenmanagement**
- Domus, Immoware24, casavi, Haufe integrieren KI-Posteingang. Spezialisten wie Hausverwalter.ai.
- Am wenigsten zu dir passend (keine Branchenkenntnis, keine Kontakte). Streichen.

**Konsequenz:** Kein Software-Produkt bauen. Die einzige Positionierung, die gegen diese Anbieter funktioniert, ist das, was der Plan auf Seite 1 schon sagt: **fertige Arbeit statt Tool** – für Betriebe, die zu klein für Workist & Co. sind und keine Zeit haben, KI-Funktionen selbst einzurichten. Das muss Kern des Angebots werden, nicht Nebensatz.

## Problem 2: Branche passt nicht zu dir
- Du willst Richtung Handwerk. Der Plan setzt Industrie als Favorit.
- Industrie ist nah an Spritzguss – da willst du raus.
- **Empfehlung:** Handwerk als Favorit. Unfairer Vorteil prüfen: Wen kennst du persönlich (Familie, Bekannte, Gäste, Dienstleister der Fewo – Handwerker, Reinigung, Hausmeister)?

## Problem 3: Zeit
- Jetzt Schicht, ab März 2027 Vertrieb bei Lang Consulting.
- Plan Monat 2–3 (Pilot mit voller Prüfung) fällt genau auf den Jobstart.
- **Vor erstem Kundenkontakt:** Arbeitsvertrag Lang auf Nebentätigkeit/Wettbewerbsverbot prüfen.
- Realistisch: 5–8 Std./Woche. Zeitplan entsprechend ×2 bis ×3 strecken.

## Problem 4: Wirtschaftlichkeit
- Kundennutzen 910 €/Monat setzt 80 % Ersparnis bei 300 Vorgängen voraus. Ein Käufer rechnet Risiko und Umstellung ab → bleibt fast nichts.
- Stärker argumentieren über **Fehlerkosten** (Falschlieferung, vergessene Position) und **Geschwindigkeit** (wer zuerst ein Angebot schickt, gewinnt).
- Handwerk zahlt eher 200–400 €/Monat als 790 €. Bei dem Preis brauchst du für 3.000 €/Monat ca. 10 Kunden – Betreuung von 5 h/Kunde = 50 h/Monat. Neben Vollzeitjob nicht machbar → Automatisierungsquote muss wirklich hoch sein, oder Preis höher.
- Berufshaftpflicht/Vermögensschaden ins Startbudget, vor dem ersten Piloten.

## Problem 5: Vertrieb
- Keine Kaltmails, kaum Telefon → bleibt Empfehlung + Brief. Reicht nicht für 20 Gespräche.
- **Hauptkanal:** Partner, die die Betriebe schon haben – Steuerberater, Handwerkersoftware-Händler, Innungen/Kreishandwerkerschaft, Einkaufsgenossenschaften. Ein Partner = viele Betriebe.
- Persönlich vorbeigehen ist im Handwerk legal und wirksamer als jede Mail.

## Was gut ist und bleiben soll
- Entscheidungstor: kein Bau ohne zahlenden Pilot
- MVP-Grenze (nur Eingang, Extraktion, Prüfung, Freigabe, Export, Log)
- Dokumente als untrusted input, keine stillen Fehler, regelbasiert vor KI
- Klare Freigabegrenzen für Agenten
- Skalierungsfreigabe mit messbaren Zielwerten

## Überarbeitete erste 30 Tage
| Zeit | Aufgabe | Ergebnis |
|---|---|---|
| Woche 1 | Arbeitsvertrag Lang prüfen. Liste aller Handwerker im eigenen Umfeld (Ziel 15). | Go/No-Go Nebentätigkeit, Kontaktliste |
| Woche 2–3 | 10 Gespräche (vor Ort/Telefon mit Bekannten). Fragen aus Plan Schritt 3 + "welche Software nutzt ihr, was nervt trotzdem?" | 3 Prozess-Hypothesen gerankt |
| Woche 3 | Für Top-Prozess: Wer löst das schon, was kostet es? | Lücke bestätigt oder verworfen |
| Woche 4 | Angebot 1 Seite + Demo mit Testdaten (manuell + Claude reicht, kein Repo) | Pilotangebot an die 3 interessiertesten Betriebe |
| Danach | Erst bei Pilotzusage: Repo, AGENTS.md, Architektur Seite 4–5 | – |

## Offene Fragen an mich selbst
- [ ] Erlaubt mein Vertrag mit Lang Consulting eine Nebentätigkeit?
- [ ] Welche 15 Handwerksbetriebe kenne ich persönlich?
- [ ] Welcher Prozess kostet die am meisten Nerven – nicht Zeit?
- [ ] Wie viele Stunden pro Woche habe ich ab März realistisch?

## Quellen
- Workist Order Agent: https://www.workist.com/en/order-entry
- Workist bei Zentis (Computerwoche): https://www.computerwoche.de/article/2823071/zentis-automatisiert-auftragserfassung-mit-ki-hilfe.html
- KI-Angebote in "Das Programm" (heise): https://www.heise.de/solutions/synatos/angebote-in-deiner-handwerkersoftware-von-der-ki-erstellen-lassen/
- Handwerkersoftware-Überblick inkl. Sage 50 Handwerk (OMR): https://omr.com/de/reviews/contenthub/beste-handwerkersoftware
- Hausverwalter.ai: https://www.softguide.de/programm/hausverwalterai
- KI in Hausverwaltungssoftware: https://skill-sprinters.de/blog/branchen/ki-fuer-gebaeudeverwalter/
