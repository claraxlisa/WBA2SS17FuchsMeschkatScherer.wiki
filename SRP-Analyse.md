
### Dienstgeber
Der Dienstgeber ist verantwortlich für die gesamte Datenlogik

### Dienstnutzer

Der Dienstnutzer übernimmt die direkte Kommunikation mit dem Client. Er ist verantwortlich für das Rendern der Website und alle zusätzlichen Anfragen. Er ist außerdem zuständig für die Benutzerauthentifizierung. Zur Abfrage von Daten stellt er Anfragen an die API, nimmt eventuell noch Berechnungen auf diesen Daten vor, und leitet sie dann an den Client weiter.

### SRP Analyse

Der Dienstgeber....
 - stellt die Plattform
 - erstellt Benutzer
 - erstellt Buchseite
 - löscht Buchseiten (wenn das Buch verkauft ist)
 - erstellt eine Liste mit allen Angebotenen Büchern einer Kategorie 

Der Dienstnutzer....
 - bezieht Daten von Dienstgeber
 - benutzt Google Books API
 - sucht Bücher
 - stellt Leseproben zur Verfügung

### Beschreibung der Anwendungslogik

Die Logik des Dienstnutzers besteht im Wesentlichen darin, als Vermittler zwischen Dienstgeber und dem Browser zu fungieren. Dabei werden anwendungsrelevante Daten vom Server verarbeitet, wie z.B. wenn ein POST - Befehl auf eine Ressource gesendet und daraufhin an den Dienstgeber weitergeleitet wird. Ursprünglich wurde überlegt verschiedene Funktionalitäten in die Anwendungslogik zu implementieren. Diese Idee wurde jedoch schließlich verworfen, da der damit zusammenhängende Aufwand zu groß geworden wäre.
 