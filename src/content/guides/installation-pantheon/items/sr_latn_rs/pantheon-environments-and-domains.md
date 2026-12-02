#### Platformski domeni

Svako Pantheon okruženje se servira na platformskom domenu:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastComments se učitava samo na domenima koji su navedeni na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg naloga. Dodajte custom domen Live sajta, kao i svaki platformski domen na kojem gledate sajt sa omogućenim FastComments-om.

#### Kod i sadržaj između okruženja

Kod se premešta nagore, od Dev do Test do Live, kroz deploy-ove. Sadržaj se premešta nadole: svako okruženje ima svoju bazu podataka i fajlove, a Test i Dev mogu biti osveženi kopijom Live baze podataka. Zato FastComments dodatak ili modul mora biti aktiviran ili omogućen na svakom okruženju, a njegova podešavanja se čuvaju po okruženju.

Kada Test ili Dev primi kopiju Live baze podataka, kopija uključuje FastComments podešavanja sačuvana na Live okruženju.

#### Niti komentara na Dev i Test

Nit komentara stranice se identifikuje po content ID-u, a ne po domenu. WordPress dodatak koristi post ID, a Drupal modul koristi `drupal-<entity type>-<entity ID>` osim ako polje definiše custom identifikator. Kada Dev ili Test ima kopiju Live baze podataka i koristi isti FastComments nalog, post na Dev ili Test prikazuje istu nit komentara kao na Live, a komentari objavljeni tamo se pojavljuju na Live. Obrišite test komentare u FastComments moderacionom dashboard-u.

Na WordPress-u, kopirana baza podataka takođe sadrži token koji povezuje dodatak sa FastComments-om, pa Dev ili Test sajt vodi svoju sinhronizaciju komentara sa istim nalogom. Deaktivirajte dodatak na Dev i Test kada se ne testira. Deaktivacija uklanja token iz baze podataka tog okruženja i zaustavlja sinhronizaciju tamo. To ne menja Live.

#### Uspavana okruženja

Pantheon Cron se ne izvršava na okruženjima koja su neaktivna i ugašena. Na WordPress-u, sinhronizacija dodatka ne radi na okruženju dok je ono ugašeno. Vidžet ne zavisi od cron-a.