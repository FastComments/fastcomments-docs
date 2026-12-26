Nastavitev SAML avtentikacije v FastComments zahteva konfiguracijo tako v vaši admin nadzorni plošči kot pri vašem ponudniku identitete.

### Predpogoji

Preden konfigurirate SAML, poskrbite, da imate:

- Paket FastComments Flex, Pro ali Unlimited (SAML ni na voljo v paketu Creators)
- Administratorski dostop do vašega FastComments računa
- Administratorski dostop do vašega ponudnika identitete
- SAML metapodatke ali podatke o certifikatu vašega IdP

### Dostop do SAML konfiguracije

1. Prijavite se v svojo [FastComments admin nadzorno ploščo](https://fastcomments.com/auth/my-account)
2. Pomaknite se do **API/SSO Settings** v levi stranski vrstici
3. Kliknite gumb **SAML Config**

Če gumba SAML Config ne vidite, preverite, da:
- ima vaš račun zahtevani paket (Flex, Pro ali Unlimited)
- imate administratorska dovoljenja
- ima vaš uporabnik vloge API Admin ali Admin Admin

### Osnovna SAML konfiguracija

#### Omogočanje SAML avtentikacije

1. Označite potrditveno polje **Enable SAML Authentication**
2. To aktivira SAML za vašega najemnika in omogoči dostop do konfiguracijskih polj

#### Obvezna polja

**IdP Single Sign-On URL** *(obvezno)*
- URL, kamor bodo uporabniki preusmerjeni za avtentikacijo
- Običajno ga zagotovi vaš ponudnik identitete
- Primer: `https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509 Certificate** *(obvezno)*
- Javni certifikat vašega ponudnika identitete
- Uporablja se za preverjanje pristnosti SAML odgovorov
- Vključiti morate celoten certifikat z oznakama BEGIN/END
- Primer formata:
```
-----BEGIN CERTIFICATE-----
MIICXjCCAcegAwIBAgIBADANBgkqhkiG9w0BAQsFADA...
-----END CERTIFICATE-----
```

#### Neobvezna polja

**IdP Entity ID / Issuer**
- Identificira vašega ponudnika identitete
- Če je prazno, se privzeto uporabi vaš FastComments URL
- Morala bi se ujemati z issuer vrednostjo, konfigurirano v vašem IdP

### Napredna konfiguracija

#### Varnostne nastavitve

**Signature Algorithm**
- Privzeto SHA-256 (priporočeno)
- Možnosti: SHA-1, SHA-256, SHA-512
- Morala bi se ujemati s konfiguracijo vašega IdP

**Digest Algorithm**
- Privzeto SHA-256 (priporočeno)
- Uporablja se za izračun povzetka (digest) v SAML odgovorih
- Morala bi se ujemati s konfiguracijo vašega IdP

**Name ID Format**
- Privzeto format e-poštnega naslova
- Določa, kako so formatirani identifikatorji uporabnikov
- Pogoste možnosti: Email Address, Persistent, Transient

#### Šifriranje (neobvezno)

**Private Key for Decryption**
- Potrebno le, če vaš IdP šifrira SAML trditve (assertions)
- Prilepite svoj zasebni ključ, uporabljen za dešifriranje
- Večina namestitev ne zahteva šifriranja trditev

### Shranjevanje konfiguracije

1. Preverite vse nastavitve za natančnost
2. Kliknite **Save SAML Configuration**
3. Sistem bo validiral vašo konfiguracijo
4. Če je uspešno, boste videli potrditveno sporočilo

### Naslednji koraki

Po shranjevanju vaše FastComments SAML konfiguracije:

1. Konfigurirajte svojega ponudnika identitete z informacijami Service Provider
2. Preizkusite potek avtentikacije
3. Po potrebi nastavite vloge in dovoljenja uporabnikov

Informacije Service Provider, potrebne za konfiguracijo vašega IdP, bodo prikazane, ko bo SAML omogočen.