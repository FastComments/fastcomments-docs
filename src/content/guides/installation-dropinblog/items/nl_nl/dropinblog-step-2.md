De snippet-editor opent. Selecteer boven het inhoudsgebied `Code View` en plak de volgende code in het inhoudsgebied:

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

Wanneer je bent ingelogd bij FastComments, bevat de snippet jouw tenant ID in plaats van `demo`. Als er nog steeds `tenantId: 'demo'` staat, log dan in en herlaad deze pagina, of vervang `demo` door jouw tenant ID.

Voer onder `Snippet Name` aan de rechterkant een naam in, zoals `FastComments`. De naam wordt alleen binnen DropInBlog weergegeven. Laat `Active` ingeschakeld.

<div class="screenshot white-bg">
    <div class="title">FastComments Code in de Snippet-editor</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="De FastComments-code geplakt in de Code View van de DropInBlog Smart Snippet-editor" />
</div>

Wanneer de snippet wordt opgeslagen, herformatteert de editor de code en voegt een `<br>` toe binnen de `<div>`. Dit heeft geen invloed op het commentaargedeelte.