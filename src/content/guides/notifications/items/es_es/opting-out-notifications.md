Las notificaciones se pueden desactivar de varias maneras. Si tu cuenta está gestionada por FastComments.com y no mediante SSO, puedes configurar tus
notificaciones a través de la [página de configuración de notificaciones](https://fastcomments.com/auth/my-account/edit-notifications).

Aquí puedes configurar las notificaciones de respuestas y menciones en comentarios, la frecuencia de notificaciones (cada minuto, cada hora o diaria), la frecuencia de notificaciones de suscripciones (cada minuto, cada hora o diaria), y cualquier notificación en general. Si eres administrador del sitio o
moderador, también tendrás una configuración separada de **Frecuencia de Notificaciones de Administrador** que controla con qué frecuencia recibes correos sobre nuevos comentarios en tu sitio (por defecto, cada hora), así como la opción de configurar la frecuencia del correo de resumen (Digest Email).

Si una suscripción a una página te envía muchos correos, te enviaremos un correo como máximo una vez por semana preguntándote si aún deseas esa frecuencia. El enlace en ese correo te lleva a la página de configuración de notificaciones para cambiarla. Para los usuarios gestionados mediante SSO, el enlace abre una página donde pueden cambiar la frecuencia de cada una de sus suscripciones a páginas, o darse de baja de una página, sin una cuenta de FastComments.com.

Además, cada correo contiene un enlace para darse de baja. Para las notificaciones de respuestas a comentarios, el correo contiene un enlace para **dejar de recibir notificaciones de ese comentario**.

Las notificaciones también tendrán un enlace de cancelación de suscripción para desactivarlas, así como los encabezados de correo apropiados.

Los enlaces de cancelación de suscripción en los correos se pueden eliminar a petición para un tenant determinado. Además, el enlace se puede personalizar por dominio en la página [My Domains](https://fastcomments.com/auth/my-account/configure-domains) bajo **Show Advanced Options**, o con `footerUnsubscribeURL` en el [DomainConfig](/guide-api.html#domain-config-structure). Los usuarios de SSO son enviados directamente a esa URL. Otros usuarios, como los comentaristas invitados, primero son dados de baja por FastComments y luego redirigidos a ella, de modo que la confirmación se pueda mostrar en tu propio sitio.