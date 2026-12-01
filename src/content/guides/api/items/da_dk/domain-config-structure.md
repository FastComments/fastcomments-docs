Et `DomainConfig`-objekt repræsenterer konfigurationen for et domæne for en tenant.

Strukturen for `DomainConfig`-objektet er som følger:

[inline-code-attrs-start title = 'Domænekonfigurationsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** Et domæne, ikke en URL, som "fastcomments.com" eller "www.example.com". Subdomæne kan inkluderes, hvis det er ønsket at begrænse til et subdomæne. Maks. 1000 tegn. **/
    domain: string
    /** Fra-navnet, der bruges ved afsendelse af e-mails. **/
    emailFromName?: string
    /** Fra-e-mailen, der bruges ved afsendelse af e-mails. Sørg for, at SPF er sat op til at tillade mail.fastcomments.com at sende e-mails som det domæne, der bruges i denne attribut. **/
    emailFromEmail?: string
    /** READONLY. Hvornår objektet blev oprettet. **/
    createdAt: string
    /** Logoet, der er knyttet til dette domæne. Bruges i e-mails. Brug HTTPS. **/
    logoSrc?: string
    /** Et mindre logo, der er knyttet til dette domæne. Brug HTTPS. **/
    logoSrc100px?: string
    /** Afmeld-URL'en, der bruges i sidefoden af hver afsendt e-mail. Skal være https, på et af dine konfigurerede domæner eller et subdomæne af et. Understøtter en "[userId]"-variabel. SSO-brugere linkes direkte til den. Andre brugere afmeldes først af FastComments og omdirigeres derefter til den. Se "Til e-mailtilpasning" nedenfor. **/
    footerUnsubscribeURL?: string
    /** De headers, der bruges i hver afsendt e-mail. Nyttigt for eksempel til at sætte afmeld-relaterede headers for at forbedre levering. En List-Unsubscribe-post understøtter en "[userId]"-variabel og bruges kun til SSO-brugere. **/
    emailHeaders?: Record<string, string>
    /** Deaktivér alle afmeld-links. Anbefales ikke, kan skade leveringsrater. **/
    disableUnsubscribeLinks?: boolean
    /** DKIM-konfiguration. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'DKIM-konfigurationsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** Domænenavnet i din DKIM-record. **/
    domainName: string
    /** DKIM-nøgleselektoren, der skal bruges. **/
    keySelector: string
    /** Den offentlige nøgle i PEM-format. Returneres i GET-svar. **/
    publicKey: string
    /** @deprecated Returneres ikke længere i API-svar. Accepteres ved skrivning af hensyn til bagudkompatibilitet. **/
    privateKey?: string
}
[inline-code-end]

### Til autentificering

Domænekonfiguration bruges til at bestemme, hvilke websteder kan hoste FastComments-widgetten for din konto. Dette er en grundlæggende form
for autentificering, hvilket betyder, at tilføjelse eller fjernelse af domænekonfigurationer kan påvirke tilgængeligheden af din FastComments-installation
i produktion.

Fjern eller opdatér ikke `domain`-egenskaben for en `Domain Config` for et domæne, der i øjeblikket er i brug, medmindre det er hensigten at deaktivere det domæne.

Dette har samme adfærd som at fjerne et domæne fra [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Bemærk også, at fjernelse af et domæne fra `My Domains`-brugergrænsefladen vil fjerne enhver tilsvarende konfiguration for det domæne, der evt. er blevet tilføjet via denne brugergrænseflade.

### Til e-mailtilpasning

Afmeld-linket i e-mailens sidefod samt funktionen til afmeld med ét klik, som mange e-mailklienter tilbyder, kan konfigureres via denne API ved at definere henholdsvis `footerUnsubscribeURL` og `emailHeaders`.

`footerUnsubscribeURL` kan også indstilles uden API'en på [My Domains](https://fastcomments.com/auth/my-account/configure-domains)-siden under **Show Advanced Options** i sektionen **Unsubscribe Page** for hvert domæne.

`footerUnsubscribeURL` skal være en `https://`-URL, hvis host er et af dine konfigurerede domæner eller et subdomæne af et. Hvis `example.com` f.eks. er konfigureret, er både `https://example.com/unsubscribed` og `https://www.example.com/unsubscribed` tilladt. Andre URL'er afvises med fejlkoden `footer-unsubscribe-url-invalid`.

Hvordan `footerUnsubscribeURL` opfører sig afhænger af den bruger, der modtager e-mailen:

- **SSO-brugere** linkes direkte til din URL, hvor `[userId]` er erstattet af deres SSO-bruger-id. Dit websted er ansvarligt for at afmelde dem, f.eks. ved at sætte `optedInNotifications` til `false` på `SSOUser` via API'en.
- **Alle andre brugere**, f.eks. gæstekommentatorer, linkes først til FastComments, fordi kun FastComments kan verificere anmodningen for dem. FastComments afmelder dem fra alle e-mails med kommentarnotifikationer og omdirigerer dem derefter til din URL, så du kan vise bekræftelsen på dit eget websted. Ingen login er nødvendig. Hvis linket er udløbet, viser FastComments sin egen fejlside i stedet for at omdirigere.

Afmeld med ét klik fra e-mailklienter fortsætter med at virke for alle brugere. Brugere, der ikke er SSO-brugere, får altid FastComments' `List-Unsubscribe`- og `List-Unsubscribe-Post`-headers, selv hvis `emailHeaders` definerer sine egne, da dit endpoint ikke har nogen mulighed for at verificere deres anmodninger. E-mailklienter sender anmodninger med ét klik i baggrunden, så disse omdirigeres aldrig.

### Til DKIM

Efter at have defineret dine DKIM DNS-records skal du blot opdatere DomainConfig med din DKIM-konfiguration ved hjælp af den definerede struktur.