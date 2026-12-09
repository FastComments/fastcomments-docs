Widget FastComments učitava se samo na domenima navedenim na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg računa. Dodajte svaki domen na kojem se stranica otvara.

#### Domeni okruženja

WP Engine stranica može imati Production, Staging i Development okruženja. Svako okruženje ima zadanu domenu u formatu `environmentname.wpenginepowered.com` ([Upravljanje stranicama i okruženjima](https://wpengine.com/support/environments/)). Dodajte sljedeće na stranici za konfiguraciju domena:

- Prilagođene domene produkcijskog okruženja, poput `example.com` i `www.example.com`.
- Domena `environmentname.wpenginepowered.com` svakog staging ili development okruženja u kojem je dodatak aktivan.
- Domena `environmentname.wpenginepowered.com` produkcijskog okruženja, ako se stranica otvara na toj domeni prije nego što je prilagođena domena usmjerena na nju.

#### Kopiranje okruženja

Kopija napravljena pomoću `Push to` ili `Pull from` u User Portalu uključuje bazu podataka kada odaberete `Full` ili `Custom` s odabranim tablicama baze podataka ([Kopiranje okruženja](https://wpengine.com/support/copy-site/)). Baza podataka sadrži postavke dodatka FastComments i token koji povezuje dodatak s vašim FastComments računom. Staging okruženje kopirano s produkcije učitava iste niti komentara kao produkcija, jer dodatak identificira svaku nit preko WordPress ID-a objave.

Od verzije 3.20.0, dodatak otkriva da stranica radi na drugoj adresi od one na koju je bio povezan. Prestaje sinkronizirati komentare i korisnike u tom okruženju i prikazuje obavijest u WordPress administraciji s tri opcije:

- `This is a copy`: sinkronizacija ostaje isključena, a komentari su samo za čitanje u ovom okruženju. Koristite ovo za staging i development okruženja.
- `The site moved`: veza se premješta na ovu adresu i sinkronizacija se ovdje nastavlja. Stranica na staroj adresi prestaje se sinkronizirati.
- `This is a new site`: stranica se odvaja od FastComments i postavljanje počinje ispočetka. Komentari u WordPressu se zadržavaju.

Dok administrator ne odabere, posjetitelji kopije i dalje mogu objavljivati komentare, a ti se komentari pojavljuju na produkcijskoj stranici. Izuzetak je okruženje u kojem WordPress prijavljuje tip okruženja različit od `production`. Komentari su tamo samo za čitanje prije nego što se odabere opcija. Odaberite `This is a copy` nakon prvog kopiranja produkcije u okruženje.

Promjena WordPress adrese produkcijskog okruženja s njegove domene `environmentname.wpenginepowered.com` na prilagođenu domenu nakon što je dodatak bio povezan također se smatra promjenom adrese. Komentari u međuvremenu nastavljaju raditi na produkcijskom okruženju. Odaberite `The site moved` za nastavak sinkronizacije.

Da biste okruženje zadržali pauziranim bez obzira na njegovu adresu, dodajte `define('FASTCOMMENTS_SAFE_MODE', true);` u njegovu `wp-config.php`. Sinkronizacija ostaje isključena, a komentari samo za čitanje dok se taj redak ne ukloni.

WP Engine konfiguracije poput izuzetaka iz predmemorije ne kopiraju se između okruženja. Provjerite prekidač `Alternate cron` na svakom okruženju posebno.