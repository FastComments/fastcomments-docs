Widget FastComments učitava se samo na domenima navedenim na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg računa. Dodajte svaki domen na kojem se stranica otvara, uključujući produkcijske, staging i preview hostove.

#### Preview URL-ovi

Aplikacija bez primarnog domena poslužuje se na `*.pressdns.com` poddomenu u preview načinu rada, a sve predmemorije su onemogućene na preview URL-ovima ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Da biste testirali FastComments na preview URL-u, dodajte taj host na stranicu za konfiguraciju domena.

#### Staging stranice

Pagely staging stranica je zasebna aplikacija sa svojim primarnim domenom, obično poddomenom poput `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Dodajte staging domen na stranicu za konfiguraciju domena.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopira i datoteke i bazu podataka, pa staging stranica klonirana iz produkcije zadržava postavke FastComments dodatka i token koji povezuje dodatak s vašim FastComments računom. Staging stranica učitava iste niti komentara kao produkcija, jer dodatak identificira svaku nit preko WordPress ID-a objave.

Od verzije 3.20.0, dodatak otkriva da stranica radi na drugoj adresi od one na koju je bio povezan. On zaustavlja sinkronizaciju komentara i korisnika na toj stranici te prikazuje obavijest u WordPress administraciji s tri opcije:

- `This is a copy`: sinkronizacija ostaje isključena, a komentari su samo za čitanje na ovoj stranici. Koristite ovo za staging stranicu.
- `The site moved`: veza se premješta na ovu adresu i sinkronizacija se ovdje nastavlja. Stranica na staroj adresi prestaje se sinkronizirati.
- `This is a new site`: stranica se odspaja od FastComments i postavljanje počinje ispočetka. Komentari u WordPressu se zadržavaju.

Dok administrator ne odabere, posjetitelji staging stranice i dalje mogu objavljivati komentare, a ti se komentari pojavljuju na produkcijskoj stranici. Izuzetak je stranica na kojoj WordPress prijavljuje tip okruženja različit od `production`. Komentari su tamo samo za čitanje dok se ne napravi izbor. Odaberite `This is a copy` nakon svakog kloniranja na novu staging adresu.

Da biste stranicu zadržali pauziranom bez obzira na njezinu adresu, dodajte `define('FASTCOMMENTS_SAFE_MODE', true);` u njezinu `wp-config.php`. Sinkronizacija ostaje isključena, a komentari samo za čitanje dok se taj redak ne ukloni.

#### Aliasni domeni

Ako stranica odgovara na dodatne domene dodane u Atomicu pod karticom `Domains` aplikacije ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), poput `www.example.com`, dodajte i svaki alias na stranicu za konfiguraciju domena.