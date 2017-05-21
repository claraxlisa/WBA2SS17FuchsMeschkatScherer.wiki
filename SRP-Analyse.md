
### Dienstgeber
Der Dienstgeber ist verantwortlich für die gesamte Datenlogik

### Dienstnutzer

Der Dienstnutzer übernimmt die direkte Kommunikation mit dem Client. Er ist verantwortlich für das Rendern der Website und alle zusätzlichen Anfragen. Er ist außerdem zuständig für die Benutzerauthentifizierung. Zur Abfrage von Daten stellt er Anfragen an die API, nimmt eventuell noch Berechnungen auf diesen Daten vor, und leitet sie dann an den Client weiter.

### SRP Analyse

Der Dienstnutzer....
 - stellt die Plattform
 - erstellt Benutzer
 - erstellt Buchseite
 - löscht Buchseiten (wenn das Buch verkauft ist)

Der Dienstnehmer....
 - bezieht Daten von Dienstgeber
 - benutzt Google Books API
 - sucht Bücher
 