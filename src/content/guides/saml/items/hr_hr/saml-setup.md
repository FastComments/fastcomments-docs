Postavljanje SAML autentifikacije u FastComments zahtijeva i konfiguraciju u vašem admin nadzornoj ploči i postavljanje kod vašeg davatelja identiteta.

### Preduvjeti

Prije konfiguracije SAML-a, provjerite imate li:

- FastComments Flex, Pro ili Unlimited plan (SAML nije dostupan na Creators planu)
- Administratorski pristup vašem FastComments računu
- Administratorski pristup vašem davatelju identiteta
- SAML metapodatke ili informacije o certifikatu vašeg IdP-a

### Pristup SAML konfiguraciji

1. Prijavite se u svoju [FastComments admin nadzornu ploču](https://fastcomments.com/auth/my-account)
2. Idite na **API/SSO Settings** u lijevom bočnom izborniku
3. Kliknite gumb **SAML Config**

Ako ne vidite gumb SAML Config, provjerite:
- Ima li vaš račun potreban paket (Flex, Pro ili Unlimited)
- Imate li administratorske dozvole
- Ima li vaš korisnik uloge API Admin ili Admin Admin

### Osnovna SAML konfiguracija

#### Omogućavanje SAML autentifikacije

1. Označite potvrdni okvir **Enable SAML Authentication**
2. Time se aktivira SAML za vašeg najmoprimca (tenant) i omogućuju polja za konfiguraciju

#### Obavezna polja

**IdP Single Sign-On URL** *(Obavezno)*
- URL na koji će korisnici biti preusmjereni radi autentifikacije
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
- Ako ostavite prazno, zadana vrijednost je vaša FastComments URL adresa
- Treba odgovarati issueru konfiguriranom u vašem IdP-u

### Napredna konfiguracija

#### Sigurnosne postavke

**Algoritam potpisa**
- Zadana vrijednost je SHA-256 (preporučeno)
- Opcije: SHA-1, SHA-256, SHA-512
- Treba odgovarati konfiguraciji vašeg IdP-a

**Algoritam sažetka (digest)**
- Zadana vrijednost je SHA-256 (preporučeno)
- Koristi se za izračun sažetka u SAML odgovorima
- Treba odgovarati konfiguraciji vašeg IdP-a

**Name ID format**
- Zadana vrijednost je format e-mail adrese
- Određuje kako se formatiraju identifikatori korisnika
- Uobičajene opcije: Email Address, Persistent, Transient

#### Šifriranje (neobavezno)

**Privatni ključ za dešifriranje**
- Potreban je samo ako vaš IdP šifrira SAML asercije
- Zalijepite svoj privatni ključ koji se koristi za dešifriranje
- Većina implementacija ne zahtijeva šifriranje asercija

### Spremanje konfiguracije

1. Pregledajte sve postavke radi točnosti
2. Kliknite **Save SAML Configuration**
3. Sustav će provjeriti vašu konfiguraciju
4. Ako je uspješno, vidjet ćete potvrdnu poruku

### Sljedeći koraci

Nakon spremanja vaše FastComments SAML konfiguracije:

1. Konfigurirajte svog davatelja identiteta koristeći informacije o davatelju usluga (Service Provider)
2. Testirajte tijek autentifikacije
3. Postavite korisničke uloge i dozvole prema potrebi

Informacije o davatelju usluga (Service Provider) potrebne za konfiguraciju vašeg IdP-a bit će prikazane nakon što se SAML omogući.