FastComments widget učitava se samo na domenima navedenim na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg računa. Dodajte svaki domen na kojem se stranica otvara.

#### Domeni okruženja

WP Engine stranica može imati Production, Staging i Development okruženja. Svako okruženje ima zadani domen u formatu `environmentname.wpenginepowered.com` ([Upravljanje stranicama i okruženjima](https://wpengine.com/support/environments/)). Dodajte sljedeće na stranici za konfiguraciju domena:

- Prilagođene domene produkcijskog okruženja, kao što su `example.com` i `www.example.com`.
- Domen `environmentname.wpenginepowered.com` svakog staging ili development okruženja u kojem je dodatak aktivan.
- Domen `environmentname.wpenginepowered.com` produkcijskog okruženja, ako se stranica otvara na tom domenu prije nego što je prilagođena domena usmjerena na nju.

#### Kopiranje okruženja

Kopija napravljena pomoću `Push to` ili `Pull from` u User Portalu uključuje bazu podataka kada odaberete `Full` ili `Custom` s odabranim tablicama baze podataka ([Kopiranje okruženja](https://wpengine.com/support/copy-site/)). Baza podataka sadrži postavke FastComments dodatka, pa staging okruženje kopirano iz produkcije koristi isti FastComments račun i učitava iste niti komentara kao produkcija, jer dodatak identificira svaku nit preko WordPress ID-a objave. Komentari objavljeni na stagingu pojavljuju se na produkcijskoj stranici. Uklonite testne komentare s FastComments stranice za moderaciju nakon testiranja.

Kopirana baza podataka također sadrži token koji povezuje dodatak s FastComments, pa kopija izvodi vlastitu sinkronizaciju komentara s istim računom. Deaktivirajte dodatak na staging i development okruženjima kada se ne testira. Deaktivacijom se uklanja token iz baze podataka tog okruženja i zaustavlja sinkronizacija tamo. To ne mijenja produkcijsku stranicu.

WP Engine konfiguracije poput izuzetaka iz predmemorije ne kopiraju se između okruženja. Provjerite prekidač `Alternate cron` na svakom okruženju odvojeno.