# Server

Die Hauptfunktion unseres Services ist die Bewertung von Aktien anhand von aktuellen Nachrichten und der Auswertung des RSI und weiterer Indikatoren. Das bedeutet, dass Nachrichten über Aktien für die sich der Benutzer interessiert, nach bestimmten Wörtern beziehungsweise Phrasen durchsucht werden. Gleichzeitig fließt der Relative Stärke-Index (RSI) sowie weitere Indikatoren ebenfalls als Faktor für die Berwertung mit ein. Je nach Ergebnis wird dann eine kauf Empfehlung oder ein Widerrat ausgesprochen.

## Funktionsweise

1. Suche nach Nachrichten über eine bestimmte Aktie
2. Durchsuchen der gefundenen Nachrichten nach Schlagwörtern
3. Vergleich ob schlechte - oder gute Nachrichten überwiegen
4. Auswertung von Indikatoren zum Aktienverlauf.
5. Betrachtung des RSI, (Für positive Bewertung muss Wert < 30% sein.)
6. Ausgabe einer Empfehlung

# Client

Bei der Anwendungslogik des Clients werden sowohl Daten zur Person wie E-Mail-Adresse, Nickname und Passwort ermittelt, sowie Daten zum Trading verhalten. Dargestellt durch "Börsenweisheiten". Auf Grundlage der persönlichen Präferenzen sowie den von der Server-Logik ausgegebenen Kaufempfehlung, wird ein detaillierteres Bild der Kaufoption deutlich. Beim Erstellen des User-Accounts wird außerdem eine erste leere Watchlist angelegt, welche mit dem Useraccount verbunden ist. Dadurch das wir keine Personenbezogenen Daten auf beziehungsweise an den Server schicken, bleiben Die Daten bestmöglich vor dem Zugriff unbefugter geschützt.

## Funktionweise