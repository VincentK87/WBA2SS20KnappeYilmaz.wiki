Es werden zwei Webservices benutzt


REST-API von Newsapi.org   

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
