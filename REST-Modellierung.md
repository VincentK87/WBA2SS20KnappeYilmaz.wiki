REST SPEZIFIKATIONEN

## Users
Resource | Methode | Semantik | content-type <br> (req)| content-type<br> (res)| status code
---------|---------|----------|-------------------|--------------------|------------
/users | POST | Fügt einen<br> neuen User<br> hinzu |application/json| application/json| 200 (OK)<br> 201 (Created)<br> 204 (No Content)
/users/?<br>name=search+term| GET| User-Liste<br> wird nach<br> bestimmten<br> Parametern<br> durchsucht | | application/json| 200 (OK)<br> 404 (Not Found)<br> 400 (Bad Request)
/users/:userID| GET| Gibt<br> Information<br> zu einen<br> bestimmten<br> User zurück | | application/json| 200 (OK)<br> 404 (Not Found)<br> 400 (Bad Request)
/users/:userID| PUT| Aktualisiert<br> Informationen<br> über bestimmten<br> User |application/json| application/json| 200 (OK)<br>201 (Created)<br>204 (No Content)
/users/:userID| DELETE| Löscht <br>bestimmten<br>User |application/json| application/json|200 (OK)<br> 202 (Accepted)<br>204 (No Content)<br>404 (Not Found)

## Aktien
Resource | Methode | Semantik | content-type <br> (req)| content-type<br> (res)| status code
---------|---------|----------|-------------------|--------------------|------------
/shares|GET|Gibt alle <br>Aktien aus||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/shares/?<br>name=search|GET|Aktien-Liste<br>wird nach<br>bestimmten<br>Parameter<br>durchsucht||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/shares/?<br>tag=filter|GET|Filtert Aktien<br>nach einem<br>bestimmten Tag||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/shares/:shareID|GET|Gibt Information<br>zu einer<br>bestimmten<br>Aktie zurück||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/shares/:shareID/:chart|GET|Aktuelle Aktienkurs<br>Chart<br>bestimmten<br>Aktie zurück||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)

## Watchlists
Resource | Methode | Semantik | content-type <br> (req)| content-type<br> (res)| status code
---------|---------|----------|-------------------|--------------------|------------
/users/:userID/watchlists|PUT|Fügt eine<br> neue Watchlist<br> hinzu|application/json|application/json|200 (OK)<br>201 (Created)<br>204 (No Content)
/users/:userID/watchlists|GET|Gibt alle<br>Watchists<br>eines Users<br>aus||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/users/:userID/<br>watchlists/?<br>name=search|GET|Aktien-Liste<br>wird nach<br>bestimmten<br>Paramenter<br>durchsucht||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/users/:userID/<br>watchlists/:watchlistID|PUT|Aktualisiert<br> Information<br> zu einer<br> bestimmten<br> Watchlist |application/json|application/json|200 (OK)<br>201 (Created)<br>204 (No Content)
/users/:userID/<br>watchlists/:watchlistID|DELETE|Löscht die<br>Watchlist<br>von einem<br> bestimmten<br> User |application/json|application/json|202 (Accepted)<br>204 (No Content)<br>200 (OK)<br>404 (Not Found)


## News
Resource | Methode | Semantik | content-type <br> (req)| content-type<br> (res)| status code
---------|---------|----------|-------------------|--------------------|------------
/news|GET|Gibt alle <br>News zu<br>allen Aktien<br> aus||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/news/:newsID|GET|Gibt eine<br> bestimmte<br> Nachricht aus<br>||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/news/?<br>tag=filter|GET|Filtert News<br> nach einem<br> bestimmten<br> Tag||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)

Weitere Statuscodes bei bedarf<br>
 303 - See Other bei Konzeptressource<br>
 410 - Gone Resource umgezogen.<br>
 415 - Unsupported Media Type <br>

# Ressourcen

Die Ressourcendefinitionen lassen sich aus dem Exposé und dem Problemszenario ableiten. Diese umfassen die Beschreibung des Benutzers (Ressource: users) und dessen jeweils eigene Beobachtungslisten (Ressourcen: watchlists). Aktien(Ressourcen: shares) können zu Watchlists hinzugefügt oder entfernt werden.

* Users
  * ID 
  * Username
  * E-Mail
  * Watchlist
  
* Watchlist
  * ID
  * Name
  * Aktien

* Aktien
  * ID
  * Charts
  * news
  * tags

* News
  * ID
  * author
  * news
  * datum
  * tags
 



