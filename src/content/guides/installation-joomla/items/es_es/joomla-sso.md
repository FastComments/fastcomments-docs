Con SSO, o inicio de sesión único (single sign-on), los usuarios que han iniciado sesión en tu sitio de Joomla comentan con su cuenta de Joomla. No hay cuentas separadas que crear ni sincronización de usuarios que ejecutar. Los ajustes se encuentran en la pestaña **Single Sign-On** del plugin.

<div class="screenshot white-bg">
    <div class="title">Ajustes de Single Sign-On</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Ajustes de Single Sign-On" />
</div>

## Modos de SSO

### None

El valor predeterminado. Los visitantes comentan como invitados o con una cuenta de FastComments.

### Secure

Firma la identidad de cada usuario con tu API Secret usando [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), de modo que FastComments pueda verificarla. Este es el único modo que evita que un visitante publique como otro usuario, y es el modo recomendado una vez que se ha configurado el API Secret. Hasta que se introduzca un API Secret, Secure funciona como None, por lo que el widget nunca pide a los usuarios con sesión iniciada que vuelvan a iniciar sesión.

### Simple

Pasa el nombre, el correo electrónico y el avatar del usuario a FastComments sin firma. No se necesita ningún API Secret.

## Otros ajustes

| Ajuste | Descripción |
|---|---|
| **Commenter Name** | Mostrar el **Name** o el **Username** de Joomla en los comentarios. |
| **Gravatar Avatars** | Usar el Gravatar de cada usuario como su avatar. La URL de Gravatar contiene un hash de la dirección de correo electrónico del usuario. |

Los Super Users de Joomla se pasan a FastComments como administradores, por lo que pueden moderar desde el widget de comentarios. Los enlaces de inicio y cierre de sesión del widget llevan a la página de inicio de sesión de Joomla y a la tarea de cierre de sesión, y devuelven al usuario al artículo.

<sup>(Opcional)</sup> Añade a tus administradores en [Users & Administrators](https://fastcomments.com/auth/my-account/users) y a los moderadores en [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) para habilitar el seguimiento de estadísticas para ellos.

## Cambiar los datos del usuario

Antes de que se firmen los datos del usuario, el plugin lanza el evento `onFastCommentsUserData`. Un plugin puede modificar los datos, por ejemplo para añadir un `displayLabel` o establecer `isModerator` para un grupo de usuarios. Los argumentos del evento son `subject` (el usuario de Joomla), `userData` y `mode` (`secure` o `simple`). El [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) incluye un plugin de ejemplo.

Para saber cómo funciona el SSO en general, consulta la [sección de SSO](/guide-customizations-and-configuration.html#sso) de la documentación de personalización.