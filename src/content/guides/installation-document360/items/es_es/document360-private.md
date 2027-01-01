La configuración de acceso de lector `Private` y `Mixed` de Document360 controla quién puede abrir un artículo. No controlan el acceso a sus comentarios, que se almacenan en FastComments. De forma predeterminada, los datos de comentarios en FastComments están disponibles públicamente.

El código de esta guía no pasa el lector conectado de Document360 a FastComments. Los lectores de una base de conocimiento privada comentan de la misma manera que los lectores de una pública.

FastComments puede autenticar a los comentaristas con Single Sign-On (SSO) y puede restringir la lectura y escritura de comentarios a usuarios de SSO. El SSO seguro requiere un servidor que cree un payload firmado para cada usuario. FastComments no proporciona una integración SSO lista para usar con Document360.

Consulte la [documentación de SSO](/guide-customizations-and-configuration.html#sso) y [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments).