テンプレートからHTMLをレンダリングするフロントエンドや、FastCommentsのフレームワークライブラリを使用しないフロントエンドでは、FastComments VanillaJSスクリプトを使ってウィジェットを読み込むことができます。テンプレートはエントリーの `sys.id` をウィジェットコンテナの `data-entry-id` 属性に書き込み、スクリプトはそれを `urlId` としてウィジェットに渡します。

コメントを表示したい位置で、エントリーをレンダリングするテンプレートに以下を追加してください。`ENTRY_ID` はエントリーの `sys.id` を出力するテンプレート式に置き換えてください。

[inline-code-attrs-start title = 'Contentful FastComments コード'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

FastCommentsにログインしている場合、上記のスニペットにはあなたのテナントIDが含まれています。ログインしていない場合は、`demo` をあなたのテナントIDに置き換えてください。

EUリージョンのアカウントの場合は、スクリプトを `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` から読み込み、設定オブジェクトに `region: 'eu'` を追加してください。

ブラウザ上で `contentful` ライブラリを使ってエントリーを取得するシングルページアプリケーションでは、属性から読み取る代わりに、`entry.sys.id` を直接 `urlId` に渡してください。

FastCommentsには他のフロントエンドフレームワーク向けのライブラリもあります。いずれも同じ方法でエントリーIDを受け取る `urlId` オプションを備えています:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)