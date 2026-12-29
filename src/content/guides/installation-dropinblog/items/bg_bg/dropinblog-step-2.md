Отваря се редакторът на снипети. Над областта със съдържание изберете `Code View`, след което поставете следния код в областта със съдържание:

[inline-code-attrs-start title = 'DropInBlog FastComments Smart Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

Когато сте влезли в FastComments, снипетът съдържа вашия tenant ID вместо `demo`. Ако все още показва `tenantId: 'demo'`, влезте в акаунта си и презаредете тази страница, или заменете `demo` с вашия tenant ID.

Под `Snippet Name` вдясно въведете име, например `FastComments`. Името се показва само в DropInBlog. Оставете `Active` включен.

<div class="screenshot white-bg">
    <div class="title">Кодът на FastComments в редактора на снипети</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="Кодът на FastComments, поставен в Code View на редактора на Smart Snippet в DropInBlog" />
</div>

Когато снипетът бъде запазен, редакторът преформатира кода и добавя `<br>` вътре в `<div>`. Това не влияе на секцията с коментари.