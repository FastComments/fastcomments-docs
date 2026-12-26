A veces FastComments tiene que enviar correos electrónicos a tus usuarios, especialmente si no estás usando Secure SSO.

Ejemplos de esto incluyen la verificación de su cuenta o actividad al comentar por primera vez. FastComments
también les enviará notificaciones por las respuestas a sus comentarios.

Cuando FastComments envía correos electrónicos a tus usuarios, usaremos un Nombre de Remitente y Correo predeterminados de `FastComments Robot` y `noreply@fastcomments.com`.

También usaremos nuestro propio logo en el pie de página de estos correos electrónicos.

Si tienes FastComments Flex, Pro o Unlimited, todo esto puede personalizarse por dominio a través de la "Página Mis Dominios":

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='Formulario de configuración de correo electrónico por dominio con los campos de Nombre de Remitente, Correo de Remitente y carga de logo'; title='Personalizando Nombre de Remitente, Correo y Logo' app-screenshot-end]

Al personalizar el logo que se muestra en los correos electrónicos, asegúrate de que el tamaño que estás subiendo sea el mismo tamaño que deseas mostrar en el pie de página del correo electrónico.

### Al Personalizar el `From Domain`

Si personalizas el `From Domain`, los proveedores y clientes de correo electrónico necesitan saber que FastComments está autorizado a enviar correos en tu nombre. De lo contrario,
definir el `From Domain` y no seguir los pasos siguientes probablemente resultará en que los correos vayan a spam.

#### 1. Configurar SPF

Para permitir que FastComments envíe correos electrónicos de forma segura como tu dominio, asegúrate de agregar un registro SPF que nos lo permita.

Asegúrate de que existan registros SPF para permitir que `mail.fastcomments.com` y `sib.fastcomments.com` envíen correo como tu dominio.

Más información sobre cómo hacer esto aquí: https://mailtrap.io/blog/multiple-spf-records/

#### 2. Configurar DKIM

Además de SPF, deberías configurar DKIM. Una vez que tu configuración de DNS esté lista, puedes hacer clic en "Show Advanced" en la página de configuración de dominios
para mostrar la configuración de DKIM por dominio.

También puedes [invocar la API](/guide-api.html#domain-config-structure) para establecer la configuración de DKIM.

### Enlaces de Baja de Suscripción

Al usar SSO, las funciones de baja de suscripción utilizadas en correos electrónicos y notificaciones pueden personalizarse [a través de la API DomainConfigs](/guide-api.html#domain-config-structure).

### Ofuscación de Enlaces en Correos Electrónicos

Si la reputación del dominio de tu sitio está haciendo que los correos de notificación lleguen a spam, puedes enrutar los botones de "ver comentario" a través de `fastcomments.com` en lugar de enlazar directamente a tu página. Los proveedores de buzón puntúan cada enlace en el cuerpo del correo contra la reputación del destino, por lo que cuando tu dominio está siendo marcado, los enlaces directos contribuyen a la puntuación de spam sin importar cuán limpio esté tu entorno de envío.

Habilita esto en "Show Advanced" en la página Mis Dominios, en la sección "Email Link Obfuscation". La configuración es por dominio.

Cuando está habilitado, los enlaces en los correos de mención, respuesta, nuevo comentario, página de suscripción, comentario de perfil y resumen se reescriben a tokens cortos que redirigen a la página original al hacer clic. El destino está vinculado a tu tenant: la redirección solo reenvía a URLs cuyo host coincide con uno de tus dominios configurados, y los tokens expiran automáticamente después de 30 días.

La experiencia al hacer clic no cambia. Los lectores siguen llegando a tu página con el comentario desplazado a la vista.