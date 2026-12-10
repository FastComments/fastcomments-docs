SSO, ili jedinstvena prijava (single-sign-on), skup je konvencija koje vama ili vašim korisnicima omogućuju korištenje FastComments bez stvaranja novog računa.

Pod pretpostavkom da ne dopuštate anonimno komentiranje, za komentiranje putem FastComments potreban je račun. Proces registracije činimo vrlo jednostavnim - korisnik samo ostavlja svoju e-poštu prilikom komentiranja.
No, razumijemo da i to predstavlja dodatno trenje koje neke stranice žele izbjeći.

To trenje možemo smanjiti tako da postoji samo jedan tijek prijave za cijelu vašu stranicu.

### Kako ga nabaviti?
Svi tipovi računa trenutno imaju pristup SSO-u. Međutim, maksimalni broj SSO korisnika varira ovisno o vašem paketu. Kao i kod ostalih značajki, Plus, Business i Pro planovi i viši pružaju izravnu razvojnu podršku.

Usporedimo opcije, a zatim uđimo u detalje svake od njih.

### Migracija korisnika i komentara

Prilikom migracije s platforme koja koristi SSO, poput Disqus-a, već imate korisnike i njihove komentare.

Komentari se uvoze kao dio migracije, bilo putem API-ja, našeg Import UI-ja ili korisničke podrške. Import UI je preferiran ako podržava platformu s koje
migrirate, jer uključuje obradu pogrešaka, izdvajanje i prijenos avatara i medija te sustav praćenja grupnih poslova.

Sam korisnici dodaju se automatski prilikom prvog pregledavanja niti komentara. Alternativno, mogu se unaprijed dodati putem API-ja, ali taj posao nema
mnogo prednosti.

Ako se komentari uvezu, a SSO korisnici nisu ručno dodani putem API-ja, komentari će se automatski migrirati na korisnikov račun prilikom
njegovog prvog stvaranja kada pregledava bilo koju nit komentara. Tada će moći upravljati, uređivati i brisati komentare koje su izvorno napisali.

Automatska migracija vrši se putem e-pošte ili korisničkog imena. Neke platforme ne pružaju e-poštu pri izvozu, poput Disqus-a, pa u tom slučaju koristimo korisničko ime.
- Sve dok proslijedite odgovarajuće korisničko ime i e-poštu u SSO payloadu, dodati ćemo e-poštu pojedinačnim objektima komentara kako bi obavijesti i spominjanja radili.

Ako želite uvesti komentare i korisnike odjednom, surađujte s podrškom kako biste komentare migrirali na odgovarajuće račune korisnika nakon što se korisnici uvezu
putem API-ja.

Dakle, najlakši put za migraciju sažeto je:

1. Uvezite komentare.
   1. Avatari i ostali mediji migriraju se automatski ako koristite Import UI u `Manage Data -> Imports`.
2. Postavite Secure ili Simple SSO.
3. Pustite da migracija provede automatski po korisniku kada se prvi put prijave.
   1. To obično dodaje manje od sekunde vremenu učitavanja stranice ako korisnik ima manje od 50k komentara.

### WordPress korisnici
Ako koristite naš <a href="https://wordpress.org/plugins/fastcomments/" target="_blank">WordPress plugin</a>, nema koda koji treba pisati! Jednostavno idite na Admin stranicu dodatka, kliknite SSO Settings, a zatim Enable.

To će vas odvesti u čarobnjak s jednim klikom koji će stvoriti vaš API ključ, poslati ga na vašu WordPress instalaciju i uključiti SSO. Sve smo to objedinili u jedan klik za vas.

Imajte na umu da ako dodatak instalirate prvi put, morat ćete završiti postupak postavljanja prije nego što vidite admin stranicu s gumbom SSO Settings.

#### WordPress SSO - Moderatori

Imajte na umu da trenutno, kako bi se "Moderator" značka prikazala uz vaše moderatore kada komentiraju putem FastComments WordPress dodatka,
oni također moraju biti dodani kao moderatori u FastComments nadzornoj ploči i imati potvrđenu e-poštu.

### Prilagođene integracije

Za prilagođene integracije postoje dvije opcije.

### Opcija jedan - Secure SSO

Sa Secure SSO-om, FastComments zna da je korisnik koji komentira, glasa i čita komentare stvarni korisnik na vašoj stranici.

Sve dok stvorite valjan payload, korisnik će uvijek imati besprijekorno iskustvo komentiranja.

Sa Secure SSO-om, SSO payload stvara se **na poslužitelju** koristeći HMAC autentifikaciju, a zatim prosljeđuje widgetu na **klijentu**.

Sa Secure SSO-om, korisnikov račun je **potpuno odvojen** od ostatka FastComments korisničke baze. To znači da ako imamo dva partnera,
Company A i Company B, svaki može imati SSO korisnika s korisničkim imenom "Bob".

#### Zahtjevi
- Osnovno znanje o razvoju pozadinskog sustava.
- Osnovno znanje o radu s tajnim API ključevima.
- Osnovno znanje o razvoju API-ja ili renderiranju na poslužitelju.

#### Prednosti
- Sigurno.
- Besprijekorno iskustvo komentiranja.

#### Nedostaci
- Zahtijeva razvoj pozadinskog sustava.

#### Ažuriranje podataka korisnika

Sa Secure SSO-om, svaki put kada proslijedite SSO payload korisnika, ažurirat ćemo njegov račun najnovijim podacima. Na primjer, ako
korisnik ima korisničko ime `X`, a vi proslijedite `Y` u SSO payloadu, njegovo korisničko ime postat će `Y`.

Ako želite ukloniti vrijednosti ovim pristupom, postavite ih na `null` (ne `undefined`).

#### Secure SSO API

Također pružamo API za interakciju sa SSO korisnicima. Pogledajte [dokumentaciju](/guide-api.html#sso-user-structure).

Imajte na umu da se prilikom korištenja Secure SSO-a korisnici automatski stvaraju u pozadini pri učitavanju stranice. Ne morate masovno uvoziti svoje korisnike.

### Opcija dva - Simple SSO

Alternativa Secure SSO-u je jednostavno prosljeđivanje podataka o korisniku widgetu za komentiranje.

Pružanje e-pošte uz Simple SSO nije obavezno, no bez nje će se njihovi komentari prikazivati kao "Unverified".

<sup>Napomena!</sup> Od početka 2022. korisnička imena uz Simple SSO ne moraju biti jedinstvena na cijelom FastComments.com.

Idealno, Simple SSO treba odabrati samo kada razvijate na platformi koja ne pruža pristup pozadinskom sustavu.

#### Zahtjevi
- Osnovno znanje o razvoju na klijentskoj strani.
- Potrebno je znati barem korisnikovu e-poštu.

#### Prednosti
- Jednostavno.
- Sva aktivnost i dalje se provjerava.
- Korisnik nikada ne unosi svoje korisničko ime ili e-poštu.

#### Nedostaci
- Manje sigurno od Secure SSO-a jer payload na klijentskoj strani može se oblikovati tako da postane bilo koji korisnik.

#### Simple SSO API

Korisnici automatski stvoreni putem Simple SSO toka pohranjuju se kao `SSOUser` objekti. Mogu se pristupiti i upravljati njima putem `SSOUser` API-ja. Pogledajte [dokumentaciju](/guide-api.html#sso-user-structure).