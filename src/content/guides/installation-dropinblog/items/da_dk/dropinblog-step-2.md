Snippet-editoren åbnes. Over indholdsområdet skal du vælge `Code View` og derefter indsætte følgende kode i indholdsområdet:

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

Når du er logget ind på FastComments, indeholder snippet'en din tenant-ID i stedet for `demo`. Hvis den stadig viser `tenantId: 'demo'`, skal du logge ind og genindlæse denne side eller erstatte `demo` med din tenant-ID.

Under `Snippet Name` til højre skal du indtaste et navn såsom `FastComments`. Navnet vises kun inde i DropInBlog. Lad `Active` være slået til.

<div class="screenshot white-bg">
    <div class="title">FastComments-kode i Snippet-editoren</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="FastComments-koden indsat i Code View i DropInBlog Smart Snippet-editoren" />
</div>

Når snippet'en gemmes, omformaterer editoren koden og tilføjer et `<br>` inde i `<div>`. Dette påvirker ikke kommentarsektionen.