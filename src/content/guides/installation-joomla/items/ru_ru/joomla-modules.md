Пакет устанавливает четыре типа модулей. Joomla не размещает их ни на одной странице, пока вы это не сделаете.

| Модуль | Описание |
|---|---|
| **FastComments - Widget** | Комментарии, живой чат, коллаборативный чат или чат с изображениями на любой странице. |
| **FastComments - Recent Comments** | Последние комментарии по всему сайту. |
| **FastComments - Recent Discussions** | Страницы с последней активностью обсуждений. |
| **FastComments - Top Pages** | Ваши страницы с наибольшим количеством комментариев. |

## Добавление модуля

1. Перейдите в `Content > Site Modules` и нажмите `New`.
2. Выберите один из модулей `FastComments - ...`.
3. Выберите позицию шаблона, например боковую панель.
4. Используйте **Menu Assignment** и **Access**, чтобы выбрать страницы, на которых он отображается, и тех, кто его видит.
5. Сохраните.

Модули используют Tenant ID, регион и настройки SSO плагина. Recent Comments, Recent Discussions и Top Pages могут задавать собственный Tenant ID, а Recent Comments и Recent Discussions — количество отображаемых элементов (от 1 до 50). Вкладка Advanced содержит параметры Layout, Module Class и Caching, как у стандартных модулей.

<div class="screenshot white-bg">
    <div class="title">Recent Comments на боковой панели</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments на боковой панели" />
</div>

## Модуль Widget

<div class="screenshot white-bg">
    <div class="title">Модуль Widget, настроенный как живой чат для всего сайта</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Модуль Widget, настроенный как живой чат для всего сайта" />
</div>

| Настройка | Описание |
|---|---|
| **Widget** | Комментарии, Live Chat, Collab Chat, Collab Chat + Comments или Image Chat. |
| **Thread Identifier** | Пустое значение даёт каждой странице свою ветку: страница статьи использует ветку статьи, остальные страницы — свой URL. Заданное значение заставляет все страницы, где отображается модуль, использовать одну ветку, например `site-chat` для живого чата на всём сайте. |
| **Content Selector** | Для Collab Chat и Image Chat — CSS-селектор элемента, к которому выполняется привязка. |

Модуль Widget размещает FastComments на страницах, которые не охватывает плагин, например на страницах контактов, страницах категорий и в сторонних компонентах. На странице статьи он может добавить другой виджет к ветке статьи, например живой чат рядом с комментариями плагина. Он не повторяет виджет, который страница уже показывает для той же ветки, поэтому модуль Comments на статье, где плагин уже отображает комментарии, ничего не выведет.