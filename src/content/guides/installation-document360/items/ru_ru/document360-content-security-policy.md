В Document360 есть необязательная настройка Content Security Policy (CSP), которая ограничивает, какие внешние ресурсы может загружать сайт базы знаний. Если она включена, добавьте домены FastComments в политику. Если она не включена, изменения не требуются.

1. В портале базы знаний перейдите в `Settings` > `Knowledge base site` > `Security`.
2. Добавьте `https://cdn.fastcomments.com` в поле `Script source`.
3. Добавьте `https://fastcomments.com` в поле `Frame source`.
4. Нажмите `Save`.

Несколько доменов в поле разделяйте запятыми.

Для аккаунтов FastComments в регионе ЕС используйте вместо этого `https://cdn-eu.fastcomments.com` и `https://eu.fastcomments.com`.

Если виджет не появляется, откройте консоль разработчика браузера на странице статьи и проверьте сообщения, упоминающие `Content-Security-Policy`.