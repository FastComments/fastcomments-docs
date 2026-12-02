Astro、Nuxt、サーバーレンダリングのテンプレートなど、React を使用しないフロントエンドでも、FastComments スクリプトを使ってウィジェットを読み込むことができます。投稿をレンダリングするテンプレートがドキュメントの `_id` を `data-document-id` 属性に書き込み、スクリプトがそれを `urlId` としてウィジェットに渡します:

[inline-code-attrs-start title = 'Sanity FastComments コード'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

FastComments にログインしている場合、上記のスニペットにはあなたのテナント ID が含まれています。ログインしていない場合は、`demo` をあなたのテナント ID に置き換えてください。

`SANITY_DOCUMENT_ID` は、公開されたドキュメントの `_id` を出力するテンプレート式に置き換えてください。例えば、Astro コンポーネントでは `data-document-id={post._id}`、Vue テンプレートでは `:data-document-id="post._id"` のように記述します。

FastComments アカウントが EU リージョンにある場合は、スクリプトを `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` から読み込み、`window.FastCommentsUI` に渡すオブジェクトに `region: 'eu'` を追加してください。

FastComments は、[Astro](/guide-lib-astro.html)、[Vue](/guide-lib-vue-next.html)、[Svelte](/guide-lib-svelte.html) など、他のフレームワーク向けのコンポーネントライブラリも提供しています。これらのライブラリでは、コメントウィジェットの `urlId` オプションとして `_id` を渡します。