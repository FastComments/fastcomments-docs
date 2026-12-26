Ovaj vodič pokriva uobičajene probleme sa SAML autentifikacijom i njihova rešenja.

### Problemi sa sertifikatima i bezbednošću

#### Greška nevažećeg sertifikata

**Simptomi**:
- Greška "Certificate validation failed"
- Korisnici ne mogu da završe SAML autentifikaciju
- SAML odgovori se odbijaju

**Uobičajeni uzroci**:
- Format sertifikata je netačan
- Sertifikat je istekao
- Pružen je pogrešan sertifikat
- Višak znakova ili praznog prostora u sertifikatu

**Rešenja**:
1. **Proverite format sertifikata**:
   - Uverite se da sertifikat uključuje markere `-----BEGIN CERTIFICATE-----` i `-----END CERTIFICATE-----`
   - Uklonite sav višak praznog prostora ili prelaza redova
   - Kopirajte sertifikat direktno iz IdP metapodataka ili konfiguracije

2. **Proverite validnost sertifikata**:
   - Proverite da sertifikat nije istekao
   - Potvrdite da je sertifikat za ispravni IdP
   - Koristite online validatore sertifikata da proverite format

3. **Ponovo preuzmite sertifikat**:
   - Preuzmite svež sertifikat sa IdP-a
   - Koristite IdP metadata URL ako je dostupan
   - Potvrdite da sertifikat odgovara trenutnoj IdP konfiguraciji

#### Provera potpisa nije uspela

**Simptomi**:
- Greške validacije potpisa SAML assertion-a
- Autentifikacija ne uspeva nakon IdP prijave
- Poruke o grešci "Invalid signature"

**Rešenja**:
1. **Neslaganje algoritma**:
   - Proverite da li se algoritam potpisa u FastComments-u poklapa sa IdP-om
   - Probajte različite algoritme potpisa (SHA-256, SHA-1, SHA-512)
   - Proverite da se digest algoritam poklapa sa IdP konfiguracijom

2. **Problemi sa sertifikatom**:
   - Uverite se da je konfigurisan ispravan sertifikat za potpisivanje
   - Proverite da sertifikat odgovara privatnom ključu koji koristi IdP
   - Proverite da li postoji rotacija sertifikata u IdP-u

### Problemi sa konfiguracijom

#### Pogrešan Entity ID ili ACS URL

**Simptomi**:
- IdP prijavljuje "Unknown Service Provider"
- SAML odgovori idu na pogrešan endpoint
- Autentifikacija se ne završava

**Rešenja**:
1. **Proverite SP informacije**:
   - Kopirajte tačan Entity ID iz FastComments konfiguracije
   - Uverite se da ACS URL odgovara formatu: `https://fastcomments.com/saml/callback/{tenant-id}`
   - Proverite da nema grešaka u kucanju tenant ID-a

2. **IdP konfiguracija**:
   - Ažurirajte IdP sa ispravnim SP Entity ID-om
   - Konfigurišite odgovarajući ACS/Reply URL
   - Proverite IdP binding podešavanja (poželjan je HTTP-POST)

#### Nedostajući ili netačni atributi

**Simptomi**:
- Korisnici se kreiraju bez odgovarajućih rola
- Nedostaju informacije o korisničkom profilu
- Greške "Email required"

**Rešenja**:
1. **Email atribut**:
   - Uverite se da IdP šalje email atribut
   - Proverite mapiranje naziva atributa (email, emailAddress, itd.)
   - Proverite da je vrednost email-a validna email adresa

2. **Atributi rola**:
   - Potvrdite da IdP šalje informacije o rolama/grupama
   - Proverite da nazivi atributa rola odgovaraju očekivanjima FastComments-a
   - Proverite da se vrednosti rola tačno poklapaju sa nazivima rola u FastComments-u

3. **Format atributa**:
   - Testirajte i format niza i format razdvojen zarezima za role
   - Uverite se da vrednosti atributa nemaju višak praznog prostora
   - Proverite osetljivost na velika i mala slova u nazivima rola

### Problemi sa tokom autentifikacije

#### Petlja preusmeravanja

**Simptomi**:
- Pretraživač se beskonačno preusmerava između FastComments-a i IdP-a
- Autentifikacija se nikada ne završava
- Višestruka preusmeravanja prikazana u developer alatima pretraživača

**Rešenja**:
1. **Proverite SP konfiguraciju**:
   - Proverite da se Entity ID tačno poklapa sa IdP konfiguracijom
   - Uverite se da je ACS URL ispravno konfigurisan u IdP-u
   - Proverite da nema kosih crta na kraju URL-ova

2. **Problemi sa sesijom**:
   - Obrišite kolačiće pretraživača i pokušajte ponovo
   - Testirajte u incognito/privatnom prozoru pretraživača
   - Proverite podešavanja isteka sesije

#### Odbijen pristup nakon autentifikacije

**Simptomi**:
- SAML autentifikacija uspeva
- Korisnik se preusmerava na FastComments
- Prikazuje se "Access denied" ili greška u dozvolama

**Rešenja**:
1. **Dodela rola**:
   - Proverite da korisnik ima odgovarajuće role u IdP-u
   - Proverite da se atribut rola šalje u SAML odgovoru
   - Potvrdite da se nazivi rola tačno poklapaju sa zahtevima FastComments-a

2. **Ograničenja paketa**:
   - Proverite da nalog ima Flex, Pro ili Unlimited plan
   - Proverite da je SAML funkcija omogućena za paket
   - Kontaktirajte podršku ako paket uključuje SAML ali funkcija nije dostupna

