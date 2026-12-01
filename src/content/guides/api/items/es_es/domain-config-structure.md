Un objeto `DomainConfig` representa la configuración de un dominio para un tenant.

La estructura del objeto `DomainConfig` es la siguiente:

[inline-code-attrs-start title = 'Estructura de Domain Config'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** Un dominio, no una URL, como "fastcomments.com" o "www.example.com". Se puede incluir un subdominio si se desea limitar a un subdominio. Máximo 1000 caracteres. **/
    domain: string
    /** El From-Name utilizado al enviar correos electrónicos. **/
    emailFromName?: string
    /** El From-Email utilizado al enviar correos electrónicos. Asegúrate de configurar SPF para permitir que mail.fastcomments.com envíe correos como el dominio usado en este atributo. **/
    emailFromEmail?: string
    /** READONLY. Cuándo se creó el objeto. **/
    createdAt: string
    /** El logo relacionado con este dominio. Se usa en los correos electrónicos. Usa HTTPS. **/
    logoSrc?: string
    /** Un logo más pequeño relacionado con este dominio. Usa HTTPS. **/
    logoSrc100px?: string
    /** La URL de cancelación de suscripción utilizada en el pie de página de cada correo enviado. Debe ser https, en uno de tus dominios configurados o en un subdominio de uno de ellos. Admite una variable "[userId]". Los usuarios SSO son enlazados directamente a ella. Los demás usuarios son dados de baja por FastComments primero y luego redirigidos a ella. Consulta "Para personalización de correo electrónico" a continuación. **/
    footerUnsubscribeURL?: string
    /** Las cabeceras utilizadas en cada correo enviado. Útil, por ejemplo, para configurar cabeceras relacionadas con la cancelación de suscripción para mejorar la entregabilidad. Una entrada List-Unsubscribe admite una variable "[userId]" y solo se usa para usuarios SSO. **/
    emailHeaders?: Record<string, string>
    /** Deshabilita todos los enlaces de cancelación de suscripción. No recomendado, puede perjudicar las tasas de entrega. **/
    disableUnsubscribeLinks?: boolean
    /** Configuración DKIM. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de DKIM Config'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** El nombre de dominio en tu registro DKIM. **/
    domainName: string
    /** El selector de clave DKIM a utilizar. **/
    keySelector: string
    /** La clave pública, en formato PEM. Se devuelve en las respuestas GET. **/
    publicKey: string
    /** @deprecated Ya no se devuelve en las respuestas de la API. Se acepta al escribir por compatibilidad con versiones anteriores. **/
    privateKey?: string
}
[inline-code-end]

### Para autenticación

La configuración de dominios se utiliza para determinar qué sitios pueden alojar el widget de FastComments para tu cuenta. Esta es una forma básica
de autenticación, lo que significa que añadir o eliminar cualquier configuración de dominio puede impactar la disponibilidad de tu instalación de FastComments
en producción.

No elimines ni actualices la propiedad `domain` de una `Domain Config` para un dominio que esté actualmente en uso, a menos que sea tu intención deshabilitar ese dominio.

Esto tiene el mismo comportamiento que eliminar un dominio de [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Ten en cuenta también que eliminar un dominio desde la interfaz de `My Domains` eliminará cualquier configuración correspondiente para ese dominio que se haya añadido a través de esta interfaz.

### Para personalización de correo electrónico

El enlace de cancelación de suscripción en el pie de página del correo, y la función de cancelación de suscripción con un clic ofrecida por muchos clientes de correo, se pueden configurar a través de esta API definiendo `footerUnsubscribeURL` y `emailHeaders`, respectivamente.

`footerUnsubscribeURL` también se puede configurar sin la API, en la página [My Domains](https://fastcomments.com/auth/my-account/configure-domains) bajo **Show Advanced Options**, en la sección **Unsubscribe Page** de cada dominio.

`footerUnsubscribeURL` debe ser una URL `https://` cuyo host sea uno de tus dominios configurados, o un subdominio de uno de ellos. Por ejemplo, si `example.com` está configurado, tanto `https://example.com/unsubscribed` como `https://www.example.com/unsubscribed` están permitidos. Otras URLs se rechazan con el código de error `footer-unsubscribe-url-invalid`.

El comportamiento de `footerUnsubscribeURL` depende del usuario que recibe el correo:

- **Los usuarios SSO** son enlazados directamente a tu URL, con `[userId]` reemplazado por su id de usuario SSO. Tu sitio es responsable de darlos de baja, por ejemplo estableciendo `optedInNotifications` en `false` en el `SSOUser` a través de la API.
- **Todos los demás usuarios**, como los comentaristas invitados, son enlazados primero a FastComments, porque solo FastComments puede verificar la solicitud por ellos. FastComments los da de baja de todos los correos de notificación de comentarios y luego los redirige a tu URL, para que puedas mostrar la confirmación en tu propio sitio. No es necesario iniciar sesión. Si el enlace ha expirado, FastComments muestra su propia página de error en lugar de redirigir.

La cancelación de suscripción con un clic desde los clientes de correo sigue funcionando para todos los usuarios. Los usuarios que no son SSO siempre reciben las cabeceras `List-Unsubscribe` y `List-Unsubscribe-Post` de FastComments, incluso si `emailHeaders` define las suyas propias, ya que tu endpoint no tiene forma de verificar sus solicitudes. Los clientes de correo envían las solicitudes de un clic en segundo plano, por lo que nunca se redirigen.

### Para DKIM

Después de definir tus registros DNS de DKIM, simplemente actualiza el DomainConfig con tu configuración DKIM utilizando la estructura definida.