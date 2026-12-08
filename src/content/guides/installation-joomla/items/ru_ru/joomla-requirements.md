- Joomla 4.4 или новее, включая Joomla 5 и 6
- PHP 7.4 или новее на Joomla 4.4 и PHP 8.1 или новее на Joomla 5 и 6, как того требует сама Joomla
- Аккаунт [FastComments](https://fastcomments.com). Для Secure SSO, синхронизации страниц и email авторов также требуется ваш API Secret.

Для Joomla 3.9 и 3.10 используйте вместо этого [пакет для Joomla 3](#joomla-3-and-k2).

Расширение зависит только от ядра Joomla. Скрипты загружаются через Web Asset Manager Joomla без inline-скриптов, поэтому виджет работает при строгой Content Security Policy.

Резервный вариант `<noscript>` показывает серверно-рендеренные комментарии посетителям и краулерам без JavaScript.