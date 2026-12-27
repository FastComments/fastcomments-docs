Nastavitev SAML avtentikacije v FastComments zahteva konfiguracijo v vaši admin nadzorni plošči in nastavitev pri vašem ponudniku identitet.

### Predpogoji

Preden konfigurirate SAML, poskrbite, da imate:

- Paket FastComments Unlimited ali prilagojen enterprise paket. Paketi Creators, Flex in Pro ne vključujejo SAML, razen nekateri starejši računi Flex in Pro, ki ga že imajo.
- Administratorski dostop do vašega FastComments računa
- Administratorski dostop do vašega ponudnika identitet
- SAML metapodatke ali podatke o certifikatu vašega IdP

### Dostop do SAML konfiguracije

1. Prijavite se v svojo [FastComments admin nadzorno ploščo](https://fastcomments.com/auth/my-account)
2. Pojdite na **API/SSO Settings** v levi stranski vrstici
3. Kliknite gumb **SAML Config**

Če gumba SAML Config ne vidite, preverite, da:
- Paket vašega računa vključuje SAML (Unlimited ali prilagojen enterprise paket)
- Imate administratorska dovoljenja
- Vaš uporabnik ima vloge API Admin ali Admin Admin

### Osnovna SAML konfiguracija

#### Omogoči SAML avtentikacijo

1. Označite potrditveno polje **Enable SAML Authentication**
2. To aktivira SAML za vašega najemnika in omogoči dostop do konfiguracijskih polj

#### Obvezna polja

**IdP Single Sign-On URL** *(Obvezno)*
- URL, kamor bodo uporabniki preusmerjeni za avtentikacijo
- Običajno ga zagotovi vaš ponudnik identitet
- Primer: `https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509 Certificate** *(Obvezno)*
- Javni certifikat vašega ponudnika identitet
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
- Identificira vašega ponudnika identitet
- Če je prazno, se privzeto uporabi vaš FastComments URL
- Vpisati morate issuer, kot je nastavljen v vašem IdP

### Napredna konfiguracija

#### Varnostne nastavitve

**Signature Algorithm**
- Privzeto SHA-256 (priporočeno)
- Možnosti: SHA-1, SHA-256, SHA-512
- Vpisati morate algoritem, kot je nastavljen v vašem IdP

**Digest Algorithm**
- Privzeto SHA-256 (priporočeno)
- Uporablja se za izračun povzetka (digest) v SAML odgovorih
- Vpisati morate algoritem, kot je nastavljen v vašem IdP

**Name ID Format**
- Privzeto format e-poštnega naslova
- Določa, kako so formatirani identifikatorji uporabnikov
- Pogoste možnosti: Email Address, Persistent, Transient

#### Šifriranje (neobvezno)

**Private Key for Decryption**
- Potrebno le, če vaš IdP šifrira SAML trditve (assertions)
- Prilepite svoj zasebni ključ, uporabljen za dešifriranje
- Večina namestitev ne zahteva šifriranja trditve

### Shranjevanje konfiguracije

1. Preverite vse nastavitve za točnost
2. Kliknite **Save SAML Configuration**
3. Sistem bo preveril vašo konfiguracijo
4. Če je uspešno, boste videli potrditveno sporočilo

### Naslednji koraki

Po shranjevanju vaše SAML konfiguracije v FastComments:

1. Konfigurirajte svojega ponudnika identitet z informacijami o Service Provider
2. Preizkusite potek avtentikacije
3. Po potrebi nastavite vloge in dovoljenja uporabnikov

Informacije o Service Provider, potrebne za konfiguracijo vašega IdP, bodo prikazane, ko bo SAML omogočen.