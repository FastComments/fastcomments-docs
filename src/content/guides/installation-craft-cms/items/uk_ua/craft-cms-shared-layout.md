Коли кілька розділів використовують спільний шаблон макета, віджет можна додати до макета один раз, замість того щоб додавати його до кожного шаблону запису. Макет також рендериться для шаблонів, які не належать до запису, тому обгорніть код перевіркою змінної `entry`:

[inline-code-attrs-start title = 'Фрагмент для Craft CMS Layout'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Craft надає змінну `entry`, коли рендерить запит за URL-адресою запису. Це включає записи в одиночних розділах, наприклад головну сторінку, створену як single, тому віджет також відображається на цих сторінках. Щоб обмежити коментарі певними розділами, додайте віджет до шаблонів цих розділів, як описано в [Додавання віджета до шаблону запису](#craft-cms-add-widget), замість цього.

Шаблон, який присвоює власну змінну з іменем `entry` за допомогою `{% set %}`, також пройде цю перевірку.

Використовуйте або цей метод, або метод для окремих розділів, але не обидва одночасно, щоб віджет не виводився двічі на одній сторінці.