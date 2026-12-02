#### Domeni platforme

Svako Pantheon okruženje poslužuje se na domenu platforme:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastComments se učitava samo na domenima navedenim na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg računa. Dodajte prilagođenu domenu Live stranice te svaku domenu platforme na kojoj gledate stranicu s omogućenim FastCommentsom.

#### Kod i sadržaj između okruženja

Kod se premješta od Dev do Test do Live putem deployeva. Sadržaj se premješta prema dolje: svako okruženje ima vlastitu bazu podataka i datoteke, a Test i Dev mogu se osvježiti kopijom Live baze podataka. FastComments dodatak ili modul stoga mora biti aktiviran ili omogućen na svakom okruženju, a njegove su postavke pohranjene po okruženju.

Kada Test ili Dev primi kopiju Live baze podataka, kopija uključuje FastComments postavke spremljene na Liveu.

#### Niti komentara na Dev i Test

Nit komentara stranice identificira se pomoću content ID-a, a ne domene. WordPress dodatak koristi post ID, a Drupal modul koristi `drupal-<entity type>-<entity ID>` osim ako polje ne postavlja prilagođeni identifikator. Kada Dev ili Test ima kopiju Live baze podataka i koristi isti FastComments račun, objava na Dev ili Test prikazuje istu nit komentara kao na Liveu, a komentari objavljeni tamo pojavljuju se na Liveu. Izbrišite testne komentare u FastComments nadzornoj ploči za moderaciju.

Na WordPressu, kopirana baza podataka također sadrži token koji povezuje dodatak s FastCommentsom, pa Dev ili Test stranica vodi vlastitu sinkronizaciju komentara s istim računom. Deaktivirajte dodatak na Dev i Test kada se ne testira. Njegova deaktivacija uklanja token iz baze podataka tog okruženja i zaustavlja sinkronizaciju tamo. Ne mijenja Live.

#### Uspavana okruženja

Pantheon Cron ne radi na okruženjima koja su mirovanju i koja su se ugasila. Na WordPressu, sinkronizacija dodatka ne radi na okruženju dok je ono ugašeno. Widget ne ovisi o cronu.