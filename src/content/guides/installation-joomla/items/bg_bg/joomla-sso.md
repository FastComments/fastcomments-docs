С SSO (single sign-on) потребителите, които са влезли във вашия Joomla сайт, коментират под своя Joomla акаунт. Няма отделни акаунти за създаване и няма синхронизация на потребители за изпълнение. Настройките са в раздела **Single Sign-On** на плъгина.

<div class="screenshot white-bg">
    <div class="title">Настройки на Single Sign-On</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Настройки на Single Sign-On" />
</div>

## Режими на SSO

### None

Настройката по подразбиране. Посетителите коментират като гости или с FastComments акаунт.

### Secure

Подписва идентичността на всеки потребител с вашия API Secret чрез [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), така че FastComments да може да я провери. Това е единственият режим, който предотвратява публикуването от името на друг потребител, и е препоръчителният режим, след като API Secret е зададен. Докато не е въведен API Secret, Secure работи като None, така че уиджетът никога не иска от влезли потребители да влязат отново.

### Simple

Предава името, имейла и аватара на потребителя към FastComments без подпис. Не се изисква API Secret.

## Други настройки

| Настройка | Описание |
|---|---|
| **Commenter Name** | Показване на Joomla **Name** или **Username** в коментарите. |
| **Gravatar Avatars** | Използване на Gravatar на всеки потребител като негов аватар. Gravatar URL адресът съдържа хеш на имейл адреса на потребителя. |

Joomla Super Users се предават към FastComments като администратори, така че могат да модерират от уиджета за коментари. Линковете за вход и изход на уиджета водят до страницата за вход на Joomla и задачата за изход и връщат потребителя към статията.

<sup>(По избор)</sup> Добавете своите администратори в [Users & Administrators](https://fastcomments.com/auth/my-account/users) и модераторите в [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators), за да активирате проследяване на статистика за тях.

## Промяна на потребителските данни

Преди потребителските данни да бъдат подписани, плъгинът изпраща събитието `onFastCommentsUserData`. Плъгин може да промени данните, например да добави `displayLabel` или да зададе `isModerator` за потребителска група. Аргументите на събитието са `subject` (Joomla потребителят), `userData` и `mode` (`secure` или `simple`). В [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) има примерен плъгин.

За това как работи SSO като цяло, вижте [раздела за SSO](/guide-customizations-and-configuration.html#sso) в документацията за персонализация.