Widgetten kan vise en autorisationsfejl som følgende:

<div class="screenshot white-bg">
    <div class="title">Domænekonfiguration mangler</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domænekonfiguration mangler" />
</div>

Denne fejl betyder, at sidens domæne ikke er på listen over domæner, der er tilladt for din FastComments-konto.

Tilføj domænet for frontend'en, der renderer dine Contentful-entries, på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains) for din konto. Contentfuls egne domæner behøver ikke tilføjes, da widgetten kører på frontend'ens sider. Hvis sitet også serveres fra andre domæner, f.eks. staging- eller preview-udrulninger, skal disse domæner også tilføjes.