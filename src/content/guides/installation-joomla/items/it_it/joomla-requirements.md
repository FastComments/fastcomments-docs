- Joomla 5.0 o successivo, incluso Joomla 6
- PHP 8.1 o successivo
- Un account [FastComments](https://fastcomments.com). SSO sicuro, sincronizzazione delle pagine ed email degli autori richiedono anche il tuo API Secret.

L'estensione dipende solo dal core di Joomla. Gli script vengono caricati tramite il Web Asset Manager di Joomla senza script inline, quindi il widget funziona anche con una Content Security Policy restrittiva.

Un fallback `<noscript>` mostra i commenti renderizzati lato server ai visitatori e ai crawler senza JavaScript.