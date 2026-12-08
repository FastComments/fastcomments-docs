С SSO (единым входом) пользователи, вошедшие на ваш сайт Joomla, комментируют под своей учётной записью Joomla. Не нужно создавать отдельные аккаунты и запускать синхронизацию пользователей. Настройки находятся на вкладке **Single Sign-On** плагина.

<div class="screenshot white-bg">
    <div class="title">Настройки единого входа</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Настройки единого входа" />
</div>

## Режимы SSO

### None

Режим по умолчанию. Посетители комментируют как гости или с аккаунтом FastComments.

### Secure

Подписывает личность каждого пользователя вашим API Secret с помощью [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), чтобы FastComments мог её проверить. Это единственный режим, который не позволяет посетителю писать от имени другого пользователя, и рекомендуемый режим после установки API Secret. Пока API Secret не введён, Secure работает как None, поэтому виджет никогда не просит вошедших пользователей входить повторно.

### Simple

Передаёт имя, email и аватар пользователя в FastComments без подписи. API Secret не требуется.

## Другие настройки

| Настройка | Описание |
|---|---|
| **Commenter Name** | Показывать в комментариях **Name** (имя) или **Username** (имя пользователя) Joomla. |
| **Gravatar Avatars** | Использовать Gravatar каждого пользователя в качестве аватара. URL Gravatar содержит хеш email-адреса пользователя. |

Суперпользователи Joomla передаются в FastComments как администраторы, поэтому они могут модерировать прямо из виджета комментариев. Ссылки входа и выхода виджета ведут на страницу входа Joomla и задачу выхода, возвращая пользователя к статье.

<sup>(Необязательно)</sup> Добавьте своих администраторов в [Users & Administrators](https://fastcomments.com/auth/my-account/users), а модераторов — в [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators), чтобы включить для них сбор статистики.

## Изменение данных пользователя

Перед подписанием данных пользователя плагин вызывает событие `onFastCommentsUserData`. Плагин может изменить данные, например добавить `displayLabel` или установить `isModerator` для группы пользователей. Аргументы события: `subject` (пользователь Joomla), `userData` и `mode` (`secure` или `simple`). Пример плагина есть в [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data).

О том, как работает SSO в целом, см. [раздел SSO](/guide-customizations-and-configuration.html#sso) документации по настройке.