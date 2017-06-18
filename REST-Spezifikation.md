## **REST** Spezifikation 

Ressource | Methode | Semantik | content-type(req) | content-type(res) 
----------|---------|----------|-------------------|-------------------
/user/*|GET |Listet alle Benutzer auf|text/plain|application/json
/user/*|POST|Anlegen eines neuen Benutzers|application/json| application/json
/book/*|GET |Listet alle Bücher auf|text/plain|application/json
/book/*|POST|Anlegen eines neuen Buchs|application/json| application/json                     
/user/{id}|GET|Zurückgeben von Information über Benutzer|application/json|application/json              
/user/{id}|PUT|Aktualisiere Benutzer|application/json|application/json
/user/{id}|DELETE|Löscht einen  bestimmten Benutzer|application/json|application/json
/user/{id}/book|GET|Listet alle Bücher auf|application/json|application/json  
/user/{id}/book|POST|Anlegen eines neuen Buches|application/json|application/json
/user/{id}/book/{id}|GET|Bestimmten Buches abrufen|application/json|application/json
/user/{id}/book/{id}|PUT|Buch aktualisieren|application/json|application/json             
/user/{id}/book/{id}|DELETE| Löschen einen bestimmtes Buch|application/json|application/json
/user/Wishlist/book|POST|Buch auf Wishlist setzen|application/json|application/json
/user/Wishlist/book|GET|Wishlist Abrufen|application/json|application/json
/user/Wishlist/book/{id}|DELETE| Bestimmtes Buch von der Wishlist nehmen|application/json|application/json
/category|GET|Kategorien Abrufen |application/json|application/json               


## HTTP Status Codes 

Dies Codes könnten von uns Verwendet werden

Code | Nachricht | Bedutung
-----|-----|-----
|200 | ok | Die Anfrage wurde erfolgreich bearbeitet und das Ergebnis der Anfrage wird in der Antwort übertragen
|204 | no Content | Die Anfrage wurde erfolgreich durchgeführt, die Antwort enthält jedoch bewusst keine Daten
|205| reset Content | Die Anfrage wurde erfolgreich durchgeführt; der Client soll das Dokument neu aufbauen und Formulareingaben zurücksetzen
|207 | multi-Status | Die Antwort enthält ein XML-Dokument, das mehrere Statuscodes zu unabhängig voneinander durchgeführten Operationen enthält
| 304 | not modified | Der Inhalt der angeforderten Ressource hat sich seit der letzten Abfrage des Clients nicht verändert und wird deshalb nicht übertragen
| 305 | use Proxy | Die angeforderte Ressource ist nur über einen Proxy erreichbar
| 400 | bad request | Die angeforderte Ressource ist nur über einen Proxy erreichbar
| 401 | unautorized | Die Anfrage kann nicht ohne gültige Authentifizierung durchgeführt werden
| 403 | forbidden | Die Anfrage wurde mangels Berechtigung des Clients nicht durchgeführt
| 404 | not found | Die angeforderte Ressource wurde nicht gefunden
| 416 | Requested range not satisfiable | Der angeforderte Teil einer Ressource war ungültig oder steht auf dem Server nicht zur Verfügung
| 423 | locked | Die angeforderte Ressource ist zurzeit gesperrt
| 429 | to many requests | Der Client hat zu viele Anfragen in einem bestimmten Zeitraum gesendet
| 500 | internal Server error | Dies ist ein „Sammel-Statuscode“ für unerwartete Serverfehler
| 502 | bad Gateway | Der Server konnte seine Funktion als Gateway oder Proxy nicht erfüllen, weil er seinerseits eine ungültige Antwort erhalten hat
| 503 | Service unavalible | Der Server steht temporär nicht zur Verfügung, zum Beispiel wegen Überlastung oder Wartungsarbeiten
| 504 | Gateway Time-out | Der Server konnte seine Funktion als Gateway oder Proxy nicht erfüllen, weil er innerhalb einer festgelegten Zeitspanne keine Antwort von seinerseits benutzten Servern oder Diensten erhalten hat

