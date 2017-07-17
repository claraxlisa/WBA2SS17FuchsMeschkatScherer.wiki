Die Publish/Subscribe Kommunikation wird über [faye](https://faye.jcoglan.com/) realisiert.

## User

* Publish
    * `/users/{id}` Publiziert wenn ein User gelöscht oder geändert wird
    * `/users/{id}/wishlist` Publiziert Änderungen an der Wishlist

* Subscribe
    * `/books` Abonniert wenn ein neues Buch eingestellt wurde
    * `/books/:isbn` Abonniert wenn ein Buch mit gewünschter ISBN eingestellt wurde

## Books

* Publish
    * `/books` Publiziert wenn ein neues Buch eingestellt wird
    * `/books/:isbn` Publiziert wenn bestimmtes Buch eingestellt wurde
* Subscribe
    * `/users/{id}/wishlist` Abonniert Änderungen an der Wishlist eines Users