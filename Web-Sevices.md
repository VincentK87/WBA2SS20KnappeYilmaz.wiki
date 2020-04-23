für die 
REST SPEZIFIKATIONEN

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
