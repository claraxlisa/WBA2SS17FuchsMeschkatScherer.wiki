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