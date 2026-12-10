SSO ali single-sign-on je niz dogovorov, ki vam ali vašim uporabnikom omogočajo uporabo FastComments brez ustvarjanja dodatnega računa.

Če ne dovoljujete anonimnega komentiranja, je za komentiranje s FastComments potreben račun. Postopek registracije naredimo zelo preprost - uporabnik ob komentiranju samo pusti svoj e-poštni naslov.
Vendar pa razumemo, da tudi to predstavlja dodatno oviro, ki se je nekatera spletna mesta želijo izogniti.

To oviro lahko zmanjšamo tako, da imate za celotno spletno mesto samo en prijavni postopek.

### Kako jo pridobim?
Vsi tipi računov trenutno imajo dostop do SSO. Vendar pa se največje število SSO uporabnikov razlikuje glede na vaš paket. Kot pri drugih funkcijah, paketi Plus, Business in Pro ter višji ponujajo neposredno razvojno podporo.

Primerjajmo možnosti in se nato podrobneje posvetimo vsaki od njih.

### Migracije uporabnikov in komentarjev

Pri migraciji s platforme s SSO, kot je Disqus, že imate uporabnike in njihove komentarje.

Komentarji se uvozijo kot del vaše migracije, bodisi prek API-ja, našega Import UI ali podpore strankam. Import UI je prednostna izbira, če podpira platformo, s katere
migrirate, saj vključuje obravnavo napak, izvlečenje in nalaganje avatarjev ter medijev, in sistem za spremljanje paketnih opravil.

Uporabniki sami se dodajo samodejno ob prvem ogledu niti komentarjev. Alternativno jih je mogoče vnaprej dodati prek API-ja, vendar to delo nima
veliko prednosti.

Če so komentarji uvoženi, SSO uporabniki pa niso ročno dodani prek API-ja, se bodo komentarji samodejno migrirali na uporabnikov račun ob prvem
ustvarjanju, ko si ogleda katero koli nit komentarjev. Nato bo lahko upravljal, urejal in brisal komentarje, ki jih je prvotno napisal.

Samodejna migracija poteka prek e-poštnega naslova ali uporabniškega imena. Nekatere platforme pri izvozu ne zagotavljajo e-poštnih naslovov, kot je Disqus, zato v tem primeru uporabimo uporabniško ime.
- Dokler podate ujemajoče se uporabniško ime in e-poštni naslov v SSO payloadu, bomo e-poštni naslov dodali posameznim objektom komentarjev, da bodo obvestila in omembe delovali.

Če želite uvoziti svoje komentarje in uporabnike hkrati, sodelujte s podporo, da se komentarji po uvozu uporabnikov prek API-ja
migrirajo na njihove ustrezne račune.

Povzetek najlažje poti za migracijo je torej:

1. Uvozite komentarje.
   1. Avatarji in drugi mediji se samodejno migrirajo, če uporabljate Import UI v `Manage Data -> Imports`.
2. Nastavite Secure ali Simple SSO.
3. Pustite, da se migracija zgodi samodejno za vsakega uporabnika, ko se prvič prijavi.
   1. To običajno podaljša čas nalaganja strani za manj kot sekundo, če ima uporabnik manj kot 50k komentarjev.

### Uporabniki WordPress
Če uporabljate naš <a href="https://wordpress.org/plugins/fastcomments/" target="_blank">WordPress vtičnik</a>, vam ni treba pisati nobene kode! Preprosto pojdite na Admin stran vtičnika, kliknite SSO Settings in nato Enable.

To vas pripelje do čarovnika z enim klikom, ki bo ustvaril vaš API ključ, ga poslal na vašo WordPress namestitev in vklopil SSO. To smo za vas združili v en sam klik.

Upoštevajte, da če vtičnik nameščate prvič, morate najprej dokončati postopek nastavitve, preden boste videli admin stran z gumbom SSO Settings.

#### WordPress SSO - Moderatorji

Upoštevajte, da se trenutno za prikaz značke "Moderator" poleg vaših moderatorjev, ko komentirajo z FastComments WordPress vtičnikom,
mora biti vsak od njih dodan tudi kot Moderator v FastComments nadzorni plošči in imeti preverjen e-poštni naslov.

### Prilagojene integracije

Za prilagojene integracije obstajata dve možnosti.

### Možnost ena - Secure SSO

S Secure SSO FastComments ve, da je uporabnik, ki komentira, glasuje in bere komentarje, resničen uporabnik na vašem spletnem mestu.

Dokler ustvarite veljaven payload, bo uporabnik vedno imel brezskrbno izkušnjo komentiranja.

S Secure SSO se SSO payload ustvari **na strežniški strani** z uporabo HMAC avtentikacije in se nato posreduje widgetu na **odjemalski strani**.

S Secure SSO je uporabnikov račun **popolnoma ločen** od preostale uporabniške baze FastComments. To pomeni, da če imamo dva partnerja,
Podjetje A in Podjetje B, ima lahko vsak SSO uporabnika z uporabniškim imenom "Bob".

#### Zahteve
- Osnovno znanje razvoja na strani strežnika.
- Osnovno znanje dela s skrivnimi API ključi.
- Osnovno znanje razvoja API-jev ali strežniškega izrisovanja.

#### Prednosti
- Varno.
- Brezskrbna izkušnja komentiranja.

#### Slabosti
- Zahteva razvoj na strani strežnika.

#### Posodabljanje podatkov uporabnika

S Secure SSO vsakič, ko posredujete sso user payload, posodobimo njihovega uporabnika z najnovejšimi informacijami. Na primer, če
ima uporabnik uporabniško ime `X`, in podate `Y` v SSO payloadu, bo njihovo uporabniško ime postalo `Y`.

Če želite z tem pristopom odstraniti vrednosti, jih nastavite na `null` (ne `undefined`).

#### Secure SSO API

Zagotavljamo tudi API za interakcijo s SSO uporabniki. Glejte [dokumentacijo](/guide-api.html#sso-user-structure).

Upoštevajte, da se pri uporabi Secure SSO uporabniki samodejno ustvarijo v ozadju ob nalaganju strani. Uporabnikov vam ni treba množično uvažati.

### Možnost dva - Simple SSO

Alternativa Secure SSO je preprosto posredovanje informacij o uporabniku widgetu za komentiranje.

Podati e-poštnega naslova pri Simple SSO ni obvezno, vendar bodo brez tega njihovi komentarji prikazani kot "Unverified".

<sup>Opomba!</sup> Od začetka leta 2022 uporabniška imena s Simple SSO ne morajo biti več enolična po vsem FastComments.com.

Idealno bi bilo, da se Simple SSO izbere le pri razvoju na platformi, ki ne omogoča dostopa do strežniške strani.

#### Zahteve
- Osnovno znanje razvoja na odjemalski strani.
- Poznati morate vsaj uporabnikov e-poštni naslov.

#### Prednosti
- Preprosto.
- Vsa aktivnost se še vedno preveri.
- Uporabnik nikoli ne vnese svojega uporabniškega imena ali e-poštnega naslova.

#### Slabosti
- Manj varno kot Secure SSO, saj je mogoče odjemalski payload oblikovati tako, da postane kateri koli uporabnik.

#### Simple SSO API

Uporabniki, samodejno ustvarjeni prek Simple SSO toka, so shranjeni kot objekti `SSOUser`. Do njih je mogoče dostopati in jih upravljati prek API-ja `SSOUser`. Glejte [dokumentacijo](/guide-api.html#sso-user-structure).