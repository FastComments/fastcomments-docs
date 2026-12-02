テンプレートからHTMLをレンダリングするフロントエンドや、FastCommentsフレームワークライブラリを使用しないフロントエンドでは、FastComments VanillaJSスクリプトを使ってウィジェットを読み込むことができます。テンプレートはストーリーの `uuid` をウィジェットコンテナの `data-story-uuid` 属性に書き込み、スクリプトはそれを `urlId` としてウィジェットに渡します。

コメントを表示したい位置で、ストーリーをレンダリングするテンプレートに以下を追加してください。`STORY_UUID` はストーリーの `uuid` を出力するテンプレート式に置き換えてください。

[inline-code-attrs-start title = 'Storyblok FastComments コード'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

FastCommentsにログインしている場合、上記のスニペットにはあなたのテナントIDが含まれています。そうでない場合は、`demo` をあなたのテナントIDに置き換えてください。

EUリージョンのアカウントの場合は、`https://cdn-eu.fastcomments.com/js/embed-v2.min.js` からスクリプトを読み込み、設定オブジェクトに `region: 'eu'` を追加してください。

ブラウザでストーリーを取得するシングルページアプリケーションでは、属性から読み取る代わりに、`story.uuid` を直接 `urlId` に渡してください。`@storyblok/api-client` は最新バージョンのChrome、Edge、Firefox、Safariをサポートしています。

FastCommentsには他のフロントエンドフレームワーク向けのライブラリもあります。いずれも同じ方法でストーリーUUIDを受け取る `urlId` オプションを備えています:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)