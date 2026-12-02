1. В админ-панели WordPress окружения WP Engine перейдите в `Plugins > Add Plugin`, найдите `FastComments`, затем установите и активируйте плагин.
2. Нажмите `FastComments` в меню админ-панели и завершите настройку.
3. Добавьте домен сайта, а также домен `environmentname.wpenginepowered.com` любого окружения, на котором вы тестируете, на [странице настройки доменов](https://fastcomments.com/auth/my-account/configure-domains).
4. Очистите кеш страниц через `WP Engine > Caching > Clear All Caches` в админ-панели WordPress, чтобы виджет загружался на кешированных страницах.
5. В User Portal WP Engine включите `Alternate cron` на странице `Utilities` окружения, чтобы синхронизация комментариев выполнялась по расписанию.