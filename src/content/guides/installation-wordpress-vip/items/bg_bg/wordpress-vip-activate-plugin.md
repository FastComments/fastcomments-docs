WordPress VIP препоръчва активирането на плъгини чрез код. Плъгин, който не е активиран чрез код, може да бъде активиран от екрана `Plugins` в WordPress администрацията.

#### Активиране чрез код

Добавете следния ред към `/client-mu-plugins/plugin-loader.php` и го качете в същия клон като плъгина:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Изисква се пътят до главния файл. `wpcom_vip_load_plugin( 'fastcomments' )` търси `fastcomments/fastcomments.php` или `fastcomments/plugin.php`, а плъгинът няма нито един от тези файлове.

След деплоймента екранът `Plugins` показва FastComments като активиран чрез код, без връзки `Activate` и `Deactivate`.

Куките за активиране не се изпълняват за плъгини, активирани чрез код ([Активиране на плъгин чрез код](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). Плъгинът FastComments не зависи от своята кука за активиране. Той създава своите таблици в базата данни и планира събитието за синхронизация при първата WordPress заявка след зареждането си, така че не е необходимо първо да бъде активиран от екрана `Plugins`.

#### Активиране от екрана Plugins

Без реда в `plugin-loader.php`, отидете на `Plugins` в WordPress администрацията на всяка среда и щракнете `Activate` под FastComments. Тази активация се съхранява в базата данни на средата, така че синхронизация на данни от друга среда ще я презапише.

#### Multisite

Плъгин, зареден с `wpcom_vip_load_plugin()`, е активен на всеки сайт в multisite мрежа. Всеки сайт се свързва с FastComments поотделно, а сайт не се свързва с FastComments, докато администратор не отвори настройките на FastComments на него. Сайтове, които не са свързани, запазват системата за коментари на WordPress.

За да заредите плъгина само на избрани сайтове, проверете ID-то на сайта:

[inline-code-attrs-start title = 'Зареждане на плъгина на избрани сайтове в мрежата'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]