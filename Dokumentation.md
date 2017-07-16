# Dokumentation „UNI-Buch“
## Ein Projekt im Rahmen der Veranstaltung Webbasierte Anwendungen 2 - Verteilte Systeme

Gruppe 02: Fabian Fuchs, Clara Meschkat, Eugen Scherer
Betreuer: Prof. Dr. Kristian Fischer, Sheree Saßmannshausen, Sascha Lemke

### Aufgabenstellung und Ziel:
Der Workshop soll die zentralen Konzepte der Datenmodellierung, synchrone sowie möglichst asynchrone Interaktion durch praktische Umsetzung mit aktuellen Werkzeugen auf nodeJS - Basis vertiefen, die unten stehender Referenzarchitektur entspricht. Die Abgabe des Codes erfolgt mittels GitHub, sodass die Commit - Operationen der einzelnen Teammitglieder zu den jeweiligen Diensten nachvollziehbar sind. 

Die Aufgaben sind folgende:
1. Vom Web Service bereitgestellte Dienste in Form einer Tabelle spezifizieren, die zur Implementation des
Dienstanbieters benötigt werden. 
2. Fertigstellung des Web Services mit den zuvor spezifizierten Ressourcen der REST - Architektur.
3. Drei Use - Cases für den Dienstnutzer des Projektes definieren.
4. Realisierung des Dienstnutzers.

### Problemszenario:
Hans-Peter braucht für seinen Betriebssystemkurs ein Fachbuch, welches ihm im Laden zu teuer ist. Währenddessen mistet Dirk sein Zimmer aus und findet einige Bücher aus seinem Studium, die in seiner Wohnung zu viel Platz wegnehmen. Dirk hat allerdings keine Lust seine Bücher zu verschicken, sondern möchte sie gerne lokal an der Hochschule loswerden, da er sich dort täglich aufhält.

### Lösungsansatz:
Dirk kann nun seine alten Fachbücher über UNIBuch bei seiner Hochschule einstellen, und andere Studierende können sehen welche Bücher dort momentan angeboten werden und mit dem Anbieter Kontakt aufnehmen.

## Projektdefinition
Die Anwendung  „UNIBuch“ ermöglicht es Studenten lokal an ihrem jeweiligen Campus ihre gebrauchten Fachbücher an andere Studenten zu verkaufen. Der Benutzer muss sich mit seiner E-Mail Adresse auf der UNIBuch Seite registrieren um Angebote einzustellen. Er kann über die Suchfunktion nach bestimmten Büchern suchen oder seiner Wunschliste hinzufügen. Auf der Startseite befindet sich außerdem eine Auswahl der beliebtesten Bücher. Wenn der Benutzer ein passendes Angebot gefunden hat kann er per Email Kontakt mit den Verkäufer aufnehmen um genauere Details des Verkaufs zu klären. 

### Dienstnutzer:
Die Anwendung soll Angaben wie Fakultät, Buchname, Semester, Modulnamen speichern, verwalten und filtern können, so dass nur relevante Informationen zu der Buchsuche angezeigt werden. Des Weiteren sollen Informationen wie die Buchbeschreibung, Cover und ISBN von der Google Books API zur Verfügung gestellt werden. 

### Dienstanbieter:
Die Angebote werden in einer Datenbank gespeichert. Außerdem verwaltet der Dienstanbieter die Informationen der Nutzer.

### Anforderungen:
* der User muss Artikel anlegen können
* der User muss seine Artikel verwalten können
* der User muss bestimmte Artikel aufrufen können
* der User muss seine Suchergebnisse filtern können
* der User muss Artikel mit einer Volltext-Suche finden können
* der User muss Artikel mit Hilfe von vordefinierten Kategorien finden können
* der User muss seine Kontaktdaten für Interessenten hinterlegen können

# Use Cases

## Use-Case 1: **Buch einstellen**
Der User kann ein Buch auf der Plattform einstellen. Dazu muss er mindestens den Buchtitel angeben, weitere Buchinformationen werden von der Google Books API bereitgestellt. Optional kann noch eine Artikelbeschreibung, der Zustand, und/oder der gewünschten Preis angegeben werden.


