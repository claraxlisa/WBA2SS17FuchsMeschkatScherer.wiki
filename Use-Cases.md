# Use-Case 1: **Buch einstellen**
Der User kann ein Buch auf der Plattform einstellen. Dazu muss er mindestens den Buchtitel angeben, weitere Buchinformationen werden von der Google Books API bereitgestellt. Optional kann noch eine Artikelbeschreibung, der Zustand, und/oder der gewünschten Preis angegeben werden.


Case | Erläuterung 
----------|---------
Precondition| Der User muss sich Registriert haben
Success End Condition| Der User hat erfolgreich ein Buch auf der Plattform eingestellt
Failed End Condition | Der User konnte das Buch nicht auf der Plattform einstellen
Primary Actors | User 
Trigger | Der User hat ungenutzte Bücher Zuhause


### Beschreibung  
1. Der User wählt die Funktion "neuen Artikel einstellen" 
2. Die Seite zur Erstellung eines Artikels öffnet sich  
3. Der User füllt die erforderlichen Felder aus und bestätigt seine Eingabe 
4. Der Artikel wird mit der Datenbank der Google Books API abgeglichen und die restlichen Informationen wie Cover, Zusammenfassung etc. werden ergänzt 
5. System speichert den Artikel

# Use-Case 2: Buchsuche
Der User kann ein Buch suchen. Zur Suche kann er den Titel oder die ISBN Nummer des gesuchten Buches verwenden. Desweiteren kann nach Kategorien gefiltert werden.

Case | Erläuterung 
----------|---------
Precondition| Der User muss sich Registriert haben
Success End Condition| Der User hat erfolgreich ein Buch gefunden
Failed End Condition | Der User konnte das Buch nicht finden
Primary Actors | User 
Trigger | Der User braucht ein bestimmtes Buch

### Beschreibung  
1. Der User wählt die Funktion "Büchersuche" 
2. Die Seite zur Büchersuche mit Such-Eingabefeld öffnet sich  
3. Der User füllt das erforderlichen Felder aus und bestätigt seine Eingabe 
4. Der User schränkt seine Suche mit Hilfe von Filterfunktionen ein
5. Die Seite mit den gefundenen Büchern wird in Listenform ausgegeben.
6. Der User klickt auf das gesuchte Angebot

# Use-Case 3: Wishlist
Der User kann eine Wishlist anlegen und dort favorisierte Angebote von Büchern speichern, oder auch wieder entfernen.

Case | Erläuterung 
----------|---------
Precondition| Der User muss sich Registriert haben 
Success End Condition| Der User hat erfolgreich ein Buch zu seiner Wishlist hinzugefügt oder entfernt
Failed End Condition | Der User konnte das Buch nicht zu seiner Wishlist hizufügen oder es entfernen
Primary Actors | User 
Trigger | Der User möchte ein bestimmtes Angebot für einen späteren Moment speichern

### Beschreibung: Hinzufügen 
1. Der User navigiert zu einer Artikelseite 
2. Der User nutzt auf das "Herz-Symbol" um den Artikel zu seiner Wishlist hinzuzufügen 

### Beschreibung: Entfernen
1. Der User navigiert zu seinem Profil
2. Der User nutzt das Wishlist-Icon um auf die die Wishlist-Seite weitergeleitet zu werden
3. Der User wählt das Angebot, dass er von seiner Wishlist entfernen möchte
4. Der user nutzt die Funktion "von der Wishlist entfernen" um den Artikel von der Wishlist zu entfernen
 

# Use-Case 4: Registrieren
Ein User kann sich auf der Plattform registrieren.

Case | Erläuterung 
----------|---------
Precondition| es muss eine Datenbank existieren um Benutzer zu speichern
Success End Condition| Der User hat sich erfolgreich registriert
Failed End Condition | Der User konnte sich nicht erfolgreich registrieren
Primary Actors | User , Datenbank 
Trigger | Der User braucht ein bestimmtes Buch und möchte sich auf der Plattform umsehen

### Beschreibung: Hinzufügen 
1. Der User nutzt die Registrationsfunktion
2. Der User füllt das Registrationsformular aus 
3. Der User bestätigt seine Eingabe
4. Das System speichert die Userdaten in der Datenbank
5. Das System gibt dem User eine Registrationsbestätigung zurück