WordPress VIP рекомендує активувати плагіни в коді. Плагін, який не активовано в коді, можна активувати на екрані `Plugins` адмін-панелі WordPress.

#### Активація в коді

Додайте наступний рядок до `/client-mu-plugins/plugin-loader.php` і закомітьте його в ту саму гілку, що й плагін:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Шлях до головного файлу є обов'язковим. `wpcom_vip_load_plugin( 'fastcomments' )` шукає `fastcomments/fastcomments.php` або `fastcomments/plugin.php`, а плагін не має жодного з цих файлів.

Після розгортання екран `Plugins` показує FastComments як увімкнений через код, без посилань `Activate` і `Deactivate`.

Хуки активації не запускаються для плагінів, активованих у коді ([Активація плагіна через код](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). Плагін FastComments не залежить від свого хука активації. Він створює свої таблиці бази даних і планує подію синхронізації при першому запиті WordPress після завантаження, тому його не потрібно спочатку активувати на екрані `Plugins`.

#### Активація на екрані Plugins

Без рядка в `plugin-loader.php` перейдіть до `Plugins` в адмін-панелі WordPress кожного середовища та натисніть `Activate` під FastComments. Ця активація зберігається в базі даних середовища, тому синхронізація даних з іншого середовища перезапише її.

#### Multisite

Плагін, завантажений за допомогою `wpcom_vip_load_plugin()`, активний на кожному сайті мультисайтової мережі. Кожен сайт підключається до FastComments окремо, і сайт не звертається до FastComments, доки адміністратор не відкриє налаштування FastComments на ньому. Сайти, які не підключені, зберігають систему коментарів WordPress.

Щоб завантажити плагін лише на вибраних сайтах, перевірте ID сайту:

[inline-code-attrs-start title = 'Завантаження плагіна на вибраних сайтах мережі'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]