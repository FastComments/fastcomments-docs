Postavljanje SAML autentifikacije u FastComments zahtijeva i konfiguraciju u vašem admin nadzornoj ploči i postavku u vašem davatelju identiteta.

### Preduvjeti

Prije konfiguriranja SAML-a, provjerite imate li:

- FastComments Unlimited plan ili prilagođeni enterprise plan. Creators, Flex i Pro ne uključuju SAML, osim nekih starijih Flex i Pro računa koji ga već imaju.
- Administratorski pristup vašem FastComments računu
- Administratorski pristup vašem davatelju identiteta
- SAML metapodatke ili informacije o certifikatu vašeg IdP-a

### Pristup SAML konfiguraciji

1. Prijavite se u svoju [FastComments admin nadzornu ploču](https://fastcomments.com/auth/my-account)
2. Idite na **API/SSO Settings** u lijevom bočnom izborniku
3. Kliknite gumb **SAML Config**

Ako ne vidite gumb SAML Config, provjerite:
- Da paket vašeg računa uključuje SAML (Unlimited ili prilagođeni enterprise plan)
- Da imate administratorske dozvole
- Da vaš korisnik ima uloge API Admin ili Admin Admin

### Osnovna SAML konfiguracija

#### Omogućavanje SAML autentifikacije

1. Označite potvrdni okvir **Enable SAML Authentication**
2. Time se aktivira SAML za vašeg stanara i omogućuju konfiguracijska polja

#### Obavezna polja

**IdP Single Sign-On URL** *(Obavezno)*
- URL na koji će korisnici biti preusmjereni za autentifikaciju
- Obično ga pruža vaš davatelj identiteta
- Primjer: `https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509 certifikat** *(Obavezno)*
- Javni certifikat vašeg davatelja identiteta
- Koristi se za provjeru autentičnosti SAML odgovora
- Mora sadržavati cijeli certifikat s BEGIN/END oznakama
- Primjer formata:
```
-----BEGIN CERTIFICATE-----
MIICXjCCAcegAwIBAgIBADANBgkqhkiG9w0BAQsFADA...
-----END CERTIFICATE-----
```

#### Neobavezna polja

**IdP Entity ID / Issuer**
- Identificira vašeg davatelja identiteta
- Ako ostavite prazno, zadano je vaša FastComments URL adresa
- Treba odgovarati issueru konfiguriranom u vašem IdP-u

### Napredna konfiguracija

#### Sigurnosne postavke

**Algoritam potpisa**
- Zadano je SHA-256 (preporučeno)
- Opcije: SHA-1, SHA-256, SHA-512
- Treba odgovarati konfiguraciji vašeg IdP-a

**Digest algoritam**
- Zadano je SHA-256 (preporučeno)
- Koristi se za izračun digesta u SAML odgovorima
- Treba odgovarati konfiguraciji vašeg IdP-a

**Name ID format**
- Zadano je format e-mail adrese
- Određuje kako se formatiraju identifikatori korisnika
- Uobičajene opcije: Email Address, Persistent, Transient

#### Šifriranje (neobavezno)

**Privatni ključ za dešifriranje**
- Potreban samo ako vaš IdP šifrira SAML tvrdnje (assertions)
- Zalijepite svoj privatni ključ koji se koristi za dešifriranje
- Većina implementacija ne zahtijeva šifriranje tvrdnji

### Spremanje konfiguracije

1. Pregledajte sve postavke radi točnosti
2. Kliknite **Save SAML Configuration**
3. Sustav će provjeriti vašu konfiguraciju
4. Ako je uspješno, vidjet ćete potvrdnu poruku

### Sljedeći koraci

Nakon spremanja FastComments SAML konfiguracije:

1. Konfigurirajte svog davatelja identiteta pomoću informacija o davatelju usluga (Service Provider)
2. Testirajte tijek autentifikacije
3. Postavite korisničke uloge i dozvole prema potrebi

Informacije o davatelju usluga (Service Provider) potrebne za konfiguraciju vašeg IdP-a bit će prikazane nakon što se SAML omogući.