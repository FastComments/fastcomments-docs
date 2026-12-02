Een LTI 1.3-tool die nog niet in de itslearning App-bibliotheek staat, moet door itslearning worden geregistreerd. De ontwikkeldocumentatie van itslearning beschrijft twee paden:

- Registratie in de App-bibliotheek. itslearning voegt een tool toe aan de wereldwijde App-bibliotheek wanneer een gezamenlijke klant daarom vraagt. Het verzoek loopt via uw lokale itslearning-kantoor.
- Registratie alleen voor de site. De mogelijkheid om uw eigen app te registreren, uitsluitend voor uw eigen site, kan door uw lokale itslearning-support worden ingeschakeld.

Neem contact op met uw itslearning-supportcontactpersoon, vraag een van deze paden aan voor FastComments en verstrek de onderstaande waarden.

#### FastComments Toolconfiguratie

itslearning vraagt bij de toolprovider om deze waarden:

| itslearning-veld | FastComments-waarde |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Privacyniveau

Het privacyniveau van itslearning voor een tool staat standaard op Anonymous. Vraag een privacyniveau aan dat de naam en het e-mailadres van de gebruiker meestuurt. FastComments gebruikt de naam als weergavenaam van de reageerder en het e-mailadres voor meldingen. Wanneer er geen naam wordt meegestuurd, worden reageerders weergegeven als "LMS User".

#### Deployment ID

itslearning kan een Deployment ID genereren voor elke klantsite of één globaal Deployment ID voor de tool gebruiken. Vraag een Deployment ID aan voor uw site.

#### Waarden die itslearning teruggeeft

Na registratie verstrekt itslearning:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Bewaar deze voor de volgende stap.