ウィジェットに以下のような認証エラーが表示される場合があります:

<div class="screenshot white-bg">
    <div class="title">ドメイン設定が見つかりません</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="ドメイン設定が見つかりません" />
</div>

このエラーは、ページのドメインがお使いのFastCommentsアカウントで許可されたドメインのリストに含まれていないことを意味します。

MkDocsサイトが公開されているドメインを、アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に追加してください。`mkdocs serve` で起動したローカルプレビューは追加する必要がありません。