ウィジェットに次のような認証エラーが表示される場合があります:

<div class="screenshot white-bg">
    <div class="title">ドメイン設定が見つかりません</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="ドメイン設定が見つかりません" />
</div>

このエラーは、ページのドメインがFastCommentsアカウントで許可されたドメインのリストに含まれていないことを意味します。

コメントを表示する各ドメインを、アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に追加してください:

- 公開アドレス。`your-app.lovable.app` の形式です。BusinessおよびEnterpriseプランのワークスペースでは、`app-name.workspace-subdomain.lovable.app` の形式のアドレスを使用できます。
- カスタムドメイン(アプリに設定している場合)。Lovableは有料プランでカスタムドメインを提供しています。カスタムドメインがプライマリドメインとして設定されている場合、`lovable.app` のアドレスやアプリのその他のドメインはそこにリダイレクトされます。
- プレビュー(ウィジェットをプレビューにも表示したい場合)。プレビューには独自のアドレスがあります。プレビューを新しいタブで開き、ブラウザのアドレスバーからホスト名をコピーしてください。

`lovable.app` より前の部分を含む完全なホスト名を追加してください。`lovable.app` だけを追加しないでください。他のLovableユーザーのアプリも同じドメイン上で公開されているためです。

Lovableプロジェクト設定でURLサブドメインを変更すると、公開されたアプリは新しい `lovable.app` アドレスに移動します。新しいアドレスをFastCommentsアカウントに追加してください。