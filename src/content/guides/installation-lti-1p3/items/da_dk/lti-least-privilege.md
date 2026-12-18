FastComments LTI 1.3-integrationen følger princippet om mindst mulige privilegium: den bruger kun de launch-claims, der er nødvendige for at identificere brugeren, knytte kommentarer til det korrekte kursus og ressource og anvende rollebaserede tilladelser.

Resten af denne side kortlægger hver claim, som integrationen forbruger, hver LTI Advantage-tjeneste, den ikke anmoder om, og hver kategori af data, den ikke indsamler. Sikkerheds- og indkøbsgennemgere kan hente svar direkte fra tabellerne nedenfor.

## Dataelementer modtaget fra LMS'en

Hvert LTI 1.3-launch indeholder en signeret JWT fra LMS'en. FastComments udtrækker følgende claims fra den JWT og bruger intet andet:

| Felt | LTI-claim | Formål | Påkrævet | Gemt |
|-------|-----------|---------|----------|--------|
| Brugeridentifikator | `sub` | Identificerer brugeren konsistent på tværs af launches, så samme person resolves til samme FastComments SSO-bruger | Ja | Ja, som en del af en stabil intern SSO-ID |
| Vist navn | `name` | Navngivelse, der vises ved siden af brugerens kommentarer | Ja (falder tilbage til "LMS User", hvis fraværende) | Ja |
| E-mail | `email` | Kontomatchning, notifikationer, moderation, supportkorrespondance | Valgfri (integrationen fungerer uden den) | Ja, når den angives |
| Avatar-URL | `picture` | Vises på brugerens kommentarer | Valgfri | Kun URL; FastComments downloader eller rehoster ikke billedet |
| Roller | `https://purl.imsglobal.org/spec/lti/claim/roles` | Afgør, om brugeren er administrator, instruktør (moderator) eller studerende | Ja | Afledte `isAdmin` / `isModerator`-flag på SSO-sessionen |
| Kursuskontekst | `https://purl.imsglobal.org/spec/lti/claim/context` (`id`, `title`) | Knytter kommentartråden til det korrekte LMS-kursus | Ja | Ja, som en del af den resolvede sideidentifikator |
| Ressourcelink | `https://purl.imsglobal.org/spec/lti/claim/resource_link` (`id`) | Knytter kommentarer til den korrekte aktivitet eller værktøjsplacering inde i kurset | Ja, når til stede | Ja, som en del af den resolvede sideidentifikator |
| Deployment-ID | `https://purl.imsglobal.org/spec/lti/claim/deployment_id` | Router launchet til den korrekte FastComments tenant-konfiguration | Ja | Ja, på FastComments LTI-konfigurationsposten |

## Claims og scopes deklareret ved registrering

Under LTI 1.3 Dynamic Registration registrerer FastComments sig selv med `scope: ""` (ingen yderligere OAuth-scopes) og deklarerer kun disse OpenID Connect-claims:

`iss`, `sub`, `name`, `email`, `picture`

Den registrerer to message types:

- `LtiResourceLinkRequest` - standardkursus-launchet ind i FastComments.
- `LtiDeepLinkingRequest` - giver instruktører mulighed for at placere FastComments-værktøjet inde i et kursus.

Der anmodes ikke om yderligere access tokens fra LMS'en.

## LTI Advantage-tjenester, der ikke anmodes om

| Tjeneste / scope | Anmodes om? | Årsag |
|------------------|------------|--------|
| Names and Role Provisioning Services (NRPS) | Nej | Integrationen har ikke brug for et kursusroster; brugeridentiteten ankommer med hvert launch |
| Assignment and Grade Services (AGS) - lineitem-, score- og result-scopes | Nej | Integrationen er ikke gradebook-bevidst |
| Deep Linking ud over standardplaceringens retur | Ingen yderligere data | Deep linking bruges kun til instruktørplacering af værktøjet; intet kursusindhold opregnes. For Collab Chat-stilene gemmer FastComments titlen og teksten, som instruktøren indsætter i sin egen picker, ikke noget læst fra LMS'en |

## Data, der ikke indsamles

Ud over selve LTI anmoder eller modtager FastComments ikke følgende fra LMS'en eller brugeren:

| Kategori | Indsamlet? |
|----------|------------|
| Studerendes karakterer | Nej |
| Opgaveafleveringer | Nej |
| Fremmøderegistreringer | Nej |
| Fuld kursusroster | Nej |
| Offentlige identifikatorer | Nej |
| Fødselsdato | Nej |
| Postadresse eller telefonnummer | Nej |
| Finansielle oplysninger | Nej |
| LMS-administratorlegitimationsoplysninger | Nej |

## Adgangsgrænser

- FastComments modtager kun data inde i et autoriseret LTI 1.3-launch signeret af LMS'ens registrerede nøgler. Integrationen kalder ikke tilbage til LMS'en for yderligere oplysninger.
- Launch-tokens er til engangsbrug og kortlivede. Genafspillede eller udløbne tokens afvises.
- LMS-administratorer styrer, hvor værktøjet deployes inde i deres platform. D2L Brightspace understøtter f.eks. per-deployment org-unit scoping og per-deployment sikkerhedsindstillinger, hvilket giver administratorer mulighed for at begrænse værktøjet til specifikke kurser eller org units i stedet for at gøre det globalt tilgængeligt. Moodle, Blackboard, Sakai og Schoology tilbyder tilsvarende per-deployment-kontroller i deres LTI 1.3-implementeringer.

## Opbevaring og retention

FastComments opbevarer LTI-afledte data i varigheden af den aktive kommentartjeneste og i henhold til kundekonfigurerede retention-indstillinger. Kommentardata gemmes i krypteret-at-rest produktionslager. Ved kontolukning eller skriftlig anmodning om sletning sletter eller anonymiserer FastComments kundedata iht. den gældende aftale.

For fulde detaljer om opbevaring og datahåndtering, se <a href="https://fastcomments.com/privacy-policy" target="_blank">FastComments' privatlivspolitik</a>.

## Gennemgangsfrekvens

Enhver ny LTI-funktion, der ville kræve yderligere claims, scopes eller LTI Advantage-tjenester, gennemgås før udgivelse for at bekræfte, at den anmodede adgang er nødvendig og proportionalt med den funktion, der udgives.

## Kort udtalelse til sikkerhedsspørgeskemaer

> FastComments anvender mindst mulige privilegium og dataminimering på sin LTI 1.3-integration. Integrationen bruger kun de LTI launch-claims, der er nødvendige for at autentificere brugeren (`sub`, `name`, `email`, `picture`), bestemme deres rolle og identificere det kursus og den ressource, som kommentarerne tilhører. FastComments anmoder ikke om Names and Role Provisioning Services, Assignment and Grade Services, gradebook-data, fremmøde, fulde rosters eller LMS-administrativ adgang. LMS-administratorer bevarer kontrollen over, hvilke org units, kurser og deployments værktøjet er tilgængeligt i.