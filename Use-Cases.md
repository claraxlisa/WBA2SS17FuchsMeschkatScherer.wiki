## Use-Case 1: **Buch einstellen**
Der User kann ein Buch auf der Plattform einstellen. Dazu muss er mindestens den Buchtitel angeben, weitere Buchinformationen werden von der Google Books API bereitgestellt. Optional kann noch eine Artikelbeschreibung, der Zustand, und/oder der gewünschten Preis angegeben werden.


Case | Erläuterung 
----------|---------
Precondition| Der User muss sich Registriert haben
Success End Condition| Der User hat erfolgreich ein Buch auf der Plattform eingestellt
Failed End Condition | Der User konnte das Buch nicht auf der Plattform einstellen
Primary Actors | User 
Trigger | Der User hat ungenutzte Bücher Zuhause
Beschreibung |* 1. Der User wählt die Funktion "neuen Artikel einstellen" *  2. Die Seite zur Erstellung eines Artikels öffnet sich  * 3. Der User füllt das die erforderlichen Felder aus und bestätigt seine Eingabe *  4. Der Artikel wird mit der Datenbank der Google Books API abgeglichen und die restlichen Informationen wie Cover, Zusammenfassung etc. werden ergänzt *  5. System speichert den Artikel

## Use-Case 2
Der User kann ein Buch suchen. Zur Suche kann er den Titel oder die ISBN Nummer des gesuchten Buches verwenden. Desweiteren kann nach Kategorien gefiltert werden.

## Use-Case 3
Der User kann eine Wishlist anlegen/bearbeiten/löschen

## Use-Case 4
Eine Person kann sich registrieren.