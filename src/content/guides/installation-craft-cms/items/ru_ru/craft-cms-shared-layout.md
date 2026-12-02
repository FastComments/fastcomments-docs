Когда несколько разделов используют общий шаблон макета, виджет можно добавить в макет один раз вместо каждого шаблона записи. Макет также рендерится для шаблонов, не относящихся к записи, поэтому оберните код проверкой переменной `entry`:

[inline-code-attrs-start title = 'Фрагмент для макета Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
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
{% endif %}
[inline-code-end]

Craft предоставляет переменную `entry` при рендеринге запроса к URL записи. Это касается и записей в одиночных разделах, например главной страницы, построенной как single, поэтому виджет отображается и на этих страницах. Чтобы ограничить комментарии определёнными разделами, добавьте виджет в шаблоны этих разделов, как описано в разделе [Добавление виджета в шаблон записи](#craft-cms-add-widget).

Шаблон, который сам присваивает переменную с именем `entry` с помощью `{% set %}`, также пройдёт эту проверку.

Используйте либо этот метод, либо метод для каждого раздела, но не оба сразу, чтобы виджет не выводился дважды на одной странице.