На WordPress VIP плагины нельзя устанавливать, обновлять или удалять через админ-панель WordPress. Они добавляются путём коммита их файлов в директорию `/plugins` репозитория wpcomvip приложения ([Добавление плагина](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP требует отдельный pull request для каждого плагина.

Каждое окружение разворачивается из одной ветки репозитория. Ветка отображается в VIP Dashboard в разделе `Code > Repository Management` для выбранного окружения. В следующих командах замените `<repository>` на имя репозитория, а `<non-production-branch>` — на ветку, из которой разворачивается непродакшн-окружение:

[inline-code-attrs-start title = 'Добавление плагина FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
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

Архив — это текущий релиз с [wordpress.org](https://wordpress.org/plugins/fastcomments/). Он распаковывается в `plugins/fastcomments`, а основной файл плагина — `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Откройте pull request из ветки `add/fastcomments` в непродакшн-ветку. Его слияние разворачивает код в этом окружении. После тестирования откройте второй pull request из ветки `add/fastcomments` в ветку, из которой разворачивается продакшн.

Эти шаги применимы к окружениям, использующим Default Deployment. Окружение с Custom Deployment разворачивает код из другого репозитория. В этом случае добавьте плагин в директорию `/plugins` там.

#### Файловая система

Контейнеры приложений на WordPress VIP доступны только для чтения, и плагины, записывающие файлы в локальную файловую систему, не работают без изменений ([Несовместимости плагинов](https://docs.wpvip.com/plugins/incompatibilities/)). Плагин FastComments не записывает файлы. Он хранит свои настройки как опции WordPress, а состояние синхронизации — в двух таблицах базы данных, `fastcomments_comment_ids` и `fastcomments_event_ids`, с префиксом таблиц сайта.

#### Исходящие запросы

Вся связь между плагином и FastComments — это исходящие HTTPS-запросы с сервера WordPress на `fastcomments.com` или `eu.fastcomments.com` для EU-аккаунтов через WordPress HTTP API. FastComments не открывает входящие соединения с сайтом.

Плагин отправляет эти запросы во время настройки, при запуске синхронизации, когда администратор использует настройки синхронизации и SSO плагина, а также, при включённом SSO, при создании или изменении пользователя WordPress. Он не отправляет запросы к FastComments при отрисовке записи. Комментарии загружает браузер посетителя.