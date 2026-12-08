Пакетът инсталира четири типа модули. Joomla не ги поставя на нито една страница, докато вие не го направите.

| Модул | Описание |
|---|---|
| **FastComments - Widget** | Коментари, жив чат, колаборативен чат или чат с изображения на всяка страница. |
| **FastComments - Recent Comments** | Най-новите коментари в целия ви сайт. |
| **FastComments - Recent Discussions** | Страниците с най-нова дискусионна активност. |
| **FastComments - Top Pages** | Вашите най-коментирани страници. |

## Добавяне на модул

1. Отидете на `Content > Site Modules` и кликнете `New`.
2. Изберете един от модулите `FastComments - ...`.
3. Изберете позиция в шаблона, например странична лента.
4. Използвайте **Menu Assignment** и **Access**, за да изберете страниците, на които се показва, и кой го вижда.
5. Запазете.

Модулите използват Tenant ID, региона и SSO настройките на плъгина. Recent Comments, Recent Discussions и Top Pages могат да зададат собствен Tenant ID, а Recent Comments и Recent Discussions задават броя на показваните елементи (от 1 до 50). Разделът Advanced съдържа опциите Layout, Module Class и Caching на стандартните модули.

<div class="screenshot white-bg">
    <div class="title">Recent Comments в странична лента</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments в странична лента" />
</div>

## Модул Widget

<div class="screenshot white-bg">
    <div class="title">Модул Widget, настроен като жив чат за целия сайт</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Модул Widget, настроен като жив чат за целия сайт" />
</div>

| Настройка | Описание |
|---|---|
| **Widget** | Коментари, Live Chat, Collab Chat, Collab Chat + Comments или Image Chat. |
| **Thread Identifier** | Празната стойност дава на всяка страница собствена нишка: страница на статия използва нишката на статията, а други страници използват своя URL. Стойност кара всяка страница, на която модулът се показва, да споделя тази нишка, например `site-chat` за жив чат за целия сайт. |
| **Content Selector** | За Collab Chat и Image Chat — CSS селектор за елемента, към който да се прикачи. |

Модулът Widget поставя FastComments на страници, които плъгинът не покрива, като страници за контакт, категории и компоненти от трети страни. На страница със статия може да добави различен уиджет към нишката на статията, например жив чат до коментарите на плъгина. Той не повтаря уиджет, който страницата вече показва за същата нишка, така че модул Comments на статия, където плъгинът показва коментари, не изобразява нищо.