- Joomla 4.4 ili novija verzija, uključujući Joomla 5 i 6
- PHP 7.4 ili noviji na Joomla 4.4, i PHP 8.1 ili noviji na Joomla 5 i 6, kako Joomla sama zahteva
- [FastComments](https://fastcomments.com) nalog. Secure SSO, sinhronizacija stranica i emailovi autora takođe zahtevaju vaš API Secret.

Za Joomla 3.9 i 3.10, koristite [Joomla 3 paket](#joomla-3-and-k2) umesto toga.

Ekstenzija zavisi samo od Joomla jezgra. Skripte se učitavaju kroz Joomla Web Asset Manager bez inline skripti, tako da widget radi pod strogim Content Security Policy-jem.

`<noscript>` rezervni prikaz pokazuje server-renderovane komentare posetiocima i crawlerima bez JavaScripta.