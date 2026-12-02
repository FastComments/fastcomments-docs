不使用 React 的前端，例如 Astro、Nuxt 或伺服器端渲染的模板，可以透過 FastComments 腳本載入小工具。渲染文章的模板會將文件的 `_id` 寫入 `data-document-id` 屬性，腳本再將其以 `urlId` 傳遞給小工具：

[inline-code-attrs-start title = 'Sanity FastComments 程式碼'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-document-id="SANITY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-document-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

如果您已登入 FastComments，上述程式碼片段已包含您的租戶 ID。否則，請將 `demo` 替換為您的租戶 ID。

請將 `SANITY_DOCUMENT_ID` 替換為模板中取得文件已發佈 `_id` 的表達式。例如，在 Astro 元件中該屬性寫作 `data-document-id={post._id}`，而在 Vue 模板中寫作 `:data-document-id="post._id"`。

如果您的 FastComments 帳號位於 EU 區域，請從 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` 載入腳本，並在傳遞給 `window.FastCommentsUI` 的物件中加入 `region: 'eu'`。

FastComments 也為其他框架提供元件庫，包括 [Astro](/guide-lib-astro.html)、[Vue](/guide-lib-vue-next.html) 和 [Svelte](/guide-lib-svelte.html)。使用這些元件庫時，請將 `_id` 作為留言小工具的 `urlId` 選項傳入。