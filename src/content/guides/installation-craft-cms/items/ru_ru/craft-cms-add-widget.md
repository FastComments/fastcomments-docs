Откройте шаблон записи и добавьте следующий код там, где должны появляться комментарии, обычно после тела записи.

[inline-code-attrs-start title = 'Фрагмент кода для шаблона записи Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

Замените `demo` на ваш tenant ID, который показан в [фрагменте кода в вашем аккаунте FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Если шаблон расширяет макет с помощью `{% extends %}`, разместите код внутри блока `{% block %}`, который выводит содержимое страницы. Twig не позволяет шаблону, расширяющему другой шаблон, выводить содержимое вне блоков.

В этом фрагменте используются следующие свойства записи:

- `entry.id`: ID элемента записи. Он используется как [urlId](/guide-customizations-and-configuration.html#url-id), поэтому ветка комментариев остаётся привязанной к записи при изменении её slug или параметра `Entry URI Format` раздела.
- `entry.url`: полный URL записи. FastComments использует его для ссылок на запись в письмах уведомлений и на странице модерации.
- `entry.title`: заголовок записи, сохраняемый вместе с веткой для использования в инструментах модерации.

Фильтр `e('js')` экранирует значения, чтобы кавычки в заголовке или URL не нарушали строку JavaScript.

Сохраните шаблон и откройте запись из раздела. Виджет комментариев появится там, где был добавлен код.