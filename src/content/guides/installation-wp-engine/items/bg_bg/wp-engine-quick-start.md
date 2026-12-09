1. В WordPress администрацията на WP Engine средата отидете на `Plugins > Add Plugin`, потърсете `FastComments`, след което инсталирайте и активирайте плъгина.
2. Кликнете `FastComments` в административното меню и завършете настройката.
3. Добавете домейна на сайта, както и домейна `environmentname.wpenginepowered.com` на всяка среда, върху която тествате, на [страницата за конфигурация на домейни](https://fastcomments.com/auth/my-account/configure-domains).
4. Изчистете кеша на страницата от `WP Engine > Caching > Clear All Caches` в WordPress администрацията, така че кешираните страници да заредят уиджета.
5. Изберете как коментарите се одобряват и как се обработва спамът на страницата [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings).
6. Добавете хората, които преглеждат коментари, на страницата [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators).
7. В WP Engine User Portal включете `Alternate cron` под страницата `Utilities` на средата, така че синхронизирането на коментари да се изпълнява по график.