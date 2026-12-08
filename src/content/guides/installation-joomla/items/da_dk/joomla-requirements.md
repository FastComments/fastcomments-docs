- Joomla 4.4 eller nyere, herunder Joomla 5 og 6
- PHP 7.4 eller nyere på Joomla 4.4, og PHP 8.1 eller nyere på Joomla 5 og 6, som Joomla selv kræver
- En [FastComments](https://fastcomments.com)-konto. Sikker SSO, sidesynkronisering og forfatter-e-mails kræver også din API Secret.

Til Joomla 3.9 og 3.10 skal du i stedet bruge [Joomla 3-pakken](#joomla-3-and-k2).

Udvidelsen afhænger kun af Joomla-kernen. Scripts indlæses via Joomlas Web Asset Manager uden inline-scripts, så widget'en fungerer under en streng Content Security Policy.

En `<noscript>`-fallback viser server-renderede kommentarer til besøgende og crawlers uden JavaScript.