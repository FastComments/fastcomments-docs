WordPress VIP рекомендует активировать плагины в коде. Плагин, не активированный в коде, можно активировать на экране `Plugins` в админ-панели WordPress.

#### Активация в коде

Добавьте следующую строку в `/client-mu-plugins/plugin-loader.php` и закоммитьте её в той же ветке, что и плагин:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Путь к основному файлу обязателен. `wpcom_vip_load_plugin( 'fastcomments' )` ищет `fastcomments/fastcomments.php` или `fastcomments/plugin.php`, а у плагина нет ни одного из этих файлов.

После деплоя на экране `Plugins` FastComments отображается как включённый через код, без ссылок `Activate` и `Deactivate`.

Хуки активации не выполняются для плагинов, активированных в коде ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). Плагин FastComments не зависит от своего хука активации. Он создаёт таблицы в базе данных и планирует событие синхронизации при первом запросе к WordPress после загрузки, поэтому его не нужно предварительно активировать на экране `Plugins`.

#### Активация на экране Plugins

Без строки в `plugin-loader.php` перейдите в `Plugins` в админ-панели WordPress каждого окружения и нажмите `Activate` под FastComments. Эта активация сохраняется в базе данных окружения, поэтому синхронизация данных из другого окружения её перезапишет.

#### Мультисайт

Плагин, загруженный с помощью `wpcom_vip_load_plugin()`, активен на каждом сайте мультисайтовой сети. Каждый сайт подключается к FastComments отдельно, и сайт не обращается к FastComments, пока администратор не откроет настройку FastComments на нём. Неподключённые сайты продолжают использовать систему комментариев WordPress.

Чтобы загрузить плагин только на выбранных сайтах, проверьте ID сайта:

[inline-code-attrs-start title = 'Загрузка плагина только на выбранных сайтах сети'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]