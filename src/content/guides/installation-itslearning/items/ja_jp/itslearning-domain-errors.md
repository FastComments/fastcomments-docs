ウィジェットに次のような認証エラーが表示される場合があります:

<div class="screenshot white-bg">
    <div class="title">ドメイン設定が見つかりません</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="ドメイン設定が見つかりません" />
</div>

このエラーは、ページのドメインが FastComments アカウントで許可されたドメインのリストに含まれていないことを意味します。

itslearning からの LTI 起動では `fastcomments.com` が提供するページ上にコメントスレッドが読み込まれるため、LTI 起動のために itslearning のドメインを追加する必要はありません。

他のページに FastComments ウィジェットのコードを直接埋め込む場合は、アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)にそれらのページのドメインを追加してください。