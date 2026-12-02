El widget puede mostrar un error de autorización como el siguiente:

<div class="screenshot white-bg">
    <div class="title">Falta la configuración del dominio</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Falta la configuración del dominio" />
</div>

Este error significa que el dominio de la página no está en la lista de dominios permitidos para su cuenta de FastComments.

Un lanzamiento LTI desde itslearning carga el hilo de comentarios en una página servida por `fastcomments.com`, por lo que no es necesario añadir el dominio de itslearning para los lanzamientos LTI.

Si también incrusta el código del widget de FastComments directamente en otras páginas, añada el dominio de esas páginas en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains) de su cuenta.