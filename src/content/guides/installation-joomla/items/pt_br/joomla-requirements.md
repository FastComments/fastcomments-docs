- Joomla 5.0 ou posterior, incluindo Joomla 6
- PHP 8.1 ou posterior
- Uma conta [FastComments](https://fastcomments.com). SSO seguro, sincronização de páginas e e-mails de autores também exigem seu API Secret.

A extensão depende apenas do núcleo do Joomla. Os scripts são carregados através do Web Asset Manager do Joomla, sem scripts inline, então o widget funciona sob uma Content Security Policy estrita.

Um fallback em `<noscript>` exibe comentários renderizados no servidor para visitantes e crawlers sem JavaScript.