FastComments vidžet se učitava samo na domenima navedenim na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg naloga. Dodajte svaki domen na kojem se sajt otvara, uključujući produkcijske, staging i preview hostnamove.

#### Preview URL-ovi

Aplikacija bez primarnog domena se u preview režimu servira na `*.pressdns.com` poddomenu, i svo keširanje je onemogućeno na preview URL-ovima ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Da testirate FastComments na preview URL-u, dodajte taj hostname na stranicu za konfiguraciju domena.

#### Staging Sajtovi

Pagely staging sajt je zasebna aplikacija sa sopstvenim primarnim domenom, obično poddomenom poput `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Dodajte staging domen na stranicu za konfiguraciju domena.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopira i fajlove i bazu podataka, tako da staging sajt kloniran iz produkcije zadržava podešavanja FastComments plugin-a i token koji povezuje plugin sa vašim FastComments nalogom. Staging sajt učitava iste niti komentara kao produkcija, jer plugin identifikuje svaku nit po WordPress post ID-u.

Od verzije 3.20.0, plugin otkriva da sajt radi na drugoj adresi od one na kojoj je bio povezan. On zaustavlja sinhronizaciju komentara i korisnika na tom sajtu i prikazuje obaveštenje u WordPress admin panelu sa tri opcije:

- `This is a copy`: sinhronizacija ostaje isključena i komentari su samo za čitanje na ovom sajtu. Koristite ovo za staging sajt.
- `The site moved`: veza se premešta na ovu adresu i sinhronizacija se ovde nastavlja. Sajt na staroj adresi prestaje sa sinhronizacijom.
- `This is a new site`: sajt se odspaja od FastComments i podešavanje počinje iznova. Komentari u WordPress-u se zadržavaju.

Dok administrator ne izabere, posetioci staging sajta i dalje mogu objavljivati komentare, i ti komentari se pojavljuju na produkcijskom sajtu. Izuzetak je sajt na kojem WordPress prijavljuje tip okruženja različit od `production`. Komentari su tamo samo za čitanje dok se ne izabere opcija. Birajte `This is a copy` nakon svakog kloniranja na novu staging adresu.

Da zadržite sajt pauziran bez obzira na njegovu adresu, dodajte `define('FASTCOMMENTS_SAFE_MODE', true);` u njegov `wp-config.php`. Sinhronizacija ostaje isključena i komentari su samo za čitanje dok se ta linija ne ukloni.

#### Aliasi Domena

Ako sajt odgovara na dodatne domene dodate u Atomic-u pod `Domains` tabom aplikacije ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), poput `www.example.com`, dodajte i svaki alias na stranici za konfiguraciju domena.