Es posible que el widget muestre un error de autorización como el siguiente:

<div class="screenshot white-bg">
    <div class="title">Falta la configuración del dominio</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Falta la configuración del dominio" />
</div>

Este error significa que el dominio de la página no está en la lista de dominios permitidos para tu cuenta de FastComments.

Añade cada dominio que deba cargar comentarios en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains) de tu cuenta:

- La dirección publicada, que tiene la forma `your-app.lovable.app`. Los espacios de trabajo en los planes Business y Enterprise pueden usar direcciones de la forma `app-name.workspace-subdomain.lovable.app`.
- Tu dominio personalizado, si la aplicación tiene uno. Lovable ofrece dominios personalizados en los planes de pago. Cuando un dominio personalizado se establece como dominio principal, la dirección `lovable.app` y los demás dominios de la aplicación redirigen a él.
- La vista previa, si el widget también debe cargar allí. La vista previa tiene su propia dirección. Abre la vista previa en una pestaña nueva y copia el nombre del host de la barra de direcciones del navegador.

Añade el nombre del host completo, incluida la parte anterior a `lovable.app`. No añadas `lovable.app` por sí solo, porque las aplicaciones de otros usuarios de Lovable se publican en el mismo dominio.

Si cambias el subdominio de la URL en la configuración del proyecto de Lovable, la aplicación publicada se mueve a una nueva dirección `lovable.app`. Añade la nueva dirección a tu cuenta de FastComments.