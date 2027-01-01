На WordPress VIP плагіни не можна встановлювати, оновлювати чи видаляти з адмінки WordPress. Їх додають, комітячи їхні файли до каталогу `/plugins` репозиторію wpcomvip застосунку ([Додавання плагіна](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP вимагає окремий pull request для кожного плагіна.

Кожне середовище розгортається з однієї гілки репозиторію. Гілку показано на VIP Dashboard у розділі `Code > Repository Management` для обраного середовища. У наведених нижче командах замініть `<repository>` на назву репозиторію, а `<non-production-branch>` — на гілку, з якої розгортається непродуктивне середовище:

[inline-code-attrs-start title = 'Додавання плагіна FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

Архів — це поточний реліз з [wordpress.org](https://wordpress.org/plugins/fastcomments/). Він розпаковується до `plugins/fastcomments`, а головний файл плагіна — `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Відкрийте pull request з гілки `add/fastcomments` на непродуктивну гілку. Його злиття розгорне код у цьому середовищі. Після тестування відкрийте другий pull request з гілки `add/fastcomments` на гілку, з якої розгортається продуктивне середовище.

Ці кроки стосуються середовищ, що використовують Default Deployment. Середовище з Custom Deployment розгортає код з іншого репозиторію. У такому разі додайте плагін до каталогу `/plugins` там.

#### Файлова система

Контейнери застосунків на WordPress VIP доступні лише для читання, і плагіни, що записують файли до локальної файлової системи, не працюють без змін ([Несумісності плагінів](https://docs.wpvip.com/plugins/incompatibilities/)). Плагін FastComments не записує файли. Він зберігає свої налаштування як опції WordPress, а стан синхронізації — у двох таблицях бази даних, `fastcomments_comment_ids` та `fastcomments_event_ids`, з префіксом таблиць сайту.

#### Вихідні запити

Уся комунікація між плагіном і FastComments — це вихідні HTTPS-запити з сервера WordPress до `fastcomments.com`, або `eu.fastcomments.com` для EU-акаунтів, через WordPress HTTP API. FastComments не відкриває вхідних з'єднань із сайтом.

Плагін надсилає ці запити під час налаштування, коли виконується синхронізація, коли адміністратор використовує налаштування синхронізації та SSO плагіна, а також, якщо SSO увімкнено, коли користувача WordPress створено або змінено. Він не надсилає запити до FastComments під час рендерингу публікації. Коментарі завантажує браузер відвідувача.