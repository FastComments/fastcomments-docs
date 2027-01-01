Widgeten kan vise en autorisationsfejl som den følgende:

<div class="screenshot white-bg">
    <div class="title">Domænekonfiguration mangler</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domænekonfiguration mangler" />
</div>

Denne fejl betyder, at sidens domæne ikke er på listen over domæner, der er tilladt for din FastComments-konto.

Tilføj det domæne, som dit Wagtail-site serveres fra, på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains) i din konto. Hvis projektet har flere sites under `Settings` → `Sites`, eller et separat staging-domæne, skal du tilføje hvert domæne, der skal kunne indlæse kommentarer.

Widgetten fungerer på `localhost` uden at tilføje den som et domæne.