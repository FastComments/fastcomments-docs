В WordPress VIP плъгините не могат да бъдат инсталирани, обновявани или изтривани от WordPress администрацията. Те се добавят чрез записване на файловете им в директорията `/plugins` на wpcomvip GitHub хранилището на приложението ([Добавяне на плъгин](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP изисква отделен pull request за всеки плъгин.

Всяка среда се внедрява от един клон на хранилището. Клонът се показва в VIP Dashboard под `Code > Repository Management` за избраната среда. В следните команди заменете `<repository>` с името на хранилището, а `<non-production-branch>` с клона, който се внедрява в непродукционна среда:

[inline-code-attrs-start title = 'Добавяне на FastComments плъгина'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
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

Архивът е текущата версия от [wordpress.org](https://wordpress.org/plugins/fastcomments/). Той се разархивира в `plugins/fastcomments`, а основният файл на плъгина е `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Отворете pull request от `add/fastcomments` към непродукционния клон. Сливането му внедрява кода в тази среда. След тестването отворете втори pull request от `add/fastcomments` към клона, който се внедрява в продукционната среда.

Тези стъпки се отнасят за среди, използващи Default Deployment. Среда, използваща Custom Deployment, внедрява код от друго хранилище. В този случай добавете плъгина към директорията `/plugins` там.

#### Файлова система

Контейнерите на приложението в WordPress VIP са само за четене, а плъгините, които записват файлове в локалната файлова система, не работят без промени ([Несъвместимости на плъгини](https://docs.wpvip.com/plugins/incompatibilities/)). FastComments плъгинът не записва файлове. Той съхранява настройките си като WordPress опции, а състоянието на синхронизацията в две таблици в базата данни, `fastcomments_comment_ids` и `fastcomments_event_ids`, с префикса на таблиците на сайта.

#### Изходящи заявки

Цялата комуникация между плъгина и FastComments е изходящ HTTPS от WordPress сървъра към `fastcomments.com`, или `eu.fastcomments.com` за EU акаунти, чрез WordPress HTTP API. FastComments не отваря входящи връзки към сайта.

Плъгинът изпраща тези заявки по време на настройката, когато се изпълнява синхронизацията, когато администратор използва настройките за синхронизация и SSO на плъгина, и, при активиран SSO, когато WordPress потребител бъде създаден или променен. Той не изпраща заявки към FastComments при изобразяване на публикация. Браузърът на посетителя зарежда коментарите.