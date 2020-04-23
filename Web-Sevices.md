Es werden zwei Webservices benutzt


***

REST-API von Newsapi.org für die Nachrichten    

<table>
  <tr>
    <th>Ressource</th>
    <th>Methode</th>
    <th>Semantik</th>
    <th>Content-Type (req)</th>
    <th>Content-Type (res)</th>
  </tr>
  <tr>
    <td>/everything</td>
    <td>GET</td>
    <td>Alle Daten auflisten</td>
    <td></td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/top-headlines</td>
    <td>GET</td>
    <td>Top Schlagzeilen auflisten<br></td>
    <td></td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/top-headlines?country=</td>
    <td>GET</td>
    <td>Top Schlagzeilen nach Länder<br></td>
    <td>Parameter "de", "us"<br></td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/top-headlines?category=</td>
    <td>GET</td>
    <td>Kategorie Auswahl</td>
    <td>"business"</td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/top-headlines?q=</td>
    <td>GET</td>
    <td>Suche nach Nachrichten KEY</td>
    <td>"Key"</td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/top-headlines?pageSize=</td>
    <td>GET</td>
    <td>Seiten Anzahl Begrenzung Nachrichten</td>
    <td>"int"</td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/top-headlines?apiKey</td>
    <td>GET</td>
    <td>Api Schlüssel</td>
    <td>"md5</td>
    <td>application/json</td>
  </tr>
</table>
https://newsapi.org/

HTTP status codes und Meldungen<br>
* 200 - OK.<br>
* 400 - Bad Request.<br> 
* 401 - Unauthorisiert  <br>
* 429 - Too Many <br>      
* 500 - Server Error <br>

***

REST-API von Alpha Vantage für die Realtime Aktienwerte und Kennzahlen

<table>
  <tr>
    <th>Ressource</th>
    <th>Methode</th>
    <th>Semantik</th>
    <th>Content-Type (req)</th>
    <th>Content-Type (res)</th>
  </tr>
  <tr>
    <td>/query?function=TIME_SERIES_INTRADAY&amp;amp;symbol=</td>
    <td>GET</td>
    <td>Serie von Tages Kursen und Volumen</td>
    <td>Querry parameter "String"<br></td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/query?function=TIME_SERIES_WEEKLY&amp;amp;symbol=</td>
    <td>GET</td>
    <td>Serie von Wochen Kurse für ein bestimmtes Wertpapier</td>
    <td>Querry parameter "String"</td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/query?function=TIME_SERIES_MONTHLY&amp;amp;symbol=</td>
    <td>GET</td>
    <td>Serie von Monats Kurse für ein bestimmtes Wertpapier</td>
    <td>Querry parameter "String"</td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/query?function=SYMBOL_SEARCH&amp;amp;keywords=</td>
    <td>GET</td>
    <td>Wertpapier Suche</td>
    <td>Querry parameter "String"</td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/query?function=SMA&amp;amp;symbol=</td>
    <td>GET</td>
    <td>SMA ( Der Gleitende Durchschnitt:Trend) einer Aktien</td>
    <td>Querry parameter "String"</td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/query?function=RSI&amp;amp;symbol=</td>
    <td>GET</td>
    <td>RSI (Relative Stärke Index:0 bis 100 Skala)einer Aktie</td>
    <td>Querry parameter "String"</td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/query?function=OBV&amp;amp;symbol=</td>
    <td>GET</td>
    <td>OBV(On-balance volume:indikator setzt den Preis und das Volumen zueinander in Beziehung) einer Aktie</td>
    <td>Querry parameter "String"</td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>/query?function={..}&amp;amp;symbol=</td>
    <td>GET</td>
    <td>{funktion}weitere Indikatoren zur technischen Chartanalyse einer Aktie</td>
    <td>Querry parameter "String"</td>
    <td>application/json</td>
  </tr>
</table>
https://www.alphavantage.co/