### Problemi specifični za Identity Provider

#### Microsoft Azure AD

**Uobičajeni problemi**:
- Dodele app rola se ne odražavaju u tokenima
- Claims se ne šalju ispravno
- Zahtevi za dodelu korisnika

**Rešenja**:
- Proverite dodelu korisnika FastComments aplikaciji
- Proverite da su app role ispravno konfigurisane
- Uverite se da mapiranje claims uključuje potrebne atribute

#### Okta

**Uobičajeni problemi**:
- Filteri grupa ne rade ispravno
- Pogrešno konfigurisane attribute statements
- Problemi sa dodelom aplikacije

**Rešenja**:
- Pregledajte konfiguraciju attribute statement-a
- Proverite dodelu grupa i pravila filtriranja
- Proverite da je aplikacija dodeljena odgovarajućim korisnicima/grupama

#### Google Workspace

**Uobičajeni problemi**:
- Prilagođeni atributi se ne mapiraju ispravno
- Članstvo u grupama se ne šalje
- Greške u konfiguraciji SAML aplikacije

**Rešenja**:
- Konfigurišite prilagođenu šemu za atribute rola
- Proverite propagaciju članstva u grupama
- Proverite mapiranje atributa SAML aplikacije

### Problemi sa mrežom i konektivnošću

#### Greške isteka vremena

**Simptomi**:
- Proces autentifikacije ističe
- Greške "Request timeout" ili slične
- Spor tok autentifikacije

**Rešenja**:
1. **Mrežna konektivnost**:
   - Proverite da firewall pravila dozvoljavaju komunikaciju sa FastComments-om
   - Proverite DNS rezoluciju za fastcomments.com
   - Testirajte mrežnu konektivnost od IdP-a do FastComments-a

2. **Problemi sa performansama**:
   - Proverite vreme odgovora IdP-a
   - Proverite da validacija lanca sertifikata nije spora
   - Razmotrite mrežni kašnjenje između IdP-a i korisnika

#### SSL/TLS problemi

**Simptomi**:
- Upozorenja o sertifikatima tokom autentifikacije
- Neuspesi SSL handshake-a
- Greške "Secure connection failed"

**Rešenja**:
- Uverite se da svi SAML endpoint-i koriste HTTPS
- Proverite validnost sertifikata za sve uključene domene
- Proverite kompatibilnost TLS verzije

### Debugovanje i logovanje

#### Omogućavanje debug informacija

1. **Developer alati pretraživača**:
   - Pratite Network tab tokom SAML toka
   - Proverite Console za JavaScript greške
   - Ispitajte SAML POST zahteve (ako su vidljivi)

2. **IdP logovanje**:
   - Omogućite SAML debugovanje u vašem IdP-u
   - Pregledajte IdP logove za detalje SAML zahteva/odgovora
   - Proverite probleme sa mapiranjem atributa

#### Uobičajene log poruke

**FastComments logovi**:
- "SAML config not found" - SAML nije omogućen ili je pogrešno konfigurisan
- "Invalid certificate" - Validacija sertifikata nije uspela
- "Missing email attribute" - Obavezan email nije pružen u SAML odgovoru

**IdP logovi**:
- "Unknown service provider" - Nepoklapanje Entity ID-a
- "Invalid ACS URL" - Assertion Consumer Service URL je netačan
- "User not assigned" - Korisnik nema pristup SAML aplikaciji

### Traženje pomoći

#### Informacije koje treba prikupiti

Kada kontaktirate podršku, pružite:
- Tačne poruke o greškama i vremenske oznake
- Detalje SAML konfiguracije (bez osetljivih podataka)
- Tip i verziju IdP-a
- Korake za reprodukciju problema
- Informacije o pretraživaču i mreži

#### FastComments podrška

Za probleme vezane za SAML:
1. Koristite [support portal](https://fastcomments.com/auth/my-account/help)
2. Uključite tenant ID i email adrese pogođenih korisnika
3. Pružite poruke o greškama i detalje konfiguracije
4. Navedite tip IdP-a i pristup konfiguraciji

#### IdP podrška

Za probleme specifične za IdP:
- Konsultujte IdP dokumentaciju za rešavanje SAML problema
- Koristite IdP kanale podrške za probleme sa konfiguracijom
- Iskoristite IdP community forume za uobičajene probleme

### Saveti za prevenciju

#### Najbolje prakse

1. **Temeljno testirajte**:
   - Testirajte izmene konfiguracije u ne-produkcionom okruženju
   - Proverite sa više test korisnika
   - Dokumentujte funkcionalne konfiguracije

2. **Redovno pratite**:
   - Podesite praćenje neuspeha SAML autentifikacije
   - Pregledajte datume isteka sertifikata
   - Pratite izmene IdP konfiguracije

3. **Dokumentacija**:
   - Održavajte dokumentaciju SAML konfiguracije
   - Dokumentujte sve prilagođene konfiguracije ili zaobilazna rešenja
   - Čuvajte kontakt informacije IdP administratora

#### Proaktivno održavanje

1. **Upravljanje sertifikatima**:
   - Pratite datume isteka sertifikata
   - Planirajte procedure rotacije sertifikata
   - Testirajte ažuriranja sertifikata pre isteka

2. **Pregledi konfiguracije**:
   - Redovno pregledajte SAML konfiguraciju
   - Proverite da IdP konfiguracija ostaje aktuelna
   - Ažurirajte dokumentaciju kako se vrše izmene