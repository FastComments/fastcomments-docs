Smart Snippetは、DropInBlogをJS埋め込みで追加したサイト、つまりDropInBlogの `Code & Layout` にある `Blog Script` と `Blog Container` を使用しているサイトで動作します。DropInBlogがコメントセクションを投稿コンテンツの直後に配置するため、この方法が推奨されます。

JS埋め込みを使用しているサイトでは、代わりにFastCommentsのコードを、DropInBlogのコードの隣にある自サイトのページに追加することもできます。コメントセクションをブログコンテナの外に配置したい場合、例えばDropInBlogがレンダリングしないページレイアウトの一部に配置したい場合は、この方法を使用してください。両方の方法を使用すると、コメントセクションが2回追加されるため、どちらか一方のみを使用してください。

DropInBlogは投稿リストとすべての投稿を同じページに表示し、アドレスに `?p=` と投稿のスラッグを追加することで投稿を開きます。以下のコードは、アドレスに `?p=` が含まれている場合にのみコメントセクションを読み込むため、投稿リストやカテゴリページには表示されません。ブログでDropInBlogのSEO Superchargerを使用してクリーンな投稿URLにしている場合、アドレスに `?p=` が含まれないため、代わりにSmart Snippetを使用してください。

以下のコードをブログページのHTMLに、`Blog Container` の直後に貼り付けてください:

[inline-code-attrs-start title = 'FastCommentsを含むDropInBlog JS埋め込み'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

最初の行は、すでにページ上に存在する `Blog Container` です。DropInBlogの `Blog Script` は元の場所にそのまま残してください。

この方法では、コメントセクションは `Back to Blog` リンクや関連投稿など、DropInBlogが投稿のためにレンダリングするすべての要素の下に表示されます。投稿コンテンツの直後に表示したい場合は、Smart Snippetを使用してください。