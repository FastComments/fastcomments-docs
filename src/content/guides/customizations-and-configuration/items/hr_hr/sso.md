SSO, ili jedinstvena prijava (single-sign-on), skup je konvencija koje vama ili vašim korisnicima omogućuju korištenje FastComments bez stvaranja novog računa.

Pod pretpostavkom da ne dopuštate anonimno komentiranje, za komentiranje putem FastComments potreban je račun. Postupak registracije činimo vrlo jednostavnim - korisnik samo ostavlja svoju e-poštu prilikom komentiranja.
Međutim, svjesni smo da čak i to predstavlja dodatno trenje koje neke stranice žele izbjeći.

To trenje možemo smanjiti tako da postoji samo jedan tijek prijave za cijelu vašu stranicu.

### Kako ga nabaviti?
Sve vrste računa trenutno imaju pristup SSO-u. Međutim, maksimalni broj SSO korisnika varira ovisno o vašem paketu. Kao i kod ostalih značajki, Pro, Plus i Business planovi i viši pružaju izravnu razvojnu podršku.

Usporedimo opcije, a zatim uđimo u detalje svake od njih.

### Migracija korisnika i komentara

Prilikom migracije s platforme koja koristi SSO, poput Disqus-a, već ćete imati korisnike i njihove komentare.

Komentari se uvoze kao dio vaše migracije, bilo putem API-ja, našeg Import UI-ja ili korisničke podrške. Import UI je poželjan ako podržava platformu s koje
se migrirate, jer uključuje rukovanje greškama, izdvajanje i prijenos avatara i medija te sustav za praćenje grupnih poslova.

Sam korisnici automatski se dodaju prilikom prvog pregledavanja niti komentara. Alternativno, mogu se unaprijed dodati putem API-ja, ali taj posao nema
mnogo prednosti.

Ako se komentari uvezu, a SSO korisnici nisu ručno dodani putem API-ja, komentari će se automatski migrirati na korisnikov račun prilikom
njegovog prvog stvaranja kada pregleda bilo koju nit komentara. Tada će moći upravljati, uređivati i brisati komentare koje je izvorno napisao.

Automatska migracija vrši se putem e-pošte ili korisničkog imena. Neke platforme ne pružaju e-poštu pri izvozu, poput Disqus-a, pa u tom slučaju koristimo korisničko ime.
- Sve dok proslijedite odgovarajuće korisničko ime i e-poštu u SSO payloadu, dodat ćemo e-poštu pojedinačnim objektima komentara kako bi obavijesti i spominjanja radili.

Ako želite uvesti komentare i korisnike odjednom, surađujte s podrškom kako biste komentare premjestili na odgovarajuće korisničke račune nakon što se korisnici uvezu
putem API-ja.

Dakle, kako sažeti najlakši put za migraciju:

1. Uvezite komentare.
   1. Avatari i ostali mediji migriraju se automatski ako koristite Import UI u `Manage Data -> Imports`.
2. Postavite Secure ili Simple SSO.
3. Dopustite da se migracija odvija automatski po korisniku kada se prvi put prijavi.
   1. To obično dodaje manje od sekunde vremenu učitavanja stranice ako korisnik ima manje od 50k komentara.

### WordPress korisnici
Ako koristite naš <a href="https://wordpress.org/plugins/fastcomments/" target="_blank">WordPress dodatak</a>, nema koda koji treba pisati! Jednostavno idite na Admin stranicu dodatka, kliknite SSO Settings, a zatim Enable.

To će vas odvesti u čarobnjak s jednim klikom koji će stvoriti vaš API ključ, poslati ga na vašu WordPress instalaciju i uključiti SSO. Sve smo to objedinili u jedan klik za vas.

Imajte na umu da ako prvi put instalirate dodatak, morat ćete završiti postupak postavljanja prije nego što vidite admin stranicu s gumbom SSO Settings.

#### WordPress SSO - Moderatori

Imajte na umu da trenutno, kako bi se "Moderator" značka prikazala uz vaše moderatore kada komentiraju putem FastComments WordPress dodatka,
oni također moraju biti dodani kao moderatori u FastComments nadzornoj ploči i imati verificiranu e-poštu.

### Prilagođene integracije

Za prilagođene integracije postoje dvije opcije.

### Opcija jedan - Secure SSO

Sa Secure SSO-om, FastComments zna da je korisnik koji komentira, glasa i čita komentare stvaran korisnik na vašoj stranici.

Sve dok stvorite valjani payload, korisnik će uvijek imati besprijekorno iskustvo komentiranja.

Sa Secure SSO-om, SSO payload stvara se **na poslužitelju** pomoću HMAC autentifikacije, a zatim prosljeđuje widgetu na **klijentu**.

Sa Secure SSO-om, korisnički je račun **potpuno odvojen** od ostatka FastComments korisničke baze. To znači da ako imamo dva partnera,
Tvrtka A i Tvrtka B, svaka može imati SSO korisnika s korisničkim imenom "Bob".

#### Zahtjevi
- Osnovno znanje o razvoju pozadinskog sustava.
- Osnovno znanje o radu s tajnim API ključevima.
- Osnovno znanje o razvoju API-ja ili renderiranju na poslužitelju.

#### Prednosti
- Sigurno.
- Besprijekorno iskustvo komentiranja.

#### Nedostaci
- Zahtijeva razvoj pozadinskog sustava.

#### Ažuriranje korisničkih podataka

Sa Secure SSO-om, svaki put kada proslijedite SSO payload korisnika, ažurirat ćemo njegov račun najnovijim informacijama. Na primjer, ako
korisnik ima korisničko ime `X`, a vi proslijedite `Y` u SSO payloadu, njegovo korisničko ime postat će `Y`.

Ako želite ukloniti vrijednosti ovim pristupom, postavite ih na `null` (ne `undefined`).

#### Secure SSO API

Također pružamo API za interakciju sa SSO korisnicima. Pogledajte [dokumentaciju](/guide-api.html#sso-user-structure).

Imajte na umu da prilikom korištenja Secure SSO-a korisnici automatski stvaraju se u pozadini pri učitavanju stranice. Ne morate masovno uvoziti svoje korisnike.

### Opcija dva - Simple SSO

Alternativa Secure SSO-u je jednostavno prosljeđivanje korisničkih podataka widgetu za komentiranje.

Prosljeđivanje e-pošte uz Simple SSO nije obavezno, međutim bez nje će se njihovi komentari prikazivati kao "Neverificirano".

<sup>Napomena!</sup> Od početka 2022. korisnička imena sa Simple SSO-om ne moraju biti jedinstvena na cijelom FastComments.com.

Idealno, Simple SSO treba odabrati samo kada razvijate na platformi koja ne pruža pristup pozadinskom sustavu.

#### Zahtjevi
- Osnovno znanje o razvoju na klijentskoj strani.
- Potrebno je znati barem korisnikovu e-poštu.

#### Prednosti
- Jednostavno.
- Sva aktivnost i dalje se verificira.
- Korisnik nikada ne unosi svoje korisničko ime ili e-poštu.

#### Nedostaci
- Manje sigurno od Secure SSO-a jer payload na klijentskoj strani može se oblikovati tako da postane bilo koji korisnik.

#### Simple SSO API

Korisnici automatski stvoreni putem Simple SSO toka pohranjuju se kao `SSOUser` objekti. Njima se može pristupiti i upravljati njima putem `SSOUser` API-ja. Pogledajte [dokumentaciju](/guide-api.html#sso-user-structure).