Case | Erläuterung 
----------|---------
Precondition| Der User muss sich Registriert haben
Success End Condition| Der User hat erfolgreich ein Buch auf der Plattform eingestellt
Failed End Condition | Der User konnte das Buch nicht auf der Plattform einstellen
Primary Actors | User 
Trigger | Der User hat ungenutzte Bücher Zuhause


**Beschreiung**  
1. Der User wählt die Funktion "neuen Artikel einstellen" 
2. Die Seite zur Erstellung eines Artikels öffnet sich  
3. Der User füllt die erforderlichen Felder aus und bestätigt seine Eingabe 
4. Der Artikel wird mit der Datenbank der Google Books API abgeglichen und die restlichen Informationen wie Cover, Zusammenfassung etc. werden ergänzt 
5. System speichert den Artikel

## Use-Case 2: Buchsuche
Der User kann ein Buch suchen. Zur Suche kann er den Titel oder die ISBN Nummer des gesuchten Buches verwenden. Desweiteren kann nach Kategorien gefiltert werden.

Case | Erläuterung 
----------|---------
Precondition| Der User muss sich Registriert haben
Success End Condition| Der User hat erfolgreich ein Buch gefunden
Failed End Condition | Der User konnte das Buch nicht finden
Primary Actors | User 
Trigger | Der User braucht ein bestimmtes Buch

**Beschreibung**  
1. Der User wählt die Funktion "Büchersuche" 
2. Die Seite zur Büchersuche mit Such-Eingabefeld öffnet sich  
3. Der User füllt das erforderlichen Felder aus und bestätigt seine Eingabe 
4. Der User schränkt seine Suche mit Hilfe von Filterfunktionen ein
5. Die Seite mit den gefundenen Büchern wird in Listenform ausgegeben.
6. Der User wählt das gesuchte Angebot

## Use-Case 3: Wishlist
Der User kann eine Wishlist anlegen und dort favorisierte Angebote von Büchern speichern, oder auch wieder entfernen.

Case | Erläuterung 
----------|---------
Precondition| Der User muss sich Registriert haben 
Success End Condition| Der User hat erfolgreich ein Buch zu seiner Wishlist hinzugefügt oder entfernt
Failed End Condition | Der User konnte das Buch nicht zu seiner Wishlist hizufügen oder es entfernen
Primary Actors | User 
Trigger | Der User möchte ein bestimmtes Angebot für einen späteren Moment speichern

**Beschreibung: Hinzufügen** 
1. Der User navigiert zu einer Artikelseite 
2. Der User nutzt auf das "Herz-Symbol" um den Artikel zu seiner Wishlist hinzuzufügen 

**Beschreibung: Entfernen**
1. Der User navigiert zu seinem Profil
2. Der User nutzt das Wishlist-Icon um auf die die Wishlist-Seite weitergeleitet zu werden
3. Der User wählt das Angebot, dass er von seiner Wishlist entfernen möchte
4. Der user nutzt die Funktion "von der Wishlist entfernen" um den Artikel von der Wishlist zu entfernen
 

## Use-Case 4: Registrieren
Ein User kann sich auf der Plattform registrieren.

Case | Erläuterung 
----------|---------
Precondition| es muss eine Datenbank existieren um Benutzer zu speichern
Success End Condition| Der User hat sich erfolgreich registriert
Failed End Condition | Der User konnte sich nicht erfolgreich registrieren
Primary Actors | User , Datenbank 
Trigger | Der User braucht ein bestimmtes Buch und möchte sich auf der Plattform umsehen

**Beschreibung**
1. Der User nutzt die Registrationsfunktion
2. Der User füllt das Registrationsformular aus 
3. Der User bestätigt seine Eingabe
4. Das System speichert die Userdaten in der Datenbank
5. Das System gibt dem User eine Registrationsbestätigung zurück