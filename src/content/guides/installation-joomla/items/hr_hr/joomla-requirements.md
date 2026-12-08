- Joomla 4.4 ili noviji, uključujući Joomla 5 i 6
- PHP 7.4 ili noviji na Joomla 4.4, te PHP 8.1 ili noviji na Joomla 5 i 6, kako Joomla sama zahtijeva
- [FastComments](https://fastcomments.com) račun. Sigurni SSO, sinkronizacija stranica i e-adrese autora također zahtijevaju vaš API Secret.

Za Joomla 3.9 i 3.10, koristite [Joomla 3 paket](#joomla-3-and-k2) umjesto toga.

Proširenje ovisi samo o Joomla coreu. Skripte se učitavaju putem Joomla Web Asset Managera bez inline skripti, pa widget radi pod strogim Content Security Policyjem.

`<noscript>` fallback prikazuje komentare renderirane na poslužitelju posjetiteljima i crawlerima bez JavaScripta.