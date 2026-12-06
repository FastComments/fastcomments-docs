SSO ali single-sign-on je niz konvencij, ki vam ali vašim uporabnikom omogočajo uporabo FastComments brez ustvarjanja novega računa.

Če ne dovolite anonimnega komentiranja, je za komentiranje s FastComments potreben račun. Postopek registracije naredimo zelo preprost - uporabnik ob komentiranju samo pusti svoj e-poštni naslov.
Vendar pa razumemo, da tudi to predstavlja dodatno oviro, ki se je nekatera mesta želijo izogniti.

To oviro lahko zmanjšamo tako, da imate za celotno spletno mesto samo en prijavni tok.

### Kako ga pridobim?
Vse vrste računov trenutno imajo dostop do SSO. Vendar pa se največje število SSO uporabnikov razlikuje glede na vaš paket. Kot pri drugih funkcijah, paketa Plus in Pro ter višji nudijo neposredno razvojno podporo.

Primerjajmo možnosti in se nato poglobimo v podrobnosti vsake od njih.

### Migracije uporabnikov in komentarjev

Pri migraciji s platforme s SSO, kot je Disqus, boste že imeli uporabnike in njihove komentarje.

Komentarji se uvozijo kot del vaše migracije, bodisi prek API-ja, našega Import UI ali podpore strankam. Import UI je prednostna izbira, če podpira platformo, s katere
migrirate, saj vključuje obravnavo napak, izvlečenje in nalaganje avatarjev ter medijev in sistem za spremljanje paketnih opravil.

Uporabniki sami se dodajo samodejno ob prvem ogledu niti komentarjev. Alternativno jih je mogoče vnaprej dodati prek API-ja, vendar to delo nima
veliko prednosti.

Če so komentarji uvoženi, SSO uporabniki pa niso ročno dodani prek API-ja, bodo komentarji samodejno migrirani na uporabnikov račun ob prvem
ustvarjanju, ko si ogleda katero koli nit komentarjev. Nato bodo lahko upravljali, urejali in brisali komentarje, ki jih je prvotno napisal.

Samodejna migracija se izvede prek e-pošte ali uporabniškega imena. Nekatere platforme pri izvozu ne zagotavljajo e-pošte, kot je Disqus, zato v tem primeru uporabimo uporabniško ime.
- Dokler posredujete ujemajoče se uporabniško ime in e-poštni naslov v SSO payload, bomo e-poštni naslov dodali posameznim objektom komentarjev, tako da bosta obvestila in omembe delovali.

Če želite uvoziti svoje komentarje in uporabnike hkrati, sodelujte s podporo za migracijo komentarjev na ustrezne račune uporabnikov, potem ko so uporabniki uvoženi
prek API-ja.

Torej, za povzetek najlažje poti za migracijo:

1. Uvozite komentarje.
   1. Avatarji in drugi mediji se samodejno migrirajo, če uporabljate Import UI v `Manage Data -> Imports`.
2. Nastavite Secure ali Simple SSO.
3. Pustite, da se migracija zgodi samodejno za vsakega uporabnika, ko se prvič prijavi.
   1. To običajno doda manj kot sekundo času nalaganja strani, če ima uporabnik manj kot 50k komentarjev.

### Uporabniki WordPress
Če uporabljate naš <a href="https://wordpress.org/plugins/fastcomments/" target="_blank">WordPress vtičnik</a>, potem ni treba pisati kode! Preprosto pojdite na Admin stran vtičnika, kliknite SSO Settings in nato Enable.

To vas bo pripeljalo do čarovnika z enim klikom gumba, ki bo ustvaril vaš API ključ, ga poslal na vašo WordPress namestitev in vklopil SSO. To smo za vas združili v en sam klik gumba.

Upoštevajte, da če vtičnik nameščate prvič, boste morali dokončati postopek nastavitve, preden videli admin stran z gumbom SSO Settings.

#### WordPress SSO - Moderatorji

Upoštevajte, da trenutno, da se znak "Moderator" prikaže ob vaših moderatorjih, ko komentirajo s FastComments WordPress vtičnikom,
mora biti dodan tudi kot Moderator v FastComments nadzorni plošči in imeti preverjen svoj e-poštni naslov.

### Integracije po meri

Za integracije po meri obstajata dve možnosti.

### Možnost ena - Secure SSO

S Secure SSO FastComments ve, da je uporabnik, ki komentira, glasuje in bere komentarje, pravi uporabnik na vašem spletnem mestu.

Dokler ustvarite veljaven payload, bo uporabnik vedno imel brezskrbno izkušnjo komentiranja.

S Secure SSO se SSO payload ustvari **strežniško** z uporabo HMAC avtentikacije in nato posreduje widgetu na **odjemalcu**.

S Secure SSO je uporabnikov račun **popolnoma ločen** od preostale uporabniške baze FastComments. To pomeni, da če imamo dva partnerja
Company A in Company B, ima lahko vsak SSO uporabnika z uporabniškim imenom "Bob".

#### Zahteve
- Nekaj osnovnega znanja o razvoju na strani strežnika.
- Nekaj osnovnega znanja o delu s skrivnimi API ključi.
- Nekaj osnovnega znanja o razvoju API-jev ali strežniškem izrisu.

#### Prednosti
- Varno.
- Brezskrbna izkušnja komentiranja.

#### Slabosti
- Zahteva razvoj na strani strežnika.

#### Posodabljanje uporabniških podatkov

S Secure SSO bomo vsakič, ko posredujete sso user payload, posodobili njihovega uporabnika z najnovejšimi informacijami. Na primer, če
ima uporabnik uporabniško ime `X`, in posredujete `Y` v SSO payload, bo njihovo uporabniško ime postalo `Y`.

Če želite s tem pristopom odstraniti vrednosti, jih nastavite na `null` (ne `undefined`).

#### Secure SSO API

Zagotavljamo tudi API za interakcijo s SSO uporabniki. Glejte [dokumentacijo](/guide-api.html#sso-user-structure).

Upoštevajte, da se pri uporabi Secure SSO uporabniki samodejno ustvarijo v ozadju ob nalaganju strani. Uporabnikov vam ni treba množično uvažati.

### Možnost dva - Simple SSO

Alternativa Secure SSO je preprosto posredovanje informacij o uporabniku widgetu za komentiranje.

Posredovanje e-poštnega naslova s Simple SSO ni obvezno, vendar brez tega bodo njihovi komentarji prikazani kot "Unverified".

<sup>Opomba!</sup> Od začetka leta 2022 uporabniška imena s Simple SSO ne potrebujejo biti enolična na vsem FastComments.com.

Idealno bi bilo, da se Simple SSO izbere le pri razvoju na platformi, ki ne zagotavlja dostopa do strežnika.

#### Zahteve
- Nekaj osnovnega znanja o razvoju na strani odjemalca.
- Treba je poznati vsaj uporabnikov e-poštni naslov.

#### Prednosti
- Preprosto.
- Vsa dejavnost še vedno dobi potrditev.
- Uporabnik nikoli ne vpiše svojega uporabniškega imena ali e-pošte.

#### Slabosti
- Manj varno kot Secure SSO, saj bi lahko bil payload na strani odjemalca izdelan tako, da postane kateri koli uporabnik.

#### Simple SSO API

Uporabniki, samodejno ustvarjeni prek Simple SSO toka, so shranjeni kot `SSOUser` objekti. Dostopni in upravljani so prek `SSOUser` API-ja. Glejte [dokumentacijo](/guide-api.html#sso-user-structure).