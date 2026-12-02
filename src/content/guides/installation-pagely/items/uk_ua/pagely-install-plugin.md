В адмін-панелі WordPress перейдіть до `Plugins > Add Plugin`, знайдіть `FastComments`, натисніть `Install Now`, а потім `Activate`. Плагін також можна завантажити з [wordpress.org](https://wordpress.org/plugins/fastcomments/) та завантажити через `Plugins > Add Plugin > Upload Plugin`.

Після активації натисніть `FastComments` в адмін-меню. Налаштування запитує, чи ваш обліковий запис знаходиться в ЄС, з'єднує сайт з обліковим записом FastComments і може завантажити наявні коментарі WordPress сайту. Тримайте сторінку налаштування відкритою, поки завантаження не завершиться. Кожен крок налаштування, а також модерація, сповіщення та SSO описані в [посібнику WordPress](/guide-installation-wordpress.html).

#### Політики плагінів Pagely

FastComments немає в [списку заборонених плагінів](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed) Pagely.

Pagely [автоматично оновлює плагіни WordPress](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), тому нові версії плагіна FastComments встановлюються без ручних оновлень.

#### Мережеві вимоги

Уся комунікація між плагіном і FastComments є вихідним HTTPS-трафіком з сервера WordPress до `fastcomments.com` або `eu.fastcomments.com` для облікових записів ЄС. Коментарі синхронізуються назад у WordPress шляхом опитування FastComments сервером WordPress, тому FastComments не відкриває вхідних з'єднань до сайту. Pagely вимагає звернення до служби підтримки та запису в IP-allowlist у своєму WAF лише для [вхідних з'єднань із зовнішніх систем](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), тому звернення до підтримки Pagely для FastComments не потрібне.