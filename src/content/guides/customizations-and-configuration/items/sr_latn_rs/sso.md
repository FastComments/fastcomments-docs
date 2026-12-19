SSO, ili jedinstveno prijavljivanje (single-sign-on), je skup konvencija koji vama ili vašim korisnicima omogućava korišćenje FastComments-a bez potrebe za kreiranjem još jednog naloga.

Pod pretpostavkom da ne dozvoljavate anonimno komentiranje, nalog je potreban za komentiranje putem FastComments-a. Proces registracije činimo vrlo jednostavnim - korisnik samo ostavlja svoju email adresu kada komentariše.
Ipak, razumemo da čak i to predstavlja dodatnu prepreku kojoj neki sajtovi žele da izbegnu.

Tu prepreku možemo smanjiti tako da postoji samo jedan tok prijave za ceo vaš sajt.

### Kako da je nabavim?
Svi tipovi naloga trenutno imaju pristup SSO-u. Međutim, maksimalan broj SSO korisnika varira u zavisnosti od vašeg paketa. Kao i kod drugih funkcionalnosti, Pro, Plus i Business planovi i viši pružaju direktnu razvojnu podršku.

Uporedimo opcije, a zatim uđimo u detalje svake od njih.

### Migracija korisnika i komentara

Prilikom migracije sa platforme koja koristi SSO, poput Disqus-a, već ćete imati korisnike i njihove komentare.

Komentari se uvoze kao deo migracije, bilo putem API-ja, našeg Import UI-ja ili korisničke podrške. Import UI je preferiran ako podržava platformu sa koje
se migrirate, jer uključuje rukovanje greškama, izdvajanje i otpremanje avatara i medija, kao i sistem za praćenje grupnih poslova.

Sam korisnici se dodaju automatski prilikom prvog pregledanja niti komentara. Alternativno, mogu se unapred dodati putem API-ja, ali taj posao nema
mnogo prednosti.

Ako se komentari uvezu, a SSO korisnici nisu ručno dodati putem API-ja, komentari će automatski biti migrirani na nalog korisnika prilikom
njegovog prvog kreiranja kada pregleda bilo koju nit komentara. Tada će moći da upravljaju, uređuju i brišu komentare koje su prvobitno napisali.

Automatska migracija se vrši putem email adrese ili korisničkog imena. Neke platforme ne pružaju email adrese pri izvozu, poput Disqus-a, pa u tom slučaju koristimo korisničko ime.
- Sve dok prosledite odgovarajuće korisničko ime i email adresu u SSO payload-u, dodaćemo email adresu pojedinačnim objektima komentara kako bi obaveštenja i pominjanja radili.

Ako želite da uvezete komentare i korisnike odjednom, sarađujte sa podrškom kako bi se komentari migrirali na odgovarajuće naloge korisnika nakon što se korisnici uvezu
putem API-ja.

Dakle, da rezimiramo najlakši put za migraciju:

1. Uvezite komentare.
   1. Avatari i drugi mediji se migriraju automatski ako koristite Import UI u `Manage Data -> Imports`.
2. Podesite Secure ili Simple SSO.
3. Dozvolite da migracija obavi automatski po korisniku kada se prvi put prijavi.
   1. Ovo obično dodaje manje od sekunde vremenu učitavanja stranice ako korisnik ima manje od 50k komentara.

### WordPress korisnici
Ako koristite naš <a href="https://wordpress.org/plugins/fastcomments/" target="_blank">WordPress plugin</a>, nema koda koji treba napisati! Jednostavno idite na Admin stranicu plugina, kliknite SSO Settings, a zatim Enable.

Ovo će vas odvesti na čarobnjak sa jednim klikom dugmetom koji će kreirati vaš API ključ, poslati ga na vašu WordPress instalaciju i uključiti SSO. Ovo smo konsolidovali u jedan klik dugmeta za vas.

Imajte na umu da ako instalirate plugin prvi put, moraćete da završite proces podešavanja pre nego što vidite admin stranicu sa dugmetom SSO Settings.

#### WordPress SSO - Moderatori

Imajte na umu da trenutno, kako bi se "Moderator" bedž prikazao pored vaših moderatora kada komentarišu putem FastComments WordPress plugina,
oni takođe moraju biti dodati kao moderatori u FastComments kontrolnoj tabli i imati verifikovanu email adresu.

### Prilagođene integracije

Za prilagođene integracije postoje dve opcije.

### Opcija jedan - Secure SSO

Sa Secure SSO-om, FastComments zna da korisnik koji komentariše, glasa i čita komentare je stvaran korisnik na vašem sajtu.

Sve dok kreirate validan payload, korisnik će uvek imati besprekorno iskustvo komentiranja.

Sa Secure SSO-om, SSO payload se kreira **na serverskoj strani** koristeći HMAC autentifikaciju, a zatim se prosleđuje vidžetu na **klijentu**.

Sa Secure SSO-om, nalog korisnika je **potpuno odvojen** od ostatka FastComments korisničke baze. To znači da ako imamo dva partnera,
Kompanija A i Kompanija B, svaka može imati SSO korisnika sa korisničkim imenom "Bob".

#### Zahtevi
- Osnovno znanje o razvoju backend-a.
- Osnovno znanje o radu sa tajnim API ključevima.
- Osnovno znanje o API razvoju ili server-side renderovanju.

#### Prednosti
- Bezbedno.
- Besprekorno iskustvo komentiranja.

#### Nedostaci
- Zahteva razvoj backend-a.

#### Ažuriranje podataka korisnika

Sa Secure SSO-om, svaki put kada prosledite sso user payload, ažuriraćemo njihovog korisnika najnovijim informacijama. Na primer, ako
korisnik ima korisničko ime `X`, a vi prosledite `Y` u SSO payload-u, njihovo korisničko ime će postati `Y`.

Ako želite da uklonite vrednosti ovim pristupom, postavite ih na `null` (ne `undefined`).

#### Secure SSO API

Takođe pružamo API za interakciju sa SSO korisnicima. Pogledajte [dokumentaciju](/guide-api.html#sso-user-structure).

Imajte na umu da prilikom korišćenja Secure SSO-a, korisnici se automatski kreiraju u pozadini pri učitavanju stranice. Ne morate masovno uvoziti svoje korisnike.

### Opcija dva - Simple SSO

Alternativa Secure SSO-u je jednostavno prosleđivanje informacija o korisniku vidžetu za komentiranje.

Prosleđivanje email adrese uz Simple SSO nije obavezno, međutim bez nje će se njihovi komentari prikazivati kao "Unverified".

<sup>Napomena!</sup> Od početka 2022. korisnička imena sa Simple SSO-om ne moraju biti jedinstvena na celom FastComments.com.

Idealno, Simple SSO bi trebalo izabrati samo prilikom razvoja na platformi koja ne pruža pristup backend-u.

#### Zahtevi
- Osnovno znanje o razvoju na klijentskoj strani.
- Mora se znati barem email adresa korisnika.

#### Prednosti
- Jednostavno.
- Sva aktivnost se i dalje verifikuje.
- Korisnik nikada ne unosi svoje korisničko ime ili email.

#### Nedostaci
- Manje bezbedno od Secure SSO-a jer payload na klijentskoj strani može biti iskorišćen da postane bilo koji korisnik.

#### Simple SSO API

Korisnici automatski kreirani putem Simple SSO toka se čuvaju kao `SSOUser` objekti. Mogu se pristupiti i upravljati njima putem `SSOUser` API-ja. Pogledajte [dokumentaciju](/guide-api.html#sso-user-structure).