Pokrenite postavljanje na produkcijskom okruženju, jer njegova baza podataka sadrži trenutne komentare stranice.

U WordPress administraciji kliknite `FastComments` u izborniku. Postavljanje zahtijeva korisnika s mogućnošću `manage_options`, primjerice administratora. Pita je vaš račun u EU-u, povezuje stranicu s FastComments računom i može učitati postojeće WordPress komentare stranice. Držite stranicu postavljanja otvorenom dok učitavanje ne završi. Svaki korak postavljanja opisan je u [WordPress vodiču](/guide-installation-wordpress.html).

Ako stranica još nije objavljena, postavite njezinu prilagođenu domenu kao primarnu domenu prije pokretanja postavljanja. Dodatak bilježi adresu stranice prilikom povezivanja, a kasnija promjena adrese pauzira sinkronizaciju dok je administrator ne potvrdi. Pogledajte [Environments and Data Sync](#wordpress-vip-environments).

#### Izvorni WordPress komentari

Nakon što je postavljanje dovršeno, FastComments widget prikazuje se umjesto odjeljka za komentare teme. Zahtjevi na `wp-comments-post.php` i stvaranje komentara putem WordPress REST API-ja odbijaju se s `403` odgovorom. Komentari se moderiraju u FastCommentsu, a stavka `Comments` u izborniku WordPress administracije zamjenjuje se stavkom `FastComments`.

Plugini za spam koji filtriraju izvorni WordPress obrazac za komentare, poput Akismeta, ne provjeravaju komentare objavljene putem FastCommentsa. FastComments ima vlastito [otkrivanje spama](/guide-moderation.html#spam-detection).

Objava s isključenom opcijom `Allow comments` u WordPressu prikazuje svoje postojeće komentare samo za čitanje ako tema ispisuje predložak komentara za tu objavu.