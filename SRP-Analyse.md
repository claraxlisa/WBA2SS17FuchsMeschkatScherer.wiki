# SRP Analyse

### Dienstgeber
Der Dienstgeber ist verantwortlich für die gesamte Datenlogik, und stellt eine RESTful API bereit, mit der der Dienstnutzer kommunizieren und Daten austauschen kann. 

### Dienstnutzer

Der Dienstnutzer übernimmt die direkte Kommunikation mit dem Client. Er ist verantwortlich für das Rendern der Website und alle zusätzlichen Anfragen. Er ist außerdem zuständig für die Benutzerauthentifizierung. Zur Abfrage von Daten stellt er Anfragen an die API, nimmt eventuell noch Berechnungen auf diesen Daten vor, und leitet sie dann an den Client weiter.