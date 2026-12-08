- Joomla 4.4 of hoger, inclusief Joomla 5 en 6
- PHP 7.4 of hoger op Joomla 4.4, en PHP 8.1 of hoger op Joomla 5 en 6, zoals Joomla zelf vereist
- Een [FastComments](https://fastcomments.com) account. Secure SSO, pagina-synchronisatie en auteur-e-mails vereisen ook je API Secret.

Voor Joomla 3.9 en 3.10, gebruik in plaats daarvan het [Joomla 3 pakket](#joomla-3-and-k2).

De extensie is alleen afhankelijk van de Joomla core. Scripts worden geladen via Joomla's Web Asset Manager zonder inline scripts, dus de widget werkt onder een strikt Content Security Policy.

Een `<noscript>` fallback toont server-gerenderde reacties aan bezoekers en crawlers zonder JavaScript.