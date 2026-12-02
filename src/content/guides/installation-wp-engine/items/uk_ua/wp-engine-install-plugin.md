В адмін-панелі WordPress перейдіть до `Plugins > Add Plugin`, знайдіть `FastComments`, натисніть `Install Now`, а потім `Activate`. Плагін також можна завантажити з [wordpress.org](https://wordpress.org/plugins/fastcomments/) та завантажити через `Plugins > Add Plugin > Upload Plugin`.

Після активації натисніть `FastComments` в меню адмін-панелі. Налаштування запитує, чи знаходиться ваш обліковий запис у ЄС, з'єднує сайт з обліковим записом FastComments і може завантажити наявні коментарі WordPress із сайту. Тримайте сторінку налаштування відкритою, доки завантаження не завершиться. Кожен крок налаштування, а також модерація, сповіщення та SSO описані в [посібнику WordPress](/guide-installation-wordpress.html).

#### Політики плагінів WP Engine

FastComments немає у [списку заборонених плагінів](https://wpengine.com/support/disallowed-plugins/) WP Engine. WP Engine зазначає, що цей список є єдиним джерелом правди щодо заборонених плагінів.

#### Мережеві вимоги

Уся комунікація між плагіном і FastComments є вихідним HTTPS-трафіком від сервера WordPress до `fastcomments.com` або `eu.fastcomments.com` для облікових записів у ЄС. Коментарі синхронізуються назад у WordPress шляхом опитування FastComments сервером WordPress, тому FastComments не відкриває вхідних з'єднань до сайту.

Сторінка налаштування плагіна викликає REST API маршрути, доступні лише адміністраторам, на сайті під `/wp-json/fastcomments/v1/api/`, запитувані як `/index.php?rest_route=/fastcomments/v1/api/...`. Ці маршрути приймають запити лише від авторизованих адміністраторів.