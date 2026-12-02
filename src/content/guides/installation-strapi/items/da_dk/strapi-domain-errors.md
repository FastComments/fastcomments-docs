Widgeten kan vise en autorisationsfejl som den følgende:

<div class="screenshot white-bg">
    <div class="title">Domænekonfiguration mangler</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domænekonfiguration mangler" />
</div>

Denne fejl betyder, at sidens domæne ikke er på listen over domæner, der er tilladt for din FastComments-konto.

Tilføj domænet for frontend'en, der renderer dit Strapi-indhold, på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains) for din konto. Domænet for Strapi admin-panelet og API'en er ikke nødvendigt, fordi widgeten kører på frontend-siderne.