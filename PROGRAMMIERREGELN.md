# Programmierregeln

Verbindliche projektübergreifende Qualitätsleitlinien für Claude, Codex und andere Mitwirkende, von Fabian am 18.12.2026 freigegeben. Projektspezifische Konventionen ergänzen diese Regeln.

## Verständlichkeit und Benennung
- Aussagekräftige, konsistente Namen verwenden; kryptische Abkürzungen vermeiden.
- Code so schreiben, dass seine Absicht verständlich ist. Kommentare erklären vor allem Gründe und nicht offensichtliche Entscheidungen.
- Bei Änderungen am Code betroffene Kommentare prüfen und bei Bedarf aktualisieren oder entfernen, damit sie das tatsächliche Verhalten korrekt beschreiben und nicht veralten.

## Einfachheit und Struktur
- Die einfachste ausreichend robuste Lösung bevorzugen (KISS); keine Funktionen oder Architektur auf Vorrat entwickeln (YAGNI).
- Funktionen und Module nach klaren Verantwortlichkeiten aufteilen, ohne künstlich zu zerstückeln; Abhängigkeiten möglichst gering halten.
- Wiederholte Logik bei erkennbarem Nutzen zusammenfassen (DRY), aber keine voreiligen oder schwer verständlichen Abstraktionen erzwingen.
- Parameterlisten übersichtlich halten; bei Bedarf passende Datenstrukturen nutzen.
- Programmierparadigmen passend zu Sprache, Aufgabe und bestehender Architektur wählen: objektorientierte Programmierung (OOP) gezielt einsetzen, wenn Klassen und Objekte klare Verantwortlichkeiten und Wartbarkeit fördern; OOP nicht pauschal erzwingen.
- Bei objektorientiertem Design Komposition gegenüber komplexer Vererbung bevorzugen, sofern sie die Lösung verständlicher und flexibler macht. Unnötige Klassen, Hierarchien und Abstraktionen vermeiden.
- Architekturentscheidungen daran messen, wie einfach typische Änderungen, Erweiterungen und Fehlerkorrekturen bleiben. Unnötige Abhängigkeiten, tiefe Vererbungshierarchien und übermäßige Abstraktionen vermeiden. Bestehende Strukturen nur bei nachvollziehbarem Nutzen umbauen.

## Codequalität und Kompatibilität
- Sprach- und Projektkonventionen sowie vorhandene Schnittstellen beachten.
- Bestehendes Verhalten, Datenformate und Kompatibilität schützen; beabsichtigte Änderungen ausdrücklich benennen.
- Fehler angemessen behandeln und diagnostizierbar machen; keine stillschweigende Unterdrückung.
- Leistungsengpässe vor der Optimierung messen und die Wirkung anschließend unter vergleichbaren Bedingungen prüfen.
- Ressourcen wie Dateien, Verbindungen und manuell verwalteten Speicher auch bei Fehlern und Abbrüchen zuverlässig freigeben.
- Tote Code-Reste und unnötig auskommentierten Code vermeiden.

## Sicherheit
- Eingaben an Vertrauensgrenzen validieren; Ausgaben und Berechtigungen kontextgerecht absichern.
- Personenbezogene und andere sensible Daten nur im erforderlichen Umfang verarbeiten und vor unbefugtem Zugriff schützen. Auch in Logs auf Datensparsamkeit achten.
- Keine Passwörter, Tokens oder sonstige Geheimnisse in Quellcode, Logs oder Commits speichern.
- Abhängigkeiten bewusst wählen und bekannte Sicherheitsrisiken berücksichtigen.

## Tests und Überprüfung
- Fachlogik so gestalten, dass sie sich unabhängig von externen Diensten und Datenbanken testen lässt.
- Wichtige Logik und kritische Pfade mit geeigneten automatisierten Tests absichern.
- Fehler möglichst zuerst reproduzieren und anschließend einen Regressionstest ergänzen. Ist ein automatisierter Test unverhältnismäßig oder technisch nicht möglich, die alternative Prüfung und den Grund dokumentieren.
- Relevante Tests, Linter und Builds soweit verfügbar tatsächlich ausführen; niemals Ergebnisse erfinden. Nicht ausgeführte Prüfungen und Restrisiken offen nennen.
- Bei Pull Requests nach Möglichkeit automatisch die Formatierung prüfen, Linter ausführen und Tests starten.
- Änderungen auf unbeabsichtigte Auswirkungen prüfen; bei risikoreichen Änderungen zusätzlich Review einplanen.

## Änderungen und Pflege
- Nur das für die Aufgabe Nötige ändern; kleine, nachvollziehbare Commits mit klaren Nachrichten bevorzugen.
- Code im berührten Bereich bei vertretbarem Aufwand verbessern (Pfadfinderregel), aber keine sachfremden Refactorings einschieben.
- Vor Abschluss kurz dokumentieren, was geändert und wie es überprüft wurde.
