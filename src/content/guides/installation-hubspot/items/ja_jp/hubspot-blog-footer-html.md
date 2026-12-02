ブログ設定の `Templates` タブには、`Header HTML` と `Footer HTML` のセクションがあります。HubSpot は Footer HTML を `standard_footer_includes` という HubL 変数を通じて出力します。この変数は、ページテンプレートやブログテンプレートで、閉じタグ `</body>` の前に配置することが必須となっています。ここに追加したコードは、ブログ投稿テンプレートを編集することなく、すべての投稿で実行されます。

1. HubSpot アカウントで、上部ナビゲーションバーの設定アイコンをクリックします。
2. 左側のサイドバーで、`Content` > `Blog` に移動します。
3. アカウントに複数のブログがある場合は、`Current view` ドロップダウンメニューで対象のブログを選択します。
4. `Templates` タブをクリックします。
5. `Use custom header/footer HTML for blog posts` を選択します。このオプションを選択しない場合、Footer HTML はブログ一覧ページにも適用され、一覧ページ自体にコメントスレッドが表示されてしまいます。
6. 以下のスニペットをブログ投稿用の footer HTML に貼り付けます。
7. 左下の `Save` をクリックします。

[inline-code-attrs-start title = 'HubSpot ブログフッター HTML スニペット'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // ウィジェットは、このセレクターに一致する最初の要素の後に挿入されます。
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

`demo` を自分のテナント ID に置き換えてください。テナント ID は [FastComments アカウントのコードスニペット](https://fastcomments.com/auth/my-account/get-acct-code) で確認できます。

このスクリプトは、ページ上の最初の `<article>` 要素の後にウィジェットを配置します。ブログ投稿テンプレートで投稿が `<article>` 要素で囲まれていない場合は、`afterSelector` を、コメントをその後に表示したい要素(投稿本文のコンテナーなど)に一致する CSS セレクターに設定してください。一致する要素がない場合、ウィジェットは `<main>` 要素の末尾に追加され、`<main>` 要素が存在しない場合はページの末尾に追加されます。

`fastcomments-widget` という ID を持つ要素がページ上に既に存在する場合、スクリプトはその要素の中にウィジェットを描画します。

`urlId` はページのパスに設定されるため、各投稿はそれぞれ固有のコメントスレッドを持ち、クエリパラメーターや別のドメインによって別のスレッドが作成されることはありません。投稿の URL スラッグを変更するとパスが変わり、その投稿に対して新しい空のスレッドが開始されます。[コード化されたブログ投稿テンプレート](#hubspot-blog-post-template) の方法では、代わりに投稿 ID によってスレッドを識別します。