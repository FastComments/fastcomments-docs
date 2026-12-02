Orodje LTI 1.3, ki še ni v knjižnici aplikacij itslearning, mora itslearning registrirati. Razvijalska dokumentacija itslearning opisuje dve poti:

- Registracija v knjižnici aplikacij. itslearning doda orodje v svojo globalno knjižnico aplikacij, ko to zahteva skupna stranka. Zahteva gre prek vašega lokalnega urada itslearning.
- Registracija samo za spletno mesto. Možnost registracije lastne aplikacije samo za vaše spletno mesto lahko omogoči vaša lokalna podpora itslearning.

Stopite v stik s svojim kontaktom za podporo itslearning, zahtevajte eno od teh poti za FastComments in posredujte spodnje vrednosti.

#### Konfiguracija orodja FastComments

itslearning od ponudnika orodja zahteva te vrednosti:

| Polje itslearning | Vrednost FastComments |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Stopnja zasebnosti

Stopnja zasebnosti itslearning za orodje je privzeto Anonymous. Zahtevajte stopnjo zasebnosti, ki pošilja ime in e-poštni naslov uporabnika. FastComments uporabi ime kot prikazano ime komentatorja, e-poštni naslov pa za obvestila. Ko ime ni poslano, so komentatorji prikazani kot "LMS User".

#### Deployment ID

itslearning lahko za vsako spletno mesto stranke ustvari Deployment ID ali uporabi en sam globalni Deployment ID za orodje. Zahtevajte Deployment ID za svoje spletno mesto.

#### Vrednosti, ki jih itslearning vrne

Po registraciji itslearning zagotovi:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Te vrednosti shranite za naslednji korak.