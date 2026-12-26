Ponekad FastComments mora da šalje emailove vašim korisnicima, posebno ako ne koristite Secure SSO.

Primeri za to uključuju verifikaciju njihovog naloga ili aktivnosti prilikom komentarisanja prvi put. FastComments
će im takođe slati obaveštenja za odgovore na njihove komentare.

Kada FastComments šalje emailove vašim korisnicima, koristićemo podrazumevano From Name i Email od `FastComments Robot` i `noreply@fastcomments.com`.

Takođe ćemo koristiti naš vlastiti logo u podnožju ovih emailova.

Ako imate FastComments Flex, Pro ili Unlimited, sve ovo može biti prilagođeno po domenu putem "My Domains stranice":

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='Forma za podešavanje emaila po domenu sa poljima From Name, From Email i otpremanjem logotipa'; title='Prilagođavanje From Name, Emaila i Logotipa' app-screenshot-end]

Kada prilagođavate logo prikazan u emailovima, proverite da veličina koju otpremate bude ista veličina koju želite da prikažete u podnožju emaila.

### Kada Prilagođavate `From Domain`

Ako prilagodite `From Domain`, dobavljači email usluga i email klijenti moraju da znaju da je FastComments ovlašćen da šalje emailove u vaše ime. U suprotnom,
definisanje `From Domain` a bez praćenja koraka u nastavku verovatno će rezultirati da emailovi završe u spamu.

#### 1. Podešavanje SPF

Da biste omogućili FastComments da bezbedno šalje email u ime vašeg domena, proverite da dodate SPF zapis koji nam to dozvoljava.

Proverite da postoje SPF zapisi koji dozvoljavaju `mail.fastcomments.com` i `sib.fastcomments.com` da šalju poštu u ime vašeg domena.

Više informacija o tome kako da ovo uradite možete pronaći ovde: https://mailtrap.io/blog/multiple-spf-records/

#### 2. Podešavanje DKIM

Pored SPF-a, trebalo bi da podesite DKIM. Kada vaša DNS konfiguracija bude spremna, možete kliknuti na "Show Advanced" na stranici za konfiguraciju domena
da biste prikazali DKIM podešavanja po domenu.

Takođe možete [pozvati API](/guide-api.html#domain-config-structure) da biste podesili DKIM konfiguraciju.

### Linkovi za Otkazivanje Pretplate

Kada koristite SSO, funkcije za otkazivanje pretplate koje se koriste u emailovima i obaveštenjima mogu biti prilagođene [putem DomainConfigs API-ja](/guide-api.html#domain-config-structure).

### Obfuskacija Linkova u Emailovima

Ako reputacija domena vašeg sajta uzrokuje da obaveštenja putem emaila završavaju u spamu, možete usmeriti dugmad "view comment" kroz `fastcomments.com` umesto direktnog linkovanja na vašu stranicu. Dobavljači poštanskih sandučića ocenjuju svaki link u telu emaila u odnosu na reputaciju odredišta, tako da kada vaš domen bude označen, goli linkovi doprinose spam oceni bez obzira na to koliko je vaše okruženje za slanje čisto.

Omogućite ovo pod "Show Advanced" na My Domains stranici, u sekciji "Email Link Obfuscation". Podešavanje važi po domenu.

Kada je omogućeno, linkovi u emailovima za pominjanje, odgovor, novi komentar, pretplaćenu stranicu, komentar na profilu i digest se prepisuju u kratke tokene koji preusmeravaju na originalnu stranicu pri kliku. Odredište je vezano za vaš tenanta: preusmerenje prosleđuje samo na URL-ove čiji host odgovara jednom od vaših konfigurisanih domena, a tokeni automatski ističu nakon 30 dana.

Iskustvo nakon klika je nepromenjeno. Čitaoci i dalje dolaze na vašu stranicu sa komentarom skrolovanim u vidno polje.