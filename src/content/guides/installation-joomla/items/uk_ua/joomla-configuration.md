Налаштування плагіна знаходяться в `System > Manage > Plugins > Content - FastComments`. Модулі використовують Tenant ID плагіна, регіон та налаштування SSO, тому їх потрібно вводити лише тут.

<div class="screenshot white-bg">
    <div class="title">Налаштування плагіна</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Налаштування плагіна" />
</div>

## Вкладка Plugin

| Налаштування | Опис |
|---|---|
| **Tenant ID** | Ваш FastComments Tenant ID, зі сторінки [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Обов'язково. |
| **API Secret** | З тієї ж сторінки. Потрібно для Secure SSO, синхронізації сторінок та email авторів. |
| **Data Region** | **United States** для акаунтів на fastcomments.com, **European Union** для акаунтів на eu.fastcomments.com. **Custom** показує поля CDN URL та Site URL для виділеного розгортання. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments або Image Chat. Див. Commenting Styles. |
| **Comment Counts in Listings** | Показує кількість коментарів кожної статті у переглядах категорій, блогу, обраних та архіву. |

## Вкладка Where to Show

| Налаштування | Опис |
|---|---|
| **Who Sees Comments** | Рівень доступу до перегляду, який потрібен відвідувачу, щоб бачити коментарі та їх кількість. За замовчуванням Public. |
| **Categories** | Усі категорії, лише вибрані категорії або всі, крім вибраних. Підкатегорії не включаються автоматично. |

Використовуйте **Who Sees Comments**, щоб обмежити коментарі для групи користувачів. Власне налаштування **Access** плагіна у правій колонці має залишатися Public, оскільки вебхуки FastComments надходять на сайт як гість.

Кожна стаття може перевизначити ці правила через свою вкладку FastComments у редакторі статей. Див. Per-Article Settings.

## Ідентифікатори гілок

Гілка коментарів кожної статті ідентифікується як `joomla-article-<id>`, використовуючи числовий ID статті, тому гілка залишається незмінною при зміні назви, псевдоніма або категорії статті. URL сторінки, що надсилається з гілкою, — це канонічний URL статті, без параметрів відстеження, таких як `utm_source`.

<sup>Примітка!</sup> Віджет коментарів відображається лише на сторінці окремої статті. У переглядах категорій, блогу, обраних та архіву показується кількість коментарів, якщо увімкнено **Comment Counts in Listings**.