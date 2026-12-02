El widget puede mostrar un error de autorización como el siguiente:

<div class="screenshot white-bg">
    <div class="title">Falta la configuración de dominio</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Falta la configuración de dominio" />
</div>

Este error significa que el dominio de la página no está en la lista de dominios permitidos para tu cuenta de FastComments.

Añade el dominio del frontend que renderiza tu contenido de Strapi en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains) de tu cuenta. El dominio del panel de administración y la API de Strapi no es necesario, porque el widget se ejecuta en las páginas del frontend.