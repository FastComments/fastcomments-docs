Настройки плагина находятся в `System > Manage > Plugins > Content - FastComments`. Модули используют Tenant ID плагина, регион и настройки SSO, поэтому их нужно вводить только в этом месте.

<div class="screenshot white-bg">
    <div class="title">Настройки плагина</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Настройки плагина" />
</div>

## Вкладка Plugin

| Настройка | Описание |
|---|---|
| **Tenant ID** | Ваш FastComments Tenant ID, из раздела [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Обязательно. |
| **API Secret** | С той же страницы. Нужен для Secure SSO, синхронизации страниц и email авторов. |
| **Data Region** | **United States** для аккаунтов на fastcomments.com, **European Union** для аккаунтов на eu.fastcomments.com. **Custom** показывает поля CDN URL и Site URL для выделенного развертывания. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments или Image Chat. См. Commenting Styles. |
| **Comment Counts in Listings** | Показывает количество комментариев каждой статьи в представлениях категорий, блога, избранных материалов и архива. |

## Вкладка Where to Show

| Настройка | Описание |
|---|---|
| **Who Sees Comments** | Уровень доступа, необходимый посетителю для просмотра комментариев и их количества. По умолчанию Public. |
| **Categories** | Все категории, только выбранные категории или все, кроме выбранных. Подкатегории не включаются автоматически. |

Используйте **Who Sees Comments**, чтобы ограничить комментарии для группы пользователей. Собственная настройка **Access** плагина в правой колонке должна оставаться Public, так как вебхуки FastComments обращаются к сайту как гость.

Каждая статья может переопределить эти правила на своей вкладке FastComments в редакторе статьи. См. Per-Article Settings.

## Идентификаторы веток

Ветка комментариев каждой статьи идентифицируется как `joomla-article-<id>`, используя числовой ID статьи, поэтому ветка остается той же при изменении заголовка, алиаса или категории статьи. URL страницы, отправляемый вместе с веткой, — это канонический URL статьи, без параметров отслеживания, таких как `utm_source`.

<sup>Примечание!</sup> Виджет комментариев отображается только на странице отдельной статьи. В представлениях категорий, блога, избранных материалов и архива отображается количество комментариев, если включена опция **Comment Counts in Listings**.