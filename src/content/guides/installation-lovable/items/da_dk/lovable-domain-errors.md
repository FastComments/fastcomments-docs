Widgeten kan vise en autorisationsfejl som den følgende:

<div class="screenshot white-bg">
    <div class="title">Domænekonfiguration mangler</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domænekonfiguration mangler" />
</div>

Denne fejl betyder, at sidens domæne ikke er på listen over domæner, der er tilladt for din FastComments-konto.

Tilføj hvert domæne, der skal indlæse kommentarer, på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains) for din konto:

- Den publicerede adresse, som har formen `your-app.lovable.app`. Workspaces på Business- og Enterprise-planer kan bruge adresser af formen `app-name.workspace-subdomain.lovable.app`.
- Dit brugerdefinerede domæne, hvis appen har et. Lovable tilbyder brugerdefinerede domæner på betalte planer. Når et brugerdefineret domæne er sat som primært domæne, omdirigerer `lovable.app`-adressen og appens andre domæner til det.
- Forhåndsvisningen, hvis widgeten også skal indlæses der. Forhåndsvisningen har sin egen adresse. Åbn forhåndsvisningen i en ny fane og kopiér værtsnavnet fra browserens adresselinje.

Tilføj det fulde værtsnavn, inklusive delen før `lovable.app`. Tilføj ikke `lovable.app` alene, fordi andre Lovable-brugeres apps er publiceret på det samme domæne.

Hvis du ændrer URL-subdomænet i Lovable-projektets indstillinger, flytter den publicerede app til en ny `lovable.app`-adresse. Tilføj den nye adresse til din FastComments-konto.