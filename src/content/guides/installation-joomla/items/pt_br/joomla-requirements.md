- Joomla 4.4 ou posterior, incluindo Joomla 5 e 6
- PHP 7.4 ou posterior no Joomla 4.4, e PHP 8.1 ou posterior no Joomla 5 e 6, conforme exigido pelo próprio Joomla
- Uma conta [FastComments](https://fastcomments.com). SSO seguro, sincronização de páginas e e-mails de autores também requerem o seu API Secret.

Para Joomla 3.9 e 3.10, use o [pacote do Joomla 3](#joomla-3-and-k2) em vez disso.

A extensão depende apenas do núcleo do Joomla. Os scripts são carregados através do Web Asset Manager do Joomla, sem scripts inline, então o widget funciona sob uma Content Security Policy estrita.

Um fallback `<noscript>` exibe comentários renderizados no servidor para visitantes e crawlers sem JavaScript.