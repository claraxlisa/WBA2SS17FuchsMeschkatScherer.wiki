Die Publish/Subscribe Kommunikation wird über [faye](https://faye.jcoglan.com/) realisiert.

## User

* Publish
    * `/users/{id}` publiziert wenn ein User gelöscht oder geändert wird
    * `/users/{id}/wishlist` publiziert Änderungen an der Wishlist

* Subscribe
    * `/books` abonniert wenn ein neues Buch eingestellt wurde
    * `/books/:isbn` abonniert wenn ein Buch mit gewünschter ISBN eingestellt wurde

## Books

* Publish
    * `/books` publiziert wenn ein neues Buch eingestellt wird
    * `/books/:isbn` publiziert wenn bestimmtes Buch eingestellt wurde
* Subscribe
    * `/users/{id}/wishlist` abonniert Änderungen an der Wishlist eines Users