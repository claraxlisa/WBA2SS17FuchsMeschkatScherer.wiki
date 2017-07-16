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

##Use Case 1: Buch einstellen
Der User kann ein Buch auf der Plattform einstellen. Dazu muss er mindestens den Buchtitel angeben, weitere Buchinformationen werden von der Google Books API bereitgestellt. Optional kann noch eine Artikelbeschreibung, der Zustand, und/oder der gewünschten Preis angegeben werden.