- Joomla 4.4 o successivo, inclusi Joomla 5 e 6
- PHP 7.4 o successivo su Joomla 4.4, e PHP 8.1 o successivo su Joomla 5 e 6, come richiesto da Joomla stesso
- Un account [FastComments](https://fastcomments.com). SSO sicuro, sincronizzazione delle pagine ed email degli autori richiedono anche il tuo API Secret.

Per Joomla 3.9 e 3.10, usa invece il [pacchetto Joomla 3](#joomla-3-and-k2).

L'estensione dipende solo dal core di Joomla. Gli script vengono caricati tramite il Web Asset Manager di Joomla senza script inline, quindi il widget funziona anche con una Content Security Policy restrittiva.

Un fallback `<noscript>` mostra i commenti renderizzati lato server ai visitatori e ai crawler senza JavaScript.