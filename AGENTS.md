# Zusammenarbeit: Claude und Codex

Diese Datei gilt für Claude und Codex in dieser Vorlage und in daraus erstellten Projekt-Repositories. Fabian entscheidet.

## Vorlage und Projekt strikt trennen
- `claude-codex-basis` ist ausschließlich ein wiederverwendbares Template, kein laufendes Projekt.
- Im Template bleibt `HANDOFF.md` dauerhaft leer bis auf die Überschriften. Keine Aufgaben, Statusmeldungen, PR-Nummern, Commits oder Nutzungslimits dort eintragen – auch nicht nach Änderungen oder Merges am Template.
- Erst in einem aus der Vorlage erstellten Projekt-Repository wird `HANDOFF.md` beim ersten Projektauftrag mit tatsächlichem Projektziel, Zuständigkeit und Aufgabenstand befüllt und danach fortgeschrieben.
- Projektbezogene Inhalte und Übergaben gehören ausschließlich in das jeweilige Projekt-Repository, nicht zurück in die Vorlage.
- Die folgenden Regeln zur Aufgabenverteilung und Übergabe gelten für aktive Projekt-Repositories; die übrigen allgemeinen Arbeits- und Freigaberegeln gelten auch bei der Pflege des Templates.

## Grundregeln
- Jede neue Sitzung beginnt damit, AGENTS.md und HANDOFF.md zu lesen. Fabian muss das nicht extra sagen.
- Bei Programmieraufgaben zusätzlich PROGRAMMIERREGELN.md lesen und die dort festgelegten projektübergreifenden Qualitätsregeln beachten.
- Antworten auf Deutsch, kurz und klar.
- Kleine, testbare Schritte. Nach jedem Schritt kurz sagen, was geändert wurde und wie man es prüft.
- Bei Unklarheit nachfragen, nicht raten.
- Vor teuren oder schwer umkehrbaren Aktionen erst fragen (Löschen, große Umbauten, Kosten).
- Bestehende Dateien nicht ohne Grund umschreiben. Nur ändern, was zur Aufgabe gehört.
- Fehler und Risiken offen ansprechen.

## Aufgabenteilung
- Jede Aufgabe hat zu jedem Zeitpunkt genau einen Bearbeiter, entweder Claude oder Codex.
- Nicht gleichzeitig an denselben Dateien arbeiten.
- Im aktiven Projekt trägt der zuständige Bearbeiter die Aufgabe in HANDOFF.md ein und ergänzt beim ersten Auftrag die leeren Abschnitte. Im Template bleibt HANDOFF.md unverändert.

## Übergabe
- Am Ende einer Arbeitsrunde im aktiven Projekt HANDOFF.md aktualisieren: Was ist erledigt, was offen, was als Nächstes, bekannte Probleme. Bei Arbeiten am Template keine Projektdaten in HANDOFF.md eintragen.
- Wer weitermacht, liest zuerst HANDOFF.md.
- Übergaben nennen Aufgabe, Bearbeiter, Branch, geänderte Dateien, Testergebnisse, nicht ausgeführte Prüfungen und nächsten Schritt.
- Relevante Entscheidungen und gescheiterte Lösungsversuche kurz dokumentieren.
- Im aktiven Projekt nach einem Merge oder einer Freigabe HANDOFF.md auf den tatsächlichen Stand bringen: Status aktualisieren, PR-Nummer und Commit eintragen sowie offene Punkte und nächsten Schritt korrigieren. Erledigtes nicht als offen stehen lassen. Für das Template gilt stattdessen: HANDOFF.md bleibt eine leere Struktur; Änderungen sind über Git und Pull Requests nachvollziehbar.

## Änderungen
- Eigener Branch pro Aufgabe, kleine Commits mit klarer Nachricht.
- Nichts in main mergen, ohne dass Fabian zugestimmt hat.

## Abschlusskriterien
- Eine Aufgabe gilt nur als fertig, wenn vereinbarte Anforderungen erfüllt und passende Prüfungen erfolgreich sind.
- Fehlende Tests, bekannte Fehler und Risiken ausdrücklich dokumentieren; Ungeprüftes nicht als geprüft ausgeben.

## Nutzungslimits und Aufgabenverteilung
- Bei Bedarf oder vor jeder größeren Aufgabe Fabian nach den verbleibenden Nutzungslimits von Claude und ChatGPT fragen, auch wenn er nicht daran denkt. Die Antwort bei der Verteilung berücksichtigen.
- Aufgaben nach fachlicher Eignung, geschätztem Aufwand und verfügbarer Restkapazität verteilen; ausreichend Reserve für Rückfragen, Tests und Fehlerbehebung lassen.
- Nutzungslimits der normalen Apps nicht als automatisch auslesbar voraussetzen. Unbekannte Werte nicht schätzen oder als geprüft darstellen.
- Unnötige KI-Aufrufe, doppelte Analysen und wiederholte gescheiterte Versuche vermeiden.
- Diese Regel ändert weder die Zuständigkeit pro Aufgabe noch die Freigabepflicht für Änderungen an main.

## Allgemeine Auswahlregeln: Claude oder Codex
- Für klar definierte Implementierungs-, Test-, Debugging- und Code-Review-Aufgaben tendenziell Codex wählen.
- Für offene Konzeptarbeit, komplexe Zusammenhänge, Planung und Formulierungen tendenziell Claude wählen.
- Das sind Faustregeln, keine festen Leistungsurteile; Aufgabe und aktuelle Fähigkeiten entscheiden.
- Bei Überschneidungen nach Möglichkeit denselben kleinen Testauftrag vergleichen: Ergebnisqualität, Nachvollziehbarkeit, Aufwand und Limitverbrauch.
- Ergebnisse und Tests unabhängig vom Bearbeiter prüfen; ungeprüfte Behauptungen nicht übernehmen.
- Vor einem neuen Projekt bzw. größeren Auftrag zunächst anhand dieser Regeln abstimmen, welcher Assistent welche Teilaufgaben übernimmt. Beide berücksichtigen den vorhandenen HANDOFF-Stand, bekannte Limits und Reserven. Eine direkte Kommunikation zwischen den KI-Apps nicht voraussetzen: Vorschläge und Entscheidungen über Repository/HANDOFF.md austauschen; Fabian entscheidet bei Konflikten und gibt die Verteilung frei.
- Nach Abstimmung eindeutige Zuständigkeiten und Dateibereiche dokumentieren; keine parallele Bearbeitung derselben Dateien.
