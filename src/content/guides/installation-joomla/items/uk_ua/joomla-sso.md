Завдяки SSO (єдиному входу) користувачі, які увійшли на ваш сайт Joomla, коментують під своїм обліковим записом Joomla. Не потрібно створювати окремі облікові записи чи запускати синхронізацію користувачів. Налаштування знаходяться на вкладці **Single Sign-On** плагіна.

<div class="screenshot white-bg">
    <div class="title">Налаштування Single Sign-On</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Налаштування Single Sign-On" />
</div>

## Режими SSO

### None

Типовий режим. Відвідувачі коментують як гості або з обліковим записом FastComments.

### Secure

Підписує особу кожного користувача за допомогою вашого API Secret з використанням [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), щоб FastComments міг її перевірити. Це єдиний режим, який запобігає публікації коментарів від імені іншого користувача, і саме його рекомендовано після встановлення API Secret. Поки API Secret не введено, Secure працює як None, тому віджет ніколи не просить користувачів, які увійшли, авторизуватися знову.

### Simple

Передає ім'я, електронну пошту та аватар користувача до FastComments без підпису. API Secret не потрібен.

## Інші налаштування

| Налаштування | Опис |
|---|---|
| **Commenter Name** | Показувати в коментарях **Name** (ім'я) або **Username** (ім'я користувача) Joomla. |
| **Gravatar Avatars** | Використовувати Gravatar кожного користувача як його аватар. URL Gravatar містить хеш електронної адреси користувача. |

Суперадміністратори Joomla передаються до FastComments як адміністратори, тому вони можуть модерацію з віджета коментарів. Посилання входу та виходу віджета ведуть на сторінку входу Joomla та завдання виходу і повертають користувача до статті.

<sup>(Необов'язково)</sup> Додайте своїх адміністраторів до [Users & Administrators](https://fastcomments.com/auth/my-account/users), а модераторів до [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators), щоб увімкнути для них відстеження статистики.

## Зміна даних користувача

Перед підписанням даних користувача плагін викликає подію `onFastCommentsUserData`. Плагін може змінити ці дані, наприклад, щоб додати `displayLabel` або встановити `isModerator` для групи користувачів. Аргументи події: `subject` (користувач Joomla), `userData` та `mode` (`secure` або `simple`). У [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) є приклад плагіна.

Про те, як загалом працює SSO, дивіться у [розділі SSO](/guide-customizations-and-configuration.html#sso) документації з кастомізації.