Поставете следния код във файла на мястото, където трябва да е секцията с коментари, например директно преди затварящия таг `</body>`:

[inline-code-attrs-start title = 'FastComments код за Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Когато сте влезли във FastComments, снипетът съдържа вашия tenant ID вместо `demo`. Ако все още показва `tenantId: 'demo'`, влезте в профила си и презаредете тази страница, или заменете `demo` с вашия tenant ID.

`<div>` е контейнерът, в който се визуализира уиджетът. За да поставите секцията с коментари на друго място на страницата, преместете `<div>` и задръжте двата тага `<script>` след него.