Widgeten kan vise en autorisationsfejl som den følgende:

<div class="screenshot white-bg">
    <div class="title">Domænekonfiguration mangler</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domænekonfiguration mangler" />
</div>

Denne fejl betyder, at sidens domæne ikke er på listen over domæner, der er tilladt for din FastComments-konto.

En LTI-launch fra itslearning indlæser kommentartråden på en side, der serveres af `fastcomments.com`, så itslearning-domænet behøver ikke at blive tilføjet for LTI-launches.

Hvis du også indlejrer FastComments-widget-koden direkte på andre sider, skal du tilføje disse siders domæne på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains) for din konto.