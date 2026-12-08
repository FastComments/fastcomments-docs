- Joomla 4.4 или новији, укључујући Joomla 5 и 6
- PHP 7.4 или новији на Joomla 4.4, и PHP 8.1 или новији на Joomla 5 и 6, како сам Joomla захтева
- [FastComments](https://fastcomments.com) налог. Безбедни SSO, синхронизација страница и имејл аутора такође захтевају ваш API Secret.

За Joomla 3.9 и 3.10, користите [Joomla 3 пакет](#joomla-3-and-k2) уместо тога.

Проширење зависи само од Joomla језгра. Скрипте се учитавају преко Joomla Web Asset Manager-а без inline скрипти, тако да виџет ради под строгом Content Security Policy.

`<noscript>` резервни приказ приказује коментаре рендероване на серверу посетиоцима и попуцима без JavaScript-а.