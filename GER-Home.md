# Beschreibung
ModifierAndValueEntryController (MAVEC) ist im Hintergrund arbeitendes Plugin, welches eine Aufgabe hat alle Modifikatoren und Werteeinträge zu verwalten. Bedeutet, dass externe Plugins über InterfaceHub, ihre Modifikatoren und WerteEinträge registrieren lassen. Dann können alle anderen Plugins auf die Modifikatoren additive und multiplikative Werte auf diese anwenden um bspw. mehr/weniger Homes als Spieler zu haben. Und bei den Werteeinträge dient als Speicherplatz für Boolean, Zahlen und/oder Textwerte.
MAVEC hat aber noch eine weitere Hintergrundmechanik, die ConditionQueryParser Funktion. Die CQP hat die Aufgabe, verschiedenste Abfrage als Test in eine boolische (true/false) Wert umzuwandeln und dann eine Aktion zu tätigen, falls der boolische Wert zutrifft. Somit kann in Textform "Wenn, sonst wenn" (if, else if, else) Abfragen getätigwerden. All dies mit Variablen. (Je nachdem welche Variabeln es sind, muss ein dritt-Plugin diese selbst einsetzten). Es gibt aber auch alle Standartvariabeln, welches MAVEC selbst einsetzt. Darunterfallen die eigenen Modifier und ValueEntrys sowie verschiedenste Vanilla Werte und PlacerholderApi Werte.

# Features
- Verwalten aller Modifiers
- Berechnung alle vorhandenen Modifier mit einem Grundwert.
- Verwalten aller ValueEntrys