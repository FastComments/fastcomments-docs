LTI 1.3 alat koji već nije u itslearning App knjižnici mora registrirati itslearning. itslearningova dokumentacija za programere opisuje dva puta:

- Registracija u App knjižnicu. itslearning dodaje alat u svoju globalnu App knjižnicu kada to zatraži zajednički korisnik. Zahtjev ide preko vašeg lokalnog itslearning ureda.
- Registracija samo za site. Mogućnost registracije vlastite aplikacije samo za vlastiti site može omogućiti vaša lokalna itslearning podrška.

Kontaktirajte svog itslearning kontakt za podršku, zatražite jedan od ovih puteva za FastComments i dostavite vrijednosti u nastavku.

#### Konfiguracija FastComments alata

itslearning traži od davatelja alata ove vrijednosti:

| itslearning polje | FastComments vrijednost |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Javni ključ (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Razina privatnosti

itslearningova razina privatnosti za alat zadano je Anonymous. Zatražite razinu privatnosti koja šalje ime i e-mail korisnika. FastComments koristi ime kao ime komentatora za prikaz, a e-mail za obavijesti. Kada ime nije poslano, komentatori se prikazuju kao "LMS User".

#### Deployment ID

itslearning može generirati Deployment ID za svaki site korisnika ili koristiti jedan globalni Deployment ID za alat. Zatražite Deployment ID za svoj site.

#### Vrijednosti koje itslearning vraća

Nakon registracije, itslearning dostavlja:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Sačuvajte ove vrijednosti za sljedeći korak.