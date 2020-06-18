Die hier dargestellte Datenstruktur ist aus Zeitgründen so einfach wie möglich gehalten worden und liefert nur das Minimum an validen und benötigten Daten. Der Validierungsprozess könnte zum Beispiel mit Tools wie dem Jsonschema von [json-schema.org](https://json-schema.org/) weiter ausgebaut werden.

## Beispiele für etwaige Datenstrukturen

### User

```JSON{
   user: [ 
    { 
     "name": [
       {
         "id": string,
         "email: email,
         "pass": password 
       }
     ] 
    }
   ]
  } 
```
### Suche nach Aktien einer Firma.
```JSON{
{"company": string}
```
