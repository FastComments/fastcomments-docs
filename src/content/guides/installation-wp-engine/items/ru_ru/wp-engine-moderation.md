Комментарии модерируются на странице FastComments [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments), а не на экране `Comments` в админ-панели WordPress. Страница плагина FastComments в админ-панели WordPress содержит ссылку на неё. Полное руководство — [Moderation guide](/guide-moderation.html).

#### Выбор объёма проверки

Количество комментариев, требующих проверки, зависит от настроек одобрения на странице [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` показывает комментарии сразу после публикации, если только они не распознаны как спам. При отключённой настройке каждый комментарий скрыт до одобрения модератором.
- `Only Auto Approve For Approved Users` требует одобрения только первого комментария автора. После одобрения одного из его комментариев последующие комментарии отображаются без проверки.
- `Only Auto Approve Verified Comments` требует одобрения только для комментариев от авторов, не подтвердивших свой адрес электронной почты.
- `Automatically Un-Approve Flagged Comments` скрывает комментарий после того, как он был отмечен указанным вами числом читателей, чтобы читатели могли убрать комментарий до того, как его увидит модератор.

Эти настройки описаны в разделах [How Approvals Work](/guide-moderation.html#moderation-approvals) и [Flagging](/guide-moderation.html#flagging).

#### Работа с очередью

- Массовые действия одобряют, удаляют, помечают как спам или как просмотренные все выбранные комментарии. `Select All` можно расширить на все комментарии, соответствующие текущему фильтру, а не только на комментарии текущей страницы. См. [Bulk Actions](/guide-moderation.html#bulk-actions).
- Автора комментария можно забанить из любого его комментария, по адресу электронной почты или по IP-адресу — навсегда или с помощью теневого бана. См. [Banning Users](/guide-moderation.html#banning-users).
- Страница модерации поддерживает [горячие клавиши](/guide-moderation.html#keyboard-shortcuts), [фильтры](/guide-moderation.html#filters) и [поиск](/guide-moderation.html#search).
- Нецензурная лексика маскируется автоматически с помощью чёрного списка слов, который вы можете редактировать. См. [Masking Profanity](/guide-moderation.html#profanity-mask).

Действия модерации применяются сразу для посетителей, у которых открыта страница. Кэш WP Engine очищать не нужно, так как комментарии не являются частью кэшированного HTML.

#### Модерация по электронной почте

Администраторы и модераторы могут получать дайджест-письма ежедневно, еженедельно или ежемесячно. Дайджест содержит три последних комментария, требующих проверки. У каждого есть ссылки для одобрения, пометки как спама или открытия для ответа — без предварительного входа в систему. Частота задаётся на странице [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). См. [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Эти письма отправляются FastComments и не используют настройки электронной почты сайта WordPress.

#### Модерация со страницы записи

Модератор, вошедший в систему, может работать с комментарием прямо из ветки комментариев на самой записи: закрепить, отредактировать, удалить, удалить и забанить автора, одобрить или скрыть, а также пометить как спам или не спам. Пункт `Close Thread` в меню в верхней части области комментариев прекращает приём новых комментариев к этой записи. См. [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

Запись с отключённой опцией `Allow comments` в редакторе WordPress показывает существующие комментарии в режиме «только для чтения».

#### Распределение работы

- Модераторы добавляются с именем и адресом электронной почты на странице [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). Им не нужна учётная запись WordPress на сайте WP Engine. См. [Adding Moderators](/guide-moderation.html#moderators-adding).
- Когда опция SSO плагина включена, пользователи WordPress входят в виджет комментариев со своей учётной записью WordPress. Добавьте своих администраторов WordPress в [Users & Administrators](https://fastcomments.com/auth/my-account/users), а модераторов — в Comment Moderators с теми же адресами электронной почты.
- Страница модераторов показывает для каждого модератора количество одобренных, просмотренных, удалённых, отредактированных и помеченных как спам комментариев, а также количество забаненных пользователей. См. [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups) ограничивают, какие комментарии видит модератор.

#### Автоматическая и управляемая модерация

[AI Agents](/guide-ai-agents.html) реагируют на события, такие как новый комментарий или достижение порога отметок, и могут помечать спам, банить пользователей и писать ответы. Каждый агент запускается в режиме dry run, в котором он записывает действия, которые выполнил бы, не выполняя их.

[Human Moderation Services](/guide-moderation.html#human-moderation-services) — это модерация вашей очереди модераторами FastComments по вашим правилам.