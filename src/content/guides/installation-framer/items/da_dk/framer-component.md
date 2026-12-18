Den nemmeste måde at tilføje FastComments til Framer på er FastComments-kodekomponenten. Den kræver ingen kode, og den tilpasser sin størrelse til kommentartråden, så der er ingen faste højder at administrere.

1. Åbn [FastComments på Framer Marketplace](https://www.framer.com/marketplace/components/fastcomments/) og tilføj den til dit projekt.
2. Træk komponenten ind på en side. For at give hvert blogindlæg eller andet CMS-element sin egen tråd, skal du i stedet trække den ind på CMS-samlingens sidetemplate.
3. Med komponenten valgt, angiv **Tenant ID** i egenskabspanelet til højre. Du kan finde din Tenant ID på [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Tilføj dit websteds domæne til din FastComments-konto](https://fastcomments.com/auth/my-account/configure-domains), inklusive dit `framer.website`- eller `framer.app`-domæne, hvis du bruger et, og udgiv derefter dit websted.

<div class="screenshot white-bg">
    <div class="title">FastComments Component Properties</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="FastComments Component Properties" />
</div>

Framer-canvas viser en pladsholder for komponenten. Den live-widget kører i Preview og på dit udgivne websted.

Komponentens kildekode findes på [GitHub](https://github.com/FastComments/fastcomments-framer), hvis du hellere vil indsætte den manuelt i en ny kodefil.