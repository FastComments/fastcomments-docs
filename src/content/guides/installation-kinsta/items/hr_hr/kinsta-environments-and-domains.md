#### Kinsta domene

FastComments se učitava samo na domenama navedenim na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg računa. Dodajte svaku domenu s koje se stranica poslužuje:

- Prilagođena domena stranice, na primjer `example.com`.
- Privremena domena, `sitename.kinsta.cloud`, ako je koriste posjetitelji ili testeri. Navedena je u MyKinsta na stranici `Domains` stranice.
- Domene staging okruženja, ako testirate FastComments na stagingu. Standardna staging okruženja koriste `stg-sitename-environmentname.kinsta.cloud`, a premium staging okruženja koriste `env-sitename-environmentname.kinsta.cloud`. Starija staging okruženja mogu koristiti `staging-sitename.kinsta.cloud`.

#### Staging okruženja

Kinsta staging okruženje je kopija live stranice. Kinsta predmemorija cijele stranice onemogućena je na stagingu prema zadanim postavkama, a cron poslovi poslužitelja live okruženja nisu aktivni na stagingu ([Kinsta dokumentacija: Staging okruženja](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

Kada se staging okruženje stvori s live stranice na kojoj već radi FastComments, kopirana baza podataka uključuje postavke dodatka i token koji ga povezuje s vašim FastComments računom.

Dodatak identificira nit komentara objave prema njezinom ID-u objave, a ne prema domeni. Objava na staging kopiji stranice prikazuje istu nit komentara kao objava na live stranici, a komentari objavljeni na stagingu pojavljuju se na live stranici. Izbrišite testne komentare u nadzornoj ploči za moderaciju FastComments.

Kopirani token omogućuje staging stranici da pokreće vlastitu sinkronizaciju komentara s istim računom. Deaktivirajte dodatak na stagingu kada se ne testira. Njegova deaktivacija uklanja token iz staging baze podataka i zaustavlja sinkronizaciju tamo. Ne mijenja live stranicu.

#### Pushanje staginga na live

Kinsta može pushati datoteke, bazu podataka ili oboje sa staginga na live. Pushanje baze podataka zamjenjuje live bazu podataka, a komentari i druge promjene napravljene na live stranici od stvaranja staging okruženja bit će izgubljeni.

Za premještanje FastComments dodatka sa staginga na live, pushajte samo `Files`, zatim aktivirajte dodatak i pokrenite FastComments postavu na live stranici. Pokretanje postave na live stranici učitava trenutne komentare live stranice.