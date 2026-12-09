1. В админ-панели WordPress окружения WP Engine перейдите в `Plugins > Add Plugin`, найдите `FastComments`, затем установите и активируйте плагин.
2. Нажмите `FastComments` в меню админ-панели и завершите настройку.
3. Добавьте домен сайта, а также домен `environmentname.wpenginepowered.com` любого окружения, на котором вы тестируете, на [странице конфигурации доменов](https://fastcomments.com/auth/my-account/configure-domains).
4. Очистите кэш страниц через `WP Engine > Caching > Clear All Caches` в админ-панели WordPress, чтобы на кэшированных страницах загружался виджет.
5. Выберите, как одобряются комментарии и как обрабатывается спам, на странице [настроек модерации комментариев](https://fastcomments.com/auth/my-account/moderate-comments/settings).
6. Добавьте людей, которые проверяют комментарии, на странице [модераторов комментариев](https://fastcomments.com/auth/my-account/moderate-comments/moderators).
7. В User Portal WP Engine включите `Alternate cron` на странице `Utilities` окружения, чтобы синхронизация комментариев выполнялась по расписанию.