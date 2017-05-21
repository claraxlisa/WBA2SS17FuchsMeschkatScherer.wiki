# API Analysen

## Analyse des Web Service "[Open Movie Database](https://www.omdbapi.com/) (OMDb)"

### Wer bietet den Service an?
Die API wurde von Brian Fritz erstellt, die Informationen werden jedoch von den Nutzern bereitgestellt und gepflegt.

### Was ist die hauptsächliche Funktionalität des Service?
OMDb stellt Informationen über Filme und die zugehörigen Bewertungen von verschiedenen Seiten wie imdb, Rotten Tomatoes und Metacritic zur Verfügung.

Anfragen an:
`http://www.omdbapi.com/?apikey=[yourkey]&`

Anfragen können noch mithilfe von Parametern erweitert werden:

Parameter | Beschreibung
--------- | ------------
i         | IMDb ID
t         | Film Titel
r         | Rückgabewert Json/XML

Bsp:  

Request: 
```http://www.omdbapi.com/?t=Godzilla```

Response:
```
{"Title":"Godzilla","Year":"2014","Rated":"PG-13","Released":"16 May 2014","Runtime":"123 min","Genre":"Action, Adventure, Sci-Fi","Director":"Gareth Edwards","Writer":"Max Borenstein (screenplay), Dave Callaham (story), Ishirô Honda (based on the character created by), Takeo Murata (based on the character created by), Shigeru Kayama (based on the character created by)","Actors":"Aaron Taylor-Johnson, CJ Adams, Ken Watanabe, Bryan Cranston","Plot":"The world is beset by the appearance of monstrous creatures, but one of them may be the only one who can save humanity.","Language":"English, Japanese","Country":"USA, Japan","Awards":"6 wins & 30 nominations.","Poster":"https://images-na.ssl-images-amazon.com/images/M/MV5BN2E4ZDgxN2YtZjExMS00MWE5LTg3NjQtNTkxMzJhOTA3MDQ4XkEyXkFqcGdeQXVyMTQxNzMzNDI@._V1_SX300.jpg","Ratings":[{"Source":"Internet Movie Database","Value":"6.4/10"},{"Source":"Rotten Tomatoes","Value":"74%"},{"Source":"Metacritic","Value":"62/100"}],"Metascore":"62","imdbRating":"6.4","imdbVotes":"317,621","imdbID":"tt0831387","Type":"movie","DVD":"N/A","BoxOffice":"$172,962,996","Production":"Warner Bros Pictures","Website":"http://godzillamovie.com","Response":"True"}```
```





### Was sind wesentliche Elemente des Vertrages: z.B. Kosten, Datenschutz, Nutzungsrechte
Die OMDb API ist unter der [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) lizensiert. Der Web Service ist kostenlos und darf in jeglicher Form geteilt oder verändert werden, solange der Service nicht für kommerzielle Zwecke eingesetzt wird. Außerdem muss unter der CC 4.0 Lizenz Autor und Web Service namentlich erwähnt werden, die Lizenz muss verlinkt werden und es muss angegeben werden, ob Veränderungen vorgenommen wurden.

## Analyse des Web Service "[Google Books](https://books.google.de)"
### Google Books API

**Ziel** : 
Digitalisierte Bücher suchen, organisieren und an personalisierte Bibliotheken anpassen. Ist gedacht für Entwickler die eine Anwendung schreiben willen die mit Google Books API interagieren soll. 

### Google Books Konzept: 
Google Books wurde auf der Basis von vier einfachen Konzepten entwickelt.

- **Volume** : ein Volume repräsentiert die Daten die Google Books von einem Buch oder einem Magazin besitzt. Es ist die Hauptressource im Books API, alle anderen Ressourcen beinhalten oder annotieren ein Volume.
- **Bookshelf** : ein bookshelf ist eine Sammlung von Volumes. Google Books bietet für jeden Benutzer eine Reihe von vordefinierten Bookshelfs, von denen einige vollständig vom Benutzer verwaltet werden, andere automatisch auf Grundlage der Benutzeraktivität ausgefüllt werden und wieder andere gemischt sind. Benutzer können andere Bookshelfs erstellen, ändern oder löschen, die immer mit Volumes manuell gefüllt werden. Bookshelfs können vom Benutzer privat oder öffentlich gemacht werden.
- **Review** : eine Review eines Volumes eine Kombination aus einer Sternbewertung und / oder einem Text. Ein Benutzer kann eine Review pro Volume einreichen. Reviews sind auch von externen Quellen erhältlich und werden entsprechend zugeschrieben.
- **Reading Position** : eine Reading Position zeigt die letzte Leseposition in einem Volume für einen Benutzer an. Ein Benutzer kann nur eine Leseposition pro Volume haben. Wenn der Benutzer das Volume noch nicht geöffnet hat, dann gibt es noch keine Leseposition. Die Leseposition kann detaillierte Positionsinformationen bis zur Auflösung eines Wortes speichern. Diese Information ist für den Benutzer immer privat.

### Books API Data Model
Eine Ressource ist eine individuelle Datenentität mit einer eindeutigen Kennung. Die Books API arbeitet auf zwei Arten von Ressourcen, basierend auf den oben beschriebenen Konzepten:

- **Volume-Ressource**: Stellt ein Volume dar.
- **Bookshelf-Ressource**: Stellt ein einziges Bookshelf für einen bestimmten Benutzer dar.

Google stellt für jeden Benutzer eine Reihe von vordefinierten Bookshelfs zur Verfügung:
Favoriten, Gekauft, zu Lesen, grade Lesend, Bewertet, zuletzt angesehen, meine eBooks, Bücher für Sie.

### Books API Operations

Operation | Beschreibung | Rest HTTP mapping
--------- | ------------ | ------------------
**list**        | listet eine Teilmenge von Ressourcen innerhalb einer Sammlung | **GET** on a collection URI.
**insert**      | Fügt eine neue Ressource in eine Sammlung ein (Erstellen einer neuen Ressource)| **POST** on a collection URI, where you pass in data for a new resource.
**get**         | Ruft eine bestimmte Ressource ab | **GET** on resource URI
**update**      | Aktualisiert eine bestimmte Ressource | **PUT** on resource URI, where you pass in data for the updated resource.
**delete**      | Löscht eine bestimmte Ressource | **DELETE** on resource URI, where you pass in data for the resource to be deleted.

### Calling styles

Es gibt folgende Möglichkeiten die API einzubinden:

- REST direkt verwenden
- Verwenden von REST aus JavaScript (kein serverseitiger Code erforderlich)






## Amazon API

Die Amazon API bietet viele Möglichkeiten. Von der Anzeige kompletter Suchergebnisse zu einem Keyword auf der eigenen Webseite, bis hin zu funktionierenden Warenkörben. Die API erlaubt den Zugriff auf (fast) alle Angaben, die Amazon zu einem Artikel anbietet.

### Vorgehensweise

Alle wichtigen Infos zum Artikel holen wir uns also durch direkte Anfragen von der Amazon API. Um aber diese Informationen finden zu können, benötigt man die ASIN des Artikels. Die ASIN ist ein Code, den Amazon für jeden im Sortiment erhältlichen Artikel vergibt. Ähnlich wie eine ISBN oder EAN-Nummer.

Leider kann man nicht einfach die ASIN an Amazon senden und hoffen alle relevanten Infos zum Artikel zu erhalten. Amazon hat ein extrem umfangreiches Sortiment und nicht alle Angaben sind für alle Produkte nötig.Um den Datenverkehr in Grenzen zu halten, lassen sich spezielle „Response Groups“ abfragen, die mehr oder weniger unterschiedliche Ergebnisse liefern.
Bei den verschiedenen Response Groups gibt es auch noch Untergruppen. Diese Untergruppen sind fest in der jeweiligen Response Group verankert und werden immer automatisch mitgeliefert. Dazu gehören zum Beispiel die Artikelbilder. Man muss also für die Artikelbilder keine weiteren Request an die API senden.

```
<?php
include ("../inc/config.php"); //Datenbankverbindung herstellen
 
