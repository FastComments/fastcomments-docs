Et LTI 1.3-værktøj, som ikke allerede findes i itslearning App-biblioteket, skal registreres af itslearning. itslearnings udviklerdokumentation beskriver to veje:

- Registrering i App-biblioteket. itslearning tilføjer et værktøj til sit globale App-bibliotek, når en fælles kunde anmoder om det. Anmodningen går via dit lokale itslearning-kontor.
- Registrering kun for sitet. Muligheden for at registrere din egen app kun til dit eget site kan aktiveres af din lokale itslearning-support.

Kontakt din itslearning-supportkontakt, anmod om en af disse veje for FastComments, og angiv værdierne nedenfor.

#### FastComments Tool-konfiguration

itslearning beder værktøjsudbyderen om disse værdier:

| itslearning-felt | FastComments-værdi |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Privatlivsniveau

itslearnings privatlivsniveau for et værktøj er som standard Anonymous. Anmod om et privatlivsniveau, der sender brugerens navn og e-mail. FastComments bruger navnet som kommentarens viste navn og e-mailen til notifikationer. Når intet navn sendes, vises kommentatorer som "LMS User".

#### Deployment ID

itslearning kan generere et Deployment ID for hvert kundens site eller bruge ét globalt Deployment ID for værktøjet. Anmod om et Deployment ID til dit site.

#### Værdier itslearning returnerer

Efter registrering giver itslearning:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Gem disse til næste trin.