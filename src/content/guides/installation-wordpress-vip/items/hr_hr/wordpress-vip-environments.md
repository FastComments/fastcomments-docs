WordPress VIP aplikacija ima jedno produkcijsko okruženje i može imati neprodukcijska okruženja. Svako novo okruženje ima prigodnu domenu, poddomenu od `go-vip.net` ili `go-vip.co`. Neprodukcijsko okruženje može zadržati svoju prigodnu domenu ili koristiti prilagođenu domenu. Produkcijsko okruženje mora imati prilagođenu domenu kako bi bilo pokrenuto ([Convenience domain](https://docs.wpvip.com/domains/convenience-domains/)).

#### Sinkronizacija podataka

Sinkronizacija podataka kopira cijelu bazu podataka jednog okruženja u drugo i zamjenjuje domene izvornog okruženja onima odredišnog ([Data sync between environments](https://docs.wpvip.com/databases/data-sync-between-environments/)). Baza podataka sadrži postavke FastComments dodatka i token koji povezuje dodatak s vašim FastComments računom. Okruženje sinkronizirano iz produkcije učitava iste niti komentara kao produkcija, jer dodatak identificira svaku nit po WordPress ID-u objave.

Od verzije 3.20.0, dodatak otkriva da se stranica izvršava na drugoj adresi od one na koju je bila povezana. To otkrivanje nije pod utjecajem zamjene domene. Dodatak prestaje sinkronizirati komentare i korisnike u tom okruženju i prikazuje obavijest u WordPress administraciji s tri mogućnosti:

- `This is a copy`: sinkronizacija ostaje isključena, a komentari su samo za čitanje u ovom okruženju. Koristite ovo za neprodukcijska okruženja.
- `The site moved`: veza se premješta na ovu adresu i sinkronizacija se ovdje nastavlja. Stranica na staroj adresi prestaje se sinkronizirati.
- `This is a new site`: stranica se odspaja od FastComments i postavljanje počinje ispočetka. Komentari u WordPressu se zadržavaju.

Prije nego što se odabere mogućnost, komentari su samo za čitanje na neprodukcijskim okruženjima. `wp_get_environment_type()` tamo vraća `development`, `staging` ili `local`, a dodatak čini komentare samo za čitanje na promijenjenoj adresi u svakom tipu okruženja osim `production`.

Odabir se pohranjuje u bazu podataka okruženja. Sljedeća sinkronizacija podataka iz produkcije prepisuje ga, a obavijest se ponovno pojavljuje.

#### Zadržite neprodukcijska okruženja samo za čitanje

Da biste pauzirali FastComments na svim neprodukcijskim okruženjima bez odabira nakon svake sinkronizacije podataka, definirajte `FASTCOMMENTS_SAFE_MODE` u `/vip-config/vip-config.php`:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

S ovom konstantom postavljenom na `true`, sinkronizacija je isključena, postojeći komentari se prikazuju samo za čitanje, a obavijest nije potrebna. FastComments postavljanje ne može se dovršiti u okruženju gdje je konstanta `true`.

#### Testiranje objave na neprodukcijskom okruženju

Za testiranje objave komentara, ostavite `FASTCOMMENTS_SAFE_MODE` nedefiniranim u tom okruženju. Ako je njegova baza podataka kopirana iz povezanog produkcijskog okruženja, odaberite `This is a new site`. Zatim pokrenite postavljanje i povežite okruženje s odvojenim FastComments računom, kako testni komentari ne bi bili dodani produkcijskim nitima komentara.

#### Pokretanje stranice

Postavljanje prilagođene domene kao primarne domene u VIP Dashboardu zamjenjuje prigodnu domenu u bazi podataka. Ako je dodatak bio povezan dok je produkcijsko okruženje koristilo svoju prigodnu domenu, ovo je promjena adrese. Posjetitelji i dalje mogu objavljivati komentare na produkcijskom okruženju, ali je sinkronizacija pauzirana. Odaberite `The site moved` u WordPress administraciji da biste je nastavili.