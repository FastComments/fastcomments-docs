ウィジェットに以下のような認証エラーが表示される場合があります:

<div class="screenshot white-bg">
    <div class="title">ドメイン設定が見つかりません</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="ドメイン設定が見つかりません" />
</div>

このエラーは、ページのドメインがFastCommentsアカウントで許可されたドメインのリストに含まれていないことを意味します。

Storyblokのストーリーをレンダリングするフロントエンドのドメインを、アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に追加してください。ステージング環境のデプロイやビジュアルエディターが使用するプレビューURLなど、サイトが他のドメインからも提供されている場合は、それらのドメインも追加するか、[ビジュアルエディターのプレビュー](#storyblok-visual-editor)で説明されているように、それらのドメイン上でウィジェットを非表示にしてください。