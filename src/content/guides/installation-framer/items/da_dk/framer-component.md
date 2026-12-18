FastComments installeres på Framer som en komponent fra Framer Marketplace. Det kræver ingen kode, og det tilpasser sig selv i størrelse til kommentartråden, så der er ingen faste højder at administrere.

1. Åbn [FastComments på Framer Marketplace](https://www.framer.com/marketplace/components/fastcomments/) og tilføj den til dit projekt.
2. Træk komponenten ind på en side. For at give hvert blogindlæg eller andet CMS-element sin egen tråd, så træk den ind på CMS-samlingens sidetemplate i stedet.
3. Med komponenten valgt, indstil **Tenant ID** i egenskabspanelet til højre. Du kan finde dit Tenant ID på [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Tilføj dit websteds domæne til din FastComments-konto](https://fastcomments.com/auth/my-account/configure-domains), inklusive dit `framer.website`- eller `framer.app`-domæne, hvis du bruger et, og udgiv derefter dit websted.

<div class="screenshot white-bg">
    <div class="title">FastComments komponentegenskaber</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="FastComments komponentegenskaber" />
</div>

Framer-canvasen viser en pladsholder for komponenten. Den live-widget kører i Preview og på dit udgivne websted.