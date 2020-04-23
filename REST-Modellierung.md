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

## Watchlists
Resource | Methode | Semantik | content-type <br> (req)| content-type<br> (res)| status code
---------|---------|----------|-------------------|--------------------|------------
/users/:userID/watchlists|PUT|Fügt eine<br> neue Watchlist<br> hinzu|application/json|application/json|200 (OK)<br>201 (Created)<br>204 (No Content)
/users/:userID/watchlists|GET|Gibt alle<br>Watchists<br>eines Users<br>aus||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/users/:userID/<br>watchlists/?<br>name=search|GET|Aktien-Liste<br>wird nach<br>bestimmten<br>Paramenter<br>durchsucht||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/users/:userID/<br>watchlists/?<br>tag=filter|GET|Filtert Aktien<br> nach einem<br> bestimmten Tag||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/users/:userID/<br>watchlists/:watchlistID|PUT|Aktualisiert<br> Information<br> zu einer<br> bestimmten<br> Watchlist |application/json|application/json|200 (OK)<br>201 (Created)<br>204 (No Content)
/users/:userID/<br>watchlists/:watchlistID|DELETE|Löscht die<br>Watchlist<br>von einem<br> bestimmten<br> User |application/json|application/json|202 (Accepted)<br>204 (No Content)<br>200 (OK)<br>404 (Not Found)


## News
Resource | Methode | Semantik | content-type <br> (req)| content-type<br> (res)| status code
---------|---------|----------|-------------------|--------------------|------------
/news|GET|Gibt alle <br>News zu<br>allen Aktien<br> aus||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/news/:newsID|GET|Gibt eine<br> bestimmte<br> Nachricht aus<br>||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)
/news/?<br>tag=filter|GET|Filtert News<br> nach einem<br> bestimmten<br> Tag||application/json|200 (OK)<br>404 (Not Found)<br>400 (Bad Request)

***
++<table>
  <tr>
    <th>Ressource</th>
    <th>Methode</th>
    <th>Semantik</th>
    <th></th>
  </tr>
News-Dienst Extern 				newsapi.org
				
Ressource	Methode	Semantik	Content-Type (req)	Content-Type (res)
/everything	GET	Alle Daten auflisten 		application/json
/top-headlines	GET	Alle Hauptartikel		application/json
/top-headlines?country=	GET	News nach Länder 	"de", "us" 	application/json
/top-headlines?category=	GET	Kategorie Auswahl	"business"	application/json
/top-headlines?q=	GET	Suche nach Nachrichten KEY	"String"	application/json
/top-headlines?pageSize=	GET	Seiten Anzahl Nachrichten	"int"	application/json
/top-headlines?apiKey	GET	Api Schlüssel 	"md5"	application/json
….				
Response objects				
status	String	HTTP status codes und Meldungen		"200 - OK.
400 - Bad Request. 
401 - Unauthorisiert  429 - Too Many       500 - Server Error"
totalResults	Int	Anzahl Nachrichten 		
articles	array[]	Nachrichten 		
source	String	resource wo der Artikel stammt 		id oder Name 
author	String	Verfasser		
title	String	Titel		
description	String	Beschreibung 		
url	String	Uhrsprungliche http Quelle 		
urlToImage	String	Artikel Bild		
publishedAt	String	Artikel Datum 		
content	String 	Artikel Inhalt		
