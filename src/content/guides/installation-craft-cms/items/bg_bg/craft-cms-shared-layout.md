Когато няколко секции споделят шаблон за оформление (layout), уиджетът може да бъде добавен към оформлението веднъж, вместо към всеки шаблон на запис. Оформлението се рендерира и за шаблони, които не принадлежат към запис, затова обградете кода с проверка за променливата `entry`:

[inline-code-attrs-start title = 'Фрагмент за оформлението в Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Craft предоставя променливата `entry`, когато рендерира заявка за URL адреса на запис. Това включва записи в единични секции, като например начална страница, изградена като single, така че тези страници също показват уиджета. За да ограничите коментарите до конкретни секции, добавете уиджета към шаблоните на тези секции, както е описано в [Добавяне на уиджета към шаблона на записа](#craft-cms-add-widget), вместо това.

Шаблон, който задава собствена променлива с име `entry` чрез `{% set %}`, също преминава тази проверка.

Използвайте или този метод, или метода за отделна секция, но не и двата, за да не се извежда уиджетът два пъти на една и съща страница.