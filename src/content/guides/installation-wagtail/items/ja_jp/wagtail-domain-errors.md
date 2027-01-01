ウィジェットに次のような認証エラーが表示される場合があります:

<div class="screenshot white-bg">
    <div class="title">ドメイン設定が未完了</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="ドメイン設定が未完了" />
</div>

このエラーは、ページのドメインがFastCommentsアカウントで許可されたドメインのリストに含まれていないことを意味します。

Wagtailサイトが提供されているドメインを、アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に追加してください。プロジェクトに `Settings` → `Sites` の下に複数のサイトがある場合や、別のステージングドメインがある場合は、コメントを読み込むべき各ドメインを追加してください。

ウィジェットは、ドメインとして追加しなくても `localhost` 上で動作します。