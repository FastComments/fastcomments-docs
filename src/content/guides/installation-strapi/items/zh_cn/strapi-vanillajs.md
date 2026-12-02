不使用 React 的前端（如 Astro、Nuxt 或服务端渲染模板）可以通过 FastComments 脚本加载评论组件。渲染条目的模板将条目的 `documentId` 写入 `data-entry-id` 属性，脚本将其作为 `urlId` 传递给组件：

[inline-code-attrs-start title = 'Strapi FastComments 代码'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-entry-id="ENTRY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

如果您已登录 FastComments，上面的代码片段中已包含您的租户 ID。否则，请将 `demo` 替换为您的租户 ID。

将 `ENTRY_DOCUMENT_ID` 替换为条目 `documentId` 的模板表达式。例如，在 Astro 组件中该属性写作 `data-entry-id={article.documentId}`，在 Vue 模板中写作 `:data-entry-id="article.documentId"`。

如果您的 FastComments 账户位于欧盟（EU）区域，请从 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` 加载脚本，并在传递给 `window.FastCommentsUI` 的对象中添加 `region: 'eu'`。

FastComments 还为其他框架提供了组件库，包括 [Astro](/guide-lib-astro.html)、[Vue](/guide-lib-vue-next.html) 和 [Svelte](/guide-lib-svelte.html)。使用这些库时，请将 `documentId` 作为评论组件的 `urlId` 选项传入。