Ta vodnik pokriva pogoste težave s SAML avtentikacijo in njihove rešitve.

### Težave s certifikati in varnostjo

#### Napaka neveljavnega certifikata

**Simptomi**:
- Napaka "Certificate validation failed"
- Uporabniki ne morejo dokončati SAML avtentikacije
- SAML odgovori so zavrnjeni

**Pogosti vzroki**:
- Format certifikata je napačen
- Certifikat je potekel
- Bil je posredovan napačen certifikat
- Dodatni znaki ali presledki v certifikatu

**Rešitve**:
1. **Preverite format certifikata**:
   - Poskrbite, da certifikat vsebuje oznaki `-----BEGIN CERTIFICATE-----` in `-----END CERTIFICATE-----`
   - Odstranite vse dodatne presledke ali prelome vrstic
   - Kopirajte certifikat neposredno iz IdP metapodatkov ali konfiguracije

2. **Preverite veljavnost certifikata**:
   - Preverite, da certifikat ni potekel
   - Potrdite, da certifikat pripada pravemu IdP
   - Uporabite spletne validatorje certifikatov za preverjanje formata

3. **Ponovno prenesite certifikat**:
   - Prenesite svež certifikat iz IdP
   - Uporabite URL IdP metapodatkov, če je na voljo
   - Potrdite, da certifikat ustreza trenutni konfiguraciji IdP

#### Preverjanje podpisa ni uspelo

**Simptomi**:
- Napake pri validaciji podpisa SAML asercije
- Avtentikacija ne uspe po prijavi v IdP
- Sporočila o napaki "Invalid signature"

**Rešitve**:
1. **Neujemanje algoritma**:
   - Preverite, da se algoritem podpisa v FastComments ujema z IdP
   - Poskusite različne algoritme podpisa (SHA-256, SHA-1, SHA-512)
   - Preverite, da se algoritem digest ujema s konfiguracijo IdP

2. **Težave s certifikatom**:
   - Poskrbite, da je konfiguriran pravi podpisni certifikat
   - Preverite, da certifikat ustreza zasebnemu ključu, ki ga uporablja IdP
   - Preverite morebitno rotacijo certifikatov v IdP

### Težave s konfiguracijo

#### Napačen Entity ID ali ACS URL

**Simptomi**:
- IdP poroča "Unknown Service Provider"
- SAML odgovori gredo na napačen endpoint
- Avtentikacija se ne dokonča

**Rešitve**:
1. **Preverite SP informacije**:
   - Kopirajte točen Entity ID iz konfiguracije FastComments
   - Poskrbite, da ACS URL ustreza formatu: `https://fastcomments.com/saml/callback/{tenant-id}`
   - Preverite morebitne tipkarske napake v tenant ID

2. **Konfiguracija IdP**:
   - Posodobite IdP s pravilnim SP Entity ID
   - Konfigurirajte pravilen ACS/Reply URL
   - Preverite nastavitve povezave IdP (priporočen HTTP-POST)

#### Manjkajoči ali napačni atributi

**Simptomi**:
- Uporabniki ustvarjeni brez pravih vlog
- Manjkajoče informacije profila uporabnika
- Napake "Email required"

**Rešitve**:
1. **Atribut e-pošte**:
   - Poskrbite, da IdP pošilja atribut e-pošte
   - Preverite preslikavo imen atributov (email, emailAddress itd.)
   - Preverite, da je vrednost e-pošte veljaven e-poštni naslov

2. **Atributi vlog**:
   - Potrdite, da IdP pošilja informacije o vlogah/skupinah
   - Preverite, da se imena atributov vlog ujemajo s pričakovanji FastComments
   - Preverite, da se vrednosti vlog točno ujemajo z imeni vlog FastComments

3. **Format atributov**:
   - Preizkusite tako format polja kot format ločen z vejicami
   - Poskrbite, da vrednosti atributov ne vsebujejo dodatnih presledkov
   - Preverite občutljivost na velike/male črke v imenih vlog

### Težave s potekom avtentikacije

#### Zanka preusmeritev

**Simptomi**:
- Brskalnik se neskončno preusmerja med FastComments in IdP
- Avtentikacija se nikoli ne dokonča
- Več preusmeritev vidnih v razvojnih orodjih brskalnika

**Rešitve**:
1. **Preverite SP konfiguracijo**:
   - Preverite, da se Entity ID točno ujema s konfiguracijo IdP
   - Poskrbite, da je ACS URL pravilno konfiguriran v IdP
   - Preverite morebitne poševnice na koncu URL-jev

2. **Težave z sejo**:
   - Počistite piškotke brskalnika in poskusite znova
   - Preizkusite v inkognitovem/zasebnem oknu brskalnika
   - Preverite nastavitve časovne omejitve seje

#### Dostop zavrnjen po avtentikaciji

**Simptomi**:
- SAML avtentikacija uspe
- Uporabnik je preusmerjen na FastComments
- Prikazana napaka "Access denied" ali napaka dovoljenj

**Rešitve**:
1. **Dodelitev vlog**:
   - Preverite, da ima uporabnik ustrezne vloge v IdP
   - Preverite, da je atribut vloge poslan v SAML odgovoru
   - Potrdite, da se imena vlog točno ujemajo z zahtevami FastComments

2. **Omejitve paketa**:
   - Preverite, da ima račun paket Unlimited ali prilagojen enterprise paket
   - Preverite, da je funkcija SAML omogočena za paket
   - Kontaktirajte podporo, če paket vključuje SAML, a funkcija ni na voljo

### Težave, specifične za ponudnike identitet

