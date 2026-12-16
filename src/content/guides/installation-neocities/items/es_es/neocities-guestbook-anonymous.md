Por defecto, el widget pide al visitante una dirección de correo electrónico antes del primer comentario. Para un libro de visitas, esto se puede desactivar para que los visitantes firmen solo con un nombre.

1. Abra la [Interfaz de Personalización del Widget](https://fastcomments.com/auth/my-account/customize-widget) y cree una regla de personalización.
2. Introduzca `guestbook` en el campo `URL ID`. La regla se aplicará entonces solo al widget cuyo `urlId` sea `guestbook`. Deje el campo vacío para aplicar la regla a todas las páginas.
3. En `Anonymization`, active `Allow Anonymous Comments`. El campo de correo electrónico se vuelve opcional.
4. Para eliminar el campo de correo electrónico, active también `Hide Email Inputs`.
5. Guarde la regla.

Estas configuraciones se almacenan en la cuenta de FastComments y no forman parte del código de la página.

Las configuraciones relacionadas se describen en [Permitir Comentarios Anónimos](/guide-customizations-and-configuration.html#allow-anon), [Desactivar Campos de Correo Electrónico](/guide-customizations-and-configuration.html#disable-email-inputs) y [Desactivar La Etiqueta de No Verificado](/guide-customizations-and-configuration.html#disable-unverified-label).