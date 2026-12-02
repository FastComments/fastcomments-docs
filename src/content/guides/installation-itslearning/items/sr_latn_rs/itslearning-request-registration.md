LTI 1.3 alat koji već nije u itslearning App biblioteci mora da registruje itslearning. itslearning dokumentacija za programere opisuje dva puta:

- Registracija u App biblioteku. itslearning dodaje alat u svoju globalnu App biblioteku kada to zahteva zajednički korisnik. Zahtev se podnosi preko vaše lokalne itslearning kancelarije.
- Registracija samo za sajt. Mogućnost registracije sopstvene aplikacije samo za svoj sajt može da omogući vaša lokalna itslearning podrška.

Kontaktirajte svoj kontakt za itslearning podršku, zatražite jedan od ovih puteva za FastComments i dostavite vrednosti navedene ispod.

#### Konfiguracija FastComments alata

itslearning traži od dobavljača alata sledeće vrednosti:

| itslearning polje | FastComments vrednost |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Nivo privatnosti

Podrazumevani nivo privatnosti u itslearning za alat je Anonymous. Zatražite nivo privatnosti koji šalje ime i email korisnika. FastComments koristi ime kao ime za prikaz komentatora, a email za notifikacije. Kada ime nije poslato, komentatori se prikazuju kao "LMS User".

#### Deployment ID

itslearning može da generiše Deployment ID za svaki sajt korisnika ili da koristi jedan globalni Deployment ID za alat. Zatražite Deployment ID za svoj sajt.

#### Vrednosti koje itslearning vraća

Nakon registracije, itslearning dostavlja:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Sačuvajte ove vrednosti za sledeći korak.