#### Microsoft Azure AD

**Pogoste težave**:
- Dodelitve app vlog se ne odražajo v žetonih
- Claimi niso pravilno poslani
- Zahteve po dodelitvi uporabnikov

**Rešitve**:
- Preverite dodelitev uporabnika aplikaciji FastComments
- Preverite, da so app vloge pravilno konfigurirane
- Poskrbite, da preslikava claimov vključuje zahtevane atribute

#### Okta

**Pogoste težave**:
- Filtri skupin ne delujejo pravilno
- Napačno konfigurirane attribute statements
- Težave z dodelitvijo aplikacije

**Rešitve**:
- Preglejte konfiguracijo attribute statement
- Preverite dodelitev skupin in pravila filtriranja
- Preverite, da je aplikacija dodeljena ustreznim uporabnikom/skupinam

#### Google Workspace

**Pogoste težave**:
- Atributi po meri se ne preslikajo pravilno
- Članstvo v skupinah ni poslano
- Napake v konfiguraciji SAML aplikacije

**Rešitve**:
- Konfigurirajte shemo po meri za atribute vlog
- Preverite propagacijo članstva v skupinah
- Preverite preslikavo atributov SAML aplikacije

### Težave z omrežjem in povezljivostjo

#### Napake časovne omejitve

**Simptomi**:
- Postopek avtentikacije poteče
- Napake "Request timeout" ali podobne
- Počasen potek avtentikacije

**Rešitve**:
1. **Omrežna povezljivost**:
   - Preverite, da pravila požarnega zidu dovoljujejo komunikacijo s FastComments
   - Preverite DNS resolucijo za fastcomments.com
   - Preizkusite omrežno povezljivost od IdP do FastComments

2. **Težave z zmogljivostjo**:
   - Preverite odzivne čase IdP
   - Preverite, da validacija verige certifikatov ni počasna
   - Upoštevajte omrežno zakasnitev med IdP in uporabniki

#### Težave SSL/TLS

**Simptomi**:
- Opozorila o certifikatih med avtentikacijo
- Napake SSL handshake
- Napake "Secure connection failed"

**Rešitve**:
- Poskrbite, da vsi SAML endpointi uporabljajo HTTPS
- Preverite veljavnost certifikatov za vse vpletene domene
- Preverite združljivost različice TLS

### Odpravljanje napak in beleženje

#### Omogočanje razhroščevalnih informacij

1. **Razvojna orodja brskalnika**:
   - Spremljajte zavihek Network med potekom SAML
   - Preverite Console za napake JavaScript
   - Preglejte SAML POST zahtevke (če so vidni)

2. **Beleženje IdP**:
   - Omogočite razhroščevanje SAML v vašem IdP
   - Preglejte dnevnike IdP za podrobnosti SAML zahtevkov/odgovorov
   - Preverite morebitne težave s preslikavo atributov

#### Pogosta sporočila v dnevnikih

**Dnevniki FastComments**:
- "SAML config not found" - SAML ni omogočen ali je napačno konfiguriran
- "Invalid certificate" - Validacija certifikata ni uspela
- "Missing email attribute" - Zahtevana e-pošta ni bila posredovana v SAML odgovoru

**Dnevniki IdP**:
- "Unknown service provider" - Neujemanje Entity ID
- "Invalid ACS URL" - Assertion Consumer Service URL je napačen
- "User not assigned" - Uporabnik nima dostopa do SAML aplikacije

### Pridobivanje pomoči

#### Informacije za zbiranje

Pri kontaktiranju podpore posredujte:
- Točna sporočila o napakah in časovne žige
- Podrobnosti SAML konfiguracije (brez občutljivih podatkov)
- Vrsto in različico IdP
- Korake za reprodukcijo težave
- Informacije o brskalniku in omrežju

#### Podpora FastComments

Za težave v zvezi s SAML:
1. Uporabite [portal podpore](https://fastcomments.com/auth/my-account/help)
2. Vključite tenant ID in e-poštne naslove prizadetih uporabnikov
3. Posredujte sporočila o napakah in podrobnosti konfiguracije
4. Navedite vrsto IdP in pristop k konfiguraciji

#### Podpora IdP

Za težave, specifične za IdP:
- Posvetujte se z dokumentacijo IdP za odpravljanje težav s SAML
- Uporabite kanale podpore IdP za težave s konfiguracijo
- Izkoristite forumi skupnosti IdP za pogoste težave

### Nasveti za preprečevanje

#### Najboljše prakse

1. **Temeljito testiranje**:
   - Preizkusite spremembe konfiguracije v neprodukcijskem okolju
   - Preverite z več testnimi uporabniki
   - Dokumentirajte delujoče konfiguracije

2. **Redno spremljanje**:
   - Nastavite spremljanje napak SAML avtentikacije
   - Preglejte datume poteka certifikatov
   - Spremljajte spremembe konfiguracije IdP

3. **Dokumentacija**:
   - Vzdržujte dokumentacijo SAML konfiguracije
   - Dokumentirajte vse konfiguracije po meri ali rešitve po meri
   - Shranite kontaktne informacije skrbnikov IdP

#### Proaktivno vzdrževanje

1. **Upravljanje certifikatov**:
   - Spremljajte datume poteka certifikatov
   - Načrtujte postopke rotacije certifikatov
   - Preizkusite posodobitve certifikatov pred potekom

2. **Pregledi konfiguracije**:
   - Redno pregledujte SAML konfiguracijo
   - Preverite, da konfiguracija IdP ostaja aktualna
   - Posodabljajte dokumentacijo ob spremembah