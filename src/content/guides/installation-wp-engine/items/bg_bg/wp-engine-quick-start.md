1. В WordPress администрацията на WP Engine средата отидете на `Plugins > Add Plugin`, потърсете `FastComments`, след което инсталирайте и активирайте плъгина.
2. Кликнете върху `FastComments` в административното меню и завършете настройката.
3. Добавете домейна на сайта, както и домейна `environmentname.wpenginepowered.com` на всяка среда, върху която тествате, на [страницата за конфигурация на домейни](https://fastcomments.com/auth/my-account/configure-domains).
4. Изчистете кеша на страниците от `WP Engine > Caching > Clear All Caches` в WordPress администрацията, така че кешираните страници да заредят уиджета.
5. В WP Engine User Portal включете `Alternate cron` под страницата `Utilities` на средата, така че синхронизирането на коментарите да се изпълнява по график.