# Programmierregeln

Projektübergreifende Qualitätsleitlinien für Claude, Codex und andere Mitwirkende. Vorschlag zur Freigabe durch Fabian; bis dahin nicht verbindlich. Projektspezifische Konventionen ergänzen diese Regeln.

## Verständlichkeit und Benennung
- Aussagekräftige, konsistente Namen verwenden; kryptische Abkürzungen vermeiden.
- Code so schreiben, dass seine Absicht verständlich ist. Kommentare erklären vor allem Gründe und nicht offensichtliche Entscheidungen.

## Einfachheit und Struktur
- Die einfachste ausreichend robuste Lösung bevorzugen (KISS); keine Funktionen oder Architektur auf Vorrat entwickeln (YAGNI).
- Funktionen und Module nach klaren Verantwortlichkeiten aufteilen, ohne künstlich zu zerstückeln; Abhängigkeiten möglichst gering halten.
- Wiederholte Logik bei erkennbarem Nutzen zusammenfassen (DRY), aber keine voreiligen oder schwer verständlichen Abstraktionen erzwingen.
- Parameterlisten übersichtlich halten; bei Bedarf passende Datenstrukturen nutzen.

## Codequalität und Kompatibilität
- Sprach- und Projektkonventionen sowie vorhandene Schnittstellen beachten.
- Bestehendes Verhalten, Datenformate und Kompatibilität schützen; beabsichtigte Änderungen ausdrücklich benennen.
- Fehler angemessen behandeln und diagnostizierbar machen; keine stillschweigende Unterdrückung.
- Tote Code-Reste und unnötig auskommentierten Code vermeiden.

## Sicherheit
- Eingaben an Vertrauensgrenzen validieren; Ausgaben und Berechtigungen kontextgerecht absichern.
- Keine Passwörter, Tokens oder sonstige Geheimnisse in Quellcode, Logs oder Commits speichern.
- Abhängigkeiten bewusst wählen und bekannte Sicherheitsrisiken berücksichtigen.

## Tests und Überprüfung
- Wichtige Logik und kritische Pfade mit geeigneten automatisierten Tests absichern.
- Fehler möglichst zuerst reproduzieren und anschließend einen Regressionstest ergänzen. Ist ein automatisierter Test unverhältnismäßig oder technisch nicht möglich, die alternative Prüfung und den Grund dokumentieren.
- Relevante Tests, Linter und Builds soweit verfügbar tatsächlich ausführen; niemals Ergebnisse erfinden. Nicht ausgeführte Prüfungen und Restrisiken offen nennen.
- Änderungen auf unbeabsichtigte Auswirkungen prüfen; bei risikoreichen Änderungen zusätzlich Review einplanen.

## Änderungen und Pflege
- Nur das für die Aufgabe Nötige ändern; kleine, nachvollziehbare Commits mit klaren Nachrichten bevorzugen.
- Code im berührten Bereich bei vertretbarem Aufwand verbessern (Pfadfinderregel), aber keine sachfremden Refactorings einschieben.
- Vor Abschluss kurz dokumentieren, was geändert und wie es überprüft wurde.
