Ponekad FastComments mora slati e-poštu vašim korisnicima, posebno ako ne koristite Secure SSO.

Primjeri za to uključuju verifikaciju njihovog računa ili aktivnosti prilikom prvog komentiranja. FastComments
će im također slati obavijesti o odgovorima na njihove komentare.

Kada FastComments šalje e-poštu vašim korisnicima, koristit ćemo zadano ime pošiljatelja i adresu `FastComments Robot` i `noreply@fastcomments.com`.

Također ćemo koristiti vlastiti logotip u podnožju tih e-poruka.

Ako imate FastComments Flex, Pro ili Unlimited, sve ovo se može prilagoditi po domeni putem stranice "My Domains":

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='Obrazac za postavke e-pošte po domeni s poljima za ime pošiljatelja, adresu pošiljatelja i prijenos logotipa'; title='Prilagodba imena pošiljatelja, adrese i logotipa' app-screenshot-end]

Prilikom prilagodbe logotipa prikazanog u e-porukama, provjerite je li veličina koju učitavate ista ona koju želite prikazati u podnožju e-poruke.

### Prilikom prilagodbe `From Domain`

Ako prilagodite `From Domain`, davatelji usluga e-pošte i klijenti moraju znati da je FastComments ovlašten slati e-poštu u vaše ime. U suprotnom,
definiranje `From Domain` bez slijeđenja dolje navedenih koraka vjerojatno će rezultirati odlaskom e-poruka u spam.

#### 1. Postavljanje SPF-a

Da biste omogućili FastCommentsu sigurno slanje e-pošte kao vaša domena, provjerite dodali ste SPF zapis koji nam to dopušta.

Provjerite postoje li SPF zapisi koji dopuštaju `mail.fastcomments.com` i `sib.fastcomments.com` slanje pošte kao vaša domena.

Više informacija o tome kako to učiniti nalazi se ovdje: https://mailtrap.io/blog/multiple-spf-records/

#### 2. Postavljanje DKIM-a

Uz SPF, trebali biste postaviti i DKIM. Kada je vaša DNS konfiguracija spremna, možete kliknuti "Show Advanced" na stranici konfiguracija domena
da biste prikazali DKIM postavke po domeni.

Također možete [pozvati API](/guide-api.html#domain-config-structure) za postavljanje DKIM konfiguracije.

### Poveznice za odjavu pretplate

Kada koristite SSO, značajke odjave pretplate korištene u e-porukama i obavijestima mogu se prilagoditi [putem DomainConfigs API-ja](/guide-api.html#domain-config-structure).

### Obfuskacija poveznica u e-pošti

Ako reputacija domene vaše stranice uzrokuje da obavijesti e-pošte završe u spamu, možete usmjeriti gumbe "view comment" kroz `fastcomments.com` umjesto izravnog povezivanja na vašu stranicu. Davatelji usluga poštanskih sandučića ocjenjuju svaku poveznicu u tijelu e-poruke prema reputaciji odredišta, pa kada je vaša domena označena, gole poveznice doprinose spam ocjeni bez obzira na to koliko je vaše okruženje za slanje čisto.

Omogućite ovo pod "Show Advanced" na stranici My Domains, u odjeljku "Email Link Obfuscation". Postavka je po domeni.

Kada je omogućeno, poveznice u e-porukama o spominjanju, odgovoru, novom komentaru, pretplaćenoj stranici, komentaru profila i sažetku prepisuju se u kratke tokene koji preusmjeravaju na izvornu stranicu nakon klika. Odredište je vezano na vašeg stanara: preusmjeravanje prosljeđuje samo na URL-ove čiji host odgovara jednoj od vaših konfiguriranih domena, a tokeni automatski istječu nakon 30 dana.

Iskustvo nakon klika ostaje nepromijenjeno. Čitatelji i dalje dolaze na vašu stranicu s komentarom vidljivim na ekranu.