Een `DomainConfig` object vertegenwoordigt de configuratie voor een domein voor een tenant.

De structuur van het `DomainConfig` object is als volgt:

[inline-code-attrs-start title = 'Domein Configuratie Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** Een domein, geen URL, zoals "fastcomments.com" of "www.example.com". Subdomein kan worden opgenomen als beperking tot een subdomein gewenst is. Max 1000 tekens. **/
    domain: string
    /** De Van-Naam (From-Name) die wordt gebruikt bij het verzenden van e-mails. **/
    emailFromName?: string
    /** Het Van-E-mailadres (From-Email) dat wordt gebruikt bij het verzenden van e-mails. Zorg ervoor dat SPF is ingesteld zodat mail.fastcomments.com e-mails mag verzenden namens het domein dat in dit attribuut wordt gebruikt. **/
    emailFromEmail?: string
    /** READONLY. Wanneer het object is aangemaakt. **/
    createdAt: string
    /** Het logo dat bij dit domein hoort. Wordt gebruikt in e-mails. Gebruik HTTPS. **/
    logoSrc?: string
    /** Een kleiner logo dat bij dit domein hoort. Gebruik HTTPS. **/
    logoSrc100px?: string
    /** De afmeld-URL die wordt gebruikt in de voettekst van elke verzonden e-mail. Moet https zijn, op een van uw geconfigureerde domeinen of een subdomein daarvan. Ondersteunt een "[userId]" variabele. SSO-gebruikers worden er direct naartoe gelinkt. Andere gebruikers worden eerst door FastComments afgemeld en vervolgens doorgestuerd. Zie "Voor e-mailaanpassing" hieronder. **/
    footerUnsubscribeURL?: string
    /** De headers die in elke verzonden e-mail worden gebruikt. Nuttig bijvoorbeeld voor het instellen van afmeld-gerelateerde headers om de bezorging te verbeteren. Een List-Unsubscribe entry ondersteunt een "[userId]" variabele en wordt alleen gebruikt voor SSO-gebruikers. **/
    emailHeaders?: Record<string, string>
    /** Schakel alle afmeldlinks uit. Niet aanbevolen, kan de bezorgingspercentages schaden. **/
    disableUnsubscribeLinks?: boolean
    /** DKIM-configuratie. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'DKIM Configuratie Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** De domeinnaam in uw DKIM-record. **/
    domainName: string
    /** De te gebruiken DKIM key selector. **/
    keySelector: string
    /** De publieke sleutel, in PEM-formaat. Wordt geretourneerd in GET-responses. **/
    publicKey: string
    /** @deprecated Wordt niet langer geretourneerd in API-responses. Wordt bij schrijfacties geaccepteerd voor backwards compatibility. **/
    privateKey?: string
}
[inline-code-end]

### Voor authenticatie

Domeinconfiguratie wordt gebruikt om te bepalen welke sites de FastComments widget voor uw account mogen hosten. Dit is een basisvorm
van authenticatie, wat betekent dat het toevoegen of verwijderen van Domeinconfiguraties de beschikbaarheid van uw FastComments-installatie
in productie kan beïnvloeden.

Verwijder of werk de `domain` eigenschap van een `Domain Config` voor een domein dat momenteel in gebruik is niet, tenzij het de bedoeling is dat domein uit te schakelen.

Dit heeft hetzelfde gedrag als het verwijderen van een domein via [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Let er ook op dat het verwijderen van een domein via de `My Domains` UI alle bijbehorende configuratie voor dat domein verwijdert die mogelijk via deze UI is toegevoegd.

### Voor e-mailaanpassing

De afmeldlink in de e-mailvoettekst, en de one-click-unsubscribe functie die door veel e-mailclients wordt aangeboden, kunnen via deze API worden geconfigureerd door respectievelijk `footerUnsubscribeURL` en `emailHeaders` te definiëren.

`footerUnsubscribeURL` kan ook worden ingesteld zonder de API, op de [My Domains](https://fastcomments.com/auth/my-account/configure-domains) pagina onder **Show Advanced Options**, in de sectie **Unsubscribe Page** voor elk domein.

`footerUnsubscribeURL` moet een `https://` URL zijn waarvan de host een van uw geconfigureerde domeinen is, of een subdomein daarvan. Als bijvoorbeeld `example.com` is geconfigureerd, zijn zowel `https://example.com/unsubscribed` als `https://www.example.com/unsubscribed` toegestaan. Andere URL's worden geweigerd met de foutcode `footer-unsubscribe-url-invalid`.

Hoe `footerUnsubscribeURL` zich gedraagt, hangt af van de gebruiker die de e-mail ontvangt:

- **SSO-gebruikers** worden direct gelinkt naar uw URL, waarbij `[userId]` is vervangen door hun SSO-gebruikers-id. Uw site is verantwoordelijk voor het afmelden, bijvoorbeeld door `optedInNotifications` op `false` te zetten op de `SSOUser` via de API.
- **Alle andere gebruikers**, zoals gastcommentatoren, worden eerst naar FastComments gelinkt, omdat alleen FastComments het verzoek voor hen kan verifiëren. FastComments meldt hen af voor alle e-mailnotificaties van reacties en stuurt ze vervolgens door naar uw URL, zodat u de bevestiging op uw eigen site kunt tonen. Inloggen is niet nodig. Als de link is verlopen, toont FastComments in plaats daarvan zijn eigen foutpagina.

One-click afmelden vanuit e-mailclients blijft voor elke gebruiker werken. Gebruikers die geen SSO-gebruikers zijn, krijgen altijd de FastComments `List-Unsubscribe` en `List-Unsubscribe-Post` headers, zelfs als `emailHeaders` zijn eigen headers definieert, omdat uw endpoint geen manier heeft om hun verzoeken te verifiëren. E-mailclients versturen one-click verzoeken op de achtergrond, dus die worden nooit doorgestuurd.

### Voor DKIM

Nadat u uw DKIM DNS-records heeft gedefinieerd, werkt u eenvoudig de DomainConfig bij met uw DKIM-configuratie volgens de gedefinieerde structuur.