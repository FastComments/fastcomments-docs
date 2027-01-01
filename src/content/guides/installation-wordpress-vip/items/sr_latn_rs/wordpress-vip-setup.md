Podesite na produkcionom okruženju, jer njegova baza podataka sadrži trenutne komentare sajta.

U WordPress admin panelu kliknite na `FastComments` u meniju. Podešavanje zahteva korisnika sa `manage_options` mogućnošću, na primer administratora. Pita da li je vaš nalog u EU, povezuje sajt sa FastComments nalogom i može da otpremi postojeće WordPress komentare sajta. Držite stranicu za podešavanje otvorenom dok se otpremanje ne završi. Svaki korak podešavanja je opisan u [WordPress vodiču](/guide-installation-wordpress.html).

Ako sajt još nije lansiran, postavite njegov prilagođeni domen kao primarni domen pre pokretanja podešavanja. Plugin beleži adresu sajta kada se poveže, a kasnija promena adrese pauzira sinhronizaciju dok administrator to ne potvrdi. Pogledajte [Environments and Data Sync](#wordpress-vip-environments).

#### Izvorni WordPress komentari

Nakon što je podešavanje završeno, FastComments vidžet se prikazuje umesto sekcije za komentare teme. Zahtevi ka `wp-comments-post.php` i kreiranje komentara putem WordPress REST API-ja se odbijaju sa `403` odgovorom. Komentari se moderišu u FastComments, a stavka `Comments` u WordPress admin meniju se zamenjuje sa `FastComments`.

Spam pluginovi koji filtriraju izvornu WordPress formu za komentare, poput Akismet-a, ne proveravaju komentare poslate kroz FastComments. FastComments ima svoju [detekciju spama](/guide-moderation.html#spam-detection).

Post sa isključenom opcijom `Allow comments` u WordPress-u prikazuje svoje postojeće komentare kao samo za čitanje ako tema ispisuje svoj šablon komentara za taj post.