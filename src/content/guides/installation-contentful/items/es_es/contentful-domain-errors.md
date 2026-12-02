El widget puede mostrar un error de autorización como el siguiente:

<div class="screenshot white-bg">
    <div class="title">Falta la configuración de dominio</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Falta la configuración de dominio" />
</div>

Este error significa que el dominio de la página no está en la lista de dominios permitidos para su cuenta de FastComments.

Añada el dominio del frontend que renderiza sus entradas de Contentful en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains) de su cuenta. Los dominios propios de Contentful no necesitan añadirse, porque el widget se ejecuta en las páginas del frontend. Si el sitio también se sirve desde otros dominios, como despliegues de staging o vista previa, añada también esos dominios.