ウィジェットに以下のような認証エラーが表示される場合があります:

<div class="screenshot white-bg">
    <div class="title">ドメイン設定が見つかりません</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="ドメイン設定が見つかりません" />
</div>

このエラーは、ページのドメインがFastCommentsアカウントで許可されたドメインのリストに含まれていないことを意味します。

アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)でドメインを追加してください。Pantheonの場合、サイトがそれらの環境で閲覧される場合は、`Environments and Domains`に記載されているDev、Test、Live、Multidev環境の`pantheonsite.io`プラットフォームドメインも含める必要があります。