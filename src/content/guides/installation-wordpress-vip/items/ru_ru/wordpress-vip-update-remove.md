#### Обновление

Плагин обновляется путём замены его директории в репозитории. В новой ветке:

[inline-code-attrs-start title = 'Обновление плагина FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Отправьте ветку и откройте pull request так же, как при первой установке. Плагин определяет новую версию при первом запросе к WordPress после развёртывания и при необходимости обновляет свои таблицы в базе данных. Подключение к FastComments и настройки плагина сохраняются.

Панель `Plugins` в VIP Dashboard отображает доступные обновления для развёрнутых плагинов ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Удаление

Деактивация плагина удаляет токен подключения из базы данных WordPress и отменяет запланированное событие синхронизации. Этот код выполняется только при деактивации плагина на экране `Plugins`. Удаление строки из `plugin-loader.php` не запускает его, и токен и запланированное событие остаются в базе данных.

Чтобы удалить плагин, который был активирован в коде:

1. Удалите строку `wpcom_vip_load_plugin()` из `/client-mu-plugins/plugin-loader.php` и выполните развёртывание. Директорию `plugins/fastcomments` сохраните.
2. На экране `Plugins` нажмите `Activate` под FastComments, если плагин неактивен, а затем нажмите `Deactivate`.
3. Удалите директорию `plugins/fastcomments` из репозитория и выполните развёртывание.

Комментарии, синхронизированные с WordPress, остаются в базе данных WordPress, а раздел комментариев темы снова отображается. Комментарии в вашем аккаунте FastComments не удаляются. Чтобы сначала скопировать недавние комментарии в WordPress, выполните `Manually Sync` перед удалением плагина.