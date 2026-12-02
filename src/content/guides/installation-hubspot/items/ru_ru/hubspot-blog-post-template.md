Шаблон записи блога с кодом (файл шаблона с аннотацией `templateType: blog_post`) может отображать виджет с помощью HubL. Этот метод устанавливает `urlId` равным ID записи, который не меняется при изменении URL-слага записи.

Создание и редактирование шаблонов в дизайн-менеджере требует разрешения Design tools в HubSpot.

1. В своём аккаунте HubSpot перейдите в `Content` > `Design Manager`. Если в вашем аккаунте есть меню `More`, перейдите в `More` > `Content` > `Design Manager`.
2. В поиске нажмите на шаблон записи блога, который использует ваш блог. Шаблон откроется в редакторе кода.
3. Найдите блок, который выводит модуль комментариев HubSpot. В базовой теме HubSpot он выглядит так:

[inline-code-attrs-start title = 'Модуль комментариев HubSpot в шаблоне записи блога'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. Замените этот блок на фрагмент кода ниже. Если в шаблоне нет блока комментариев, добавьте фрагмент после элемента, который выводит `content.post_body`.

[inline-code-attrs-start title = 'Фрагмент кода для шаблона записи блога HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. Используйте выпадающий список `Preview` для проверки шаблона, затем нажмите `Publish changes`.

Замените `demo` на ID вашего тенанта, который показан в [фрагменте кода в вашем аккаунте FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Фрагмент кода использует следующие переменные HubL:

- `content.id`: уникальный ID записи блога. Он используется как [urlId](/guide-customizations-and-configuration.html#url-id), поэтому у каждой записи своя ветка обсуждения.
- `content.absolute_url`: полный URL записи. FastComments использует его для ссылок на запись в письмах-уведомлениях и на странице модерации.
- `content.name`: заголовок записи, который сохраняется вместе с веткой для использования в инструментах модерации.

Фильтр `escape_js` экранирует значения, чтобы кавычки в заголовке или URL не нарушали строку JavaScript.

Если шаблон записи блога принадлежит теме, которую нельзя редактировать напрямую, например теме, установленной из маркетплейса HubSpot, документация HubSpot по [дочерним темам](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) описывает, как создать дочернюю тему и переопределить шаблоны родительской темы. Количество дочерних тем, которые может иметь аккаунт, зависит от подписки HubSpot.