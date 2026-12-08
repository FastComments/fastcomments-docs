- Joomla 4.4 o posterior, incluyendo Joomla 5 y 6
- PHP 7.4 o posterior en Joomla 4.4, y PHP 8.1 o posterior en Joomla 5 y 6, tal como lo requiere el propio Joomla
- Una cuenta de [FastComments](https://fastcomments.com). SSO seguro, sincronización de páginas y correos de autores también requieren tu API Secret.

Para Joomla 3.9 y 3.10, usa el [paquete de Joomla 3](#joomla-3-and-k2) en su lugar.

La extensión depende únicamente del núcleo de Joomla. Los scripts se cargan a través del Web Asset Manager de Joomla sin scripts en línea, por lo que el widget funciona bajo una Content Security Policy estricta.

Un fallback `<noscript>` muestra comentarios renderizados en el servidor a visitantes y rastreadores sin JavaScript.