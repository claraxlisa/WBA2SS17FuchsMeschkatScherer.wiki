## **REST** Spezifikation 

Ressource | Methode | Semantik | content-type(req) | content-type(res) 
----------|---------|----------|-------------------|-------------------
/user/*|GET |Listet alle Benutzer|text/plain|application/json
/user/*|POST|Anlegen eines neuen Benutzers|application/json| application/json                   
/user/{id}|GET|Zurückgeben von Information über Benutzer|application/json|application/json              
/user/{id}|PUT|Aktualisiere Benutzer|application/json|application/json                


## HTTP Status Codes 
Dies Codes könnten von uns Verwendet werden

Code | Nachricht | Bedutung
-----|-----|-----
|200 | ok | Die Anfrage wurde erfolgreich bearbeitet und das Ergebnis der Anfrage wird in der Antwort übertragen
|204 | no Content | Die Anfrage wurde erfolgreich durchgeführt, die Antwort enthält jedoch bewusst keine Daten
|205| reset Content | Die Anfrage wurde erfolgreich durchgeführt; der Client soll das Dokument neu aufbauen und Formulareingaben zurücksetzen
|207 | multi-Status | Die Antwort enthält ein XML-Dokument, das mehrere Statuscodes zu unabhängig voneinander durchgeführten Operationen enthält
| 304 | not modified | Der Inhalt der angeforderten Ressource hat sich seit der letzten Abfrage des Clients nicht verändert und wird deshalb nicht übertragen
| 305 | use Proxy | 
Die angeforderte Ressource ist nur über einen Proxy erreichbar
| 400 | bad request | 
Die angeforderte Ressource ist nur über einen Proxy erreichbar
| 401 | unautorized | Die Anfrage kann nicht ohne gültige Authentifizierung durchgeführt werden
| 
