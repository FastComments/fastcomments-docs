#### Kinsta Domeni

FastComments se učitava samo na domenima koji su navedeni na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg naloga. Dodajte svaki domen sa kog se sajt servira:

- Prilagođeni domen sajta, na primer `example.com`.
- Privremeni domen, `sitename.kinsta.cloud`, ako ga koriste posetioci ili testeri. Naveden je u MyKinsta na stranici `Domains` sajta.
- Domeni staging okruženja, ako testirate FastComments na stagingu. Standardna staging okruženja koriste `stg-sitename-environmentname.kinsta.cloud`, a premium staging okruženja koriste `env-sitename-environmentname.kinsta.cloud`. Starija staging okruženja mogu koristiti `staging-sitename.kinsta.cloud`.

#### Staging Okruženja

Kinsta staging okruženje je kopija sajta uživo. Kinsta keš celih stranica je podrazumevano onemogućen na stagingu, a server cron poslovi okruženja uživo nisu aktivni na stagingu ([Kinsta Dokumentacija: Staging Okruženja](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

Kada se staging okruženje kreira sa sajta uživo na kome već radi FastComments, kopirana baza podataka uključuje podešavanja dodatka i token koji ga povezuje sa vašim FastComments nalogom.

Dodatak identifikuje nit komentara objave prema njenom ID-ju objave, a ne prema domenu. Objava na staging kopiji sajta prikazuje istu nit komentara kao objava uživo, a komentari objavljeni na stagingu pojavljuju se uživo. Obrišite test komentare u FastComments moderacionom kontrolnom panelu.

Kopirani token omogućava staging sajtu da vodi sopstvenu sinhronizaciju komentara sa istim nalogom. Deaktivirajte dodatak na stagingu kada se ne testira. Njegova deaktivacija uklanja token iz staging baze podataka i zaustavlja sinhronizaciju tamo. To ne menja sajt uživo.

#### Guranje Staginga na Live

Kinsta može da gura fajlove, bazu podataka ili oboje sa staginga na live. Guranje baze podataka zamenjuje bazu uživo, a komentari i druge izmene napravljene na sajtu uživo od kada je staging okruženje kreirano se gube.

Da biste preneli FastComments dodatak sa staginga na live, gurajte samo `Files`, zatim aktivirajte dodatak i pokrenite FastComments podešavanje na sajtu uživo. Pokretanje podešavanja na live sajtu otprema trenutne komentare sajta uživo.