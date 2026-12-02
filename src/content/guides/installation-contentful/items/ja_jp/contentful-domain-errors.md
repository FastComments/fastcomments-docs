ウィジェットに以下のような認証エラーが表示される場合があります:

<div class="screenshot white-bg">
    <div class="title">ドメイン設定が見つかりません</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="ドメイン設定が見つかりません" />
</div>

このエラーは、ページのドメインがFastCommentsアカウントで許可されたドメインのリストに含まれていないことを意味します。

Contentfulのエントリをレンダリングするフロントエンドのドメインを、アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に追加してください。ウィジェットはフロントエンドのページ上で動作するため、Contentful自身のドメインを追加する必要はありません。ステージングやプレビュー環境など、サイトが他のドメインからも提供されている場合は、それらのドメインも追加してください。