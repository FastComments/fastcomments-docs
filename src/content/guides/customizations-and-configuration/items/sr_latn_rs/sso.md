SSO, ili jedinstvena prijava (single-sign-on), je skup konvencija koji vama ili vašim korisnicima omogućava korišćenje FastComments bez potrebe za kreiranjem novog naloga.

Pod pretpostavkom da ne dozvoljavate anonimno komentaranje, nalog je potreban za komentaranje putem FastComments. Proces registracije činimo vrlo jednostavnim - korisnik samo ostavlja svoju email adresu prilikom komentara.
Ipak, razumemo da čak i to predstavlja dodatnu prepreku koju neki sajtovi žele da izbegnu.

Tu prepreku možemo smanjiti tako da postoji samo jedan tok prijave za ceo vaš sajt.

### Kako da ga nabavim?
Svi tipovi naloga trenutno imaju pristup SSO. Međutim, maksimalan broj SSO korisnika varira u zavisnosti od vašeg paketa. Kao i kod drugih funkcionalnosti, Plus, Business i Pro planovi i viši obezbeđuju direktnu razvojnu podršku.

Uporedimo opcije, a zatim uđimo u detalje svake od njih.

### Migracija korisnika i komentara

Prilikom migracije sa platforme koja koristi SSO, poput Disqus-a, već ćete imati korisnike i njihove komentare.

Komentari se uvoze kao deo migracije, bilo putem API-ja, našeg Import UI, ili korisničke podrške. Import UI je preferiran ako podržava platformu sa koje
se migrira, jer uključuje rukovanje greškama, izdvajanje i otpremanje avatara i medija, kao i sistem za praćenje grupnih poslova.

Sam korisnici se dodaju automatski prilikom prvog pregledanja niti komentara. Alternativno, mogu se unapred dodati putem API-ja, ali taj posao nema
mnogo prednosti.

Ako se komentari uvezu, a SSO korisnici nisu ručno dodati putem API-ja, komentari će automatski biti migrirani na nalog korisnika prilikom prvog
kreiranja naloga kada pregleda bilo koju nit komentara. Tada će moći da upravljaju, uređuju i brišu komentare koje su prvobitno napisali.

Automatska migracija se vrši putem email adrese ili korisničkog imena. Neke platforme ne obezbeđuju email adrese pri izvozu, poput Disqus-a, pa u tom slučaju koristimo korisničko ime.
- Sve dok prosledite odgovarajuće korisničko ime i email adresu u SSO payload-u, dodaćemo email adresu pojedinačnim objektima komentara kako bi obaveštenja i pominjanja radila.

Ako želite da uvezete komentare i korisnike odjednom, sarađujte sa podrškom da se komentari migriraju na odgovarajuće naloge korisnika nakon što se korisnici uvezu
putem API-ja.

Dakle, da rezimiramo najlakši put za migraciju:

1. Uvezite komentare.
   1. Avatari i drugi mediji se migriraju automatski ako koristite Import UI u `Manage Data -> Imports`.
2. Podesite Secure ili Simple SSO.
3. Dozvolite da se migracija dešava automatski po korisniku kada se prvi put prijavi.
   1. Ovo obično dodaje manje od sekunde vremenu učitavanja stranice ako korisnik ima manje od 50k komentara.

### WordPress korisnici
Ako koristite naš <a href="https://wordpress.org/plugins/fastcomments/" target="_blank">WordPress plugin</a>, nema koda koji treba napisati! Jednostavno idite na Admin stranicu plugina, kliknite SSO Settings, a zatim Enable.

Ovo će vas odvesti na čarobnjak sa jednim klikom dugmetom koji će kreirati vaš API ključ, poslati ga na vašu WordPress instalaciju i uključiti SSO. Konsolidovali smo ovo u jedan klik dugmeta za vas.

Imajte na umu da ako prvi put instalirate plugin, moraćete da završite proces podešavanja pre nego što vidite admin stranicu sa dugmetom SSO Settings.

#### WordPress SSO - Moderatori

Imajte na umu da trenutno, kako bi se "Moderator" bedž prikazao pored vaših moderatora kada komentarišu putem FastComments WordPress plugina,
oni takođe moraju biti dodati kao moderatori u FastComments kontrolnoj tabli i imati verifikovanu email adresu.

### Prilagođene integracije

Za prilagođene integracije postoje dve opcije.

### Opcija jedan - Secure SSO

Sa Secure SSO, FastComments zna da korisnik koji komentariše, glasa i čita komentare je stvaran korisnik na vašem sajtu.

Sve dok kreirate validan payload, korisnik će uvek imati besprekorno iskustvo komentaranja.

Sa Secure SSO, SSO payload se kreira **na serverskoj strani** koristeći HMAC autentifikaciju, a zatim se prosleđuje vidžetu na **klijentskoj strani**.

Sa Secure SSO, korisnički nalog je **potpuno odvojen** od ostatka FastComments korisničke baze. To znači da ako imamo dva partnera,
Kompanija A i Kompanija B, svaka može imati SSO korisnika sa korisničkim imenom "Bob".

#### Zahtevi
- Osnovno znanje o razvoju backend-a.
- Osnovno znanje o radu sa tajnim API ključevima.
- Osnovno znanje o razvoju API-ja ili server-side rendering-u.

#### Prednosti
- Bezbedno.
- Besprekorno iskustvo komentaranja.

#### Nedostaci
- Zahteva razvoj backend-a.

#### Ažuriranje podataka korisnika

Sa Secure SSO, svaki put kada prosledite sso user payload, ažuriraćemo njihov korisnika najnovijim informacijama. Na primer, ako
korisnik ima korisničko ime `X`, a vi prosledite `Y` u SSO payload-u, njihovo korisničko ime će postati `Y`.

Ako želite da uklonite vrednosti ovim pristupom, postavite ih na `null` (ne `undefined`).

#### Secure SSO API

Takođe obezbeđujemo API za interakciju sa SSO korisnicima. Pogledajte [dokumentaciju](/guide-api.html#sso-user-structure).

Imajte na umu da prilikom korišćenja Secure SSO, korisnici se automatski kreiraju u pozadini pri učitavanju stranice. Ne morate masovno uvoziti svoje korisnike.

### Opcija dva - Simple SSO

Alternativa Secure SSO je jednostavno prosleđivanje informacija o korisniku vidžetu za komentaranje.

Prosleđivanje email adrese uz Simple SSO nije obavezno, međutim bez nje će se njihovi komentari prikazivati kao "Unverified".

<sup>Napomena!</sup> Od početka 2022. godine korisnička imena sa Simple SSO ne moraju biti jedinstvena na celom FastComments.com.

Idealno, Simple SSO treba birati samo prilikom razvoja na platformi koja ne obezbeđuje pristup backend-u.

#### Zahtevi
- Osnovno znanje o razvoju na klijentskoj strani.
- Potrebno je znati barem email adresu korisnika.

#### Prednosti
- Jednostavno.
- Sve aktivnosti se i dalje verifikuju.
- Korisnik nikada ne unosi svoje korisničko ime ili email.

#### Nedostaci
- Manje bezbedno od Secure SSO jer payload na klijentskoj strani može biti iskovan da postane bilo koji korisnik.

#### Simple SSO API

Korisnici automatski kreirani putem Simple SSO toka čuvaju se kao `SSOUser` objekti. Mogu se pristupiti i upravljati njima putem `SSOUser` API-ja. Pogledajte [dokumentaciju](/guide-api.html#sso-user-structure).