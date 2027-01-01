El widget puede mostrar un error de autorización como el siguiente:

<div class="screenshot white-bg">
    <div class="title">Falta la configuración del dominio</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Falta la configuración del dominio" />
</div>

Este error significa que el dominio de la página no está en la lista de dominios permitidos para tu cuenta de FastComments.

Añade el dominio desde el que se sirve tu sitio Wagtail en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains) de tu cuenta. Si el proyecto tiene varios sitios en `Settings` → `Sites`, o un dominio de staging separado, añade cada dominio desde el que deban cargarse los comentarios.

El widget funciona en `localhost` sin necesidad de añadirlo como dominio.