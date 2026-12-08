Пакет встановлює чотири типи модулів. Joomla не розміщує їх на жодній сторінці, доки ви цього не зробите.

| Модуль | Опис |
|---|---|
| **FastComments - Widget** | Коментарі, живий чат, колаборативний чат або чат із зображеннями на будь-якій сторінці. |
| **FastComments - Recent Comments** | Останні коментарі на всьому вашому сайті. |
| **FastComments - Recent Discussions** | Сторінки з найсвіжішою активністю обговорень. |
| **FastComments - Top Pages** | Ваші сторінки з найбільшою кількістю коментарів. |

## Додати модуль

1. Перейдіть до `Content > Site Modules` і натисніть `New`.
2. Виберіть один із модулів `FastComments - ...`.
3. Виберіть позицію шаблону, наприклад бічну панель.
4. Використовуйте **Menu Assignment** та **Access**, щоб обрати сторінки, на яких він відображатиметься, і хто його бачитиме.
5. Збережіть.

Модулі використовують Tenant ID, регіон та налаштування SSO плагіна. Recent Comments, Recent Discussions та Top Pages можуть встановлювати власний Tenant ID, а Recent Comments та Recent Discussions — кількість елементів для показу (від 1 до 50). Вкладка Advanced містить опції Layout, Module Class та Caching, як і в стандартних модулях.

<div class="screenshot white-bg">
    <div class="title">Recent Comments у бічній панелі</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments у бічній панелі" />
</div>

## Модуль Widget

<div class="screenshot white-bg">
    <div class="title">Модуль Widget, налаштований як живий чат для всього сайту</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Модуль Widget, налаштований як живий чат для всього сайту" />
</div>

| Налаштування | Опис |
|---|---|
| **Widget** | Коментарі, Live Chat, Collab Chat, Collab Chat + Comments або Image Chat. |
| **Thread Identifier** | Порожнє значення дає кожній сторінці власну гілку: сторінка статті використовує гілку статті, інші сторінки — свій URL. Значення змушує всі сторінки, де показується модуль, спільно використовувати цю гілку, наприклад `site-chat` для живого чату на всьому сайті. |
| **Content Selector** | Для Collab Chat та Image Chat — CSS-селектор елемента, до якого слід прикріпити віджет. |

Модуль Widget розміщує FastComments на сторінках, які плагін не охоплює, наприклад сторінках контактів, категорій та сторонніх компонентів. На сторінці статті він може додати інший віджет до гілки статті, наприклад живий чат поруч із коментарями плагіна. Він не повторює віджет, який сторінка вже показує для тієї ж гілки, тому модуль Comments на сторінці статті, де плагін показує коментарі, не відображає нічого.