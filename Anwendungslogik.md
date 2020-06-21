# Server

Die Hauptfunktion unseres Services ist die Bewertung von Aktien anhand von aktuellen Nachrichten und der Auswertung des RSI. Das bedeutet, dass Nachrichten über Aktien für die sich der Benutzer interessiert, nach bestimmten Wörtern beziehungsweise Phrasen durchsucht werden. Gleichzeitig fließt der Relative Stärke-Index (RSI) ebenfalls als Faktor für die Berwertung mit ein. Je nach Ergebnis wird dann eine kauf Empfehlung oder ein Widerrat ausgesprochen.

## Funktionsweise

1. Suche nach Nachrichten über eine bestimmte Aktie
2. Durchsuchen der gefundenen Nachrichten nach Schlagwörtern
3. Vergleich ob schlechte - oder gute Nachrichten überwiegen
4. Betrachtung des RSI, (Für positive Bewertung muss Wert < 30% sein.)
4. Ausgabe einer Empfehlung

# Client

## Funktionweise
