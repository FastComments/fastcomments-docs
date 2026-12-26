De forma predeterminada, FastComments incluye detección de spam entrenable.

A medida que modera los comentarios y los marca como **Spam**, o marca como **Not Spam** los comentarios detectados automáticamente como **Spam**, el sistema de detección de spam aprenderá de estas acciones para determinar con mayor precisión lo que usted considera spam.

Los comentarios marcados como **Spam** no se aprobarán automáticamente, por lo que no se mostrarán hasta que se marquen explícitamente como **Not Spam**.

La Detección de Spam se puede desactivar desde la página de Configuración de Moderación de Comentarios.

### Diferentes Detectores de Spam

FastComments admite tres formas de detectar spam:

1. Un clasificador tradicional Naïve-Bayes que se entrena continuamente, compartido entre todos los tenants de FastComments.com.
2. Un clasificador tradicional Naïve-Bayes que se entrena continuamente, **aislado** para su tenant.
3. Usando un LLM (modelo de lenguaje de gran escala).

Todos tienen acceso a los clasificadores Naïve-Bayes compartidos y aislados.

La opción LLM se puede seleccionar en la página de Configuración de Moderación de Comentarios si está en el plan Flex, que factura según los tokens utilizados, o en Unlimited, que lo incluye.

### Factor de Confianza

FastComments ajusta el filtro de spam para un usuario según cuánta confianza tenga en el sitio determinado.

Por ejemplo, si los administradores han fijado muchos de sus comentarios, probablemente sea un usuario muy confiable. O bien, si ha sido miembro del sitio durante mucho tiempo y tiene muchos comentarios, su factor de confianza también puede ser alto.

### SSO

Los comentarios publicados por usuarios de SSO pueden considerarse spam y se verificarán como tales. La excepción es si el usuario de SSO tiene el mismo correo electrónico que un usuario del tenant con uno o más de los siguientes permisos:

- Account Owner
- Super Admin
- Comment Moderator Admin

Los usuarios de SSO con estos permisos no tendrán sus comentarios verificados en busca de spam.

### Mensajes Repetidos

FastComments detectará y evitará los mensajes repetidos. También detectará mensajes repetidos que sean muy similares para ayudar a prevenir el spam. Esto no se puede desactivar, ya que evita que nuestra plataforma se utilice para abusos. Si tiene un factor de confianza alto, esto se tiene en cuenta al realizar la prevención de mensajes repetidos.