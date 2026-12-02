Када више секција дели исти шаблон распореда, виџет може бити додат на распоред једном уместо на сваки шаблон уноса. Распоред се такође приказује и за шаблоне који не припадају уносу, па умотајте код у проверу променљиве `entry`:

[inline-code-attrs-start title = 'Craft CMS исечак распореда'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Craft обезбеђује променљиву `entry` када приказује захтев за URL уноса. Ово укључује уносе у појединачним секцијама, као што је почетна страница изграђена као single, тако да те странице такође приказују виџет. Да бисте ограничили коментаре на одређене секције, додајте виџет у шаблоне тих секција као што је описано у [Додавање виџета у шаблон уноса](#craft-cms-add-widget) уместо тога.

Шаблон који додељује сопствену променљиву названу `entry` помоћу `{% set %}` такође пролази ову проверу.

Користите или овај метод или метод по секцији, а не оба, како виџет не би био приказан два пута на истој страници.