//Amazon-Keys und Affiliate-ID
define('AWS_API_KEY', 'DEIN_API_KEY');
define('AWS_API_SECRET_KEY', 'DEIN_SECRET_API_KEY');
define('AWS_ASSOCIATE_TAG', 'deine-amazon-id-21');
 
include('aws_signed_request.php'); //Datei inkludieren
 
$sql = "select * from artikel"; //SQL-Abfrage beginnen
$result = mysqli_query($db,$sql);
 
while ($zeile = mysqli_fetch_array($result))
{
$asin = $zeile[asin];
 
// generate signed URL
$request = aws_signed_request('de', array(
        'Operation' => 'ItemLookup',
        'ItemId' => $asin,
        'ResponseGroup' => 'Large'), AWS_API_KEY, AWS_API_SECRET_KEY, AWS_ASSOCIATE_TAG);
 
// do request (you could also use curl etc.)
$response = @file_get_contents($request);
 
if ($response === FALSE) {
    echo "Request failed.\n";
} else {
    // parse XML
    $pxml = simplexml_load_string($response);
    if ($pxml === FALSE) {
        echo "Response could not be parsed.\n";
    } else {
 
            $titel = $pxml->Items->Item->ItemAttributes->Title;
			}
}
 
 
};
```

Dieser Code speichert die drei Angaben für Amazon in Konstanten. Dort müssen natürlich die von Amazon erhaltenen Schlüssel und die Tracking-ID eingetragen werden.
Danach wird die aws_signed_request.php inkludiert, die mit diesen Angaben gleich den Aufruf bei der Amazon-API vollbringt.
Aus unserer Datenbanktabelle Artikel lesen wir mit „SELECT * from Artikel“ alle Zeilen aus, die durch die darauf folgende While-Schleife nun Zeile für Zeile abgearbeitet wird.

### Struckturbaum

War die Anfrage an die Amazon-API von Erfolg gekrönt, befindet sich die Antwort im Array $pxml. Um diese nun aus dem Array heraus nutzen zu können, muss man sich die Position erstmal heraus suchen. Da die Antwort im Prinzip aus einer XML-Datei besteht, kann man sich natürlich da durch wühlen.

Alternativ lassen sich die Positionen aber auch in der Amazon-Dokumentation rausfinden. Dazu muss in der Liste der möglichen Response Groups die verwendete (hier Large) ausgewählt und dann das betreffende Element angeklickt werden. Am unteren Rand der Seite befindet sich ein XML-Beispielcode, der den Aufbau und damit quasi die Pfade zum auserwählten Element darstellt.

Das obige Beispiel wird ab $titel mit folgenden Anweisungen ergänzt:

```
$titel = $pxml->Items->Item->ItemAttributes->Title;
$preis = $pxml->Items->Item->OfferSummary->LowestNewPrice->FormattedPrice;
$smallimage = $pxml->Items->Item->SmallImage->URL;
$mediumimage = $pxml->Items->Item->MediumImage->URL;
$largeimage = $pxml->Items->Item->LargeImage->URL;
$link = $pxml ->Items->Item->DetailPageURL;
$feature1 = $pxml ->Items->Item->ItemAttributes->Feature[0];
$feature2 = $feature . $pxml ->Items->Item->ItemAttributes->Feature[1];
$feature3 = $feature . $pxml ->Items->Item->ItemAttributes->Feature[2];
$feature4 = $feature . $pxml ->Items->Item->ItemAttributes->Feature[3];
```

### Datenbank

Ist die Datenbanktabelle einsatzbereit, müssen die noch leeren Felder jetzt mit den Daten aus der Amazon API gefüllt werden.
Die while-Schleife sorgt dafür, dass auch wirklich jede ASIN aus der Datenbank an Amazon gesendet wird und die passenden Daten geliefert werden.
Dummerweise läuft die Schleife bisher jetzt nur durch, speichert aber die gelieferten Daten noch nicht in der Datenbank ab. Um das zu bewerkstelligen, wird der Update-Befehl von MySQL verwendet, denn der Datensatz besteht ja schon und soll nicht erneut angelegt werden.
Vor der schließenden, geschweiften Klammer der while-Schleife wird nun das Update des Datensatzes in der Datenbanktabelle durchgeführt.

```
$insert = "update artikel set name = '$titel', preis = '$preis', link = '$link', feature1 = '$feature1', feature2 = '$feature2', feature3 = '$feature3', feature4 = '$feature4', smallimage = '$smallimage', mediumimage = '$mediumimage', largeimage = '$largeimage' where asin = '$asin'";
mysqli_query($db,$insert);
```

Mit den so erstellten Daten lassen sich die Produkte von Amazon in neuem Gewand auf der eigenen Webseite darstellen.
