Ressourcen | Methode | Semantik | Content Type (req) | Content Type (res) | Statuscodes
------------ | -------------| -------------| -------------| -------------| -------------
**users**
/ | GET|Gibt die <br>Registrierungsseite aus | | JSON | 200:Erfolgreich <br>500:Serverfehler
/user| POST| Legt einen <br> neuen Benutzer an|JSON |JSON |200:Erfolgreich<br>400:Fehlerhafte Nachricht<br>500:Serverfehler
//user/:name |DELETE| löscht bestimmten Benutzer | / | / |200:Erfolgreich<br>500:Serverfehler
**news**
/ | GET| Liste mit Business headlines | | JSON | 200:Erfolgreich <br>500:Serverfehler
/:company| GET| Liste mit headlines zu einer bestimmten Firma||JSON| 200:Erfolgreich <br>500:Serverfehler
/company/:id| GET|||JSON| 200:Erfolgreich <br>500:Serverfehler
**stock**
/ | GET| Liste mit allen in Deutschland gehandelten Aktien | | JSON | 200:Erfolgreich <br>500:Serverfehler
/:share|GET| Gibt eine bestimmte Aktie aus||JSON| 200:Erfolgreich <br>500:Serverfehler
/:share/quote | GET | ||JSON| 200:Erfolgreich <br>500:Serverfehler
rating
/:company | GET| Bewertung zu einer Firma |||JSON | 200:Erfolgreich <br>500:Serverfehler
/ta/:symbol|GET|||JSON|200:Erfolgreich <br>500:Serverfehler
**admin**
/news| PATCH|Setzt die "logicbibnews" auf Standart zurück|||
|POST|Erweiterung der "Good News" und "Bad News"|JSON|JSON|200:Erfolgreich<br>400:Fehlerhafte
|DELETE|Löschen von "Good News" oder "Bad News"|||200:Erfolgreich<br>500:Serverfehler
**watchlists**
/|GET|Zeigt Watchlisten an ||JSON| 200:Erfolgreich <br>500:Serverfehler
|POST| Legt eine neue Watchlist an. |JSON|JSON|200:Erfolgreich<br>400:Fehlerhafte
/:watchlist|GET| Zeigt eine bestimmte Watchlist||JSON| 200:Erfolgreich <br>500:Serverfehler
/:w|POST|Fügt eine Aktie zur Watchlist hinzu|JSON|JSON| 200:Erfolgreich<br>400:Fehlerhafte
/:w|DELETE|Entfernt eine Aktie von der Watchlist||| 200:Erfolgreich<br>500:Serverfehler