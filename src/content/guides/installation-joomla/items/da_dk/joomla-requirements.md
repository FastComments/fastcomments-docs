- Joomla 5.0 eller nyere, inklusive Joomla 6
- PHP 8.1 eller nyere
- En [FastComments](https://fastcomments.com) konto. Sikker SSO, sidesynkronisering og forfatter-e-mails kræver også din API Secret.

Udvidelsen afhænger kun af Joomla core. Scripts indlæses via Joomlas Web Asset Manager uden inline scripts, så widgetten fungerer under en streng Content Security Policy.

En `<noscript>` fallback viser server-renderede kommentarer til besøgende og crawlers uden JavaScript.