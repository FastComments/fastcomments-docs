- Joomla 5.0 ili noviji, uključujući Joomla 6
- PHP 8.1 ili noviji
- [FastComments](https://fastcomments.com) račun. Sigurni SSO, sinkronizacija stranica i e-adrese autora također zahtijevaju vaš API Secret.

Proširenje ovisi samo o Joomla coreu. Skripte se učitavaju putem Joomla Web Asset Managera bez inline skripti, pa widget radi pod strogim Content Security Policyjem.

`<noscript>` rezervni prikaz prikazuje poslužiteljski renderirane komentare posjetiteljima i crawlerima bez JavaScripta.