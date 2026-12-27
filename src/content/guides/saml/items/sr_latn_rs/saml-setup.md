Podešavanje SAML autentifikacije u FastComments zahteva i konfiguraciju u vašem admin kontrolnom tabli i podešavanje kod vašeg identity provider-a.

### Preduslovi

Pre konfigurisanja SAML-a, proverite da imate:

- FastComments Unlimited plan ili custom enterprise plan. Creators, Flex i Pro planovi ne uključuju SAML, osim nekih starijih Flex i Pro naloga koji ga već imaju.
- Administratorski pristup vašem FastComments nalogu
- Administratorski pristup vašem identity provider-u
- SAML metapodatke ili informacije o sertifikatu vašeg IdP-a

### Pristup SAML konfiguraciji

1. Prijavite se na svoj [FastComments admin kontrolni tabli](https://fastcomments.com/auth/my-account)
2. Idite na **API/SSO Settings** u levoj bočnoj traci
3. Kliknite na dugme **SAML Config**

Ako ne vidite dugme SAML Config, proverite da li:
- Paket vašeg naloga uključuje SAML (Unlimited ili custom enterprise plan)
- Imate administratorske dozvole
- Vaš korisnik ima uloge API Admin ili Admin Admin

### Osnovna SAML konfiguracija

#### Omogućavanje SAML autentifikacije

1. Čekirajte polje **Enable SAML Authentication**
2. Ovo aktivira SAML za vaš tenant i čini polja za konfiguraciju dostupnim

#### Obavezna polja

**IdP Single Sign-On URL** *(Obavezno)*
- URL na koji će korisnici biti preusmereni radi autentifikacije
- Obično ga obezbeđuje vaš identity provider
- Primer: `https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509 Certificate** *(Obavezno)*
- Javni sertifikat vašeg identity provider-a
- Koristi se za proveru autentičnosti SAML odgovora
- Mora sadržati ceo sertifikat sa BEGIN/END markerima
- Primer formata:
```
-----BEGIN CERTIFICATE-----
MIICXjCCAcegAwIBAgIBADANBgkqhkiG9w0BAQsFADA...
-----END CERTIFICATE-----
```

#### Opciona polja

**IdP Entity ID / Issuer**
- Identifikuje vaš identity provider
- Ako ostavite prazno, podrazumeva se vaša FastComments URL adresa
- Trebalo bi da se poklapa sa issuer-om konfigurisanim u vašem IdP-u

### Napredna konfiguracija

#### Bezbednosna podešavanja

**Signature Algorithm**
- Podrazumevano SHA-256 (preporučeno)
- Opcije: SHA-1, SHA-256, SHA-512
- Trebalo bi da se poklapa sa konfiguracijom vašeg IdP-a

**Digest Algorithm**
- Podrazumevano SHA-256 (preporučeno)
- Koristi se za izračunavanje digest-a u SAML odgovorima
- Trebalo bi da se poklapa sa konfiguracijom vašeg IdP-a

**Name ID Format**
- Podrazumevano format Email Address
- Određuje kako se formatiraju identifikatori korisnika
- Česte opcije: Email Address, Persistent, Transient

#### Enkripcija (opciono)

**Private Key for Decryption**
- Potrebno samo ako vaš IdP enkriptuje SAML assertion-e
- Nalepite svoj privatni ključ koji se koristi za dekripciju
- Većina primena ne zahteva enkripciju assertion-a

### Čuvanje konfiguracije

1. Pregledajte sva podešavanja radi tačnosti
2. Kliknite na **Save SAML Configuration**
3. Sistem će validirati vašu konfiguraciju
4. Ako je uspešno, videćete poruku o potvrdi

### Sledeći koraci

Nakon čuvanja vaše FastComments SAML konfiguracije:

1. Konfigurišite svoj identity provider koristeći Service Provider informacije
2. Testirajte proces autentifikacije
3. Podesite uloge i dozvole korisnika po potrebi

Service Provider informacije potrebne za konfiguraciju vašeg IdP-a biće prikazane kada se SAML omogući.