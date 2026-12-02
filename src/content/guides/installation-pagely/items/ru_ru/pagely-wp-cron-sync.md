Плагин копирует новые комментарии, правки и удаления из FastComments в базу данных WordPress с помощью события WP-Cron, `fastcomments_cron_hook`. Интервал задаётся параметром `Sync Interval` в разделе `Advanced Settings` на странице плагина FastComments: каждые 24 часа (по умолчанию), каждый час, каждые 15 минут или каждые 5 минут. Большой первоначальный импорт комментариев также продолжается в фоновом режиме через одноразовые события WP-Cron.

#### Как Pagely запускает WP-Cron

На Pagely WP-Cron не запускается при загрузке страниц. Серверный cron запускает запланированные задачи WordPress каждые три минуты по умолчанию на тарифах VPS, и интервал можно изменить ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). Синхронизация FastComments выполняется по расписанию независимо от того, отдаются ли страницы из кэша, с задержкой примерно до трёх минут после наступления срока. Изменять конфигурацию не требуется.

Панель управления WordPress может показывать уведомление о том, что `DISABLE_WP_CRON` установлен в true и запланированные задачи не выполняются. Pagely описывает это уведомление как ожидаемое поведение: запланированные задачи выполняются серверным cron ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Проверка события синхронизации

По SSH можно вывести список события синхронизации и времени его следующего запуска с помощью WP-CLI или запустить его немедленно:

[inline-code-attrs-start title = 'Проверка события синхронизации FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Синхронизацию также можно запустить со страницы плагина FastComments с помощью `Manually Sync`.