Vidžet FastComments se učitava samo na domenima navedenim na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg naloga. Dodajte svaki domen na kojem se sajt otvara.

#### Domeni okruženja

WP Engine sajt može imati Production, Staging i Development okruženja. Svako okruženje ima podrazumevani domen u formatu `environmentname.wpenginepowered.com` ([Upravljanje sajtovima i okruženjima](https://wpengine.com/support/environments/)). Dodajte sledeće na stranici za konfiguraciju domena:

- Prilagođene domene produkcionog okruženja, kao što su `example.com` i `www.example.com`.
- Domen `environmentname.wpenginepowered.com` svakog staging ili development okruženja u kojem je priključak aktivan.
- Domen `environmentname.wpenginepowered.com` produkcionog okruženja, ako se sajt otvara na tom domenu pre nego što se prilagođeni domen poveže na njega.

#### Kopiranje okruženja

Kopija napravljena pomoću `Push to` ili `Pull from` u User Portal-u uključuje bazu podataka kada izaberete `Full`, ili `Custom` sa izabranim tabelama baze podataka ([Kopiranje okruženja](https://wpengine.com/support/copy-site/)). Baza podataka sadrži podešavanja FastComments priključka i token koji povezuje priključak sa vašim FastComments nalogom. Staging okruženje kopirano iz produkcije učitava iste niti komentara kao produkcija, jer priključak identifikuje svaku nit po WordPress ID-u objave.

Od verzije 3.20.0, priključak otkriva da sajt radi na drugoj adresi od one na kojoj je bio povezan. On zaustavlja sinhronizaciju komentara i korisnika u tom okruženju i prikazuje obaveštenje u WordPress administraciji sa tri izbora:

- `This is a copy`: sinhronizacija ostaje isključena, a komentari su samo za čitanje u ovom okruženju. Koristite ovo za staging i development okruženja.
- `The site moved`: veza se premešta na ovu adresu i sinhronizacija se ovde nastavlja. Sajt na staroj adresi prestaje sa sinhronizacijom.
- `This is a new site`: sajt se prekida sa FastComments i podešavanje počinje iznova. Komentari u WordPress-u se zadržavaju.

Dok administrator ne izabere, posetioci kopije i dalje mogu objavljivati komentare, i ti komentari se pojavljuju na produkcionom sajtu. Izuzetak je okruženje u kojem WordPress prijavljuje tip okruženja različit od `production`. Komentari su tamo samo za čitanje pre nego što se izabere. Izaberite `This is a copy` nakon prvog kopiranja produkcije u okruženje.

Promena WordPress adrese produkcionog okruženja sa njegovog domena `environmentname.wpenginepowered.com` na prilagođeni domen nakon što je priključak bio povezan takođe predstavlja promenu adrese. Komentari i dalje rade na produkcionom okruženju u međuvremenu. Izaberite `The site moved` da biste nastavili sinhronizaciju.

Da biste zadržali okruženje pauzirano bez obzira na njegovu adresu, dodajte `define('FASTCOMMENTS_SAFE_MODE', true);` u njegov `wp-config.php`. Sinhronizacija ostaje isključena, a komentari su samo za čitanje dok se ta linija ne ukloni.

WP Engine konfiguracije, kao što su izuzeci keša, ne kopiraju se između okruženja. Proverite prekidač `Alternate cron` na svakom okruženju posebno.