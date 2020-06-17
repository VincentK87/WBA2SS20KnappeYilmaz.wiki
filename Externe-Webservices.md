# Newsapi.org
## Beschreibung

Die newsapi.org-API ist eine einfache HTTP-REST-API zum Suchen und Abrufen von Live-Artikeln aus dem gesamten Web.

## Funktionaler Umfang

Newsapi.org bietet eine Vielzahl von verschiedenen Suchoptionen welche sich miteinander kombinieren lassen.<br/>Diese Umfassen: 
* Schlüsselwörter oder Prahsen
* Veröffentlichungsdatum
* Quellenname 
* Webseitenbezogene suche - suche nach Nachrichten die auf einer bestimmten Website veröffentlicht wurden.
* Sprache
 
Da es sich ebenfalls um eine REST-API handelt, ist es bestens für die Anbindung an unser System geeignet und sollte somit kaum zu schwierigkeiten führen.

## Funktionen die wir benötigen

In der ersten Umsetzung unseres Services werden wir uns auf die **Schlüsselwortsuche** in Kombination mit der **Sprache** beschränken. Bei einer Vortsetzung des Projektes über den Rahmen der Veranstaltung hinaus, wäre eine Anbindung der anderen Suchoptionen durchaus Sinnvoll um den vollen Umfang des Services nutzen zu können.  

# finnhub.io
## Beschreibung

finnhub.io bietet einen Zugang zum Aktienmarkt in Echtzeit. Dabei basiert die API auf dem REST Prinzip, gibt Antworten im JSON-Format wieder und verwendet Standard-HTTP-Antwortcodes. 

## Funktionaler Umfang

Der Umfang den finnhub.org bietet ist sehr umfangreich und umfasst ebenfalls eine Premiumfunktion mit verfeinerten Suchoptionen. Von "Last-Price-Update" bis hin zu "Ökonomischen Daten" lässt sich beinah jedes denkbare Suchmuster anwenden.

## Funktionen die wir benötigen

Genau wie bei newsapi.org werden wir uns im Rahmen des Projektes, aus zeitlichen Gründen nur mit einem geringen Teil der Möglichkeiten des Services befassen können. Konkret werden wir erst einmal nur die [Company Profile 2](https://finnhub.io/docs/api#company-profile2) Funktion nutzen. Später wäre es Sinnvoll, andere Funktionen für ein genaueres Ergebnis hinzuzufügen.