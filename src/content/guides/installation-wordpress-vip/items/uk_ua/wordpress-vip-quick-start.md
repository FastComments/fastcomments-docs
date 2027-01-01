1. Додайте плагін FastComments до каталогу `/plugins` репозиторію wpcomvip GitHub застосунку, як описано в [Додавання плагіна до репозиторію](#wordpress-vip-add-plugin).
2. Активуйте його, додавши `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );` до `/client-mu-plugins/plugin-loader.php`.
3. Щоб копії бази даних production не публікувалися в коментарях production, визначте `FASTCOMMENTS_SAFE_MODE` для непродакшн-середовищ у `/vip-config/vip-config.php`, як описано в [Середовища та синхронізація даних](#wordpress-vip-environments).
4. Об'єднайте зміни з гілкою, яка розгортається в непродакшн-середовище, протестуйте їх, а потім об'єднайте їх із гілкою, яка розгортається в production.
5. В адмінці WordPress production-середовища натисніть `FastComments` у меню та завершіть налаштування.
6. Додайте домени сайту на [сторінці налаштування доменів](https://fastcomments.com/auth/my-account/configure-domains).
7. Очистіть кеш сторінок, які мають негайно показувати новий розділ коментарів. Інші сторінки оновлюються після закінчення терміну дії їхнього запису кешу — за замовчуванням через 30 хвилин.