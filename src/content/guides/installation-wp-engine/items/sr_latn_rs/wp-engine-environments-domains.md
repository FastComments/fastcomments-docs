FastComments vidžet se učitava samo na domenima navedenim na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg naloga. Dodajte svaki domen na kojem se sajt otvara.

#### Domeni okruženja

WP Engine sajt može imati Production, Staging i Development okruženja. Svako okruženje ima podrazumevani domen u formatu `environmentname.wpenginepowered.com` ([Upravljanje sajtovima i okruženjima](https://wpengine.com/support/environments/)). Dodajte sledeće na stranici za konfiguraciju domena:

- Prilagođene domene produkcionog okruženja, kao što su `example.com` i `www.example.com`.
- Domen `environmentname.wpenginepowered.com` svakog staging ili development okruženja u kojem je dodatak aktivan.
- Domen `environmentname.wpenginepowered.com` produkcionog okruženja, ako se sajt otvara na tom domenu pre nego što se prilagođeni domen poveže na njega.

#### Kopiranje okruženja

Kopija napravljena pomoću `Push to` ili `Pull from` u User Portal-u uključuje bazu podataka kada izaberete `Full`, ili `Custom` sa izabranim tabelama baze podataka ([Kopiranje okruženja](https://wpengine.com/support/copy-site/)). Baza podataka sadrži podešavanja FastComments dodatka, pa staging okruženje kopirano iz produkcije koristi isti FastComments nalog i učitava iste niti komentara kao produkcija, jer dodatak identifikuje svaku nit po WordPress ID-u objave. Komentari objavljeni na staging okruženju pojavljuju se na produkcionom sajtu. Uklonite test komentare sa FastComments stranice za moderaciju nakon testiranja.

Kopirana baza podataka takođe sadrži token koji povezuje dodatak sa FastComments, pa kopija pokreće sopstvenu sinhronizaciju komentara sa istim nalogom. Deaktivirajte dodatak na staging i development okruženjima kada se ne testira. Njegova deaktivacija uklanja token iz baze podataka tog okruženja i zaustavlja sinhronizaciju tamo. To ne menja produkcionu lokaciju.

WP Engine konfiguracije, kao što su izuzeci keša, ne kopiraju se između okruženja. Proverite prekidač `Alternate cron` na svakom okruženju posebno.