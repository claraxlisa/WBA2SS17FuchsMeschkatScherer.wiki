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

## [Use Cases](https://github.com/claraxlisa/WBA2SS17FuchsMeschkatScherer/wiki/Use-Cases)
## [Proof of Concept](https://github.com/claraxlisa/WBA2SS17FuchsMeschkatScherer/wiki/Proof-of-Concept)
## [REST Spezifikationen](https://github.com/claraxlisa/WBA2SS17FuchsMeschkatScherer/wiki/REST-Spezifikation)
## [Topic Modellierung](https://github.com/claraxlisa/WBA2SS17FuchsMeschkatScherer/wiki/Topic-Modellierung)
## [Dienstgeber und Dienstnutzer](https://github.com/claraxlisa/WBA2SS17FuchsMeschkatScherer/wiki/SRP-Analyse)

## Vorgehensweise und Irrwege

Im Folgenden soll der Arbeitsprozess im Verlauf des Projektes beschreiben
und aufgetretene Schwierigkeiten aufgezeigt werden.
Das Vorgehen orientierte sich größtenteils an den Meilensteinen des 
Workshops. Aufgaben die während der Workshop Termine nicht erledigt 
werden konnten, wurden außerhalb der Termine erarbeitet.
Der Prozess zur Erstellung und Bearbeitung des Projekts kann in die 
folgenden Phasen eingeteilt werden:

### _Die Ideenfindung_
für die Realisierung des Projekts benötigten wir eine passende Idee die den 
Anforderungen entsprechen würde. Das System sollte nach den Prinzipien 
von REST (Representational State Transfer) entwickelt werden und über einen 
Dienstgeber und einen Dienstnutzer verfügen. Letzten Endes haben wir uns 
für ein Bücher Verkaufsportal für Studenten entscheiden.

### _Dienstgeber und Dienstnutzer_
Auf die Projektidee folgt die Implementierung. Die Definition der 
erforderlichen Ressourcen des Systems und deren Implementierung als auch 
Nutzung wurden zuerst umgesetzt. Dies wurde beispielsweise durch die 
Erstellung von Tabellen für die REST-Ressourcen und ihre HTTP-Methoden 
sowie deren Code-Umsetzung verwirklicht. Im Anschluss konnte schließlich 
der Dienstnutzer realisiert werden.

### _REST-Konformität_
Da die REST-Prinzipien als Vorgabe für die Realisierung galten, wurden diese 
als Orientierung genutzt.

### _Client Umsetzung_
Um dem System eine Basis zu liefern, haben wir uns in der Realisierungsphase für eine Webseite entschieden. So können sämtliche Funktionen präsentiert und ausgeführt werden. Diese galt es zu erstellen und zu gestalten. Während der Umsetzung gab es einige Irrwege und Probleme, die zu bewältigen waren.
Eine Schwierigkeit bestand darin, mit den neuen Prinzipen und Techniken umzugehen. Beispielsweise hatten wir zu Beginn große Probleme damit die Datenhaltung zu implementieren. Aufgrund dieser und weiterer Probleme befand sich das System in ständiger Weiterentwicklung. Wegen von unzureichenden Informationen benötigte diese Implementierung sehr viel Zeit, was zur Schmälerung der umgesetzten Funktionalitäten zu einem bestimmten Zeitpunkt führte.  

# Fazit

Im Folgenden soll das Projekt kritisch reflektiert werden. Dabei ist zu sagen, dass das Projekt zum derzeitigen Zeitpunkt noch nicht abgeschlossen ist.
Es werden nachträglich noch Funktionen implementiert und die Dokumentation weitergeführt sowie vervollständigt. Wie bereits oben unter dem Unterpunkt _Vorgehensweise und Irrwege_ erwähnt, haben sich die Implementierung der Datenhaltung so wie die der Routen Auslagerung auf einen Webserver leicht verzögert. Dies war hauptsächlich auf die Unerfahrenheit der Teammitglieder und der verwirrenden Nummerierung der Screencasts zurückzuführen. 
Obwohl zu Beginn des Projekts geplant war eine Vorschläge-Option basierend auf den Artikeln auf der Wishlist zu implementieren, hat sich diese jedoch als zu Zeitaufwändig erwiesen und wurde deshalb verworfen.Deshalb wurde diese durch eine Vorschläge-Option basierend auf einem Counter ersetzt, welcher dem User die beliebtesten Artikel aufzeigt.

In den Semesterferien werden wir noch weiter am Projekt arbeiten und dieses erweitern und verfeinern. Folgende Implementierungen sind noch für die Ferienzeit geplant:

* Die Detailseite für die Einzelnen Bücher ist bisher nur in JSON verfügbar, soll aber noch realisiert werden. Auf der Detailseite des Buches findet man dann die Informationen zum Buch, sowie die Informationen vom Verkäufer (Buch Zustand, Preis etc..)
* Auf der Buchseite wird Angezeigt, ob dieses gerade Verfügbar oder bereits Verkauft ist. (Online/Offline)
* Eine Wishlist wird erstellt und der Benutzer bekommt eine Meldung, sobald ein von Ihm gewünschtes Buch wieder verfügbar ist (Weiterentwicklung von Pub/Sub mit faye)
* Die Buttons (recommend/delete) auf der Seite werden lauffähig sein
* Die Anwendungslogik weiterentwickeln:
    * Bücher sollen entweder bewertbar sein, und der Dienstnutzer errechtnet die durchschnittlichen Buchbewertungen, oder
    * Bücher erhalten einen 'recommendedCounter' und das System sortiert, welche Bücher am häufigsten Empfohlen wurden

## Arbeitsmatrix

Aufgabe | Fabian Fuchs | Clara Meschkat | Eugen Scherer
----------|--------- | ------- | ----------
Projektidee |33,33%|33,33%|33.33%
Exposé |40%|30%|30%
Wiki |30%|40%|30%
Implementierung des Dienstgebers |25%|25%|50%
Implementierung des Dienstnutzers |40%|30%|30%
Dokumentation |30%|40%|30%
**Zusammenfassung** |33,33%|33,33%|33,33%