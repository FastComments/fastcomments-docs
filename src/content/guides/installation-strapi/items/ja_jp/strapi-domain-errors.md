ウィジェットに次のような認証エラーが表示される場合があります:

<div class="screenshot white-bg">
    <div class="title">ドメイン設定が見つかりません</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="ドメイン設定が見つかりません" />
</div>

このエラーは、ページのドメインが FastComments アカウントで許可されたドメインのリストに含まれていないことを意味します。

Strapi コンテンツを表示するフロントエンドのドメインを、アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に追加してください。ウィジェットはフロントエンドのページ上で動作するため、Strapi 管理パネルや API のドメインは不要です。