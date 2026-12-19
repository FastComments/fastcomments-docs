SSO ali single-sign-on je nabor konvencij, ki vam ali vašim uporabnikom omogočajo uporabo FastComments brez ustvarjanja dodatnega računa.

Če ne omogočate anonimnega komentiranja, je za komentiranje s FastComments potreben račun. Postopek registracije naredimo zelo preprost - uporabnik ob komentiranju samo pusti svoj e-poštni naslov.
Vendar pa razumemo, da tudi to predstavlja dodatno oviro, ki se je nekatera spletna mesta želijo izogniti.

To oviro lahko zmanjšamo tako, da imate za celotno spletno mesto samo en prijavni postopek.

### Kako jo pridobim?
Vse vrste računov trenutno imajo dostop do SSO. Vendar pa se največje število SSO uporabnikov razlikuje glede na vaš paket. Kot pri drugih funkcijah, paketi Pro, Plus in Business ter višji zagotavljajo neposredno podporo pri razvoju.

Primerjajmo možnosti in se nato poglobimo v podrobnosti vsake od njih.

### Migracije uporabnikov in komentarjev

Pri migraciji s platforme s SSO, kot je Disqus, že imate uporabnike in njihove komentarje.

Komentarji se uvozijo kot del vaše migracije, bodisi prek API-ja, našega Import UI ali podpore strankam. Import UI je prednostna izbira, če podpira platformo, s katere
migrirate, saj vključuje obravnavo napak, izvlečenje in nalaganje avatarjev ter medijev, in sistem za spremljanje paketnih opravil.

Uporabniki sami se dodajo samodejno ob prvem ogledu niti komentarjev. Alternativno jih je mogoče vnaprej dodati prek API-ja, vendar to delo nima
veliko prednosti.

Če so komentarji uvoženi, SSO uporabniki pa niso ročno dodani prek API-ja, se bodo komentarji samodejno migrirali na uporabnikov račun ob prvem
ustvarjanju, ko si ogleda katero koli nit komentarjev. Takrat bo lahko upravljal, urejal in brisal komentarje, ki jih je prvotno napisal.

Samodejna migracija poteka prek e-pošte ali uporabniškega imena. Nekatere platforme pri izvozu ne zagotavljajo e-pošte, kot je Disqus, zato v tem primeru uporabimo uporabniško ime.
- Dokler podate ujemajoče se uporabniško ime in e-poštni naslov v SSO payloadu, bomo e-poštni naslov dodali posameznim objektom komentarjev, tako da bodo obvestila in omembe delovali.

Če želite uvoziti komentarje in uporabnike hkrati, sodelujte s podporo za migracijo komentarjev na ustrezne račune uporabnikov, potem ko so uporabniki uvoženi
prek API-ja.

Če povzamemo, najlažja pot za migracijo je:

1. Uvozite komentarje.
   1. Avatarji in drugi mediji se samodejno migrirajo, če uporabljate Import UI v `Manage Data -> Imports`.
2. Nastavite Secure ali Simple SSO.
3. Pustite, da se migracija zgodi samodejno za vsakega uporabnika, ko se prvič prijavi.
   1. To običajno podaljša čas nalaganja strani za manj kot eno sekundo, če ima uporabnik manj kot 50k komentarjev.

### Uporabniki WordPress
Če uporabljate naš <a href="https://wordpress.org/plugins/fastcomments/" target="_blank">WordPress vtičnik</a>, potem ni treba pisati kode! Preprosto pojdite na Admin stran vtičnika, kliknite SSO Settings in nato Enable.

To vas pripelje do čarovnika z enim klikom, ki bo ustvaril vaš API ključ, ga poslal v vašo WordPress namestitev in vklopil SSO. To smo za vas združili v en sam klik.

Upoštevajte, da če vtičnik nameščate prvič, morate najprej dokončati postopek nastavitve, preden vidite admin stran z gumbom SSO Settings.

#### WordPress SSO - Moderatorji

Upoštevajte, da se trenutno za prikaz značke "Moderator" poleg vaših moderatorjev, ko komentirajo z FastComments WordPress vtičnikom,
mora biti vsak od njih dodan tudi kot Moderator v FastComments nadzorni plošči in imeti preverjen e-poštni naslov.

### Prilagojene integracije

Za prilagojene integracije obstajata dve možnosti.

### Možnost ena - Secure SSO

S Secure SSO FastComments ve, da je uporabnik, ki komentira, glasuje in bere komentarje, resničen uporabnik na vašem spletnem mestu.

Dokler ustvarite veljaven payload, bo uporabnik vedno imel brezhibno izkušnjo komentiranja.

S Secure SSO je SSO payload ustvarjen **na strežniški strani** z uporabo HMAC avtentikacije in nato posredovan gradniku na **odjemalski strani**.

S Secure SSO je uporabnikov račun **popolnoma ločen** od preostale uporabniške baze FastComments. To pomeni, da če imamo dva partnerja
Podjetje A in Podjetje B, ima lahko vsak SSO uporabnika z uporabniškim imenom "Bob".

#### Zahteve
- Nekaj osnovnega znanja o razvoju na strani strežnika.
- Nekaj osnovnega znanja o delu s skrivnimi API ključi.
- Nekaj osnovnega znanja o razvoju API-jev ali strežniškem izrisu strani.

#### Prednosti
- Varno.
- Brezhibna izkušnja komentiranja.

#### Slabosti
- Zahteva razvoj na strani strežnika.

#### Posodabljanje podatkov uporabnika

S Secure SSO vsakič, ko posredujete sso user payload, posodobimo njihovega uporabnika z najnovejšimi informacijami. Na primer, če
ima uporabnik uporabniško ime `X`, in posredujete `Y` v SSO payloadu, bo njihovo uporabniško ime postalo `Y`.

Če želite s tem pristopom odstraniti vrednosti, jih nastavite na `null` (ne `undefined`).

#### Secure SSO API

Zagotavljamo tudi API za interakcijo s SSO uporabniki. Glejte [dokumentacijo](/guide-api.html#sso-user-structure).

Upoštevajte, da se pri uporabi Secure SSO uporabniki samodejno ustvarijo v ozadju ob nalaganju strani. Uporabnikov vam ni treba množično uvažati.

### Možnost dva - Simple SSO

Alternativa Secure SSO je preprosto posredovanje informacij o uporabniku gradniku za komentiranje.

Podati e-poštni naslov s Simple SSO ni obvezno, vendar brez tega bodo njihovi komentarji prikazani kot "Unverified".

<sup>Opomba!</sup> Od začetka leta 2022 uporabniška imena s Simple SSO ne morejo biti enolična po vsem FastComments.com.

Idealno bi bilo, da se Simple SSO izbere le pri razvoju na platformi, ki ne zagotavlja dostopa do strežniške strani.

#### Zahteve
- Nekaj osnovnega znanja o razvoju na odjemalski strani.
- Poznati morate vsaj uporabnikov e-poštni naslov.

#### Prednosti
- Preprosto.
- Vsa dejavnost je še vedno preverjena.
- Uporabnik nikoli ne vnese svojega uporabniškega imena ali e-pošte.

#### Slabosti
- Manj varno kot Secure SSO, saj bi lahko bil odjemalski payload izdelan tako, da postane kateri koli uporabnik.

#### Simple SSO API

Uporabniki, samodejno ustvarjeni prek Simple SSO toka, so shranjeni kot objekti `SSOUser`. Do njih je mogoče dostopati in jih upravljati prek API-ja `SSOUser`. Glejte [dokumentacijo](/guide-api.html#sso-user-structure).