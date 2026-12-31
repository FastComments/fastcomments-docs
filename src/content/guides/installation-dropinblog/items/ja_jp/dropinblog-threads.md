スニペットはすべての投稿で同じものであり、FastComments は各投稿ごとに個別のスレッドを保持します。デフォルトでは、ウィジェットはページのアドレスによってスレッドを識別します。DropInBlog の投稿にはそれぞれ固有のアドレス(例: `https://example.com/blog/my-first-post` や `https://example.com/blog/?p=my-first-post`)があるため、各投稿にはそれぞれのコメントが表示されます。

投稿のスラッグを変更したり、ブログを別のアドレスに移動したり、`?p=` を含まないクリーンな URL を投稿に与える DropInBlog の SEO Supercharger を有効にしたりすると、そのアドレスが変わります。すると、その投稿には新しい空のスレッドが表示され、既存のコメントは古いアドレスに紐付いたままになります。既存のコメントを新しいアドレスに移行するには、[ページの移行](/guide-migrations.html#migrating-pages)を、ブログ全体が新しいドメインに移行する場合は[ドメインの移行](/guide-migrations.html#migrating-domains)をご覧ください。

スレッドの識別方法の詳細、および固定の `urlId` を設定する方法については、[コメントとページ・記事の紐付けの仕組み](/guide-customizations-and-configuration.html#url-id)をご覧ください。